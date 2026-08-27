---
title: "Debugging"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Programming Fundamentals]]"
related:
  - "[[Logging]]"
  - "[[Observability]]"
tags:
  - concept
---

# Debugging

## Definition
The systematic process of locating the root cause of a failure by forming hypotheses, instrumenting to gather evidence, and verifying fixes — rather than guessing.

## Why It Exists
Bugs are inevitable; guessing is slow. A method converts "why is this broken?" into a repeatable, fast, evidence-driven process that scales to complex systems.

## Mental Model
Debugging is hypothesis testing. You are a detective: form a hypothesis about the cause, make a prediction, gather evidence to confirm or refute, and iterate. Binary search narrows the suspects.

## How It Works
1. **Reproduce** the bug reliably (smallest input that triggers it).
2. **Form a hypothesis** about the cause.
3. **Instrument** — logs, debugger breakpoints, print, isolate by bisection.
4. **Test the hypothesis** (change one variable at a time).
5. **Fix** and **verify** with a regression test.
6. Look at what changed recently (`git bisect`).

## Example
```bash
# Bisect: which commit introduced a regression?
git bisect start
git bisect bad          # current is broken
git bisect good v1.2.3  # this worked
git bisect run pytest -q
```

## Common Mistakes
- Fixing symptoms, not root cause.
- Changing multiple variables at once (can't attribute results).
- Not reproducing first; debugging blind.
- Skimming logs instead of reading them fully.
- Skipping the regression test so the bug returns.

## When NOT To Use
- Don't re-derive known tooling errors — read the stack trace first.

## Related Concepts
[[Logging]] · [[Observability]] · [[Unit Testing]]

## Quiz
<details>
<summary>Why reproduce the bug before touching code?</summary>
Without a reliable reproduction you can't verify any hypothesis or any fix. You'd be changing code with no feedback loop, so you can't know if you fixed it.
</details>

---
> [!info] Review
> Practice in [[LAB — Set Up the Toolchain]].

---
> [!info] Next
> [[Software Development Lifecycle]] · Back to [[Software Architecture Roadmap]]
