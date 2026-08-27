---
title: "Clean Architecture"
type: concept
stage: "Software Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[Layered Architecture]]"
  - "[[Coupling and Cohesion]]"
related:
  - "[[Hexagonal Architecture]]"
  - "[[Dependency Injection]]"
tags:
  - concept
---

# Clean Architecture

## Definition
An architecture where business rules live in an inner, dependency-free core, and outward layers (interfaces, infrastructure) depend **toward** the core through abstractions. Dependency direction is inward; the core knows nothing about the web framework or database.

## Why It Exists
Layered architecture still lets infrastructure leak into the core. Clean architecture inverts the dependencies so the **domain is the center** — the part that's stable and testable — while frameworks become swappable plugins around it.

## Mental Model
Concentric circles. In the very middle: entities and use cases (pure business rules). Around them: interface adapters (controllers, presenters, repositories). Outside: frameworks and drivers (FastAPI, PostgreSQL, Redis). Rules point inward; the arrow of dependency always points toward the center.

```mermaid
flowchart TD
    FW[Frameworks: FastAPI, Postgres] --> IF[Interface Adapters]
    IF --> UC[Use Cases]
    UC --> E[Entities]
```

## How It Works
- **Entities:** core business objects.
- **Use cases:** application-specific business rules.
- **Interface adapters:** translate between use cases and external formats.
- **Frameworks:** the outermost, replaceable ring.

Dependency Rule: source-code dependencies point only inward. The core never imports a framework.

## Example (dependency inversion)
```python
# Core defines the port (interface)
class UserRepository(ABC):
    @abstractmethod
    def find_by_id(self, id): ...

# Framework/DB implements it outside the core
class PostgresUserRepository(UserRepository):
    def find_by_id(self, id): ...

# Use case depends on the abstraction, not the DB
class GetUserUseCase:
    def __init__(self, repo: UserRepository):
        self.repo = repo
```

## Common Mistakes
- Adding layers without the dependency inversion (then it's just layered, not clean).
- Business rules still importing SQLAlchemy/FastAPI into the core.
- Boilerplate cost exceeding the benefit for simple apps.

## When To Use
- Complex, long-lived domains; test-heavy codebases where you swap DB/HTTP.
- When the framework churn risk justifies the indirection.

## When NOT To Use
- Small CRUD where it adds ceremony; the standard layered approach is often enough.

## Related Concepts
[[Hexagonal Architecture]] · [[Layered Architecture]] · [[Dependency Injection]] · [[SOLID Principles]]

## Quiz
<details>
<summary>In Clean Architecture, which layer decides the shape of the repository interface, the core or the framework?</summary>
The core defines the port (interface) to express what it needs; the framework supplies an adapter implementing it. The dependency points inward, so the core dictates the contract.
</details>

---
> [!info] Next
> [[Hexagonal Architecture]] · Back to [[Software Architecture Roadmap]]
