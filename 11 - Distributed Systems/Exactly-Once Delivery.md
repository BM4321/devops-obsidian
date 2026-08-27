---
title: "Exactly-Once Delivery"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[At-Least-Once Delivery]]"
  - "[[Idempotency]]"
related:
  - "[[At-Least-Once Delivery]]"
tags:
  - concept
---

# Exactly-Once Delivery

## Definition
A delivery guarantee that a message is delivered to its consumer **exactly once** — neither lost nor duplicated. Also called "exactly-once semantics" or EOS.

## Why It Exists
Some operations (payments, idempotency-sensitive writes) can't tolerate duplicates. Exactly-once is the goal — but on a lossy, asynchronous network, true physical exactly-once is impossible in general, so systems *approximate* it.

## Mental Model
Exactly-once is a myth to chase, not a switch to flip. You can't make the network perfect, so you achieve the *observable effect* of exactly-once by combining an at-least-once transport with a deduplicating consumer.

## How It Works
Approaches that approximate exactly-once:
1. **At-least-once + idempotent consumer:** dedupe by key; the observable state changes once. See [[At-Least-Once Delivery]], [[Idempotency]].
2. **Transactional outbox:** write the message and its effect in the same local transaction, then publish — so the effect and the message are atomic.
3. **Exactly-once in stream processing (e.g., Kafka):** uses transaction logs + idempotent producers + transactional reads to make each record's effect-once across the pipeline.

The honest rule: you can make the *consumer* effect exactly-once; you cannot make the *transport* exactly-once.

## Common Mistakes
- Believing a broker "guarantees exactly-once" without building idempotent consumers.
- Forgetting that retries still happen at the network layer regardless.

## When To Use
- Payments, financial ledger, idempotency-sensitive message handling.

## When NOT To Use
- Where the added machinery (transactions, dedupe keys) exceeds the cost of a rare duplicate.

## Related Concepts
[[At-Least-Once Delivery]] · [[Idempotency]] · [[Message Queues]] · [[Message Delivery]]

## Quiz
<details>
<summary>Why is exact-once-on-the-wire impossible but effectively-once achievable?</summary>
A sender can't tell a lost message from a lost acknowledgment, so it must retry → duplicates possible. But if the consumer is idempotent, the *observable* effect of a duplicate is identical to once, giving exactly-once semantics.
</details>

---
> [!info] Next
> [[Retries and Timeouts]] · Back to [[Software Architecture Roadmap]]
