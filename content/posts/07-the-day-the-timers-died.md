---
title: "The Day the Timers Died"
date: 2026-12-09T15:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "Debugging a silent Argo CD regression, and why the fleet is webhook-driven now"
ShowBreadCrumbs: false
showToc: true
tags: ["argocd", "debugging", "webhooks", "incident", "gitops"]
categories: ["Home Lab Series", "Story Time"]
---

## The Merge That Bit Back

Two posts ago I promised that one of those trusting Renovate merges would eventually bite. This is that story — and it is the best kind of incident: nothing was down, nothing errored, and everything was wrong.

The merge in question: an Argo CD chart bump, from the 10.18 line to 10.20 — a patch-level application upgrade, v3.6.1 to v3.6.4. CI validated it. The sync went green. Argo CD restarted itself into the new version and kept running. By every signal the platform emits, this was a non-event.

The first symptom appeared the same morning, disguised as my own impatience: a freshly pushed commit was not deploying. Status said `Synced`, health said `Healthy` — but synced to a revision from before my push. No sync error. No degraded state. Just a platform calmly insisting that nothing new existed.

---

## Nothing Fails Like Nothing Failing

The debugging session is worth retelling because every hypothesis died by evidence.

The application's `reconciledAt` timestamp had simply **stopped advancing**. Not slowed — stopped. The reconciliation interval was configured at six minutes; eleven minutes had passed without an attempt. Meanwhile ten other applications reconciled exactly on schedule.

Hypotheses, in order of death:

* **Repo server hanging on fetch?** Its logs showed no fetch attempt at all — the controller never even asked.
* **Resource pressure?** The node has history here (post four), but the controller sat at four millicores, far below any limit.
* **A stray annotation?** The stalled app carried a leftover annotation an unaffected app also carried. Correlation without discrimination — dismissed.
* **Errors anywhere?** `grep -iE "error|warn"` across the controller logs for the entire window: empty.

Then the pattern: the two stalled applications were exactly the two watching *the repository that had just received a push*. The apps with work to do were the apps that stopped working.

And it spread. Over the following hour, the stall claimed application after application — ten of twelve, each with `reconciledAt` frozen mid-morning, each perfectly green. The per-application refresh timers were dying one by one, silently, after firing a few times post-upgrade. A manual refresh annotation revived any of them instantly — and their timers eventually died again.

I did not find the root cause in Argo CD's code, and upstream issues in the same area exist without an exact match. For operating purposes the diagnosis sufficed: **the version I upgraded to progressively loses its polling timers, and no signal exposes it.** This is the failure mode monitoring cannot save you from — a system that fails by *doing nothing* looks identical to a system with nothing to do.

---

## Webhooks: The Fix That Should Have Been the Architecture

The honest realization: polling was always the wrong model, and the regression merely forced the correction.

Argo CD's API server accepts GitHub webhooks. On push, GitHub calls the already-public endpoint from post three, Argo matches the repository to its applications and refreshes them immediately — through the same code path as a manual refresh, which the incident had just proven alive while the timers were dead. The bug and the fix did not even share a mechanism.

The migration was one secret and seven `POST /repos/.../hooks` calls, and the secret itself rolled out through the machinery it improves: committed to the config repository, synced by Argo — the last important deployment this platform ever performed at polling speed.

Results, measured on the next pushes:

* **Before:** up to six minutes from push to sync
* **After:** refresh requested the *same second* GitHub delivers; config changes live in under thirty seconds

With webhooks primary, polling demoted to a once-per-hour fallback — not zero, deliberately: GitHub does not retry failed webhook deliveries, so a push that arrives while the platform is down would otherwise wait for the *next* push. The hourly sweep is the net under the net. And the Renovate bump that started all this? Pinned back to the 10.18 line, with a manifest comment explaining why, so future-me does not merge the re-bump Renovate will inevitably open before upstream fixes the regression.

Three lessons, compressed:

* **Green is not evidence.** `Synced/Healthy` describes the last reconciliation, and says nothing about whether reconciliation still happens. Staleness — `reconciledAt` age — is the signal worth watching.
* **Event-driven beats polling even when polling works.** The latency win alone justified webhooks; surviving a timer regression was the bonus.
* **Patch versions are versions.** v3.6.1 to v3.6.4 broke the platform's central nervous system. CI validated the manifests rendered correctly — nothing validates *behavior* except time in production. On a one-node platform, production is where you find out.

**A system that fails silently has not failed yet — it is failing continuously.**
