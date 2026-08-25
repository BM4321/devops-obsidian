---
title: "Python"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites:
  - "[[Programming Fundamentals]]"
related:
  - "[[LAB — Set Up the Toolchain]]"
tags:
  - concept
---

# Python

## Definition
A high-level, interpreted, dynamically-typed programming language used across the curriculum as the primary backend language (with FastAPI).

## Why It Exists
Python is chosen because it reads almost like prose, has a huge standard library and ecosystem, and is excellent for backend services (FastAPI), scripting, and data. It lowers the barrier to expressing architecture and business logic clearly.

## How It Works
- Interpreted: source is executed by the Python interpreter (CPython).
- Dynamically typed with type hints (`from typing import ...`).
- Key idioms: comprehensions, context managers (`with`), dataclasses, generators.

```python
from dataclasses import dataclass

@dataclass
class User:
    id: int
    name: str
```

## Common Mistakes
- Using `float` for money (precision) — use Decimal.
- Ignoring type hints, losing IDE help and early errors.
- Mutable default arguments.

## Related Concepts
[[Programming Fundamentals]] · [[Backend Engineering]]

## Quiz
<details>
<summary>Why use type hints in Python even though it's dynamically typed?</summary>
They make interfaces self-documenting, enable editor autocomplete and static checks (mypy), and catch whole classes of bugs before runtime — improving clarity and safety without changing runtime behavior.
</details>
