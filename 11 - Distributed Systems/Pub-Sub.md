---
title: "Pub-Sub"
type: concept
stage: "8 - Distributed Systems"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Message Queues]]"
  - "[[Distributed Systems Fundamentals]]"
  - "[[Event-Driven Architecture]]"
related:
  - "[[Message Queues]]"
  - "[[Event-Driven Architecture]]"
  - "[[Backpressure]]"
  - "[[Idempotency]]"
tags:
  - concept
  - distributed-systems
---

# Pub-Sub

> [!abstract] One-line summary
> **Publish/subscribe** decouples **publishers** (who emit events) from **subscribers** (who react) through a **topic/broker**, so a single event fans out to many interested consumers without the publisher knowing who (or how many) they are.

## Definition
**Pub-sub** is a messaging pattern where **publishers** send messages to a named **topic**, and any number of **subscribers** that subscribed to that topic receive the messages. Unlike a [[Message Queues|message queue]] (where each message goes to *one* consumer — competing consumers), pub-sub **fan-outs** each message to *all* subscribers. The broker decouples the two sides entirely: publishers never know who subscribes, and subscribers never know who publishes.

## Why It Exists
A single event (a message sent, a user joined, an order placed) often needs to trigger **multiple independent reactions**: update the feed, send a notification, update analytics, invalidate a cache. Doing this with point-to-point calls means each reaction is hard-coded and coupled — adding a new reaction requires editing the sender. Pub-sub lets a publisher emit once and let **many subscribers** react independently. It exists to achieve **loose coupling** and **fan-out** of events.

## Mental Model
**A radio station broadcast.** The station (publisher) broadcasts on a frequency (topic). Any number of radios (subscribers) tuned to the frequency hear it. The station doesn't know how many radios are listening, and radios don't talk to the station directly. If you want a different audience, you tune to a different station — but the station doesn't know or care which radios are listening. (Unlike a queue, everyone tuned in hears every broadcast.)

## How It Works

### The pattern
```mermaid
sequenceDiagram
    participant P1 as Publisher (chat API)
    participant B as Broker / Topic
    participant S1 as Subscriber A (search index)
    participant S2 as Subscriber B (analytics)
    participant S3 as Subscriber C (notification)
    P1->>B: publish "message.created"
    B->>S1: deliver
    B->>S2: deliver
    B->>S3: deliver  # fan-out to all subscribers
```

- **Publisher** publishes to a **topic**.
- The **broker** routes the message to all **subscribers** of the topic.
- Subscribers **consume** independently; one slow subscriber doesn't block another (usually).

### The core decision: Redis Pub/Sub vs Kafka (and queues)
The biggest choice is which broker's *semantics* you need:

| Aspect | Redis Pub/Sub | Kafka |
|--------|---------------|-------|
| Durability | Fire-and-forget, **drops messages if no active subscriber** | Durable, persisted, replayable |
| Delivery | At-most-once (no ack) | At-least-once with offset |
| Replay | None | Yes (from offset) |
| Fan-out | Per subscriber | Consumer *groups* |
| Backpressure | No built-in | Bounded / configurable |
| Use when | Low-cost real-time fan-out, tolerant of loss | Durable event streams, replay, exactly-once-ish |

A **message queue** (competing consumers) is the *opposite* of fan-out: it routes each message to one worker for load balancing. Pub-sub is for broadcast; queues are for work distribution.

## Example
The chat app publishes a `message.created` event per message. Three subscribers react: the search index updates, the notification service triggers a push, and analytics records a metric. Adding a new reaction (e.g., a sentiment analyzer) just means adding a new subscriber — the publisher isn't touched.

## Code Example
Redis Pub/Sub (fire-and-forget fan-out):

```python
import redis, threading
r = redis.Redis()
r.publish("message.created", "msg:42")   # publisher: emit once

# subscriber
sub = redis.Redis()
ps = sub.pubsub()
ps.subscribe("message.created")
for item in ps.listen():
    if item["type"] == "message":
        handle(item["data"])              # each subscriber gets every message
```

