---
title: "Architecture Diagrams"
type: concept
stage: "Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Architecture Fundamentals]]"
related:
  - "[[Architecture Decision Records]]"
tags:
  - concept
---

# Architecture Diagrams

## Definition
Visual representations of a system's components, relationships, data flow, or behavior. In this vault they're drawn with Mermaid (flowcharts, sequence diagrams, ER diagrams, state machines).

## Why It Exists
Architecture is hard to communicate in prose. A good diagram shows structure at a glance, exposes coupling, and gives reviewers a shared object to critique. Diagrams are the lingua franca of architecture reviews.

## Mental Model
A diagram is an argument, not a decoration. Each box and arrow should answer a question a reviewer would ask. If a diagram doesn't make the design easier to challenge, it's noise.

## How It Works
Different diagram types for different questions:
- **Flowchart** — components and data flow (high-level architecture).
- **Sequence** — time-ordered interaction between parts (a specific request).
- **ERDiagram** — entities and relationships (data model).
- **StateMachine** — states and transitions (e.g., a connection's lifecycle).
- **Deployment** — nodes and what runs on them.

## Example
```mermaid
flowchart LR
    Client[Flutter Client] -->|HTTPS/REST| LB[Load Balancer]
    LB --> API1[API Server 1]
    LB --> API2[API Server 2]
    API1 --> PG[(PostgreSQL)]
    API2 --> PG
    API1 <--> RD[(Redis Pub/Sub)]
    API2 <--> RD
```

## Common Mistakes
- Drawing "everything" — a diagram that shows every class hides the architecture.
- Wrong diagram type (using a flowchart to show timing).
- Orphan arrows with no explained data flow.
- Diagrams that drift from the real system (keep them in sync or delete them).

## When To Use
- During design, to think.
- During reviews, to communicate and critique.
- In ADRs and docs, to record.

## Related Concepts
[[Architecture Decision Records]] · [[System Design Approach]] · [[Architecture Fundamentals]]

## Quiz
<details>
<summary>Which diagram type best shows the sequence of calls in a "send message" request?</summary>
A sequence diagram — it models time-ordered interactions between participants, which is exactly what a request's lifecycle is.
</details>
