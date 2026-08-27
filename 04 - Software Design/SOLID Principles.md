---
title: "SOLID Principles"
type: concept
stage: "Software Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Programming Fundamentals]]"
related:
  - "[[Coupling and Cohesion]]"
  - "[[Clean Architecture]]"
tags:
  - concept
---

# SOLID Principles

## Definition
Five design principles (Single Responsibility, Open-Closed, Liskov Substitution, Interface Segregation, Dependency Inversion) that guide how to split and connect code so it stays maintainable and testable as it grows.

## Why It Exists
Code that works at 1,000 lines often collapses at 100,000. SOLID guards the seams between components — the places where change happens and where dependencies point — keeping growth from becoming chaos.

## Mental Model
Think of SOLID as firewalls between moving parts:
- **S**ingle responsibility — one job per unit.
- **O**pen-closed — extend behavior without editing existing code.
- **L**iskov — substitutes must behave like the base they replace.
- **I**nterface segregation — don't force callers to depend on what they don't use.
- **D**ependency inversion — depend on abstractions, not concrete details.

## How It Works
- **S:** A class/function has one reason to change.
- **O:** Add new behavior via new classes (strategy, plugin) not `if` chains in core.
- **L:** A derived class must uphold the base class's contract (no surprise breaks).
- **I:** Split fat interfaces into role-specific ones.
- **D:** High-level policy depends on interfaces; low-level details plug in.

## Example
```python
from abc import ABC, abstractmethod

# D: depend on abstraction
class MessageSender(ABC):
    @abstractmethod
    def send(self, msg: str) -> None: ...

# Low-level details implement the abstraction
class WebSocketSender(MessageSender):
    def send(self, msg): ...

class EmailSender(MessageSender):
    def send(self, msg): ...
```

## Common Mistakes
- Literal "one class = one method" (that's fragmentation, not SRP).
- Using interfaces everywhere with no clear abstraction boundary.
- Violating Liskov by letting subclasses throw new exceptions or change semantics.

## When To Use
From the start, but pragmatically — don't add interfaces for a single concrete implementation.

## Related Concepts
[[Coupling and Cohesion]] · [[Dependency Injection]] · [[Clean Architecture]]

## Quiz
<details>
<summary>Which SOLID principle does a class that both saves to a DB and sends emails violate?</summary>
Single Responsibility — it has two reasons to change (schema change, email change). Split into two collaborators.
</details>

---
> [!info] Next
> [[Coupling and Cohesion]] · Back to [[Software Architecture Roadmap]]
