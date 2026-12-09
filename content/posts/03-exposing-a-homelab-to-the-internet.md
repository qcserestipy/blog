---
title: "Exposing a Home Lab to the Internet"
date: 2026-12-09T11:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "Traefik, Route53, Let's Encrypt — and why my TLS secrets live in Git"
ShowBreadCrumbs: false
showToc: true
tags: ["traefik", "tls", "lets-encrypt", "route53", "homelab", "security"]
categories: ["Home Lab Series"]
---

## A Platform Nobody Can Reach Is a Science Project

The services on this platform are not toys. n8n runs real automation workflows. Grafana is the window into everything. Argo CD is how the platform is operated. All of them need to be reachable from outside my apartment, over HTTPS, with real certificates.

The ingress layer is **Traefik**, deployed like everything else: an Argo CD application pointing at the upstream Helm chart, with my values in Git. Each service gets an `Ingress` with a hostname under a domain I own, and DNS lives in **AWS Route53** — the one piece of cloud this project allows itself, because DNS is the single thing a home lab genuinely cannot self-host credibly.

The result is a handful of public endpoints:

* `argocd.` — the platform's own control plane
* `grafana.` and `mimir.` — observability
* `loki.` — log ingestion
* `n8n.` — workflow automation

---

## Certificates: The Boring Problem That Refuses to Stay Solved

TLS certificates are a solved problem in production. cert-manager watches your ingresses, solves ACME challenges, rotates secrets, done.

I deliberately did not start there. I wanted to feel the problem first — a theme of this series. The first iteration was a shell script wrapping **acme.sh** with the Route53 DNS-01 solver:

```bash
NAME=n8n DOMAIN=n8n.example.com NAMESPACE=n8n \
SECRET_NAME=n8n-tls ./refresh-cert.sh
```

The script issues the certificate, then renders a Kubernetes TLS secret manifest with `kubectl create secret tls --dry-run=client -o yaml` and writes it to a file.

Why a file, and not straight into the cluster? Because of the lesson from the previous post: **self-heal reverts anything that is not in Git.** A certificate applied directly to the cluster survives exactly until the next reconciliation. The manifest has to be committed and pushed — the secret is just another declared resource.

The first version of this script taught me a classic lesson in the dumbest possible way. It wrote every certificate to the same shared files — `fullchain.pem`, `tls.yaml` — regardless of domain. Renewing the Argo CD certificate silently overwrote the n8n certificate, Argo CD pruned the clobbered secret, and n8n went down. The fix was mechanical (derive every output path from the certificate name, so collisions become impossible), but the lesson is general:

**Scripts that write to shared paths are outages waiting for a schedule.**

---

## Yes, My TLS Keys Are in Git

This is the part where someone reading along closes the tab in horror, so let me be precise about it.

The TLS secret manifests — private keys included — are committed in plaintext to private Git repositories. No SOPS, no sealed-secrets, no external secret store.

This is a deliberate, documented decision, not an oversight. The reasoning:

* The repositories are **private**. The threat model of a home lab is not the threat model of a company. If my GitHub account is compromised, leaked TLS keys for my hobby domains are among the least interesting consequences.
* Every secrets-encryption tool adds a bootstrap dependency. Sealed-secrets needs its controller key backed up somewhere — which is itself a secret outside Git. SOPS needs a KMS or an age key — same problem, recursed. For a platform whose core promise is *rebuild from Git alone*, every external secret dependency weakens the promise.
* I run SOPS-encrypted GitOps at work, on EKS, where it belongs. I know what it costs to operate. The cost is justified by the threat model there. It is not justified here.

The honest framing: this is an **accepted risk**, written down, with a clear trigger for revisiting it (the repos ever becoming public, or the platform ever serving anyone but me).

Production practice is not about maximal security. It is about *deliberate* security. Most home labs have neither — they have configuration that happens to exist, with trade-offs nobody chose. Choosing and documenting your risks is the production habit worth copying, even when the choice itself would never pass a corporate review.

---

## What Was Still Wrong

At the end of this stage, the platform had real ingress, real certificates, and a renewal process that worked. It also had a renewal process that depended entirely on **me remembering to run it**.

Spoiler: I did not remember. A later post in this series starts with a certificate ten days from expiry and ends with a pipeline that makes this entire post obsolete. That is the arc of this series in miniature — every manual process is a bug report against myself that hasn't been filed yet.

**If a human has to remember it, it is already broken.**
