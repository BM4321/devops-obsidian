---
title: "ADR Index"
type: index
stage: "Architecture"
tags:
  - index
  - adr
---

# Architecture Decision Records — Index

> [!abstract] Purpose
> A running log of the architectural decisions in this curriculum. Each ADR records *context, decision, alternatives, reasoning, tradeoffs, consequences, and status*. Read the method first: [[Architecture Decision Records]].

## Active
| # | Decision | Status |
|---|----------|--------|
| [[ADR-001 — PostgreSQL vs MongoDB\|ADR-001]] | Store messages and app data in PostgreSQL | Accepted |
| [[ADR-002 — WebSockets vs Polling\|ADR-002]] | Use WebSockets for real-time delivery | Accepted |
| [[ADR-003 — Monolith First\|ADR-003]] | Start as a modular monolith, not microservices | Accepted |
| [[ADR-004 — Redis for Presence\|ADR-004]] | Use Redis for presence + pub/sub | Accepted |

## Deprecated / Superseded
| # | Decision | Status |
|---|----------|--------|
| *(none yet)* | | |

## How to add an ADR
1. Copy [[ADR Template]].
2. Number it next (ADR-005, ...).
3. Write it at decision time with real reasoning.
4. Add it to the Active table above.

---
> [!info] Related
> [[Architecture Decision Records]] · [[Architecture Fundamentals]] · [[Architecture Principles]]
