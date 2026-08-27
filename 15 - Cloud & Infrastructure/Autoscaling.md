---
title: "Autoscaling"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Compute]]"
  - "[[Load Balancer]]"
  - "[[Cloud Fundamentals]]"
related:
  - "[[Compute]]"
  - "[[Managed Databases]]"
  - "[[Object Storage]]"
  - "[[Infrastructure as Code]]"
tags:
  - concept
  - cloud
  - infrastructure
  - scaling
---

# Autoscaling

## Definition
**Autoscaling** is the automatic adjustment of compute capacity to match demand. There are two directions: **vertical scaling** (make each instance bigger — more CPU/RAM) and **horizontal scaling** (add/remove instances). **Auto scaling groups** monitor metrics (CPU, queue depth, request count) and add or remove instances automatically. The key requirement for horizontal scaling is that your service is **stateless**.

## Why It Exists
Traffic is rarely flat. If you size for peak, you pay for idle capacity most of the time; if you size for average, you fall over during spikes. Autoscaling lets you **pay for what you need when you need it** — scale out during load, scale in when idle — while keeping availability high. It's the core benefit of the cloud's elasticity, and it's only possible because compute is on-demand and metered.

## Mental Model
Think of a **restaurant that adds tables and cooks when it gets busy**:

- **Vertical scaling** = buying a bigger kitchen (one cook does more). Simple, but there's a ceiling and a single point of failure.
- **Horizontal scaling** = adding more cooks and tables (more instances). Unlimited in theory, but every cook must be able to work independently — they can't all depend on the same notepad (shared state).
- **Autoscaling** = a manager who watches the line and **adds cooks when the queue grows** and **sends them home when it's quiet**.

The rule: **make your service stateless, then scale it horizontally.**

## How It Works
```mermaid
flowchart LR
    U[Users] --> LB[Load balancer]
    LB --> A1[Instance 1]
    LB --> A2[Instance 2]
    LB --> A3[Instance 3 - added on load]
    Metrics[Metrics: CPU / queue / requests] --> AS[Autoscaling policy]
    AS -->|scale out| A3
    AS -->|scale in| A2
    A1 --> Redis[(Shared state: Redis / DB)]
    A2 --> Redis
    A3 --> Redis
```
- **Metrics** (CPU utilization, request count, queue depth, memory) are collected from instances.
- A **policy** defines thresholds: e.g. scale out when average CPU > 70% for 5 minutes; scale in when < 30% for 10 minutes.
- **Cooldowns** prevent flapping (rapid add/remove).
- **Statelessness** is required: any instance must be able to serve any request, so shared state (sessions, room state) lives in Redis/DB, not on the instance.

### Vertical vs horizontal
| Criterion | Vertical | Horizontal |
|-----------|----------|------------|
| Change | Bigger instance | More instances |
| Ceiling | Hardware limit | Effectively unlimited |
| Downtime | Requires restart | None (LB drains) |
| State | Can keep local state | Must be stateless |
| Cost | Stepwise (jumps) | Granular |
| Failure domain | Single point of failure | Distributed |

## Example
The chat API runs in an **auto scaling group** behind a load balancer. When CPU crosses 70% for 5 minutes, the group adds an instance; when it drops below 30% for 10 minutes, it removes one. Because the API is **stateless** (session/room state lives in Redis), any instance can serve any connection, so scaling is safe.

## Code Example
A Terraform auto scaling group (see [[Terraform Concepts]]):
```hcl
resource "aws_autoscaling_group" "api" {
  min_size         = 2
  max_size         = 10
  desired_capacity = 2
  vpc_zone_identifier = [aws_subnet.private_a.id, aws_subnet.private_b.id]
  target_group_arns   = [aws_lb_target_group.api.arn]
}

resource "aws_autoscaling_policy" "cpu" {
  name                   = "scale-on-cpu"
  autoscaling_group_name = aws_autoscaling_group.api.name
  policy_type            = "TargetTrackingScaling"
  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 70.0
  }
}
```

## Architecture Example
```mermaid
flowchart TB
    subgraph ASG[Auto scaling group]
        A1[API instance]
        A2[API instance]
        A3[API instance - scales]
    end
    LB[Load balancer] --> ASG
    ASG --> Redis[(Redis - shared state)]
    ASG --> DB[(Managed DB)]
    Metrics[CPU / requests] --> Policy[Scaling policy]
    Policy --> ASG
```
The load balancer distributes traffic across the group; the group scales based on metrics; shared state lives in Redis/DB so instances are interchangeable.

