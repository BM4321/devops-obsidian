---
title: "Message Queues"
type: concept
stage: "8 - Distributed Systems"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Pub-Sub]]"
  - "[[Event-Driven Architecture]]"
  - "[[Backpressure]]"
  - "[[Retries and Timeouts]]"
  - "[[Idempotency]]"
tags:
  - concept
  - distributed-systems
---

# Message Queues

> [!abstract] One-line summary
> A **message queue** is a buffer between a **producer** (which writes messages) and one or more **consumers** (which process them), so the producer doesn't have to wait for the consumer and each is decoupled and resilient to the other's slowness or failure.

## Definition
A **message queue** is a durable or in-memory **buffer** through which messages pass from **producers** to **consumers**. Producers enqueue work; consumers pull and process it. The queue decouples the two sides in **time** (producer isn't blocked when the consumer is busy) and **space** (they don't reference each other directly). Key properties you choose: **delivery semantics** (at-least-once vs exactly-once), **ordering** (per-key vs global), and **backpressure** behavior (bounded queues, rejection).

## Why It Exists
Without a queue, a producer must call a consumer directly — and wait. If the consumer is slow, down, or overloaded, the producer blocks, fails, or drops work. Queues exist to:
- **Decouple** the producer from consumer availability.
- **Absorb bursts** / spikes in load (smooth out peaks).
- **Decouple failure** — a consumer crash doesn't lose the producer's work.
- **Enable scaling** — add consumers to process more (competing consumers).

The pain it solves: synchronous point-to-point calls that couple availability, block under load, and lose work on failure.

## Mental Model
**A ticket queue at a counter.** Customers (producers) drop their tickets and leave; a clerk (consumer) takes one ticket at a time and processes it. The clerk can't handle a flood at once, so the queue absorbs it. If the clerk goes on break (down), tickets still accumulate — nothing is lost. If a ticket is processed, the clerk ticks it off. The trick: because processing can fail after taking a ticket, you must decide *when* to remove the ticket so you don't process it twice (delivery semantics) or lose it.

## How It Works

### Core mechanics
```mermaid
sequenceDiagram
    participant P as Producer (API)
    participant Q as Queue
    participant C as Consumer (worker)
    P->>Q: enqueue(task)
    Q-->>P: ack (stored)
    C->>Q: poll / pull
    Q-->>C: task
    C->>C: process (may crash)
    C-->>Q: ack (only then is it deleted)
```

- **Producer** enqueues; the queue **acknowledges** once it has the message durably.
- **Consumer** polls/pulls; processes; sends **ack** — only then is the message removed.
- If the consumer crashes *before* ack, the message is **redelivered** → at-least-once.

### Delivery semantics
- **At-most-once:** remove the message before processing; a crash loses it. Simple, but data loss.
- **At-least-once:** remove only after processing+ack; a crash redelivers → **duplicates possible**. Most common; requires idempotent consumers (see [[Idempotency]]).
- **Exactly-once:** the myth — approximated by at-least-once + dedupe (see [[Exactly-Once Delivery]]).

### Ordering
- **Per-key ordering:** messages with the same key (e.g., `room_id`) are processed in order — achieved by partitioning on the key and using one consumer per partition.
- **Global ordering:** only one consumer, strict FIFO — expensive, low throughput.

### Backpressure & bounded queues
An unbounded queue can fill memory/disk. Real queues are **bounded**; when full they **reject** (producer gets an error) or **block** (see [[Backpressure]]).

### Dead letter queue (DLQ)
Messages that fail repeatedly (poison messages) are moved to a **DLQ** so they don't block the main queue forever — you inspect/fix them later.

## Example
The chat app's **notification service**: when a message is sent, the API enqueues a "notify" task. A separate notification worker consumes it and calls the push/email provider (which is slow and sometimes fails). The queue lets the API return instantly to the sender while the slow notification runs async, and retries failed notifications.

## Code Example
Producer + consumer with at-least-once and idempotency:

```python
import redis
r = redis.Redis()

# Producer
r.lpush("notify", '{"user":42,"text":"hi"}')

# Consumer: pop, process, ack via idempotent dedupe
def consume():
    raw = r.rpop("notify")           # may be redelivered on crash before ack
    if raw is None: return
    job = json.loads(raw)
    key = f"done:{job['user_id']}:{job['text']}"
    if r.setnx(key, "1"):            # idempotency guard
        send_email(job)              # the actual side effect (once)
    # if we crash before delete, rpop already removed it -> at-least-once-ish
```

