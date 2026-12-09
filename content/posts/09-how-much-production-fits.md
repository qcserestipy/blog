---
title: "How Much Production Actually Fits?"
date: 2026-12-09T17:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "Grading the experiment: what transferred, what didn't, and what 'production-grade' means at home"
ShowBreadCrumbs: false
showToc: true
tags: ["homelab", "retrospective", "platform-engineering", "gitops"]
categories: ["Home Lab Series", "Opinion"]
---

## Answering the Opening Question

The first post of this series asked: **how much production can fit into a home lab?** Eight posts later, one Mac Mini, one kind cluster, and a dozen Argo CD applications constitute an answer. Time to grade it honestly.

What the platform does today, with zero scheduled human involvement:

* Every change deploys through Git — webhook-triggered, synced in seconds, self-healed against drift
* Dependency updates arrive as pull requests, pre-validated by CI that renders exactly what Argo CD will render
* TLS certificates renew, validate, deploy, and verify themselves against the live endpoints
* Metrics, logs, and dashboards cover the platform; an independent prober watches it from outside the cluster
* The host backs up stateful workloads nightly

My recurring operational duty has shrunk to one activity: reviewing pull requests the platform opens against itself.

---

## The Rebuild Claim, Tested

Post two called an untested disaster recovery story *a hypothesis, not a story*. The hypothesis got its test — not as a drill, but as a necessity: a Kubernetes version upgrade meant discarding the kind cluster entirely and rebuilding from scratch.

The promise held. Fresh cluster, vanilla Argo CD, two manifests applied — and the fleet reassembled itself from Git: the control plane reconfigured itself, the root app discovered every repository, applications turned green in dependency order. The gaps that surfaced were exactly the ones the design predicted: the handful of bootstrap-order quirks around repository credentials and CRD timing, each now documented where it bit.

Since the rebuild, the claim is no longer a design goal. It is an executed procedure. That one event retired more anxiety than any amount of monitoring ever could.

---

## What Transferred, What Didn't

**Transferred cleanly from production practice:**

* **GitOps as the only write path.** Not one component is managed outside Git. This transferred so completely that `kubectl apply` now feels like vandalism.
* **PR-driven everything.** Renovate, Image Updater, certificate renewal — the platform proposes, a human (or a green checkmark) approves.
* **CI that tests the deployed artifact.** Rendering what Argo renders caught real bugs before they gated a single PR.
* **Credential elimination over credential management.** OIDC federation where possible, short-lived tokens where not, standing secrets only where accepted deliberately.
* **Writing decisions down.** The accepted-risks list, the why-comments in manifests, this blog itself.

**Deliberately did not transfer — and the honesty matters:**

* **High availability.** One node, one host, one apartment. A power cut is an outage. Production solves this with money; a home lab solves it with acceptance.
* **Secrets encryption.** Plaintext in private repos, documented in post three, unchanged and unregretted.
* **A staging environment.** Every merge deploys to the only environment. CI narrows the risk; the timer incident of post seven proved it cannot eliminate behavioral regressions. In production this is the strongest argument for progressive delivery; at home, it is an accepted thrill.
* **The watcher-of-the-watcher chain.** It terminates at a Mac Mini in my living room.

The pattern in the second list: everything that did not transfer was *priced out consciously*, not forgotten. That distinction is the actual thesis of this series. A production mindset in a home lab does not mean replicating production infrastructure. It means **knowing, for every gap between your platform and a real one, whether you chose that gap**.

---

## What the Constraint Taught

Would any of this have been learned faster on real infrastructure? The opposite. The 16 GB budget forced an understanding of resource profiles that autoscalers hide. The single node turned every noisy-neighbor effect into a lesson. The absence of staging made CI honest. The missing cert-manager forced me through ACME, DNS-01, IAM federation, and rate limits by hand — and the automation built on that understanding is automation I can debug at 2 a.m.

Constraints are a curriculum. The lab did not get close to production *despite* the Mac Mini. It got close *because* squeezing production practices into a Mac Mini requires actually understanding them.

So: how much production fits into a home lab?

**All of the discipline. None of the redundancy. And the discipline was always the hard part.**

The experiment continues — the platform still opens PRs against itself, upstream will eventually fix the regression that post seven pinned away, and somewhere in the backlog a parked Crossplane repository waits for its comeback. The system keeps breathing.

**Automation or nothing — and it turns out a home lab can afford automation.**