## Tradeoffs
| Criterion | Vertical | Horizontal + autoscaling |
|-----------|----------|--------------------------|
| Simplicity | High | Medium (needs statelessness, LB, metrics) |
| Cost efficiency | Low (pay for peak) | High (pay for demand) |
| Availability | Lower (single point) | Higher (distributed) |
| Latency | Stable | Slight variance during scale events |
| Ops complexity | Low | Higher (monitoring, policies, cooldowns) |

## Common Mistakes
- **Scaling a stateful service horizontally** → sessions/state lost or inconsistent. Make it stateless first.
- **Scaling the database horizontally** — DBs are stateful; scale vertically or use replicas/sharding instead.
- **No cooldowns / too-sensitive thresholds** → flapping (instances churning, cost spikes).
- **Scaling on the wrong metric** — CPU may be fine while the queue is backing up; pick the metric that reflects real demand.
- **Right-sizing instead of autoscaling** — sometimes a bigger instance is simpler and cheaper than autoscaling complexity.
- **Ignoring cold-start / warm-up** — new instances take time to become ready; account for it.

## When To Use
- **Spiky or unpredictable traffic** (e.g. a chat app during peak hours).
- You want **high availability** and **cost efficiency** together.
- Your service is (or can be made) **stateless**.
- You have the monitoring and IaC to manage the complexity.

## When NOT To Use
- **Steady, predictable traffic** — right-sizing a single instance is simpler and cheaper.
- **Stateful workloads** (databases) — scale vertically or use replicas, not autoscaling.
- **Very small apps** — the complexity of autoscaling outweighs the benefit.
- When **latency sensitivity** makes scale events (and their warm-up) unacceptable.

## Related Concepts
- [[Compute]] — what you're scaling (VMs, containers, serverless).
- [[Load Balancer]] — distributes traffic across the scaled instances.
- [[Managed Databases]] — the stateful part you don't autoscale.
- [[Object Storage]] — offloading files keeps instances stateless.
- [[Infrastructure as Code]] — defining the scaling group as code.

## Case Study
The chat app's API was a single VPS — it fell over during peak hours and idled at night. The team made the API **stateless** (moved sessions/room state to Redis, files to object storage), put it behind a **load balancer**, and ran it in an **auto scaling group** that scales on CPU and request count. Now it scales out during peak and scales in at night, paying only for what it uses. The database stayed **managed and vertical** — it's stateful and doesn't autoscale. The lesson: autoscale the stateless tier, keep the stateful tier managed.

## Quiz
<details>
<summary>1. Why must a horizontally scaled service be stateless?</summary>
Because any instance must be able to serve any request. If state (sessions, room state, files) lives on an instance, a request routed to a different instance loses it, and scaling in/out breaks. Shared state must live in an external store (Redis, DB, object storage) so instances are interchangeable.
</details>

<details>
<summary>2. What is the difference between vertical and horizontal scaling?</summary>
Vertical scaling makes each instance bigger (more CPU/RAM) — simple but with a hardware ceiling, requires restart, and is a single point of failure. Horizontal scaling adds/removes instances — effectively unlimited, no downtime, but requires statelessness, a load balancer, and scaling policies.
</details>

<details>
<summary>3. Why might you choose right-sizing over autoscaling?</summary>
For steady, predictable traffic, a single well-sized instance is simpler and cheaper than the complexity of autoscaling (load balancer, metrics, policies, cooldowns). Autoscaling pays off when traffic is spiky or unpredictable and you want both availability and cost efficiency.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat API autoscales on CPU, but during a traffic spike you see new instances added yet the queue still grows and latency climbs. Diagnose the likely causes and describe how you'd fix the scaling behavior.

<details>
<summary>Reference approach</summary>
CPU may not be the right metric — a chat API is often I/O-bound (waiting on DB/Redis/network), so CPU stays low while the request queue backs up. **Switch to a queue-depth or request-count metric** that reflects real demand. Also check **warm-up time**: new instances take time to boot, connect to the pool, and become ready — if the load balancer sends traffic before they're ready, they add load without capacity. Add a **health-check/registration delay** and a **warm-up period**. Check **cooldowns** — if they're too long, scaling lags the spike. And verify the **bottleneck isn't downstream** (DB connection limits, Redis) — scaling the API won't help if the DB is saturated. The senior answer: pick the right metric, account for warm-up, tune cooldowns, and check the downstream bottleneck.
</details>

---
> [!info] Next
> [[Infrastructure as Code]] · Back to [[Software Architecture Roadmap]]
