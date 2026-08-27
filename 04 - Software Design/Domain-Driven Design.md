---
title: "Domain-Driven Design"
type: concept
stage: "Software Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[Domain Model]]"
  - "[[Separation of Concerns]]"
related:
  - "[[Clean Architecture]]"
  - "[[Event-Driven Architecture]]"
tags:
  - concept
---

# Domain-Driven Design (DDD)

## Definition
An approach to software design that centers on the **domain** (the business/problem space), using a shared **ubiquitous language**, explicit **bounded contexts**, and building blocks like aggregates, entities, and value objects to model complex business logic faithfully.

## Why It Exists
For complex domains, naive "tables map to classes" fails because business rules are intricate and interlocking. DDD keeps the model faithful to the business, making rules explicit, testable, and less likely to be violated accidentally.

## Mental Model
The business is a collection of neighborhoods (**bounded contexts**), each with its own slang (**ubiquitous language**). Within each neighborhood, buildings (**aggregates**) protect their residents (entities) behind a front door (aggregate root). You enter through the door; you never grab residents directly.

## How It Works
- **Ubiquitous language:** engineers and business people share terms ("conversation", "membership", "message").
- **Bounded context:** the boundary where a model applies (messaging context vs identity context vs billing). The same word can mean different things in different contexts.
- **Entity:** object with identity across time (a User).
- **Value object:** immutable, defined by attributes (an Address).
- **Aggregate:** a cluster of entities with one root enforcing invariants (a Conversation + its Messages).
- **Repository:** retrieves/saves aggregates.
- **Domain events:** things that happened, emitted for other contexts.

## Example
```python
class Conversation:
    def __init__(self, id, members):
        self.id = id
        self._members = set(members)

    def add_message(self, sender, text):
        # Aggregate root enforces the invariant
        if sender not in self._members:
            raise PermissionError("Not a member")
        return Message(sender, text)
```

## Common Mistakes
- Over-engineering: DDD is for complex domains, not CRUD.
- Treating the DB schema as the aggregate model.
- Making entities that expose internals (breaking aggregate integrity).
- Ignoring bounded contexts and letting one model mean everything.

## When To Use
Complex domains with rich rules (chat has surprisingly rich rules: membership, permissions, state, E2EE).

## When NOT To Use
- Simple CRUD; DDD adds ceremony with little payoff.

## Related Concepts
[[Domain Model]] · [[Clean Architecture]] · [[Event-Driven Architecture]] · [[Schema Design]]

## Quiz
<details>
<summary>Why is exposing a `Message` and mutating it directly outside the `Conversation` root dangerous?</summary>
It bypasses the aggregate's invariants. Someone could add a message from a non-member, or delete outside the root's control, silently violating business rules.
</details>

---
> [!info] Next
> [[Layered Architecture]] · Back to [[Software Architecture Roadmap]]
