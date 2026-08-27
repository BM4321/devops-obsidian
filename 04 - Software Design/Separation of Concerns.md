---
title: "Separation of Concerns"
type: concept
stage: "Software Design"
difficulty: beginner
status: learning
prerequisites:
  - "[[Programming Fundamentals]]"
related:
  - "[[Coupling and Cohesion]]"
  - "[[Layered Architecture]]"
tags:
  - concept
---

# Separation of Concerns

## Definition
Dividing a program into distinct sections that each address a single concern — such as presentation, business logic, and data access — so each can be understood, tested, and changed independently.

## Why It Exists
Mixing concerns (e.g., SQL sprinkled through UI code) makes every change touch everything. Separating concerns localizes change, enables parallel work, and lets each layer be tested in isolation.

## Mental Model
A restaurant has a kitchen, a front-of-house, and a storeroom. The waiter doesn't butcher meat; the chef doesn't seat guests. Each role has a clear boundary — so you can improve the menu without rebuilding the dining room.

## How It Works
Common layers: **presentation** (API/UI) → **application/use-case** (orchestration) → **domain** (business rules) → **infrastructure** (DB, external services). Each depends inward; the domain is the stable core.

```mermaid
flowchart TD
    UI[Presentation] --> App[Application/Use cases]
    App --> Dom[Domain Rules]
    App --> Inf[Infrastructure]
    Dom -. depends on interfaces .-> Inf
```

## Common Mistakes
- Letting concerns leak (queries in views, business rules in controllers).
- Over-layering: adding layers that do nothing but forward calls.
- Skipping the domain layer, so business rules scatter into controllers.

## When To Use
Almost always at some level; the question is how many layers earn their place.

## Related Concepts
[[Layered Architecture]] · [[Clean Architecture]] · [[Coupling and Cohesion]]

## Quiz
<details>
<summary>Where should the rule "only conversation members may send messages" live, and why?</summary>
In the domain layer, because it's a business rule that shouldn't change with the UI or the database. That way any interface (REST, WebSocket, CLI) enforces it automatically.
</details>

---
> [!info] Next
> [[Domain-Driven Design]] · Back to [[Software Architecture Roadmap]]
