---
title: "Coupling and Cohesion"
type: concept
stage: "Software Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Programming Fundamentals]]"
related:
  - "[[SOLID Principles]]"
  - "[[Clean Architecture]]"
tags:
  - concept
---

# Coupling and Cohesion

## Definition
- **Cohesion:** how closely the elements within a module belong together (same responsibility).
- **Coupling:** how interdependent modules are on one another.

High cohesion + low coupling is the design sweet spot.

## Why It Exists
These are the underlying forces SOLID and architecture patterns manipulate. If modules are tightly coupled, a change in one ripples everywhere; if a module has low cohesion, it's doing too much and is hard to reason about or reuse.

## Mental Model
**Coupling** is how many strings connect two puppets — fewer strings means you can move one puppet without disturbing the other. **Cohesion** is how unified each puppet's purpose is — one puppet shouldn't be half bird, half rock.

## How It Works
- **Low coupling:** modules interact through narrow, stable interfaces; they don't reach into each other's internals or share global state.
- **High cohesion:** a module's parts all serve its single purpose (all the code that saves a user lives together).

You trade coupling across modules for cohesion within them.

## Example
```python
# Tight coupling: A knows B's internals
class OrderService:
    def ship(self, order):
        invoice = order.invoice            # reaching into internals
        invoice.pay()
        order.status = "shipped"

# Loose coupling: A talks to B through a stable interface
class OrderService:
    def __init__(self, payer: Payer):
        self.payer = payer                 # depends on abstraction
    def ship(self, order):
        self.payer.charge(order)
        order.mark_shipped()
```

## Common Mistakes
- Shared global state/mutation that couples everything.
- Deep inheritance hierarchies (subclasses coupled to parent internals).
- One "god module" that knows about everything (low cohesion + high coupling).

## When To Use
Always as a lens; use it when deciding where to draw module boundaries and which dependencies to invert.

## Related Concepts
[[SOLID Principles]] · [[Separation of Concerns]] · [[Clean Architecture]]

## Quiz
<details>
<summary>Why is a single "god service" that handles auth, messaging, and billing both low-cohesion and high-coupling?</summary>
Its parts serve different purposes (low cohesion) while every other module depends on it (high coupling) — so it's a rewrite magnet and a change-ripple hub at once.
</details>

---
> [!info] Next
> [[Separation of Concerns]] · Back to [[Software Architecture Roadmap]]
