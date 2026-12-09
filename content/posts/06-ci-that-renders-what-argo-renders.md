---
title: "CI That Renders What Argo Renders"
date: 2026-12-09T14:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "One validation script for every GitOps repository in the fleet"
ShowBreadCrumbs: false
showToc: true
tags: ["github-actions", "ci", "kubeconform", "helm", "kustomize", "gitops"]
categories: ["Home Lab Series"]
---

## The Missing Safety Net

The previous post ended on a confession: automated PRs were flowing into the fleet, and nothing verified them before merge. A Renovate chart bump could be incompatible with my values file. An Image Updater PR could reference a manifest structure that no longer renders. I would find out *after* Argo CD synced it into the only environment I have.

The fix is continuous integration — but CI for GitOps repositories has a specific trap worth naming: **testing something other than what will actually be deployed.** Linting YAML syntax is nearly worthless. The question that matters is: *will Argo CD render and apply this?*

So the CI's job description writes itself: **render exactly what Argo CD would render, then validate that.**

---

## One Script, Seven Repositories

Every repository in the fleet declares its deployments the same way — Argo CD `Application` manifests with the multi-source pattern. That uniformity pays off: a single validation script works everywhere, unchanged.

The script walks every `Application` the repository defines and mirrors Argo CD's own behavior:

* **Chart sources** → `helm template` at the *pinned* `targetRevision`, with the repo's value files and inline `valuesObject` — resolved the same way Argo resolves them
* **Path sources** → Argo CD's auto-detection logic: a `kustomization.yaml` means kustomize build, a `Chart.yaml` means a local chart, anything else is a plain directory of manifests
* **App-of-apps** → the root chart is rendered first, and the resulting `Application` manifests are themselves validated and traversed

Everything rendered — plus the `Application` manifests themselves — goes through **kubeconform** with strict schema validation, extended with a community CRD catalog so Argo CD, Traefik, and monitoring CRDs validate instead of being skipped.

The crucial property: the chart version is *parsed from the application manifest at CI time*, never hardcoded in the workflow. When Renovate bumps `targetRevision`, CI templates the *new* chart version against my values. That is precisely the compatibility question I could not answer before.

The workflow around the script is deliberately thin — checkout, install kubeconform, run the script. Each run takes ten to twenty seconds.

---

## CI Finding Bugs Before It Was Finished

Writing the validator surfaced three real issues before it ever gated a PR — the most convincing argument that it was overdue.

**A YAML file without a trailing newline.** The script concatenates application manifests with `---` separators. One file in the fleet ended without a final newline, so the separator glued itself onto the last line, and `selfHeal: true` silently became the string `true---`. Validation failed on a type error: *got string, want boolean*. The bug was in my script, not the manifest — but it is exactly the class of quiet corruption that YAML tooling loves, caught only because something was finally *checking types* against schemas.

**A stale community schema.** kubeconform flagged a CRD field as invalid that the live CRD in the cluster explicitly allows — the community catalog lagged the installed version. Lesson: schema catalogs are dependencies too, with their own staleness. The field's kind is skipped with a comment explaining why, which beats both false alarms and silent gaps.

**A dormant repository.** One fleet repo turned out to define no applications at all — its root-app templates were empty, everything parked. CI refused to pretend to validate it, which forced an honest decision: skip the repo explicitly rather than ship a green checkmark that checks nothing.

---

## The Branch Protection Wall

The plan was obvious: make the check *required*, so nothing merges red. GitHub's answer was less obvious:

> "Upgrade to GitHub Pro or make this repository public to enable this feature."

Branch protection on private repositories is a paid feature, and these repositories cannot go public — the TLS keys from post three live in them. So enforcement is soft: every PR shows its check, Renovate never merges anything itself, and the human in the loop sees red before clicking. For a platform whose entire review board is me, the honest difference between "blocked" and "clearly visible" is small. In a team, I would pay the four dollars.

The deeper point survives the limitation. Every automated PR now arrives pre-answered: *this renders, this validates, this is what Argo will see.* The act-of-faith merges from the last post are gone.

**Test the artifact you deploy, not the files you wrote.**
