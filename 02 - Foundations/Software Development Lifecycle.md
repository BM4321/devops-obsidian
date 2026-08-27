---
title: "Software Development Lifecycle"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Programming Fundamentals]]"
related:
  - "[[Requirements Engineering]]"
  - "[[Testing Strategy]]"
  - "[[CI-CD]]"
tags:
  - concept
---

# Software Development Lifecycle (SDLC)

## Definition
The end-to-end process of turning an idea into maintained production software: requirements → design → implementation → testing → deployment → operations.

## Why It Exists
Software that "just gets built" accrues debt, misunderstanding, and unmanageable complexity. A lifecycle provides checkpoints and feedback loops so quality is designed in, not patched in.

## Mental Model
Think of the lifecycle as a loop, not a line. Each iteration tightens the idea-build-measure feedback cycle. The faster the loop, the faster you learn whether you built the right thing and built it right.

## How It Works
Typical stages (often overlapping in modern iterative practice):
1. **Requirements** — what to build and why. See [[Requirements Engineering]].
2. **Design** — architecture + API + data model. See [[Software Design]].
3. **Implementation** — writing code.
4. **Testing** — verification. See [[Testing Strategy]].
5. **Deployment** — shipping. See [[Deployment Strategies]].
6. **Operations** — monitoring, support. See [[Observability]].
7. **Feedback** — drives the next iteration.

Models vary: waterfall (linear, rigid) vs agile (iterative, responsive).

## Common Mistakes
- Skipping requirements and discovering the mismatch at the end.
- Treating testing as a final phase instead of continuous.
- No feedback loop between production and roadmap.

## When To Use
Every project — the specifics differ, but the loop (idea → learn → refine) always applies.

## Related Concepts
[[Requirements Engineering]] · [[Testing Strategy]] · [[CI-CD]] · [[Software Architecture Roadmap]]

## Quiz
<details>
<summary>Why does "shipping features to production" belong inside the SDLC, not after it?</summary>
Because real-world feedback (how users actually use it, how it behaves under load) is the highest-value input for the next requirements/design iteration. Shortening that loop is the whole point.
</details>

---
> [!info] Review
> Map every later note back to its SDLC stage.

---
> [!info] Next
> [[Internet Architecture]] · Back to [[Software Architecture Roadmap]]
