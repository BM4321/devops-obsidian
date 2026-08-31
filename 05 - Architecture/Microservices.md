---
title: "Microservices"
type: concept
stage: "Architecture"
difficulty: advanced
status: learning
prerequisites:
  - "[[Modular Monolith]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Modular Monolith]]"
  - "[[Architecture Decision Records]]"
tags:
  - concept
---

# Microservices

## Definition
An architecture where the application is decomposed into small, independently deployable services, each owning its own data, communicating over a network (typically HTTP/gRPC or events).

## Why It Exists
When a system is large, has many teams, or has modules with radically different scaling/operating needs, independent deployability and independent scaling become valuable. Microservices buy those — at the price of distribution.

## Mental Model
Separate buildings, each a small team's own house with its own plumbing. You can renovate or scale a house independently — but now there are roads between them (network calls) with traffic jams (latency, failures), and you need zoning (service discovery, monitoring).

## How It Works
- Each service: own process, own data store, own deploy.
- Communication: synchronous (HTTP/gRPC) or asynchronous ([[Message Queues]], [[Pub-Sub]]).
- Coordination needs: service discovery, load balancing, tracing, API gateway, decentralized data.

```mermaid
flowchart LR
    GW[API Gateway] --> AuthS[AUTH]
    GW --> ChatS[CHAT]
    GW --> PresS[PRESENCE]
    ChatS --> ChatDB[(chat db)]
    PresS --> Redis[(Redis)]
    ChatS -. events .-> PresS
```

## Tradeoffs
| Criterion | Assessment |
|-----------|-----------|
| Complexity | High |
| Deploy freedom | High |
| Independent scaling | High |
| Consistency | Harder (network partitions) |
| Ops burden | High (many moving parts) |
| Dev experience | Harder locally |

## Common Mistakes
- Splitting for split's sake (see [[Modular Monolith]]).
- Shared database across services (couples them, removes independence).
- Synchronous service-to-service chains (latency, cascading failure).
- Distributed transactions trying to pretend there's no network.

## When To Use
- Large engineering teams with clear ownership.
- Genuinely different scaling/availability needs per module.
- Stronger reliability isolation needed.

## When NOT To Use
- Solo dev, small team, modest scale — a [[Modular Monolith]] is the right call (see [[ADR-003 — Monolith First|ADR-003]]).

## Related Concepts
[[Modular Monolith]] · [[Progressive Architecture]] · [[Distributed Systems Fundamentals]] · [[Event-Driven Architecture]]

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between a monolith and microservices, and why is a shared database between two 'microservices' an anti-pattern?" Then explain when microservices are actually justified.

## Common Wrong Mental Models
- **Wrong:** "Microservices are the default for any new system."
  **Correct:** Microservices add real cost (network, deployment, ops, distributed-systems complexity). They're justified only when a real need (independent scaling, team ownership) exists — start with a modular monolith.
- **Wrong:** "Two services sharing a database are microservices."
  **Correct:** A shared DB couples their schemas and reads/writes, so they can't change, scale, or fail independently — you get distribution cost without the independence that justifies it.
- **Wrong:** "Microservices are just smaller services."
  **Correct:** They're independently deployable, scalable, and owned units with their own data. Size alone isn't the point; independence is.
- **Wrong:** "Microservices are always more reliable."
  **Correct:** They add network failures, distributed transactions, and consistency problems. Reliability comes from design, not from splitting.

## Scenarios

### Scenario 1: "Two services share a database"
**Situation:** 'Microservices' share one DB.

**Reasoning:** This is a **distributed monolith** — coupled but distributed.

**What you'd do:** Give each service its own data (or a clear ownership boundary) so they can evolve independently. See the Quiz above.

### Scenario 2: "The team chose microservices to look modern"
**Situation:** No real need for independent scaling/ownership.

**Reasoning:** Premature distributed systems.

**What you'd do:** Start with a modular monolith; split only when a real requirement demands it. See [[Modular Monolith]] and [[Progressive Architecture]].

### Scenario 3: "A service needs to scale independently"
**Situation:** One component has different scaling needs.

**Reasoning:** This is a legitimate reason to split.

**What you'd do:** Extract that component as a service with its own data and deployment, when the need is real and measured.

## Progressive Exercises
1. **Beginner:** Explain the difference between a monolith and microservices.
2. **Intermediate:** Identify why a shared DB makes 'microservices' a distributed monolith.
3. **Advanced:** Decide when to split a modular monolith into a service, with justification.
4. **Engineering:** Design the service boundaries for a chat app, deciding what stays in the monolith and what (if anything) splits.

## Reasoning Quiz
<details>
<summary>1. Why is a shared database between two 'microservices' an anti-pattern?</summary>
It couples the two services' schemas and reads/writes to one store, so they can't change, scale, or fail independently — you get distribution cost without the independence that justifies it.
</details>

<details>
<summary>2. What makes something a microservice, not just a smaller service?</summary>
Independence — independently deployable, scalable, and owned, with its own data. Size alone isn't the point; independence is.
</details>

<details>
<summary>3. When are microservices actually justified?</summary>
When a real, measured need exists — independent scaling, independent team ownership, or independent deployment. Otherwise a modular monolith is simpler and cheaper.
</details>

<details>
<summary>4. Why aren't microservices automatically more reliable?</summary>
They add network failures, distributed transactions, and consistency problems. Reliability comes from design, not from splitting.
</details>

## Quiz
<details>
<summary>Why is a shared database between two "microservices" an anti-pattern?</summary>
It couples the two services' schemas and reads/writes to one store, so they can't change, scale, or fail independently — you get distribution cost without the independence that justifies it.
</details>
