---
title: "Cloud Fundamentals"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux Basics]]"
  - "[[Docker]]"
  - "[[Nginx]]"
related:
  - "[[VPS Concepts]]"
  - "[[Compute]]"
  - "[[Managed Databases]]"
  - "[[Object Storage]]"
  - "[[Infrastructure as Code]]"
tags:
  - concept
  - cloud
  - infrastructure
---

# Cloud Fundamentals

## Definition
**Cloud computing** is the delivery of computing resources (compute, storage, networking, databases) as **on-demand, metered services** over the internet, provided by a third party that owns and operates the physical hardware. The three service models are **IaaS** (Infrastructure as a Service), **PaaS** (Platform as a Service), and **SaaS** (Software as a Service). The **shared responsibility model** defines who secures and operates what at each layer.

## Why It Exists
Before the cloud, you bought physical servers, racked them, wired them, and waited weeks for delivery. That meant huge **upfront capital**, **slow provisioning**, and **poor elasticity** — you sized for peak and paid for idle. The cloud turns infrastructure into a **utility**: you rent exactly what you need, scale it up and down in minutes, and pay only for what you use. It also shifts operational burden to specialists who run data centers at massive scale, so a small team can get enterprise-grade reliability.

## Mental Model
Think of the cloud as a **menu of increasingly pre-cooked meals**:

- **IaaS** = raw ingredients + a kitchen you rent. You cook everything (OS, runtime, app, security). Maximum control, maximum work.
- **PaaS** = a meal kit. The platform handles the stove, oven, and cleanup; you just assemble the app and deploy. Less control, far less toil.
- **SaaS** = a restaurant. You order and eat; you don't see the kitchen at all.

The **shared responsibility model** is the "who cleans up" rule: the provider is responsible for the **security of the cloud** (physical hosts, network, hypervisor), and you are responsible for **security in the cloud** (your OS, app, data, access). The boundary moves depending on the service model.

## How It Works
```mermaid
flowchart TB
    subgraph Provider[Provider owns & operates]
        DC[Data centers] --> HW[Physical servers]
        HW --> Hyper[Hypervisor / virtualization]
        Hyper --> VM[Virtual machines]
    end
    subgraph You[You rent & control]
        VM --> OS[Your OS & runtime]
        OS --> App[Your application]
        App --> Data[Your data]
    end
    You -- API / console / CLI --> Provider
```

- **Virtualization** lets one physical server host many isolated VMs, which is what makes on-demand provisioning cheap.
- **APIs and consoles** let you create/destroy resources programmatically — the foundation of [[Infrastructure as Code]].
- **Metering** tracks usage (CPU-hours, GB-months, requests) and bills accordingly.

### Service models compared
| Model | You manage | Provider manages | Example |
|-------|-----------|------------------|---------|
| **IaaS** | OS, runtime, app, data, security | Physical host, network, virtualization | AWS EC2, DigitalOcean Droplet, a VPS |
| **PaaS** | App, data | OS, runtime, scaling, patching | Heroku, AWS Elastic Beanstalk, Render |
| **SaaS** | Just usage | Everything | Gmail, Slack, Notion |

### Deployment models
- **Public cloud** — shared infrastructure, multi-tenant, pay-as-you-go (AWS, GCP, Azure).
- **Private cloud** — dedicated to one org, on-prem or hosted; more control, more cost.
- **VPS** — a single virtual machine you rent; the simplest "cloud" and the best teaching tool (see [[VPS Concepts]]).
- **Hybrid / multi-cloud** — mix of on-prem + public, or multiple providers; adds complexity.

## Example
A small team starts on a **VPS** (IaaS): one Ubuntu box running Nginx + the app + PostgreSQL. As they grow, they move PostgreSQL to a **managed database** (PaaS-ish), put static files in **object storage** behind a **CDN**, and run the stateless API on **autoscaling compute**. They never needed Kubernetes.

## Code Example
Provisioning a VPS via a cloud provider's CLI (DigitalOcean `doctl`):
```bash
doctl compute droplet create chat-api \
  --size s-2vcpu-4gb \
  --image ubuntu-24-04 \
  --region fra1 \
  --ssh-keys <your-key-id> \
  --enable-monitoring
```
The same action via Terraform (see [[Terraform Concepts]]):
```hcl
resource "digitalocean_droplet" "api" {
  name     = "chat-api"
  region   = "fra1"
  size     = "s-2vcpu-4gb"
  image    = "ubuntu-24-04"
  ssh_keys = [digitalocean_ssh_key.main.id]
}
```

