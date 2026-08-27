---
title: "Event-Driven Architecture"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Message Queues]]"
  - "[[Pub-Sub]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Pub-Sub]]"
  - "[[Message Queues]]"
  - "[[Idempotency]]"
  - "[[Exactly-Once Delivery]]"
tags:
  - concept
  - distributed-systems
---

# Event-Driven Architecture

> [!abstract] One-line summary
> An **event-driven architecture** treats **events** (facts that already happened) as the contract between services: producers record facts, and consumers react — giving strong decoupling, async flow, and replay, at the cost of distributed consistency, ordering, and debuggability.

## Definition
**Event-driven architecture (EDA)** is a design where components communicate by **emitting and consuming events** rather than by synchronous request/response calls. An **event** is a *fact* that has already occurred ("message sent", "user joined"), immutable and timestamped. Services are decoupled: a producer emits an event to a broker ([[Pub-Sub]]/[[Message Queues]]); consumers react independently. Key supporting patterns: **event sourcing**, the **outbox pattern**, and **CQRS**.

## Why It Exists
Synchronous, point-to-point calls couple services: every service must be up, the caller blocks, and adding a new consumer means changing the producer. Events **decouple in time and space**: the producer doesn't wait for consumers, and new consumers can subscribe without touching the producer. EDA also gives **replayability** (reprocess the past), **auditability** (a log of facts), and **scalability** (independent consumers). It exists because tightly-coupled synchronous services don't scale, evolve, or fail gracefully.

## Mental Model
**A town's events calendar.** The town (producers) posts events — "carnival Tuesday", "road closed Friday". Shops, residents, and the news each subscribe (consumers) and react independently: a shop plans a sale, a resident avoids the road. Nobody calls anyone; they just read the calendar. The calendar keeps past events (event log), so you can *replay* history. If a new subscriber joins, they read all past events (replay). The downside: nobody *asks* anyone anything; you only know what was *announced* — so you must design around facts, not requests.

## How It Works

### Events as the contract
The **event schema** (name, fields, version) is the contract between services. Producers must not break consumers; versioning events is required.

### Event sourcing
Instead of storing only the *current state*, store the **sequence of events** that led to it. Current state is a **projection** you can rebuild by replaying events. Benefits: full history, auditability, replay. Costs: schema evolution, more storage, eventual-consistency of projections.

### The outbox pattern (critical)
Problem: if you write to the DB *and* publish an event, and they're not atomic, you get inconsistency (DB updated but event not published, or vice-versa). The **outbox** solves this: write the business change **and** an event row in the **same local transaction**. A separate **relay** reads the outbox and publishes to the broker. This gives a reliable, exactly-once-ish event pipeline.

### CQRS
Separate the **command** path (writes) from the **query** path (reads), often using different models/stores. Events update read projections. Enables independent scaling and specialization of read vs write.

### Idempotent consumers
Because events are at-least-once, every consumer must be **idempotent** (see [[Idempotency]]) — dedupe by event ID so replays/redeliveries don't double-apply.

```mermaid
flowchart LR
    App[API] -->|tx: write + outbox row| DB[(DB: state + outbox)]
    Relay[Outbox relay] -->|publish| B[(Broker)]
    B --> C1[Consumer: search]
    B --> C2[Consumer: notification]
    B --> C3[Consumer: analytics]
```

## Example
The chat app: when a user joins a room, an event `room.joined` is emitted. Consumers: update the member list projection, notify existing members, record analytics. The producer just emits the fact; each consumer reacts independently. A new consumer (e.g., "recommend similar rooms") can subscribe to the same event without changing the join logic.

## Code Example
Transactional outbox with a relay:

```python
# 1) In the SAME transaction, write state + an outbox row:
def on_join(room_id, user_id):
    with db.transaction() as tx:
        db.execute("INSERT INTO members (room,user) VALUES (%s,%s)", (room_id, user_id))
        db.execute(
            "INSERT INTO outbox (event_type, payload, published) VALUES (%s,%s,FALSE)",
            ("room.joined", json.dumps({"room": room_id, "user": user_id})))
    # tx commits both atomically -> outbox is consistent with state

# 2) Relay publishes outbox rows (idempotent, can be retried/replayed)
def relay():
    rows = db.execute("SELECT * FROM outbox WHERE published=FALSE LIMIT 100")
    for row in rows:
        broker.publish(row.event_type, row.payload)   # idempotent consumers dedupe
        db.execute("UPDATE outbox SET published=TRUE WHERE id=%s", (row.id,))
```

