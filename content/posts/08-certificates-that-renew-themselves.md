---
title: "Certificates That Renew Themselves"
date: 2026-12-09T16:00:00+01:00
draft: false
hidemeta: false
comments: false
description: "Zero-touch TLS with GitHub Actions, OIDC federation, and the GitOps loop"
ShowBreadCrumbs: false
showToc: true
tags: ["tls", "lets-encrypt", "github-actions", "oidc", "aws", "automation"]
categories: ["Home Lab Series"]
---

## Ten Days From Expiry

Post three ended with a prophecy: the manual certificate renewal process was going to fail, because it depended on me remembering.

Here is how I actually noticed: by accident. During unrelated work, a certificate check showed the Argo CD endpoint ten days from expiry, with n8n one day behind it. Monitoring would have alerted eventually, but the alert would still have had a human runbook behind it — SSO login, renewal script, commit, push. That morning's manual renewal was annoying enough to become the last one.

The end state cert-manager offers was still not what I wanted. cert-manager puts a controller *and AWS credentials* inside the cluster, and manages secrets that live nowhere in Git — breaking the rebuild-from-Git-alone property for one component. If certificates are just another file in a repository, why shouldn't a pipeline renew them like Renovate renews chart versions?

So: certificates get the dependency-update treatment. **A renewal is a pull request against reality.**

---

## No Standing Credentials Anywhere

The renewal needs Route53 access for the ACME DNS-01 challenge, and my previous setups all solved this badly — expired session tokens cached in acme.sh's config on my laptop was the actual state of the art here.

GitHub Actions' **OIDC federation** eliminates the credential class entirely. The workflow requests a short-lived token from GitHub's identity provider; AWS trusts that provider for one IAM role; the role's trust policy constrains callers to workflows on `main` in my repositories. The permission policy is minimal to the point of comedy — the role may manipulate DNS records matching `_acme-challenge.*` in one zone, read-only otherwise:

```json
{
  "Action": "route53:ChangeResourceRecordSets",
  "Resource": "arn:aws:route53:::hostedzone/<zone>",
  "Condition": {
    "ForAllValues:StringLike": {
      "route53:ChangeResourceRecordSetsNormalizedRecordNames": ["_acme-challenge.*"]
    }
  }
}
```

No secret is stored in GitHub. No key can leak, because no key exists. Even in a lab that accepts plaintext secrets in private repos, deleting a credential beats protecting one.

---

## The Pipeline

Each certificate-bearing repository carries the same workflow — a weekly cron plus manual dispatch with a `force` flag. Identical logic everywhere; only an env block with domain, namespace, secret name, and manifest path differs.

1. **Check:** decode the committed certificate, exit green if it is valid for more than 30 days. The common case costs nothing — no ACME call, no AWS call, just `openssl x509 -checkend`.
2. **Issue:** assume the role via OIDC, run **lego** with the DNS-01 solver. (Pinned to the v4 line — v5 renamed the CLI flags out from under me. Patch-version paranoia from the last post, vindicated within the week.)
3. **Render:** `kubectl create secret tls --dry-run=client -o yaml` — the manifest, not the cluster. The self-heal lesson from post two, now load-bearing design.
4. **Validate:** run the CI validation script from post six *inside the renewal job*, before pushing. (A GitHub quirk forces this: pushes made with the workflow's own token do not trigger other workflows, so the validation gate must travel with the push.)
5. **Push:** commit to `main`. The webhook from post seven fires, Argo syncs, Traefik picks up the new secret.
6. **Verify:** poll the *live public endpoint* until it serves the new certificate's serial number, fail loudly if it never arrives.

Step six is the one I insist on. The pipeline does not report "I pushed a commit" — it reports "clients worldwide now receive the new certificate." Between those two statements lie every component of this series: webhook delivery, Argo sync, self-heal, secret mounting, Traefik reload. The verification step tests the whole chain, every renewal. First forced end-to-end run: **33 seconds** from push to the new certificate live on the internet.

Operational envelope, for the curious: certificates live 90 days and renew at 30 remaining, so each domain issues roughly every 60 days. The weekly check is deliberate anyway — if a due renewal fails, there are four more scheduled attempts inside the renewal window before expiry. Let's Encrypt's rate limits (five duplicates per week being the only one in reach) are three orders of magnitude away.

---

## The Posts Erase Each Other

Post three documented the manual renewal process. This post deletes it. The renewal script still exists in the repository, demoted to a disaster-recovery tool, and the human runbook is now: *read the failure email, if one ever arrives.*

That is the series' trajectory compressed into one subsystem — manual process, documented pain, near-miss, automation, verification — and the grading scale behind "automation or nothing" made concrete. The certificate subsystem went from the weakest part of this platform to the part I would show off first.

**The best runbook is an empty one.**
