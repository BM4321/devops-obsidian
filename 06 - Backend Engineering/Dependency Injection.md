---
title: "Dependency Injection"
type: concept
stage: "3 - Backend Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Backend Architecture]]"
related:
  - "[[Configuration Management]]"
  - "[[Background Jobs]]"
tags:
  - concept
  - design
---

# Dependency Injection

## Definition
A design technique where an object receives its dependencies (the things it needs to work) from the outside, rather than creating them itself. Instead of a service constructing its own database connection, the connection is **injected** into it.

## Why It Exists
When a class creates its own dependencies, it's tightly coupled to them and impossible to test in isolation. Dependency injection **decouples** a class from its dependencies, making it testable (swap real DB for a fake), flexible (swap implementations), and easier to reason about.

## Mental Model
Dependency injection is **handing someone the tools they need** rather than making them build the tools. A chef (service) doesn't forge their own knives (dependencies) — the kitchen (container) hands them over. To test the chef, you hand them a plastic knife (mock) instead.

## How It Works

### Manual vs framework
- **Manual DI:** you construct dependencies and pass them in yourself. Simple, explicit, no magic. Good for small apps.
- **Framework DI (container):** a container resolves and injects dependencies automatically based on type/interface. Less boilerplate, but more magic and harder to trace.

### Constructor injection
- Pass dependencies through the constructor. The most common and testable form: the dependency is fixed at construction time and can't be swapped mid-life.

## Example
A `ConversationService` needs a `MessageRepository` and a `NotificationService`. Instead of `ConversationService` creating them, they're passed in. To test, you pass a fake repository and a mock notification service.

## Code Example
```python
from fastapi import FastAPI, Depends

app = FastAPI()

# Dependencies are plain objects, injected via FastAPI's Depends
def get_db():
    db = Database.connect(settings.database_url)
    try:
        yield db
    finally:
        db.close()

class ConversationService:
    def __init__(self, db, notifier):
        self.db = db
        self.notifier = notifier

    def send_message(self, conversation_id, text):
        self.db.insert_message(conversation_id, text)
        self.notifier.notify(conversation_id, text)

def get_conversation_service(db=Depends(get_db)):
    return ConversationService(db, NotificationService())

@app.post("/messages")
async def send_message(body: SendMessage, svc: ConversationService = Depends(get_conversation_service)):
    svc.send_message(body.conversation_id, body.text)
    return {"ok": True}
```

**Testing benefit:** in a test, you construct `ConversationService(FakeDB(), MockNotifier())` directly — no HTTP, no real DB.

## Architecture Example
A chat app wires dependencies at the composition root (startup): the DB connection, repository, notification service, and message service are constructed and injected. Services never create their own dependencies. This makes each service unit-testable with fakes and lets the app swap implementations (e.g., a real notifier in prod, a mock in tests) without changing service code.

## Tradeoffs
| Approach | Pros | Cons |
|----------|------|------|
| Manual DI | Explicit, traceable, no magic | Boilerplate, wiring by hand |
| Framework container | Less boilerplate, auto-wiring | Magic, harder to debug, hidden deps |
| Constructor injection | Testable, fixed at construction | Verbose for many deps |

## Common Mistakes
- **Service locator / global singletons:** hiding dependencies, hard to test.
- **Creating dependencies inside the class** (defeats the purpose).
- **Over-injection:** passing too many dependencies (a sign of a god object).
- **Framework magic obscuring the graph:** hard to see what depends on what.
- **Not using a composition root:** wiring scattered everywhere.

## When To Use
- Use DI for anything you want to test in isolation.
- Use constructor injection as the default.
- Use a container when the dependency graph is large and you want auto-wiring.

## When NOT To Use
- Don't use a heavy container for a tiny app where manual wiring is clearer.
- Don't inject everything — value objects and primitives don't need injection.
- Don't over-engineer with interfaces if you have a single implementation.

## Related Concepts
[[Backend Architecture]] · [[Configuration Management]] · [[Background Jobs]]

## Case Study
A chat app's `MessageService` created its own `Database` and `NotificationService` internally. Unit tests required a real DB and real network calls, so they were slow and flaky. Refactor: moved dependency creation to a composition root and injected `Database` and `NotificationService` via the constructor. Tests now pass fakes, run in milliseconds, and the same service runs in prod with real dependencies.

## Quiz
<details>
<summary>How does dependency injection make a service easier to test?</summary>
Because the service receives its dependencies from outside, a test can inject fakes or mocks (a fake DB, a mock notifier) instead of real ones. The service is tested in isolation without network or database, making tests fast, deterministic, and focused on the service's own logic.
</details>

> [!challenge]
> Senior Engineer Challenge: Refactor a chat app's message-sending path so that `MessageService` depends on abstractions (repository, notifier) injected at a composition root. Then write a unit test that verifies the service's behavior using fakes — and explain how you'd swap the real notifier for a queue-backed one without changing the service.

---
> [!info] Next
> [[Background Jobs]] · Back to [[Software Architecture Roadmap]]
