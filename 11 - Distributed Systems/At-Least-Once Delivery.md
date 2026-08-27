---
title: "At-Least-Once Delivery"
type: concept
stage: "8 - Distributed Systems"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Message Queues]]"
related:
  - "[[Exactly-Once Delivery]]"
  - "[[Idempotency]]"
tags:
  - concept
---

# At-Least-Once Delivery

## Definition
A delivery guarantee where every message is delivered **at least once**, but may be delivered more than once (duplicates possible). The most common and practical guarantee in real-time and queued systems.

## Why It Exists
Genuinely delivering a message *exactly once* across a network is essentially impossible because you can't distinguish "the message was lost" from "the acknowledgement was lost." At-least-once is the achievable, robust default — you handle the duplicates on the consumer side.

## Mental Model
A courier who guarantees your package arrives, but might deliver two copies on a bad day. You don't mind — as long as you can tell when you've already received it. That "tell" is deduplication.

## How It Works
- The sender keeps the message until it gets an acknowledgement.
- If no ack (or an error), it retries — possibly delivering a duplicate.
- The consumer makes delivery safe by being **idempotent**: applying the same message twice has the same effect as once (via a unique key, or an idempotent write).
- At-least-once + idempotent consumer ≈ effectively-once. See [[Exactly-Once Delivery]] and [[Idempotency]].

## Common Mistakes
- Assuming at-least-once means you'll never see duplicates (you will).
- Non-idempotent consumers (e.g., appending to a list, incrementing without a key) → duplicates corrupt state.

## When To Use
Most message queues, most real-time delivery (see [[Message Delivery]]), most background jobs.

## When NOT To Use
- Where duplicates are unacceptable and you must reject/lose rather than duplicate (rare).

## Related Concepts
[[Exactly-Once Delivery]] · [[Idempotency]] · [[Message Queues]] · [[Message Delivery]]

## Quiz
<details>
<summary>How does at-least-once become "effectively exactly once"?</summary>
Make the consumer idempotent: deduplicate by a stable key so applying a redelivered message has the same effect as applying it once. That achieves exactly-once semantics at the observable level.
</details>

---
> [!info] Next
> [[Exactly-Once Delivery]] · Back to [[Software Architecture Roadmap]]