Note the **loss semantics**: if the subscriber isn't connected/processing when a message publishes, it's lost. For durable fan-out, use Kafka (persisted, replayable).

## Architecture Example
```mermaid
flowchart TB
    API[API] -->|publish| T[(Topic: message.created)]
    T --> S1[Search index consumer]
    T --> S2[Notification consumer]
    T --> S3[Analytics consumer]
    T --> S4[Cache invalidation consumer]
```

## Tradeoffs
| Criterion | Redis Pub/Sub | Kafka |
|-----------|---------------|--------|
| Latency | Very low | Low |
| Durability | None | High (persisted) |
| Replay | No | Yes |
| Throughput | Medium | Very high |
| Ordering | Per-pub | Per-partition |
| Ops | Simple | Complex (partitions, offsets) |

## Common Mistakes
- Using Redis Pub/Sub when you need **durability** — messages are lost if no subscriber is online.
- Confusing pub-sub with a **message queue** — fan-out vs competing-consumers are opposite.
- No **idempotency** — at-least-once brokers can redeliver, and multiple subscribers react to the same event; guard each side effect.
- Letting one slow subscriber block others (in some brokers, or via a shared consumer group).
- Assuming ordering is global — ordering is per-partition/per-key, not global.

## When To Use
- An event must reach **multiple independent consumers** (fan-out).
- Real-time notifications, live feed fan-out, cross-service event propagation.
- Low-coupling event distribution (events as the contract, see [[Event-Driven Architecture]]).

## When NOT To Use
- When exactly one worker must process each message (use a [[Message Queues]] competing-consumer queue).
- When you need durability/replay and messages may be lost (use Kafka).
- For a single point-to-point synchronous call (use RPC).

## Related Concepts
[[Message Queues]] · [[Event-Driven Architecture]] · [[Backpressure]] · [[Idempotency]] · [[Distributed Systems Fundamentals]]

## Case Study
The chat app uses **Kafka** with a `message.created` topic. The search index, notification, and analytics each run in a **consumer group** reading from the topic. Kafka's **durability** matters: if the search consumer is down, it re-reads from its last offset when it returns (no messages lost). Per-room ordering uses **partition-by-key** (partition on `room_id`), so each room's messages are ordered. The app does NOT use Redis Pub/Sub for this because losing messages on a crash would corrupt the search index.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between a message queue and pub-sub, and why does Kafka persist messages while Redis Pub/Sub doesn't?" Then explain why durability matters for a search index.

## Common Wrong Mental Models
- **Wrong:** "Pub-sub and message queues are the same."
  **Correct:** A queue uses **competing consumers** (each message to one worker). Pub-sub uses **fan-out** (each message to all subscribers). Queue = route to one; pub-sub = broadcast to many.
- **Wrong:** "Redis Pub/Sub is durable."
  **Correct:** Redis Pub/Sub is fire-and-forget — messages are **lost** if there's no active subscriber, and there's no ack/replay. Kafka persists messages, tracks offsets, and allows replay.
- **Wrong:** "Pub-sub guarantees delivery."
  **Correct:** It depends on the implementation. Redis Pub/Sub loses messages with no subscriber; Kafka gives at-least-once with offsets. Choose by your durability needs.
- **Wrong:** "Use pub-sub for everything."
  **Correct:** If losing a message corrupts state (e.g., a search index), you need durability (Kafka), not fire-and-forget (Redis Pub/Sub).

## Scenarios

### Scenario 1: "The search index is missing messages after a crash"
**Situation:** A consumer crashed; messages were lost.

**Reasoning:** Redis Pub/Sub is fire-and-forget — no replay.

**What you'd do:** Use Kafka (persists messages, tracks offsets) so a crashed consumer re-reads from its last offset. See the Case Study above.

### Scenario 2: "I need per-room message ordering"
**Situation:** Messages in a room must be ordered.

