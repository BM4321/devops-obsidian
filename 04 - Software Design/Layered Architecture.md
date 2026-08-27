---
title: "Layered Architecture"
type: concept
stage: "Software Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Separation of Concerns]]"
related:
  - "[[Clean Architecture]]"
  - "[[Backend Architecture]]"
tags:
  - concept
---

# Layered Architecture

## Definition
Organizing code into horizontal layers, each with a specific responsibility, where higher layers depend on lower layers — typically: presentation → application/service → domain → data access.

## Why It Exists
It's the default starting architecture: cheap, familiar, and it creates a dependency direction that keeps concerns separated. Good for most business apps that aren't deeply complex.

## Mental Model
A stack of trays. Requests come in the top, flow down through business logic to storage, and answers flow back up. Rules flow downward; you can swap a bottom tray (database) without touching the top (API).

## How It Works
Layers depend **downward only**:
- **Presentation:** HTTP/WebSocket handlers, serialization.
- **Application/Service:** orchestration, transactions, use cases.
- **Domain:** business rules, entities.
- **Infrastructure:** DB access, external clients, config.

```mermaid
flowchart TD
    C[Controller] --> S[Service]
    S --> R[Repository]
    S --> D[Domain]
    R --> DB[(Database)]
```

## Common Mistakes
- Letting controllers contain business logic (all rules in the top layer).
- Anemic domain: domain layer is just empty data bags, all rules in services.
- Dependencies skipping layers (controller talks straight to DB).

## When To Use
Most CRUD and moderate-complexity applications — the pragmatic default.

## When NOT To Use
- Highly complex domains where DDD/hexagonal is warranted.
- Tiny services where layers add ceremony.

## Related Concepts
[[Clean Architecture]] · [[Hexagonal Architecture]] · [[Domain-Driven Design]]

## Quiz
<details>
<summary>What's the downside of controllers containing business logic?</summary>
The rules live at the wrong layer: they can't be reused by other entry points (WebSocket, CLI, tests) and they couple the UI to the rules, making both fragile.
</details>

---
> [!info] Next
> [[Clean Architecture]] · Back to [[Software Architecture Roadmap]]
