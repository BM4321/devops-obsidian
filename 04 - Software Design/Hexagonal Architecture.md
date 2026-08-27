---
title: "Hexagonal Architecture"
type: concept
stage: "Software Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[Clean Architecture]]"
  - "[[Dependency Injection]]"
related:
  - "[[Clean Architecture]]"
tags:
  - concept
---

# Hexagonal Architecture (Ports and Adapters)

## Definition
An architecture pattern that isolates the core application from the outside world by defining **ports** (interfaces) on the edges and **adapters** (implementations) that plug into them — so the core can talk to any driver (HTTP, WebSocket, tests) and any driven resource (PostgreSQL, Redis, an external API).

## Why It Exists
The goal: the application core should be completely unaware of how it's triggered (HTTP vs CLI vs WebSocket) and how it stores data (Postgres vs files vs mock). This makes the core fully testable and lets you swap the world around it.

## Mental Model
The core is a hub with hexagonal edges (multiple "sides"). Each side is a **port** — a socket the outside can plug into. **Adapters** are the cables/devices that fit each socket. The hub doesn't know whether a cable leads to a phone, a screen, or a server room — it only knows the socket's shape.

## How It Works
- **Ports (driven):** interfaces the core defines to get things done (a `UserRepository` port).
- **Ports (driving):** interfaces the outside uses to drive the core (a command/query API).
- **Adapters (driven):** implementations of driven ports (PostgresUserRepository).
- **Adapters (driving):** HTTP controllers, CLI, message handlers.

```mermaid
flowchart LR
    HTTP[HTTP Adapter] -->|driving port| CORE
    WS[WebSocket Adapter] -->|driving port| CORE
    CORE -->|driven port| PG[(Postgres Adapter)]
    CORE -->|driven port| RD[(Redis Adapter)]
```

## Example
```python
# Port (driven)
class MessageStore(ABC):
    @abstractmethod
    def save(self, m: Message): ...

# Adapter
class PostgresMessageStore(MessageStore):
    def save(self, m: Message):
        # SQL here
        ...

# Core use case only knows the port
class SendMessageUseCase:
    def __init__(self, store: MessageStore):
        self.store = store
```

## Common Mistakes
- Adding ports for every single class (only abstract the unstable boundaries).
- Letting framework types (Request/Response) leak into the core.
- Treating it as a substitute for domain modeling.

## When To Use
Same profile as Clean Architecture: complex cores, testability needs, high external churn.

## When NOT To Use
- Simple apps where one DB and one HTTP interface never change.

## Related Concepts
[[Clean Architecture]] · [[Dependency Injection]] · [[Coupling and Cohesion]]

## Quiz
<details>
<summary>Is a port the interface or the implementation?</summary>
The port is the interface (the contract). The adapter is the concrete implementation plugged into it.
</details>

---
> [!info] Next
> [[Flutter Architecture]] · Back to [[Software Architecture Roadmap]]
