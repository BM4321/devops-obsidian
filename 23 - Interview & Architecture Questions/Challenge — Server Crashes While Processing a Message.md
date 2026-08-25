---
title: "Challenge — Server Crashes While Processing a Message"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Transactions]]"
  - "[[Event-Driven Architecture]]"
  - "[[Message Queues]]"
  - "[[Idempotency]]"
tags:
  - challenge
  - durability
  - outbox
  - retries
---

# Challenge — Server Crashes While Processing a Message

> [!challenge] Scenario
> A server receives a message, starts processing it, and **crashes halfway through** — after writing the message to the database but before publishing it to the fan-out queue. The message is now in the DB but was never delivered. Design the **durability, outbox, and retry** mechanism that guarantees the message is eventually delivered exactly once.

## Requirements
- A crash between "write to DB" and "publish to queue" must not lose the message.
- The message must eventually be delivered, even after a crash.
- No duplicate delivery (or dedupe on the consumer).
- Explain the **outbox pattern** and why it solves the dual-write problem.

## Constraints
- The DB write and the queue publish are two separate systems — you cannot make them atomic with a normal transaction.
- The crash can happen at any point in the sequence.
- You must handle retries without duplicating the message.

## Hints
- The problem is the **dual-write**: DB and queue can't be updated atomically.
- The **outbox pattern** writes the message to a table in the *same* DB transaction as the business data, then a relay publishes it to the queue.
- The relay is **idempotent** — it can retry safely.
- This is the classic "transactional outbox" from event-driven architecture.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — where exactly can the crash happen? Between DB write and queue publish is the dangerous window.
2. **Estimate** — how often do crashes happen; how much outbox backlog can accumulate.
3. **Identify the bottleneck** — the **dual-write problem**: two systems that can't be updated atomically.
4. **Design around it** — the **transactional outbox**: write the message to an outbox table in the same DB transaction as the business data; a relay reads the outbox and publishes to the queue; the relay is idempotent.
5. **Evaluate tradeoffs** — outbox adds a relay and a poll; alternatives (2PC, CDC) are heavier.
6. **Discuss failure** — relay crashes, outbox grows, duplicate publish; make the consumer dedupe.

## Evaluation Criteria
A good answer:
- [ ] Identifies the dual-write problem explicitly
- [ ] Explains the transactional outbox pattern
- [ ] Writes the outbox row in the same DB transaction as the business data
- [ ] Uses an idempotent relay / consumer
- [ ] Discusses failure (relay crash, outbox backlog, duplicate publish)
- [ ] Compares to alternatives (2PC, CDC)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The core problem is the **dual-write**: the DB and the queue are separate systems, so you can't atomically "write to DB and publish to queue." A crash in between loses the message.
>
> **The transactional outbox pattern:**
> 1. In the **same DB transaction** that stores the business data (the message), also insert a row into an **outbox table** (message payload + status).
> 2. A **relay** (a background poller or CDC consumer) reads new outbox rows and publishes them to the queue.
> 3. The relay marks the row as published. If it crashes, it resumes from un-published rows — so nothing is lost.
>
> Because the outbox row and the business data commit atomically, a crash can never leave the message "in the DB but not queued." The relay guarantees eventual delivery.
>
> **Idempotency:** the relay and the consumer must be **idempotent** — if a message is published twice (relay retried), the consumer dedupes by message ID (see [[Idempotency]]). This gives at-least-once delivery that appears exactly-once.
>
> **Tradeoffs:** the outbox adds a relay and a poll (or CDC). Alternatives — two-phase commit (2PC) is heavy and fragile; CDC (change data capture) is elegant but adds infrastructure. The outbox is the pragmatic standard.
>
> **Failure modes:** relay crash (resume from un-published rows), outbox backlog (monitor and scale the relay), duplicate publish (consumer dedupes).
>
> See [[Transactions]], [[Event-Driven Architecture]], and [[Message Queues]] for the full treatment.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Transactions]] · [[Event-Driven Architecture]] · [[Message Queues]] · [[Idempotency]]
