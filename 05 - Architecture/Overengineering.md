---
title: "Overengineering"
type: concept
stage: "Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Progressive Architecture]]"
related:
  - "[[Progressive Architecture]]"
  - "[[Architecture Principles]]"
tags:
  - concept
---

# Overengineering

## Definition
Adding complexity (abstraction layers, services, infrastructure, "flexibility") that has no current, measured need — building for hypothetical futures that never arrive.

## Why It Exists
It's a real, pervasive failure mode, worth naming as a first-class concept. The temptation comes from enthusiasm and from "senior-looking" choices, but it produces systems that are slower to build, harder to understand, and costlier to run.

## Mental Model
Building a cargo ship to carry a kayak. You didn't need the capacity, the crew, or the fuel. The kayak floats fine, and it was cheaper and faster to launch. Size is a liability until you actually need to carry more.

## How It Works
Overengineering appears as:
- Abstractions/interfaces with exactly one implementation, no imminent second one.
- Microservices where a monolith suffices (see [[Microservices]]).
- A message broker where a function call works.
- Kubernetes where Docker Compose does (see [[Docker Compose]]).
- Config systems and plugins no one uses.

The fix is [[Progressive Architecture]]: add each component on a *measured* trigger.

## Common Mistakes
- Confusing "impressive stack" with "good architecture."
- Mistaking abstraction for cleanliness (abstraction without a driving need is cost).
- Predicting scale and optimizing for it early.

## When To Use
Use the *lens* everywhere: before every component, ask "does this earn its complexity now, under measured need?"

## Related Concepts
[[Progressive Architecture]] · [[Architecture Principles]] · [[ADR-003 — Monolith First|ADR-003]]

## Quiz
<details>
<summary>When does adding an interface become overengineering rather than good design?</summary>
When it has exactly one implementation and no concrete reason to expect a second soon. The abstraction then adds indirection and indirection cost with no flexibility benefit.
</details>
