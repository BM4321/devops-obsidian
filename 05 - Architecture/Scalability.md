---
title: "Scalability"
type: concept
stage: "Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Progressive Architecture]]"
  - "[[Capacity Estimation]]"
related:
  - "[[Replication]]"
  - "[[Sharding]]"
  - "[[Autoscaling]]"
tags:
  - concept
---

# Scalability

## Definition
The ability of a system to handle growing load (more users, traffic, data) by adding resources, without redesigning. **Vertical** scaling = bigger machine; **horizontal** scaling = more machines.

## Why It Exists
Load grows. A system that works for 100 users must keep working for 100k. Scalability is the property that makes growth cheap rather than catastrophic — and it's decided by architecture long before it's exercised.

## Mental Model
Vertical scaling is a bigger truck; horizontal scaling is more trucks. Horizontal scaling needs the cargo to be splittable across trucks (statelessness, sharding). If your cargo is one giant block on one truck, more trucks don't help.

## How It Works
- **Vertical:** more CPU/RAM/disk on one node. Simple, has a ceiling, can't beat a single-machine limit.
- **Horizontal:** add nodes. Requires stateless app servers (share state via DB/Redis), a load balancer, and data partitioning.
- The **bottleneck** determines what to scale: read-heavy → cache + replicas; write-heavy → sharding; connections → more servers + fan-out.

```mermaid
flowchart LR
    LB[Load Balancer] --> S1[Server 1]
    LB --> S2[Server 2]
    LB --> S3[Server 3]
    S1 --> DB[(Shared store)]
    S2 --> DB
    S3 --> DB
```

## Tradeoffs
| Aspect | Vertical | Horizontal |
|--------|----------|-----------|
| Effort | Low (bigger box) | High (statelessness, sharding) |
| Ceiling | Hard (one machine) | Soft (add more) |
| Cost | Superlinear (big boxes are expensive) | Linear-ish per node |
| Failure | Single point | Redundant |
| State | Trivial | Must be shared/moved |

## Common Mistakes
- Scaling horizontally without making servers stateless (breaks sessions, WebSockets).
- Sharding prematurely when caching/replication would suffice — see [[Progressive Architecture]].
- Scaling CPU when the bottleneck is the DB connection pool.

## When To Use
Design for horizontal from the start (statelessness is cheap to maintain); *deploy* it only when measured load justifies — see [[When Complexity Is Justified]].

## Related Concepts
[[Replication]] · [[Sharding]] · [[Autoscaling]] · [[Load Balancer]] · [[Scaling WebSocket Servers]]

## Quiz
<details>
<summary>Why must app servers be stateless to scale horizontally?</summary>
With multiple servers, any request can hit any server. If state lives in the server's memory (sessions, WebSockets), a request routed elsewhere can't access it. Stateless servers share state via DB/Redis/cookies so any node can serve any request.
</details>
