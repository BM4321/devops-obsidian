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

## Quiz
<details>
<summary>Why is a shared database between two "microservices" an anti-pattern?</summary>
It couples the two services' schemas and reads/writes to one store, so they can't change, scale, or fail independently — you get distribution cost without the independence that justifies it.
</details>
