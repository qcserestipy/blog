---
title: "Updates While You Sleep"
date: 2026-12-09T13:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "Renovate and Argo CD Image Updater: dependency automation with guardrails"
ShowBreadCrumbs: false
showToc: true
tags: ["renovate", "argocd-image-updater", "automation", "gitops", "homelab"]
categories: ["Home Lab Series"]
---

## Clusters Rot

The default fate of a home lab is decay. The platform gets built in an enthusiastic weekend, versions are current for a month, and two years later nothing can be upgraded anymore because every component is five major versions behind and the upgrade paths have closed.

Production platforms do not get to rot, because dependency updates are automated. The same machinery fits in a home lab, and the GitOps foundation makes it almost free: since every version is pinned in Git, *updating* is just *committing*.

Two tools split the work:

* **Renovate** watches chart and dependency versions across all repositories
* **Argo CD Image Updater** watches container registries for new application images

Both produce the same output: a pull request. Nothing updates itself silently. The cluster changes only when a commit lands on `main` — automation proposes, Git disposes.

---

## Renovate, Self-Hosted the GitOps Way

Renovate runs *inside the cluster* as a CronJob, deployed by Argo CD from the official chart — the platform maintaining the platform.

The authentication is the one genuinely fiddly part. Instead of a long-lived personal access token, Renovate authenticates as a **GitHub App** and mints a short-lived installation token for each run. An init container does the token dance before the main container starts. More moving parts than a PAT — but a leaked PAT is a persistent credential with my whole account's reach, while a leaked installation token is scoped and expires in an hour. Even inside the accepted-risk posture of this lab, standing credentials are worth eliminating when the replacement is this cheap.

What Renovate catches here: Argo CD chart bumps, Mimir, Loki, Grafana, Traefik, the n8n chart — every `targetRevision` in every application manifest across the fleet.

---

## Image Updater and the Multi-Pin Problem

Application images move faster than charts. For n8n, **Argo CD Image Updater** watches the registry and opens a pull request when a new version appears — write-back-to-Git mode, never direct cluster mutation. The PR branch lands in the same repository the application deploys from, so merging *is* deploying.

One sharp edge deserves documentation: n8n's version is pinned in **three places** — the main deployment image, the task runner, and a version marker in the values. They must move together. A naive setup bumps one and ships a version-skewed deployment that fails in creative ways. The updater configuration groups them so a single PR moves all three pins atomically.

This is a general pattern, not an n8n quirk: real applications are rarely one image. The moment you automate image updates, you must know your application's *version surface* — everything that encodes the version — and make the automation treat it as one unit.

The second tuning lesson: the updater's default check interval generated constant registry polling and reconcile churn — meaningful load on a node where CPU is rationed (the same lesson as the observability post, in a different costume). Fifteen-minute intervals are plenty. My deployments do not race anyone.

---

## PRs Are the Interface

The end state is pleasantly boring. The platform generates its own maintenance work queue:

* Renovate PR: *Update Helm release argo-cd to 10.20.6*
* Image Updater PR: *Update n8n to 1.121.3*

My job shrank from *tracking updates* to *reviewing diffs*. Each PR is a one-line version bump whose blast radius I can reason about at breakfast.

But a queue of unreviewed version bumps raises an uncomfortable question: how do I know a merge will not break the platform? At this point in the story, honestly — I did not. Merging was an act of faith in upstream changelogs, and the only test environment was production (there is no staging; there is barely one node). One of those faithful merges eventually bit back hard, and it is coming up in two posts.

First, the next post builds the safety net.

**Automation without verification is just faster mistakes.**
