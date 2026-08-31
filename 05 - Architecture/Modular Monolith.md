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

## Explain It Yourself
> Without looking at the note, explain: "What is a modular monolith, and why is it a good default?" Then explain the risk that turns a monolith into a 'distributed monolith'.

## Common Wrong Mental Models
- **Wrong:** "A monolith is a big ball of mud."
  **Correct:** A **modular** monolith is a single deployable with clear module boundaries and interfaces. It's not a ball of mud — it's structured for future extraction.
- **Wrong:** "A monolith can't scale."
  **Correct:** A monolith scales horizontally (stateless app servers) and vertically. It only hits limits at very high scale, which most systems never reach.
- **Wrong:** "A monolith and microservices are mutually exclusive."
  **Correct:** A modular monolith is the *starting point*; you extract services from it when a real need arises. It's a path, not a dead end.
- **Wrong:** "Any monolith is fine as long as it's one deployable."
  **Correct:** Without module boundaries and explicit interfaces, it becomes a distributed monolith when you later split — coupled but distributed.

## Scenarios

### Scenario 1: "The monolith is hard to change"
**Situation:** Changes ripple across the codebase.

**Reasoning:** No module boundaries — it's a ball of mud, not a modular monolith.

**What you'd do:** Introduce clear module boundaries and explicit interfaces (see [[Clean Architecture]]).

### Scenario 2: "We split into services but they share a DB"
**Situation:** 'Microservices' share a database.

**Reasoning:** This is a **distributed monolith** — coupled but distributed.

**What you'd do:** Keep it a modular monolith until you can give each service its own data. See the Quiz above.

### Scenario 3: "One module needs to scale independently"
**Situation:** A real, measured scaling need.

**Reasoning:** This is the trigger to extract a service.

**What you'd do:** Extract that module as a service with its own data and deployment, from the modular monolith.

## Progressive Exercises
1. **Beginner:** Explain what makes a monolith 'modular'.
2. **Intermediate:** Identify the risk that turns a monolith into a distributed monolith.
3. **Advanced:** Design module boundaries for a chat app within a monolith.
4. **Engineering:** Decide when (and how) to extract a service from a modular monolith, with justification.

## Reasoning Quiz
<details>
<summary>1. What's the risk that turns a monolith into a 'distributed monolith'?</summary>
When modules share a database, or communicate through implicit/leaky interfaces, so they're coupled but distributed — you get microservices' deployment cost without their independence.
</details>

<details>
<summary>2. Why is a modular monolith a good default?</summary>
It's a single deployable with clear module boundaries and interfaces — simpler to run and evolve than microservices, while still structured for future extraction when a real need arises.
</details>

<details>
<summary>3. Can a monolith scale?</summary>
Yes — horizontally (stateless app servers) and vertically. It only hits limits at very high scale, which most systems never reach.
</details>

<details>
<summary>4. How do you go from a modular monolith to microservices?</summary>
Extract a module as a service with its own data and deployment when a real, measured need (independent scaling/ownership) arises. It's a path, not a rewrite.
</details>

## Quiz
<details>
<summary>What's the risk that turns a monolith into a "distributed monolith"?</summary>
When modules share a database, or communicate through implicit/leaky interfaces, so they're coupled but distributed — you get microservices' deployment cost without their independence.
</details>
