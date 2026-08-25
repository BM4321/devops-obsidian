---
title: "Architecture Principles"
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

# Architecture Principles

## Definition
Enduring rules that guide architectural decisions and keep a system coherent as it evolves — e.g., "design for failure," "keep the domain independent of frameworks," "favor progressive architecture over gold-plating."

## Why It Exists
Principles are the stable reference frame. When two engineers face a novel decision, principles give a consistent answer instead of ad-hoc judgment. They make architecture *explainable* and *defensible*.

## Mental Model
Principles are the constitution; ADRs are the court rulings; the codebase is the day-to-day law. The constitution doesn't answer every case, but it constrains every ruling.

## The Core Principles in This Curriculum
1. **Everything is a tradeoff** — no "X > Y," only "X > Y under these conditions." Always name the conditions.
2. **Clarify before you design** — requirements and NFRs first.
3. **Estimate before you build** — scale, latency, cost shape every choice.
4. **Progressive architecture** — add a component only when it earns its complexity. See [[Modular Monolith]] and [[Progressive Architecture]].
5. **Name the bottleneck** — every design is shaped by one limiting factor.
6. **Design for failure** — assume things break; degrade gracefully. See [[Graceful Degradation]].
7. **Observe, don't guess** — you can't fix what you can't see. See [[Observability]].
8. **Depend inward** — keep the domain free of frameworks ([[Clean Architecture]]).
9. **Defend your decisions** — you must be able to justify every choice with tradeoffs.
10. **Make it reversible** — prefer cheap-to-change decisions early; lock in late.

## How It Works
Apply principles at decision points: every architecture option is ranked against the principles, and the ADR records the reasoning. When principles conflict, the conflict itself is resolved by stating which matters more *for this system*.

## Example
- Principle "design for failure" → you design [[Circuit Breaker]] around Redis, not just a `try/except`.
- Principle "progressive architecture" → you start monolith + PostgreSQL + Redis, and only add [[Message Queues]] and [[Sharding]] when measured load justifies it.
- Principle "defend your decisions" → every tech choice lands in an [[Architecture Decision Records|ADR]].

## Common Mistakes
- Treating principles as absolute laws, refusing exceptions justified by context.
- Accumulating principles so abstract they're unusable.
- Violating principles silently (an unrecorded exception is debt).

## When To Use
Always — as a lens for every decision from [[Architecture Fundamentals]] through the [[Capstone Project]].

## Related Concepts
[[Architecture Fundamentals]] · [[Architecture Decision Records]] · [[Progressive Architecture]] · [[System Design Approach]]

## Quiz
<details>
<summary>Why is "design for failure" more honest than "make it highly available"?</summary>
"Highly available" is a goal, but failure is inevitable; "design for failure" is a tactic — it forces you to specify what happens on each failure (degradation, retry, fallback), which is the only way availability is actually achieved.
</details>
