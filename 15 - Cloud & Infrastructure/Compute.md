---
title: "Compute"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[VPS Concepts]]"
  - "[[Docker]]"
  - "[[Linux Basics]]"
related:
  - "[[Cloud Fundamentals]]"
  - "[[Autoscaling]]"
  - "[[Managed Databases]]"
  - "[[Object Storage]]"
tags:
  - concept
  - cloud
  - infrastructure
  - compute
---

# Compute

## Definition
**Compute** is where your code actually runs. The three main models are **Virtual Machines (VMs)**, **containers**, and **serverless functions**. They differ in how much of the runtime and infrastructure you manage, how they're isolated, how they scale, and how you're billed. Choosing the right one is a core architecture decision.

## Why It Exists
Different workloads have different needs: some need a full OS and long-running processes (VMs), some need fast, portable, repeatable deployments (containers), and some are short, event-driven, and bursty (serverless). No single model is best — each trades **control, cost, latency, and operational burden** differently. Understanding the spectrum lets you match the compute to the job instead of forcing one model everywhere.

## Mental Model
Think of **levels of abstraction over the same hardware**:

- **VM** = you rent a whole apartment (OS + everything). Full control, heavy, slow to start.
- **Container** = you rent a furnished room with a shared building core (host OS kernel). Light, fast, portable.
- **Serverless** = you rent a task, not a room. You write a function; the platform runs it on demand and you pay per invocation.

The trend is: **more abstraction → less ops, less control, more cost at scale, and a different scaling model.**