The outbox guarantees no lost events even if the publish step fails (the relay retries).

## Architecture Example
```mermaid
flowchart TB
    subgraph "Command side"
        API[API] -->|event: message.created| DB[(DB: messages + outbox)]
    end
    DB -->|relay| B[(Broker/topic)]
    B --> Q1[Query projection]
    Q1 -->|CQRS read model| R[(Read store)]
    B --> Q2[Notification]
    B --> Q3[Analytics]
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Decoupling | High | Producer/consumer independent |
| Scalability | High | Independent consumers |
| Complexity | High | Events, outbox, versioning, replay |
| Consistency | Weaker | Eventual between projections |
| Debuggability | Harder | Flow spans services; needs tracing |
| Auditability | High | Event log = history |

## Common Mistakes
- Publishing events without an **outbox** → lost/inconsistent events on crash.
- **Non-idempotent** consumers → duplicate side effects on replay/redelivery.
- Breaking event contracts (changing fields without versioning) → silent consumer failures.
- Using events for **request/reply** flows they don't fit (events are facts, not commands with responses).
- Treating the broker as the source of truth instead of the event store/DB.
- Ignoring ordering — events are per-key ordered at best (see [[Ordering]]).

## When To Use
- Multiple services must react independently to the same facts.
- You need replay/audit of what happened.
- Cross-service decoupling and async scaling.
- CQRS read-model projection from a command store.

## When NOT To Use
- Simple request/response where the caller needs the immediate result.
- Small systems where a queue/event log is overkill.
- Where strict synchronous consistency between producer and consumer is required.
- When you can't invest in idempotency, outbox, versioning, and observability.

## Related Concepts
[[Pub-Sub]] · [[Message Queues]] · [[Idempotency]] · [[Exactly-Once Delivery]] · [[Ordering]]

## Case Study
The chat app is event-driven: message sends and room joins produce events into an outbox, relayed to Kafka. The member-list projection, search index, notifications, and analytics all consume events. Each consumer is idempotent (dedupes by message ID), so replaying the Kafka topic is safe. The outbox guarantees that a committed message always produces its event — no lost notifications, no inconsistent projections. The app uses CQRS: writes go to Postgres, reads serve from a projection built by events.

## Quiz
<details>
<summary>Answer</summary>
It writes the business change and an event row in the **same local DB transaction**; a relay publishes the outbox rows to the broker asynchronously. It solves the atomicity problem of "write to DB AND publish an event" — without it, a crash between the two leaves the DB and event stream inconsistent (a committed change with no event, or an event with no change).
</details>

<details>
<summary>Answer</summary>
Brokers are at-least-once, and event sourcing/replay re-delivers events. Without idempotency, replaying or redelivering duplicates side effects (double notification, double increment). Idempotent consumers dedupe by event key, so replay is safe and reconstruction is possible.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> The chat app wants to switch from synchronous calls to an event-driven architecture. A message send currently must: store the message, update the member list, notify members, and update analytics. You have a brief where "event sourcing + CQRS" is prescribed. Design the event flow (outbox, topic, projections), explain what stays synchronous vs becomes async, where ordering is guaranteed, and where you'd refuse event sourcing (and why).

<details>
<summary>Answer</summary>
Store the message + emit `message.created` via a **transactional outbox** in the same tx as the message insert; a relay publishes to Kafka (partitioned by room for per-room ordering). The member-list, search, and analytics are **async projections** (consumers) — each idempotent, replayable. Notification can be async. What must stay synchronous: the *author* seeing their own message (read-your-writes — route that read to the projection updated from the event, or the primary) and the 201 response. Ordering: **per-room** sequence (partition by `room_id`), not global. **Refuse event-driven** for the message *write* path that must be strongly consistent with the DB — keep that as a command/transaction; use events only for downstream reactions. And don't make the author's read async if they must see their message instantly.
</details>

## Further Reading
- Kleppmann, *DDIA* chapter 11 (event-based systems) and the outbox pattern.
- Vaughn Vernon, *Implementing Domain-Driven Design* (event sourcing/CQRS).

---
> [!info] Next
> [[Idempotency]] · Back to [[Software Architecture Roadmap]]