**Reasoning:** Global ordering is expensive; per-key ordering is enough.

**What you'd do:** Use **partition-by-key** (partition on `room_id`) so each room's messages are ordered. See the Case Study above.

### Scenario 3: "I need lowest-latency fan-out and can tolerate loss"
**Situation:** Presence/typing indicators.

**Reasoning:** Loss is acceptable; latency matters.

**What you'd do:** Use Redis Pub/Sub for the lowest latency, accepting that messages are lost with no subscriber.

## Progressive Exercises
1. **Beginner:** Explain the difference between a queue and pub-sub.
2. **Intermediate:** Compare Redis Pub/Sub vs Kafka for durability and replay.
3. **Advanced:** Set up partition-by-key for per-room ordering.
4. **Engineering:** Design the pub-sub usage for a chat app: Kafka for durable events (search index), Redis Pub/Sub for loss-tolerant real-time fan-out.

## Reasoning Quiz
<details>
<summary>1. What's the difference between a message queue and pub-sub?</summary>
A queue uses competing consumers: each message is delivered to exactly one worker for load balancing. Pub-sub uses fan-out: each message is delivered to all subscribers. Queue = route to one; pub-sub = broadcast to many.
</details>

<details>
<summary>2. Why does Kafka persist messages while Redis Pub/Sub doesn't?</summary>
Redis Pub/Sub is fire-and-forget — messages are lost if there's no active subscriber, and there's no ack/replay. Kafka persists messages, lets consumers track offsets and replay, and gives at-least-once delivery — so a crashed consumer can catch up without losing data.
</details>

<details>
<summary>3. When should you choose Kafka over Redis Pub/Sub?</summary>
When durability/replay matter (e.g., a search index that must not lose events). Choose Redis when loss is acceptable and you want the lowest latency.
</details>

<details>
<summary>4. How do you get per-room ordering in a pub-sub system?</summary>
Use partition-by-key — partition on room_id so each room's messages are ordered within a partition, without global ordering cost.
</details>

## Quiz
<details>
<summary>Answer</summary>
A message queue uses **competing consumers**: each message is delivered to exactly *one* worker for load balancing. Pub-sub uses **fan-out**: each message is delivered to *all* subscribers. Queue = route to one; pub-sub = broadcast to many.
</details>

<details>
<summary>Answer</summary>
Redis Pub/Sub is fire-and-forget — messages are **lost** if there's no active subscriber, and there's no ack/replay. Kafka **persists** messages, lets consumers track offsets and **replay**, and gives at-least-once delivery — so a crashed consumer can catch up without losing data. Choose Kafka when durability/replay matter; Redis when loss is acceptable and you want the lowest latency.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You're designing the chat app's `message.created` fan-out. Someone proposes Redis Pub/Sub because it's fast. But the search index, notifications, and analytics each have different availability needs: search can tolerate short gaps, notifications must not be silently lost, and a slow analytics consumer must not slow down message delivery. Select a pub/sub design that satisfies each, and justify when Redis Pub/Sub is acceptable versus when you need a durable broker (and why).

<details>
<summary>Answer</summary>
Use **Kafka** as the durable backbone: each subscriber (search, notification, analytics) is an independent **consumer group** reading the `message.created` topic. Search can lag and catch up later; notifications are durable (never silently lost — consumer acks after acting, redelivery handled by idempotency); a slow analytics consumer only lags its own group, it does **not** block message delivery to others. Redis Pub/Sub would be acceptable only for **optional, loss-tolerant** real-time notifications (e.g., live typing presence), never for the durable notification or the search index (crash = lost history). The rule: choose Redis for fire-and-forget low-value events; choose a durable broker for anything you can't afford to lose or must replay.
</details>

## Further Reading
- Kafka design docs (topic/partition/consumer-group model).
- Redis Pub/Sub vs Kafka — practical comparisons.

---
> [!info] Next
> [[Event-Driven Architecture]] · Back to [[Software Architecture Roadmap]]
