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

## Explain It Yourself
> Without looking at the note, explain: "Why is 'design for failure' more honest than 'make it highly available'?" Then explain why principles guide decisions but must be applied with judgment.

## Common Wrong Mental Models
- **Wrong:** "Principles are rules to follow literally."
  **Correct:** Principles are *guidelines* that guide decisions; they trade off against each other and must be applied with judgment in context.
- **Wrong:** "'Highly available' is a design tactic."
  **Correct:** It's a *goal*. Failure is inevitable; "design for failure" is the tactic — specifying what happens on each failure (degradation, retry, fallback) is how availability is actually achieved.
- **Wrong:** "Principles are the same as requirements."
  **Correct:** Requirements are what the system must do; principles are the values/guidelines that shape how you meet them. They're different things.
- **Wrong:** "More principles = better architecture."
  **Correct:** Principles trade off (e.g., simplicity vs flexibility). Applying too many conflicting principles rigidly produces over-engineering.

## Scenarios

### Scenario 1: "The system is 'highly available' but fails on a DB outage"
**Situation:** A DB outage takes down the whole app.

**Reasoning:** "Highly available" was a goal, not a design. No failure handling was specified.

**What you'd do:** Design for failure — specify what happens on a DB outage (degradation, fallback, retry). See the Quiz above.

### Scenario 2: "Two principles conflict"
**Situation:** Simplicity vs flexibility conflict.

**Reasoning:** Principles trade off; there's no single right answer.

**What you'd do:** Apply judgment in context — choose the principle that best serves the actual NFRs.

### Scenario 3: "Principles applied rigidly cause over-engineering"
**Situation:** Every principle applied to every decision.

**Reasoning:** Conflicting principles applied literally produce needless complexity.

**What you'd do:** Use principles as guides, not rules; weigh them against each other and the requirements.

## Progressive Exercises
1. **Beginner:** List the key architecture principles and what each guides.
2. **Intermediate:** Apply 'design for failure' to a chat app — specify behavior on each failure.
3. **Advanced:** Resolve a conflict between two principles in a real decision.
4. **Engineering:** Produce a set of architecture principles for a chat app and show how they guide decisions.

## Reasoning Quiz
<details>
<summary>1. Why is 'design for failure' more honest than 'make it highly available'?</summary>
'Highly available' is a goal, but failure is inevitable; 'design for failure' is a tactic — it forces you to specify what happens on each failure (degradation, retry, fallback), which is the only way availability is actually achieved.
</details>

<details>
<summary>2. Why are principles guidelines, not rules?</summary>
They trade off against each other (e.g., simplicity vs flexibility) and must be applied with judgment in context. Applying them literally and rigidly causes over-engineering.
</details>

<details>
<summary>3. What's the difference between a principle and a requirement?</summary>
A requirement is what the system must do; a principle is a value/guideline that shapes how you meet it. They're different things.
</details>

<details>
<summary>4. Why is 'more principles = better' wrong?</summary>
Principles conflict; applying too many rigidly produces over-engineering. Use them as guides, weighed against each other and the actual requirements.
</details>

## Quiz
<details>
<summary>Why is "design for failure" more honest than "make it highly available"?</summary>
"Highly available" is a goal, but failure is inevitable; "design for failure" is a tactic — it forces you to specify what happens on each failure (degradation, retry, fallback), which is the only way availability is actually achieved.
</details>
