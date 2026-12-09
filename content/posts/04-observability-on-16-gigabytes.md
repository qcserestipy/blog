---
title: "Observability on 16 Gigabytes"
date: 2026-12-09T12:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "Running the full Grafana stack — Mimir, Loki, Alloy — on a single small node"
ShowBreadCrumbs: false
showToc: true
tags: ["grafana", "mimir", "loki", "alloy", "observability", "homelab"]
categories: ["Home Lab Series"]
---

## You Cannot Operate What You Cannot See

In the intro post I wrote that observability lets you *see the system breathing*. On this platform that is not a luxury feature — it is how a one-person operations team survives.

The stack is the Grafana ecosystem, the same one I operate professionally:

* **Mimir** for metrics
* **Loki** for logs
* **Alloy** as the collection agent
* **Grafana** as the front end

Each component is its own Git repository, its own Argo CD application, and the same three-source pattern from the bootstrap post: upstream chart, pinned version, my values, plus a kustomize directory for ingress and TLS.

The interesting part is not the installation. The interesting part is what a 16 GB single-node budget does to your engineering decisions.

---

## Distributed Systems on a Node That Isn't

Mimir and Loki are designed as horizontally scalable distributed systems. Ingesters, distributors, queriers, compactors — architectures built for fleets of machines, deployed here onto one Apple M4.

This produces a special kind of comedy. The `mimir-distributed` chart happily schedules its microservices zoo onto my single node, and every component then coordinates with its neighbors over localhost as if they were racks apart. It works. It is also a standing reminder that I am running these systems far outside their design center, and the constraint shows up in two recurring ways.

**Memory is the real currency.** Every component's requests and limits are hand-tuned in the values files. The Argo CD application controller itself got OOM-killed at one point and needed its memory limit raised — the control plane competing with the workloads it manages is a failure mode you simply do not have when the control plane owns dedicated nodes. On a shared node, *everything* is a noisy neighbor of everything else.

**Reconciliation has a CPU cost.** Argo CD re-rendering and diffing a dozen applications every few minutes is background noise on a production cluster and a measurable tax here. I widened the reconciliation interval when the churn started crowding the node — a tuning decision that later turned out to matter for completely different reasons, which gets its own post.

In a real environment, both problems dissolve: you buy them away with node pools. The home lab version forces you to actually understand resource profiles instead of outsourcing them to a cluster autoscaler. I have learned more about Mimir's memory behavior from this Mac Mini than from any production incident.

---

## Upgrade Races and Retry Honesty

One production-grade lesson arrived uninvited. Mimir's `rollout-operator` serves a webhook that coordinates safe downscaling. During chart upgrades, the operator restarts — and an upgrade that restarts the webhook *while depending on it* races against itself. Syncs failed intermittently, only during upgrades, in a way that looked random until it didn't.

The fix is embarrassing in its simplicity — a retry policy on the application:

```yaml
syncPolicy:
  retry:
    limit: 5
    backoff:
      duration: 20s
      factor: 2
      maxDuration: 3m
```

I left a comment in the manifest explaining *why* the retry exists, because a retry policy without a documented reason is how cargo cult configuration is born. Six months from now, the comment is the difference between "this handles the rollout-operator webhook race" and "nobody knows, don't touch it."

---

## The Host Watches the Cluster

One deliberate architectural decision: the machine that *hosts* the cluster also watches it from outside.

The Mac Mini runs **Gatus** directly on the host — not inside Kubernetes — probing every public endpoint: availability, response codes, and TLS certificate expiry. Alongside it, the host runs nightly PostgreSQL dumps of the stateful workloads and its own Alloy instance shipping host-level logs into the cluster's Loki.

The reasoning: a monitoring stack inside the cluster shares fate with the cluster. When kind eats itself — and a Docker-in-Docker cluster on a desktop machine *will* eventually eat itself — the dashboards die with the patient. The outside-looking-in probe is the only signal that survives.

And who watches Gatus? Nobody. If the Mac Mini dies, monitoring dies with it, silently. That is a documented, accepted risk — the watcher-of-the-watcher chain has to end somewhere. In production you would end it at a managed external service. At home, it ends at "the machine is in my living room and I will notice."

**An accepted risk you wrote down is a decision. The same risk unwritten is a surprise.**