Note: a real queue (SQS, RabbitMQ) uses explicit ack semantics rather than rpop; here the pattern shows the idempotency guard that makes redelivery safe.

## Architecture Example
```mermaid
flowchart LR
    API[API] --> Q[(Queue)]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
    Q --> DLQ[(DLQ)]
    W1 -->|permanent fail| DLQ
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Decoupling | High | Producer/consumer independent |
| Burst handling | High | Queue absorbs spikes |
| Latency | Adds some | Producer not in consumer's path |
| Complexity | Medium | Ordering, redelivery, DLQ, visibility |
| Consistency | Weaker | At-least-once → duplicates |
| Ops | Medium | Monitoring queue depth, DLQ |

## Common Mistakes
- Assuming exactly-once — queues are at-least-once; you must dedupe.
- Unbounded queue growth → OOM; no [[Backpressure]].
- Ignoring ordering — global FIFO isn't free; you need per-key ordering or accept reordering.
- No DLQ — a poison message blocks the queue forever.
- Making the queue a source of truth — the queue is a buffer; the database is the truth.

## When To Use
- Decoupling a producer from a slow/unreliable consumer (email, notifications).
- Absorbing bursts of work (image processing, async workflows).
- Fan-out work to many workers (competing consumers).
- Choreography of background jobs.

## When NOT To Use
- When the consumer must respond synchronously (use an RPC, not a queue).
- Small, occasional work — a queue is overhead.
- Where you need strong consistency between producer and consumer in the same transaction (use a transactional outbox instead, see [[Event-Driven Architecture]]).
- Where ordering is strict and global — hard to guarantee under concurrency.

## Related Concepts
[[Pub-Sub]] · [[Event-Driven Architecture]] · [[Backpressure]] · [[Retries and Timeouts]] · [[Idempotency]] · [[Exactly-Once Delivery]]

## Case Study
The chat app uses a message queue to decouple the message-write path from the notification path. When a message is sent, the API enqueues a notification task and returns immediately. A consumer pulls it, and because the notification provider is flaky, it retries with backoff and sends the provider result to a DLQ if it fails permanently. Redelivery is safe because the consumer dedupes by the message ID. The queue's bounded depth + rejection protects the worker from overload ([[Backpressure]]).

## Quiz
<details>
<summary>Answer</summary>
Because a consumer can crash *after* processing but *before* acknowledging — the queue redelivers the message, so the side effect can happen twice. To approximate exactly-once you add **idempotency**: dedupe by a message key so the second delivery has no effect. True exactly-once is impossible in practice; at-least-once + dedupe is the standard approach.
</details>

<details>
<summary>Answer</summary>
An unbounded queue grows memory until the process crashes or slows everything. Bounded queues either **reject** new messages (producer gets an error and must handle it) or **block** the producer (backpressure). This is the signal that the consumer can't keep up and the system must slow the producer rather than accumulate.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> The chat app's notification queue has grown to a huge backlog during a promotion; every user gets their email hours late, and the queue keeps growing. A teammate says "add more consumers." Another says "cap the queue and drop." Evaluate each, and design a solution that delivers notifications *fresh enough* without overwhelming the provider and without silently dropping important messages.

<details>
<summary>Answer</summary>
"Just add more consumers" is wrong if the provider (external email API) has a rate limit — more consumers just get throttled/queued. "Drop" loses messages. Correct: (1) implement **backpressure/load-shedding** — a bounded queue that rejects when full, so the producer stops enqueuing (and returns an error to the client rather than silently queueing stale messages); (2) apply **prioritization** — important notifications (password reset) ahead of marketing; (3) **rate-limit** the consumer to the provider's limit with retry/backoff, moving permanently-failed to a DLQ; (4) for the notification use case, accept that *stale* notifications may be **dropped** (a 2-hour-old "new message" is useless — drop, don't queue). Choose which messages are worth queuing at all.
</details>

## Further Reading
- *Designing Data-Intensive Applications*, chapter 11 — message queues.
- AWS SQS & Kafka documentation on delivery semantics.

---
> [!info] Next
> [[Pub-Sub]] · Back to [[Software Architecture Roadmap]]
