---
title: "Why a Central Platform Matters"
date: 2025-10-04T18:41:00+02:00
draft: false
hidemeta: false
comments: false
description: "An IdP is Not Magic (Yet)"
ShowBreadCrumbs: false
showToc: true
tags: ["platform-engineering", "infrastructure", "strategy", "operations"]
categories: ["Opinion", "Story Time"]
-------------------------------------

## Context

I work as a Senior Cloud DevOps engineer in the digital R&D department of a global German chemical company. Part of my job involves attending industry conferences like KubeCon, where I regularly see companies demonstrating highly automated internal developer platforms (IdPs).

In these environments, developers can choose a template for infrastructure or an application, enter a few parameters, and within minutes they have a running service deployed on company infrastructure. Behind the scenes, tools such as Backstage, Argo CD, Crossplane, and CI/CD systems handle the heavy lifting.

Watching these systems in action always leaves me with the same thought:

*This is the developer experience I wish we had.*

---

## The Core Problem

Back in the day-to-day reality of my department, things look different.

Our teams operate with a large degree of independence. Each team manages its own development workflows, infrastructure, and operational responsibilities. Meanwhile, the company’s central IT organization focuses on global concerns such as:

* cloud landing zones
* identity and access management
* networking
* security and compliance

This separation of responsibilities has advantages. It allows teams like ours to move quickly and build solutions tailored to our research and development needs.

However, it also creates gaps.

The default message from central IT often sounds like this:

> “If you want to run the application, you also run the infrastructure.”

In practice that means:

* build the application
* deploy the infrastructure
* operate the platform
* maintain security compliance
* keep up with changes in cloud tooling

For engineers working in infrastructure or DevOps roles, this is expected work. But for feature developers, this can become a serious challenge. Suddenly they are responsible not only for building features, but also for managing infrastructure, security, and operations that lie outside their core expertise.

---

## How an Internal Developer Platform Could Help

This is where an **Internal Developer Platform (IdP)** can make a significant difference.

An IdP provides a centralized platform that abstracts away infrastructure complexity and offers **self-service capabilities** for developers. Instead of manually building and operating infrastructure, developers interact with pre-configured workflows that follow organizational best practices.

A key concept behind these platforms is the idea of **“golden paths.”**

Golden paths are standardized workflows that guide developers through common tasks such as creating services, deploying applications, or provisioning infrastructure. These workflows reduce complexity and allow developers to focus on writing code instead of managing infrastructure.

An effective platform provides:

* self-service infrastructure provisioning
* standardized CI/CD pipelines
* integrated observability and monitoring
* built-in security and compliance practices

From a governance perspective, this approach also has advantages.

Instead of every team inventing their own solutions, the organization maintains a set of trusted, pre-approved workflows. Developers can confidently use these “golden paths,” knowing that they already comply with security and operational standards.

Consistency improves, duplication of effort decreases, and teams facing similar challenges no longer have to reinvent the wheel.

---

## Platforms Should Be Invisible

A successful internal developer platform should not feel like an additional tool developers must learn.

Ideally, it becomes almost invisible.

The best platforms quietly remove friction from everyday work. Developers follow established workflows without needing to think about the infrastructure behind them. If a developer creates a new service using the platform, the correct CI/CD pipeline, security scanning, logging, and monitoring should already be configured.

This is the essence of platform engineering.

Platform engineering focuses on building internal developer platforms that provide **self-service workflows and standardized golden paths**, enabling development teams to deliver software faster and more reliably.

When implemented well, a platform achieves something subtle but powerful.

Developers stop thinking about the platform itself.

They simply follow the path that allows them to build and ship software quickly. Security, compliance, and operational best practices become default behavior rather than additional work.

In that sense, the most successful platform is the one that stays quiet.

If developers rarely talk about it, that usually means it is doing its job.

---

## Why an Organization Might Decide Against an IdP

Despite the benefits, there are also valid reasons why organizations decide **not** to build an internal developer platform.

### Organizational readiness

Building a platform requires ownership. Without a clearly defined platform team responsible for maintaining and evolving the system, an IdP can quickly become neglected or fragmented.

### Investment and expertise

Platform engineering requires experienced engineers who can design and operate shared infrastructure. Hiring or training these engineers is costly, and the investment competes with other priorities such as product development and research.

### Continuous maintenance

An IdP is never finished.

It requires continuous work:

* updating dependencies and tooling
* maintaining templates and workflows
* implementing security fixes
* supporting new developer requirements

Until the organization reaches sufficient scale, it may be difficult to justify this ongoing investment.

---

## Conclusion

In my opinion, the real value of an internal developer platform does not come from the platform itself.

The real value comes from **removing friction from developers’ daily work**.

Developers should be able to focus on what they do best: building products that create value for the organization.

A well-designed platform achieves this by providing reliable, standardized workflows that handle infrastructure complexity behind the scenes.

However, building a full internal developer platform is not always realistic.

In those situations, even small improvements can make a meaningful difference. Shared services, standardized templates, and common infrastructure components can already reduce friction and improve consistency across teams.

In the end, the goal is simple:

**Make the right way the easiest way.**

Because when systems become consistent and predictable, everyone benefits.

