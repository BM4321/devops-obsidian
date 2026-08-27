---
title: "Programming Fundamentals"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Command Line]]"
related:
  - "[[Software Development Lifecycle]]"
tags:
  - concept
---

# Programming Fundamentals

## Definition
The core building blocks every language shares: values, variables, control flow, functions, data structures, and the discipline of turning logic into instructions a computer executes.

## Why It Exists
Computers only run simple deterministic steps. Programming gives us abstractions to express complex behavior correctly, and languages shape how clearly that behavior can be stated.

## Mental Model
A program is a recipe: ingredients (data), instructions (statements), a sequence (control flow), and reusable helpers (functions). The language is the cookbook dialect.

## How It Works
- **Values & types** — data classified into kinds (int, string, bool, object).
- **Variables** — named references to values; mutable vs immutable.
- **Control flow** — branches (`if`), loops (`for`, `while`), functions.
- **Functions** — isolate logic, take inputs, return outputs, have a small surface.
- **Errors** — the program signals failure instead of silently corrupting data.

## Example
```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    admin: bool = False

def can_send_message(user: User, channel_is_public: bool) -> bool:
    # Authorization rule: admins can post anywhere; others need public channel.
    return user.admin or channel_is_public
```

## Common Mistakes
- Functions that do too much (low cohesion → hard to test).
- Relying on mutation order rather than pure, named functions.
- Ignoring types: strings for money, floats for currency.
- Not writing tests for the logic you just expressed.

## When To Use
Always — this is the substrate of every later stage.

## Related Concepts
[[Data Structures]] · [[Algorithms]] · [[Debugging]]

## Practical Exercise
Refactor a 100-line script into pure, tested functions. Name every function as a verb describing exactly one thing.

## Quiz
<details>
<summary>Why prefer small functions over one big function?</summary>
Testability, reusability, and reasoning. Each small function has a single responsibility you can verify in isolation; failures localize.
</details>

---
> [!info] Review
> Practice daily in [[LAB — Set Up the Toolchain]].

---
> [!info] Next
> [[Data Structures]] · Back to [[Software Architecture Roadmap]]
