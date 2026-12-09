---
title: "The Cluster That Installs Itself"
date: 2026-12-09T10:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "Bootstrapping a self-managing Argo CD on a single Mac Mini"
ShowBreadCrumbs: false
showToc: true
tags: ["kubernetes", "argocd", "gitops", "homelab", "kind"]
categories: ["Home Lab Series"]
---

## Where We Left Off

In the [first post](/posts/01-production-at-home/), I made a promise: if my entire home lab disappeared tomorrow, recovery should be three steps. Buy a machine. Install Docker. Run a bootstrap script.

This post is about making that promise real.

The hardware is a Mac Mini with an Apple M4 chip and 16 GB of memory. The cluster is **kind** — Kubernetes in Docker. That choice raises eyebrows, because kind is marketed as a tool for CI pipelines and local testing, not as a durable runtime. I use it anyway, for a simple reason: it makes the cluster itself disposable. If the cluster is disposable, nothing inside it is allowed to be precious. Every piece of state has to live somewhere else.

That constraint is the entire design.

---

## The Chicken and the Egg

GitOps has a well-known bootstrapping problem. Argo CD deploys everything from Git — but who deploys Argo CD?

The answer: Argo CD does.

The bootstrap installs a vanilla Argo CD once, by hand. Immediately afterwards, an Argo CD `Application` is applied that points back at the Git repository containing Argo CD's own configuration. From that moment on, Argo CD reconciles itself. The manual installation is only scaffolding; the first sync replaces it with the declared state.

The application uses Argo CD's multi-source pattern, which took me a while to appreciate:

```yaml
sources:
  - repoURL: 'https://argoproj.github.io/argo-helm'
    chart: argo-cd
    targetRevision: 10.18.0
    helm:
      valueFiles:
        - $values/helm/values.yaml

  - repoURL: 'git@github.com:qcserestipy/argocd-helm.git'
    targetRevision: HEAD
    ref: values

  - repoURL: 'git@github.com:qcserestipy/argocd-helm.git'
    targetRevision: HEAD
    path: kustomize
```

Three sources, three jobs:

* the **upstream Helm chart**, pinned to an exact version
* my **values file**, living in my own repository
* a **kustomize directory** for everything the chart does not cover: RBAC, ingress, repository credentials, TLS secrets

This separation means I never fork upstream charts. The chart stays pristine and upgradeable, my configuration stays in my repository, and the glue between them is declared in one place.

---

## The App of Apps

One self-managing application is a trick. A whole platform needs a root.

The `app-controller` application is the app-of-apps: a tiny Helm chart whose templates are nothing but other Argo CD `Application` manifests. It also watches the application manifests of every other repository in the fleet:

```yaml
sources:
  - repoURL: 'git@github.com:qcserestipy/argocd-helm.git'
    path: root-app
  - repoURL: 'https://github.com/qcserestipy/obs-lab-grafana.git'
    path: argocd
    directory:
      include: 'application.yaml'
  - repoURL: 'https://github.com/qcserestipy/n8nhome.git'
    path: .
    directory:
      include: 'argocd-application.yaml'
  # ... one source per fleet repository
```

Every application in the platform is owned by this root. When a repository changes its own `application.yaml` — say, a Helm chart version bump — the root app deploys that change. No `kubectl apply`, ever.

One detail deserves a warning. The root app runs with:

```yaml
syncPolicy:
  automated:
    selfHeal: true
    prune: true
```

`prune: true` on an app-of-apps means: **deleting an application manifest from Git deletes the application and, through finalizers, its workloads.** Git is not just the source of truth. Git is armed. I consider this a feature — it forces discipline — but it is the kind of feature you want to know about before you learn it empirically.

---

## Self-Heal Changes How You Operate

Every application in the fleet runs with `selfHeal: true`. Any manual change to the cluster is reverted within seconds.

This sounds restrictive. In practice it is liberating, because it removes an entire category of failure: configuration drift. The Docker Swarm system I described in the first post died of drift. This platform cannot drift, because drift is automatically corrected.

But self-heal has a consequence that bites exactly once: **`kubectl apply` is no longer an operation.** It is a suggestion that the cluster politely declines a few seconds later. I learned this while rotating a TLS certificate — I applied the new secret directly, verified it, moved on, and found the old certificate back in place moments later. The fix was obvious in hindsight: commit the secret to the repository, push, and let the machinery do its job.

When the only write path is Git, every change is reviewed, versioned, and reproducible. That is not overhead. That is the point.

---

## What This Buys Me

The entire control plane configuration — Argo CD's Helm values, its RBAC, its ingress, the repository credentials, the root application — lives in one repository. The observability stack, the workloads, and their application manifests live in theirs.

The rebuild story from post one is now concrete:

1. Install Docker and kind on a fresh machine
2. Install a vanilla Argo CD
3. Apply two manifests: the self-managing `argo-cd` application and the `app-controller` root

Then you watch. Argo CD mutates its own configuration into the declared state, the root app discovers the fleet, and application after application turns green. The first time you see a platform assemble itself from nothing, you understand why I keep using the phrase *watching the system breathe*.

Later in this series I will put this claim to the test, because a disaster recovery story you have never executed is a hypothesis, not a story.

**A cluster you can delete is a cluster you understand.**
