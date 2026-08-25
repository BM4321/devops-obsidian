---
title: "Progressive Architecture"
type: concept
stage: "Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Architecture Principles]]"
  - "[[Functional vs Non-Functional Requirements]]"
related:
  - "[[Modular Monolith]]"
  - "[[ADR-003 — Monolith First|ADR-003]]"
tags:
  - concept
---

# Progressive Architecture

## Definition
Starting with the simplest architecture that meets current, *measured* needs, and adding components (cache, queues, brokers, sharding) only when evidence — not prediction — justifies the added complexity.

## Why It Exists
Premature distribution and over-engineering are the most common architectural failures. Progressive architecture keeps complexity proportional to actual need, reduces cost and cognitive load, and preserves reversible decisions.

## Mental Model
Architecture is a staircase, not a blueprint. You don't build the whole staircase before you've climbed one step. Each new component must *earn* its place by solving a demonstrated problem — measure, then add.

## How It Works
The progression for the chat app (the curriculum's spine):
1. **Flutter → FastAPI → PostgreSQL** — the minimal real system.
2. **+ Redis** — when you need caching or pub/sub for fan-out across multiple app servers.
3. **Load balancer → multiple app servers → Redis → PostgreSQL** — when one server saturates CPU/connections.
4. **+ queues/workers, object storage, CDN** — when you have slow background work (file processing, notifications) and hot reads.
5. **+ replication, sharding, observability** — at real scale.

Each step has a *trigger* and a *cost* — you document the trigger (measured) and accept the cost (ops burden).

## Example
| Component | Added when (measured trigger) | Cost added |
|-----------|-------------------------------|-----------|
| Redis cache | read-heavy endpoints, DB slow | another service to run |
| Message queue | background jobs (email, uploads) blocking requests | new moving part |
| WebSocket scaling (Redis pub/sub) | >1 app server needs to fan out | connection state complexity |
| Sharding | write throughput exceeds one PG node | query complexity |

## Common Mistakes
- Adding components in advance because "we'll scale to 10M users" (usually false — see [[Capacity Estimation]]).
- Adding a queue/broker when a function call suffices.
- Not measuring, so you can't tell when a bottleneck is real.

## When To Use
Always — especially as the default posture for new systems and for this curriculum's labs.

## Related Concepts
[[Architecture Principles]] · [[Modular Monolith]] · [[Overengineering]] · [[ADR-003 — Monolith First|ADR-003]]

## Quiz
<details>
<summary>Why does the curriculum push "measure, then decide" over "predict, then build"?</summary>
Prediction about future scale is almost always wrong; measurement is ground truth. Adding complexity for a predicted-but-unrealized bottleneck is how systems become needlessly hard to run and evolve.
</details>
