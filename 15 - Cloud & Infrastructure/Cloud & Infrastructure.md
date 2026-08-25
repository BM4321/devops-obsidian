---
title: "Cloud & Infrastructure"
type: index
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Software Architecture Roadmap]]"
  - "[[Linux Basics]]"
  - "[[Docker]]"
  - "[[Nginx]]"
related:
  - "[[Cloud Fundamentals]]"
  - "[[VPS Concepts]]"
  - "[[Compute]]"
  - "[[Managed Databases]]"
  - "[[Object Storage]]"
  - "[[Autoscaling]]"
  - "[[Infrastructure as Code]]"
  - "[[Terraform Concepts]]"
tags:
  - index
  - cloud
  - infrastructure
---

# Cloud & Infrastructure

> [!abstract] Purpose
> This stage teaches you to run software on real infrastructure — starting with a **bare VPS you fully control**, then moving to **managed cloud services** that remove operational burden, then **autoscaling and Infrastructure as Code** so your environment is reproducible. **Kubernetes is deliberately deferred** to an advanced, optional, later stage. You do not need it to be a strong cloud engineer.

## Goal
By the end of this stage you can: provision a hardened VPS, deploy a service on it, decide when to move to managed services, scale a stateless workload horizontally, and describe your entire infrastructure as code that can be recreated from scratch.

## Objectives
- Explain the **shared responsibility model** and the managed-vs-self-managed tradeoff.
- Provision and **secure a VPS** (SSH, users, firewall, fail2ban, systemd).
- Compare **VM vs container vs serverless** and pick the right compute for a job.
- Decide between **managed and self-hosted databases**.
- Use **object storage** for static assets and integrate a **CDN**.
- Scale **vertically vs horizontally** and design for **statelessness**.
- Write **declarative infrastructure** with **Terraform** (plan/apply, state, modules).

## Progression (the core idea)
```mermaid
flowchart LR
    A[VPS - full control] --> B[Managed cloud services - less ops]
    B --> C[Autoscaling - elasticity]
    C --> D[Infrastructure as Code - reproducibility]
    D -. optional, later .-> E[Kubernetes]
    style E stroke-dasharray: 5 5
```

**VPS first.** A VPS teaches you the *mechanisms*: SSH, systemd, firewalls, process management, backups. If you jump straight to managed services you never learn what they abstract away — and you can't debug what you don't understand. Master the VPS, then let managed services remove the toil.

## Notes
- [[Cloud Fundamentals]] — IaaS/PaaS/SaaS, shared responsibility, public vs private vs VPS.
- [[VPS Concepts]] — what a VPS is, specs, SSH, hardening, systemd.
- [[Compute]] — VM vs container vs serverless.
- [[Managed Databases]] — why managed DBs beat self-hosting (and when they don't).
- [[Object Storage]] — S3-style buckets, static assets, CDN, lifecycle.
- [[Autoscaling]] — vertical vs horizontal, metrics, statelessness.
- [[Infrastructure as Code]] — declarative, reproducible environments.
- [[Terraform Concepts]] — provider/resource/state, plan/apply, modules.

## Labs
- **[[LAB — Deploy to a VPS]] (advanced):** harden a VPS, deploy the chat backend behind Nginx + systemd, add HTTPS, set up backups.
- **Lab — Managed services:** move the database to a managed PostgreSQL, move static assets to object storage + CDN.
- **Lab — Autoscale:** put the stateless API behind a load balancer and an autoscaling group; watch it scale on load.
- **Lab — IaC:** recreate the whole environment with Terraform from an empty account.

## Project
**Project — Reproducible Cloud Deployment.** Deploy the chat application to a cloud provider such that:
1. The API runs on autoscaling compute (stateless).
2. PostgreSQL is managed with automated backups.
3. Static assets live in object storage behind a CDN.
4. The entire environment is defined in Terraform and can be destroyed and recreated in minutes.
5. A runbook documents how to scale, roll back, and restore.

## Final Assessment
- Provision a fresh VPS and deploy a service end-to-end without notes.
- Explain, with tradeoffs, why each piece of the project uses the compute/storage choice it does.
- Recreate the full environment from an empty cloud account using only your Terraform code.
- Answer: "When would you *not* use a managed service, and why?"

## See also
[[Software Architecture Roadmap]] · [[Linux Basics]] · [[Docker]] · [[Nginx]] · [[CDN]] · [[PostgreSQL]] · [[Load Balancer]] · [[Backups]] · [[Disaster Recovery]]
