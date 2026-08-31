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

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between vertical and horizontal scaling, and why must app servers be stateless to scale horizontally?" Then explain why you scale in a specific order.

## Common Wrong Mental Models
- **Wrong:** "Scaling is just adding more servers."
  **Correct:** Scaling is a *sequence*: optimize → vertical → horizontal (stateless app servers) → read replicas → sharding. Each step has a cost; you do the cheapest that meets the need.
- **Wrong:** "App servers can be stateful and still scale horizontally."
  **Correct:** With multiple servers, any request can hit any server. If state lives in server memory (sessions, WebSockets), a request routed elsewhere can't access it. Stateless servers share state via DB/Redis/cookies.
- **Wrong:** "Vertical scaling is always bad."
  **Correct:** It's the simplest and often the right first move — until you hit a single-node limit (hardware ceiling, cost).
- **Wrong:** "Sharding is the first thing to do."
  **Correct:** Sharding is the last resort — it adds cross-shard query/transaction and rebalancing complexity. Do it only when a single node's storage or write throughput is the hard limit.

## Scenarios

### Scenario 1: "The app can't scale because sessions are in memory"
**Situation:** Adding servers breaks sessions.

**Reasoning:** Stateful app servers — a request routed to a different node can't access the session.

**What you'd do:** Make servers stateless; move sessions to a shared store (Redis/DB) or cookies. See the Quiz above.

### Scenario 2: "Reads are the bottleneck"
**Situation:** Read load exceeds the primary.

**Reasoning:** Time to scale reads.

**What you'd do:** Add **read replicas** and route reads to them. See [[Replication]].

### Scenario 3: "A single node's storage/write is the limit"
**Situation:** The DB can't hold or write fast enough.

**Reasoning:** This is the trigger for sharding.

**What you'd do:** Shard by a partition key matching the access pattern. See [[Sharding]].

## Progressive Exercises
1. **Beginner:** Explain vertical vs horizontal scaling.
2. **Intermediate:** Make a stateful app server stateless (move sessions to a shared store).
3. **Advanced:** Order the scaling steps for a chat app and justify each.
4. **Engineering:** Design the scaling path for a chat app: optimize → vertical → horizontal → replicas → sharding, with the trigger for each.

## Reasoning Quiz
<details>
<summary>1. Why must app servers be stateless to scale horizontally?</summary>
With multiple servers, any request can hit any server. If state lives in the server's memory (sessions, WebSockets), a request routed elsewhere can't access it. Stateless servers share state via DB/Redis/cookies so any node can serve any request.
</details>

<details>
<summary>2. Why is scaling a sequence, not a single action?</summary>
Each step has a cost: optimize (cheap) → vertical (simple) → horizontal (stateless servers) → read replicas → sharding (complex). You do the cheapest that meets the need, in order.
</details>

<details>
<summary>3. When is vertical scaling the right first move?</summary>
It's the simplest and often right first — until you hit a single-node limit (hardware ceiling, cost). Don't jump to distributed complexity prematurely.
</details>

<details>
<summary>4. Why is sharding the last resort?</summary>
It adds cross-shard query/transaction and rebalancing complexity. Do it only when a single node's storage or write throughput is the hard limit.
</details>

## Quiz
<details>
<summary>Why must app servers be stateless to scale horizontally?</summary>
With multiple servers, any request can hit any server. If state lives in the server's memory (sessions, WebSockets), a request routed elsewhere can't access it. Stateless servers share state via DB/Redis/cookies so any node can serve any request.
</details>
