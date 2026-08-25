---
title: "Architecture Decision Records"
type: concept
stage: "Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Architecture Fundamentals]]"
related:
  - "[[ADR Index]]"
tags:
  - concept
---

# Architecture Decision Records (ADRs)

## Definition
Short documents that capture a single architectural decision: its context, the decision, the alternatives considered, the reasoning, and the consequences. An ADR is a lightweight, immutable record of *why* a choice was made.

## Why It Exists
Architectural decisions are the most expensive to reverse, yet teams routinely lose the reasoning behind them. When "why is Redis here?" arises, an ADR answers it. ADRs preserve institutional memory, enable newcomers, and make decisions reviewable.

## Mental Model
ADRs are the court rulings that cite the constitution (principles) and record the precedent. Future engineers consult precedent instead of re-litigating settled cases — or they overturn an ADR explicitly (a new ADR supersedes the old).

## How It Works
One ADR per decision, written at decision time. Use [[ADR Template|the template]]:
- **Context:** forces and constraints.
- **Decision:** the choice.
- **Alternatives:** what else was considered, and why rejected.
- **Reasoning:** tied to principles/tradeoffs, *under these conditions*.
- **Tradeoffs:** what's gained and given up.
- **Consequences:** positive/negative follow-ups.
- **Status:** proposed → accepted → superseded/deprecated.

Number sequentially: ADR-001, ADR-002, ...

## Example
See [[ADR Index]] for worked examples: PostgreSQL vs MongoDB, WebSockets vs polling, and more.

## Common Mistakes
- Writing ADRs after the fact with no reasoning ("we chose Redis").
- Making them essays instead of crisp records.
- Never reviewing or superseding them (they ossify).
- Recording trivial, reversible choices as ADRs.

## When To Use
- Significant, hard-to-reverse decisions.
- Decisions where reasoning would otherwise be lost.
- Technology choices, protocol choices, data-model splits.

## When NOT To Use
- Trivial, cheap-to-reverse choices (naming, minor library swaps).

## Related Concepts
[[ADR Index]] · [[Architecture Fundamentals]] · [[Architecture Principles]]

## Quiz
<details>
<summary>Why does an ADR capture *alternatives* rather than just the chosen option?</summary>
Alternatives preserve the reasoning — they show what was considered and why it lost, so future engineers understand the tradeoff space and know when the decision might no longer hold.
</details>