## How It Works
### Virtual Machines
A **hypervisor** virtualizes hardware; each VM runs its own full OS and kernel. Isolation is strong (a kernel bug in one VM doesn't affect others). Billed by the hour/instance. Slow to boot (OS startup), heavy (full OS overhead).

### Containers
A **container runtime** (Docker) uses the **host kernel** plus **namespaces** (isolation) and **cgroups** (resource limits) to run isolated processes. Containers share the host OS, so they're lighter and start in milliseconds. They package the app + its dependencies, making them **portable** across machines. Isolation is weaker than VMs (shared kernel).

### Serverless (FaaS)
You deploy a **function**; the platform provisions, scales, and runs it on demand, often scaling to zero when idle. Billed per **invocation + duration + memory**. Cold starts add latency. No server to manage — but limited runtime, execution time, and state.

```mermaid
flowchart TB
    subgraph VM[VM]
        A1[App] --> O1[Full OS + kernel]
    end
    subgraph Container[Container]
        A2[App + deps] --> O2[Shared host kernel]
    end
    subgraph Serverless[Serverless]
        A3[Function] --> O3[Platform runtime]
    end
    O1 --> HW[Physical hardware]
    O2 --> HW
    O3 --> HW
```

## Example
- **VM:** a database server, a legacy app, anything needing a specific OS or kernel module.
- **Container:** the chat API, a web service, CI build jobs — anything you deploy repeatedly and want to run identically anywhere.
- **Serverless:** a webhook handler, image-resize on upload, a scheduled job, an API endpoint with spiky traffic.

## Code Example
Run the chat API as a container:
```bash
docker build -t chat-api .
docker run -d --name chat-api \
  -p 8000:8000 \
  -e DATABASE_URL=postgres://... \
  --restart unless-stopped \
  chat-api
```
A serverless function (AWS Lambda, Python):
```python
import json

def handler(event, context):
    # runs on demand, billed per invocation
    return {"statusCode": 200, "body": json.dumps({"ok": True})}
```

## Architecture Example
```mermaid
flowchart LR
    U[Users] --> LB[Load balancer]
    LB --> C1[Container instance 1]
    LB --> C2[Container instance 2]
    LB --> C3[Container instance N]
    C1 --> DB[(Managed DB)]
    C2 --> DB
    C3 --> DB
    subgraph Events[Event-driven]
        S3[Upload] --> F[Serverless resize]
        F --> OS[(Object storage)]
    end
```
The long-running API runs as **containers** behind a load balancer (scalable, portable). The bursty, short-lived image-resize runs as **serverless** (no idle cost). The DB is a **managed VM** underneath.

## Tradeoffs
| Criterion | VM | Container | Serverless |
|-----------|----|-----------|------------|
| Control | High | Medium | Low |
| Isolation | Strong | Medium (shared kernel) | Platform-managed |
| Start time | Seconds–minutes | Milliseconds | Cold start (ms–s) |
| Scaling | Manual/vertical | Horizontal (orchestrated) | Automatic, to zero |
| Cost model | Per hour | Per hour | Per invocation |
| Ops burden | High | Medium | Low |
| State | Any | Any (but prefer stateless) | Stateless by design |
| Best for | DBs, legacy, full OS | Long-running services | Bursty, event-driven, short tasks |

## Common Mistakes
- **Running a database in a container** without persistent volumes and proper backup → data loss on restart.
- **Using serverless for long-running or stateful workloads** → timeouts, cost surprises, cold-start latency.
- **Ignoring cold starts** for user-facing serverless → slow first requests.
- **Treating containers as VMs** (SSHing in, storing state in the container) → breaks portability and scaling.
- **Not making services stateless** → can't scale horizontally (see [[Autoscaling]]).

## When To Use
- **VM:** databases, anything needing a full OS, kernel modules, or strong isolation; legacy apps.
- **Container:** the default for long-running web services and APIs; portable, repeatable deploys.
- **Serverless:** event-driven, bursty, short-lived tasks; low-traffic APIs; when you want zero idle cost and no server management.

## When NOT To Use
- **VM:** for simple, portable web services where containers are lighter and faster to deploy.
- **Container:** for workloads needing strong isolation or a specific kernel (use a VM); for short bursty tasks (serverless is cheaper).
- **Serverless:** for long-running, stateful, or latency-sensitive workloads; when you need a specific runtime or long execution time.

## Related Concepts
- [[VPS Concepts]] — a VM you rent directly.
- [[Autoscaling]] — scaling compute horizontally.
- [[Managed Databases]] — the DB is often a managed VM.
- [[Object Storage]] — where serverless/containers put files.
- [[Docker]] — the container runtime.

## Case Study
The chat app runs its **API as containers** behind a load balancer — portable, easy to scale, easy to roll back. The **database stays on a managed VM** (managed PostgreSQL) because it's stateful and needs strong isolation and durability. A **serverless function** handles avatar image resizing on upload — bursty, short-lived, and it scales to zero so it costs nothing when idle. Each workload uses the compute model that fits its shape.

## Quiz
<details>
<summary>1. Why is a container lighter and faster to start than a VM?</summary>
A container shares the host kernel and only packages the app + its dependencies, so there's no full OS to boot. A VM runs its own complete OS and kernel, which adds overhead and startup time. Containers use namespaces and cgroups for isolation instead of a hypervisor.
</details>

<details>
<summary>2. What is a cold start and why does it matter for serverless?</summary>
A cold start is the delay when the platform provisions a new function instance (loading the runtime and your code) before handling a request. It adds latency to the first request after idle. It matters for user-facing, latency-sensitive workloads, where you may prefer always-warm containers.
</details>

<details>
<summary>3. Why should a database generally not run in a container?</summary>
Containers are ephemeral and stateless by design; a database needs durable, persistent storage and careful backup/recovery. Running a DB in a container risks data loss on restart unless you use persistent volumes and proper backup tooling — and you lose the strong isolation and operational tooling a managed VM provides.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You must host a real-time WebSocket chat service with thousands of concurrent connections, plus a bursty image-processing pipeline. Choose a compute model for each and justify it against the alternatives, including cost, latency, and scaling behavior.

<details>
<summary>Reference approach</summary>
**WebSocket chat:** containers behind a load balancer. WebSockets are long-lived, stateful connections — serverless functions have execution-time limits and cold starts that break long-lived connections, and VMs are heavier than needed. Containers give you horizontal scaling (add instances as connections grow), fast deploys, and portability. You must make the app **stateless** (store session/room state in Redis) so any instance can serve any connection. **Image processing:** serverless. It's bursty, short-lived, and event-driven (triggered by upload), so serverless scales to zero when idle (no cost) and scales out automatically under load — perfect fit. The senior answer pairs a long-running, connection-oriented workload with containers and a bursty, short-lived workload with serverless, and explicitly handles the statelessness requirement of the former.
</details>

---
> [!info] Next
> [[Managed Databases]] · Back to [[Software Architecture Roadmap]]
