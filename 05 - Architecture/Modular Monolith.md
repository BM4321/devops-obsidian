---
title: "Modular Monolith"
type: concept
stage: "Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Architecture Fundamentals]]"
  - "[[Coupling and Cohesion]]"
related:
  - "[[Architecture Decision Records]]"
  - "[[Progressive Architecture]]"
tags:
  - concept
---

# Modular Monolith

## Definition
A single deployable application organized into well-defined, independent modules (each with its own internal structure and a clear interface), rather than a tangled "big ball of mud" or a premature microservices split.

## Why It Exists
It captures the maintainability benefits of separation (modules can change independently) without the operational costs of distribution. For most teams and scales, it is the pragmatic sweet spot — the "make it reversible" choice that preserves the option to extract services later.

## Mental Model
A single building with strong firewalls between rooms. Each room (module) has its own furniture and its own door; you don't walk through the kitchen to get to the bedroom. The building is one unit, but each room is independently renovatable.

## How It Works
- Modules are independent: they own their code, their database tables/schemas, and expose a public API; other modules can't reach into their internals.
- Modules communicate through well-defined interfaces (function calls, or internal events for decoupling).
- One deployable artifact, one process, but code organized in bounded modules.

```mermaid
flowchart LR
    API[Public API] --> Auth[Auth Module]
    API --> Chat[Chat Module]
    API --> Pres[Presence Module]
    Auth --> Users[(users table)]
    Chat --> Msg[(messages table)]
    Pres -. events .-> Chat
```

## Example
For the chat app: the auth, chat, presence, and file modules are separate folders/packages with their own tables and interfaces — but they're all in one FastAPI application, deployed as one service. Later, presence could be extracted.

## Tradeoffs
| Criterion | Assessment |
|-----------|-----------|
| Complexity | Low-moderate |
| Deploy simplicity | High (one deploy) |
| Module independence | Good (if boundaries held) |
| Independent scaling | Poor (whole thing scales) |
| Ops burden | Low |
| Dev experience | Good |

## Common Mistakes
- Drawing module boundaries on paper but not enforcing them in code (a "distributed monolith" in disguise).
- Sharing the same database schema across modules (couples them).
- Letting modules grow into god modules.

## When To Use
The default for most applications, including the capstone.

## When NOT To Use
- When a module genuinely needs independent scaling/deployment/teams (then microservices, see [[Microservices]]).

## Related Concepts
[[Microservices]] · [[Progressive Architecture]] · [[Clean Architecture]] · [[ADR-003 — Monolith First|ADR-003]]

## Quiz
<details>
<summary>What's the risk that turns a monolith into a "distributed monolith"?</summary>
When modules share a database, or communicate through implicit/leaky interfaces, so they're coupled but distributed — you get microservices' deployment cost without their independence.
</details>
