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
Python is chosen because it reads almost like prose, has a huge standard library and ecosystem, and is excellent for backend services (FastAPI), scripting, and data. It lowers the barrier to expressing architecture and business logic clearly, so you can focus on *design* rather than fighting the language.

## Mental Model
Python is a **high-level, interpreted language with batteries included**. You write plain, readable statements; the CPython interpreter compiles them to bytecode and runs them on a virtual machine. "Dynamically typed" means values carry types at runtime, not variables — so the same name can hold different types, and type errors surface when code runs, not when it compiles. Type hints are optional *annotations* that tools (mypy, your IDE) use to catch mistakes before runtime without changing behavior.

## How It Works
- **Interpreted:** source is executed by the Python interpreter (CPython) — no separate compile step.
- **Dynamically typed with type hints** (`from typing import ...`) — hints are documentation + static-check fodder, not runtime enforcement.
- **Key idioms:** comprehensions, context managers (`with`), dataclasses, generators, `*args`/`**kwargs`.
- **The GIL:** CPython allows only one thread to run Python bytecode at a time — so CPU-bound parallelism needs processes or async, not threads. I/O-bound work is fine with threads or `asyncio`.

```python
from dataclasses import dataclass

@dataclass
class User:
    id: int
    name: str
```

## Architecture Example
Python is the curriculum's **backend language**, typically behind **FastAPI** (an async ASGI framework). A typical service: FastAPI routes → Pydantic validation → service layer → SQLAlchemy/psycopg to PostgreSQL → Redis for caching. Python's ecosystem (FastAPI, Pydantic, SQLAlchemy, Celery) covers the whole backend stack, which is why it's the primary language here.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Readability | Very high | Reads like prose; low barrier to entry |
| Development speed | High | Huge stdlib + ecosystem; fast iteration |
| Performance | Medium | Interpreted + GIL; fine for I/O-bound APIs, not hot loops |
| Concurrency | Medium | Async/processes work; threads limited by GIL |
| Type safety | Medium | Optional hints; runtime is dynamic |
| Operational burden | Low | Simple to deploy (uvicorn/gunicorn) |

## Common Mistakes
- Using `float` for money (precision) — use `Decimal`.
- Ignoring type hints, losing IDE help and early errors.
- Mutable default arguments (`def f(x=[])`) — shared state across calls.
- Blocking the event loop in async code (a `time.sleep` or sync DB call stalls everything).
- Assuming threads give CPU parallelism (GIL).

## When To Use
- Backend APIs (FastAPI), scripting, automation, data processing, tooling.
- When developer velocity and readability matter more than raw throughput.

## When NOT To Use
- CPU-bound hot paths needing maximum performance (use a compiled language or offload).
- Very low-latency, high-throughput real-time kernels where the GIL and interpreter overhead hurt.

## Related Concepts
[[Programming Fundamentals]] · [[Backend Engineering]] · [[LAB — Set Up the Toolchain]]

## Quiz
<details>
<summary>Why use type hints in Python even though it's dynamically typed?</summary>
They make interfaces self-documenting, enable editor autocomplete and static checks (mypy), and catch whole classes of bugs before runtime — improving clarity and safety without changing runtime behavior.
</details>

<details>
<summary>Why can't Python threads give you CPU parallelism?</summary>
The GIL (Global Interpreter Lock) allows only one thread to execute Python bytecode at a time, so CPU-bound work doesn't speed up with threads. Use multiple processes or async for I/O-bound concurrency instead.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your FastAPI chat backend is slow under load. You suspect the GIL, blocking DB calls in async handlers, and N+1 queries. Explain how you'd diagnose each (profiling, `EXPLAIN`, async vs sync), and justify whether you'd switch to processes, async drivers, or a compiled service for the hot path.

## Further Reading
- *Fluent Python* (Ramalho) — idiomatic, deep Python.
- FastAPI official docs — async, Pydantic, dependency injection.

---
> [!info] Next
> [[Data Structures]] · Back to [[Software Architecture Roadmap]]