## Architecture Example
```mermaid
flowchart LR
    U[Users] --> CDN[CDN - static assets]
    U --> LB[Load balancer]
    LB --> A1[API instance 1]
    LB --> A2[API instance 2]
    A1 --> DB[(Managed PostgreSQL)]
    A2 --> DB
    A1 --> OS[(Object storage)]
    A2 --> OS
    OS --> CDN
```
The API is **stateless** (scales horizontally), the DB is **managed** (backups/HA handled), and static assets are **offloaded** to object storage + CDN. Each choice trades control for reduced operational burden.

## Tradeoffs
| Criterion | IaaS / VPS | PaaS | Managed services |
|-----------|-----------|------|------------------|
| Control | High | Low | Medium |
| Operational burden | High | Low | Low |
| Cost (small scale) | Low | Medium | Medium |
| Cost (large scale) | Low | High | Medium |
| Vendor lock-in | Low | High | Medium |
| Learning value | High | Low | Medium |

## Common Mistakes
- **Jumping to managed services before understanding the VPS** — you can't debug what you never learned.
- **Assuming "cloud" means "serverless/Kubernetes"** — most workloads are fine on a VPS or a few managed services.
- **Ignoring the shared responsibility model** — the provider secures the host, not your app or your data.
- **Sizing for peak** instead of using autoscaling or right-sizing.
- **Not reading the bill** — egress bandwidth, idle instances, and orphaned volumes quietly cost money.

## When To Use
- You need **elasticity** (traffic varies) or **global reach**.
- You want to **avoid capital expense** and physical ops.
- You want **enterprise reliability** (HA, backups, patching) without a big ops team.

## When NOT To Use
- A single low-traffic app where one VPS is cheaper and simpler.
- **Regulatory/air-gapped** environments that forbid third-party hosting.
- When **predictable, flat cost** and full control matter more than elasticity.

## Related Concepts
- [[VPS Concepts]] — the simplest IaaS, and where you start.
- [[Compute]] — VM vs container vs serverless.
- [[Managed Databases]] — a managed service in practice.
- [[Object Storage]] — storage as a managed service.
- [[Infrastructure as Code]] — managing cloud resources as code.

## Case Study
**The chat app's journey:** Stage 11 deployed it on a single VPS (Nginx + FastAPI + PostgreSQL + Redis). At Stage 12, the team moves PostgreSQL to a **managed database** (automated backups, point-in-time restore), static assets to **object storage + CDN**, and the stateless API to **autoscaling compute** behind a load balancer. The whole thing is defined in **Terraform**. They deliberately skip Kubernetes — the added orchestration complexity isn't justified by their traffic. The lesson: **choose the least complex thing that meets your reliability and cost goals.**

## Quiz
<details>
<summary>1. In the shared responsibility model, who is responsible for patching the OS on an IaaS VM?</summary>
You are. The provider secures the physical host, hypervisor, and network; you secure and patch the OS, runtime, app, and data. On PaaS, the provider patches the OS/runtime and you only manage the app.
</details>

<details>
<summary>2. Why is a VPS a better teaching tool than jumping straight to serverless?</summary>
A VPS exposes the mechanisms — SSH, systemd, firewalls, process management, backups — that managed services abstract away. If you never learn them, you can't debug or reason about what the managed service is doing for you.
</details>

<details>
<summary>3. What is the main tradeoff of PaaS compared to IaaS?</summary>
You trade control and flexibility for reduced operational burden. PaaS handles the OS, runtime, scaling, and patching, but you're more locked in and have less ability to customize the environment.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A startup asks you to choose between (a) one beefy VPS, (b) a managed PaaS, and (c) a full managed-cloud setup with autoscaling + IaC. Traffic is currently low but spiky and expected to grow 10x in a year. Recommend a path and justify the migration triggers.

<details>
<summary>Reference approach</summary>
Start with (a) a single VPS to keep cost and complexity near zero and to learn the mechanisms — but design the app to be **stateless** and keep the DB separate so it can move later. The migration triggers are concrete and measurable: when you need automated backups/HA (move DB to managed), when static assets grow (move to object storage + CDN), when the single box can't absorb spikes or you need zero-downtime deploys (move the API to autoscaling compute behind a load balancer). Adopt IaC (Terraform) *before* the multi-service move so the environment is reproducible. Skip Kubernetes until you have many services, a dedicated platform team, and a real orchestration need. The senior answer is a **progressive path with explicit triggers**, not a one-time "best" choice.
</details>

---
> [!info] Next
> [[VPS Concepts]] · Back to [[Software Architecture Roadmap]]
