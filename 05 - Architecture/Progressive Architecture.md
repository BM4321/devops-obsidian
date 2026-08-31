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

## Explain It Yourself
> Without looking at the note, explain: "What is progressive architecture, and why does the curriculum push 'measure, then decide' over 'predict, then build'?" Then explain how it relates to the modular monolith.

## Common Wrong Mental Models
- **Wrong:** "Architecture is decided once, up front."
  **Correct:** Progressive architecture evolves the design as the system and its requirements grow — you start simple and add structure when a real, measured need arises.
- **Wrong:** "Predicting future scale is reliable."
  **Correct:** Prediction about future scale is almost always wrong; measurement is ground truth. Adding complexity for a predicted-but-unrealized bottleneck makes systems needlessly hard to run and evolve.
- **Wrong:** "Progressive architecture means no planning."
  **Correct:** It means planning for *evolution* — keeping seams so you can change direction — not locking in a final design prematurely.
- **Wrong:** "It's the same as 'just build it and see'."
  **Correct:** It's deliberate: start with a modular monolith, keep clean boundaries, and extract services only when a measured need justifies it.

## Scenarios

### Scenario 1: "The team wants to build microservices from day one"
**Situation:** No measured need for independent scaling.

**Reasoning:** Premature distributed systems — complexity for a predicted-but-unrealized bottleneck.

**What you'd do:** Start with a modular monolith; extract services when a real, measured need arises. See the Quiz above.

### Scenario 2: "A bottleneck appears after launch"
**Situation:** A real scaling need emerges.

**Reasoning:** Now you have measurement (ground truth).

**What you'd do:** Apply the cheapest scaling step that meets the need (optimize → vertical → horizontal → replicas → sharding). See [[Scalability]].

### Scenario 3: "The architecture can't change direction"
**Situation:** A change is very expensive.

**Reasoning:** No seams — the design was locked in prematurely.

**What you'd do:** Keep clean module boundaries and interfaces so the architecture can evolve. See [[Modular Monolith]].

## Progressive Exercises
1. **Beginner:** Explain why 'measure, then decide' beats 'predict, then build'.
2. **Intermediate:** Identify where a chat app should start (modular monolith) and what would trigger a split.
3. **Advanced:** Apply the cheapest scaling step to a measured bottleneck.
4. **Engineering:** Design the progressive architecture path for a chat app: start simple, keep seams, and evolve with measured need.

## Reasoning Quiz
<details>
<summary>1. Why does the curriculum push 'measure, then decide' over 'predict, then build'?</summary>
Prediction about future scale is almost always wrong; measurement is ground truth. Adding complexity for a predicted-but-unrealized bottleneck is how systems become needlessly hard to run and evolve.
</details>

<details>
<summary>2. What is progressive architecture?</summary>
Evolving the design as the system and its requirements grow — start simple (modular monolith), keep clean boundaries, and add structure (services) when a real, measured need arises.
</details>

<details>
<summary>3. How does progressive architecture relate to the modular monolith?</summary>
The modular monolith is the starting point — a single deployable with clean seams. You extract services from it when a measured need justifies it, rather than building distributed from day one.
</details>

<details>
<summary>4. Why isn't progressive architecture 'just build it and see'?</summary>
It's deliberate: plan for evolution by keeping seams and clean boundaries, so you can change direction cheaply — not lock in a final design prematurely.
</details>

## Quiz
<details>
<summary>Why does the curriculum push "measure, then decide" over "predict, then build"?</summary>
Prediction about future scale is almost always wrong; measurement is ground truth. Adding complexity for a predicted-but-unrealized bottleneck is how systems become needlessly hard to run and evolve.
</details>
