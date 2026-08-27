---
title: "Backend Architecture"
type: concept
stage: "3 - Backend Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[Separation of Concerns]]"
related:
  - "[[Layered Architecture]]"
  - "[[Request Lifecycle]]"
tags:
  - concept
---

# Backend Architecture

## Definition
The high-level structure of a server application: how it receives requests, applies business logic, and stores/returns data — organized so it's maintainable, testable, and evolvable.

## Why It Exists
A backend accumulates features fast. Without structure, controllers bloat, business rules scatter, and every change is risky. Architecture organizes the request path and keeps the *stable* parts (business rules) independent of the *changing* parts (frameworks, DB).

## Mental Model
The backend is a funnel: requests come in through a narrow, uniform opening (the API), get validated, routed to the right handler, pass through business logic, touch storage, and return. The shape of the funnel stays the same even as you swap the pieces.

## How It Works (typical layers)
1. **API/Controller:** parse request, serialize response. No business logic.
2. **Middleware:** cross-cutting concerns (auth, logging, rate limiting).
3. **Service/Use case:** orchestrate business logic and transactions.
4. **Repository/Data access:** talk to the database.
5. **Domain:** the actual business rules (see [[Clean Architecture]]).

```mermaid
flowchart TD
    R[HTTP Request] --> MW[Middleware: auth/log/rate]
    MW --> C[Controller]
    C --> S[Service]
    S --> D[Domain rules]
    S --> Repo[Repository]
    Repo --> DB[(Database)]
```

## Example
A `POST /conversations` request: middleware checks the JWT → controller parses the body → service validates membership + creates the conversation in a transaction → repository inserts rows → response returns the created resource.

## Common Mistakes
- Business logic in controllers.
- Controllers doing raw SQL.
- No service layer, so rules are duplicated everywhere.
- Mixing request/response types into the domain layer.

## When To Use
Always — the layering is the default skeleton.

## Related Concepts
[[Request Lifecycle]] · [[Layered Architecture]] · [[Clean Architecture]] · [[Separation of Concerns]]

## Quiz
<details>
<summary>Where should the rule "only a conversation member may post" live?</summary>
In the domain/service layer, so it's enforced by any entry point and is unit-testable without HTTP.
</details>

---
> [!info] Next
> [[Request Lifecycle]] · Back to [[Software Architecture Roadmap]]
