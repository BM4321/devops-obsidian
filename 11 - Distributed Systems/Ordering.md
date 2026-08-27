---
title: "Ordering"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Consistency Models]]"
  - "[[Consensus]]"
related:
  - "[[Consistency Models]]"
  - "[[Consensus]]"
  - "[[Replication]]"
  - "[[Exactly-Once Delivery]]"
tags:
  - concept
  - distributed-systems
---

# Ordering

> [!abstract] One-line summary
> **Ordering** — getting events to appear in a defined sequence across replicas/consumers — is hard because there is **no global clock**; the practical answer is **per-key ordering** via sequence numbers, not timestamps or global total order.

## Definition
**Ordering** is the guarantee about the *sequence* in which operations/events are observed. Options range from **global total order** (everyone sees the same single sequence) to **per-key ordering** (events sharing a key are ordered; unrelated ones aren't) to **no ordering**. Because nodes lack a global clock ([[Distributed Systems Fundamentals]]), ordering must be established by **sequence numbers, logical clocks, or per-key partitioning** — never by wall-clock timestamps.

## Why It Exists
Consider a chat room: two users send messages. Recipients must see them in a sensible order — a reply must follow its question. Without ordering, replicas could present them in any order, breaking the user experience and correctness (a state update applied in the wrong order corrupts state). Ordering exists because **the order in which events are applied changes the result**, so the system must *define* and *guarantee* an order — or at least an order-per-key that's correct enough.

## Mental Model
**Two couriers delivering packages to a house.** Each package has a *sequence number* from a central dispatcher (the single source of order). The house assembles packages by number regardless of which courier delivered them first. But imagine there's *no* central dispatcher — two couriers each number their own packages 1,2,3. The house can't tell which "1" came first — there's no shared order. That's why you need a **single authority for sequence numbers** (consensus or a single writer per key), not timestamps from different machines.

## Why Global Ordering Is Hard
- **No global clock:** two nodes can't agree on "which happened first" via time.
- **Concurrent events:** events that genuinely happen at the same time on different nodes have no natural order — you must *choose* one.
- **Throughput:** a global total order forces everything through one serialization point → low throughput.

So global ordering is expensive (a single bottleneck) and often unnecessary. Most systems need **per-key ordering** (all messages for room X in order) rather than global.

## How It Works

### Establishing order: sequence numbers, not timestamps
- **Sequence numbers** from a single authoritative source (a leader/consensus log) give a total, agreed order.
- **Wall-clock timestamps** are unreliable (clock drift) → do not use for ordering.
- **Logical clocks / vector clocks** give ordering for causality without a global clock (see [[Consistency Models]]).

### Per-key ordering (the workhorse)
Partition the stream **by key** (e.g., `room_id`); within a key, events are strictly ordered; across keys there is no order. This is how Kafka, and many chat/message systems, achieve useful ordering without a global bottleneck.

```mermaid
flowchart LR
    P[Producer] -->|partition by room_id| B[(Broker partitions)]
    B --> P1[Partition: room A (ordered)]
    B --> P2[Partition: room B (ordered)]
    P1 --> C1[Consumer]
    P2 --> C2[Consumer]
    Note over P1,C1: per-key order guaranteed
```

### Exactly-once vs per-key ordering
- **Exactly-once** (truly, globally) is a myth ([[Exactly-Once Delivery]]).
- **Per-key ordering + exactly-once *per key*** is achievable and usually what you actually need: each key's events are ordered and applied once.

## Example
A chat room: messages must appear in send order per room. The app assigns each message a **monotonic sequence number per room** (from the room's write leader), so all clients display them in that order — regardless of which region each client reads from. Across *different* rooms there's no global order (nobody needs it).

## Code Example
Assigning a per-key sequence number atomically:

```python
# Using a per-room counter in the DB (atomic increment) as the ordering source:
def send_message(room_id, text):
    with db.transaction() as tx:
        # atomic increment gives a unique, ordered seq per room
        seq = tx.execute("""
            INSERT INTO room_seq (room_id, next)
            VALUES (%s, 1)
            ON CONFLICT (room_id)
            DO UPDATE SET next = room_seq.next + 1
            RETURNING next""", (room_id,))
        tx.execute("INSERT INTO messages (room_id, seq, text) VALUES (%s,%s,%s)",
                   (room_id, seq, text))
        return seq
```

The per-room counter is the **single source of order** for that key, so every replica and consumer sees the same sequence.

## Architecture Example
```mermaid
flowchart TB
    W[Writer] -->|seq per room| Q[(Queue/partition by room)]
    Q --> R1[Replica 1]
    Q --> R2[Replica 2]
    R1 -->|apply in seq order| App1
    R2 -->|apply in seq order| App2
```

## Tradeoffs
| Criterion | Global order | Per-key order | No order |
|-----------|--------------|---------------|----------|
| Throughput | Lowest (single serializer) | High (parallel per key) | Highest |
| Latency | Higher | Low | Lowest |
| Consistency | Strongest | Strong per-key | Weakest |
| Complexity | High (consensus) | Medium | Low |
| Use case | Global counters/ledgers | Chat rooms, feeds | Metrics, presence |

## Common Mistakes
- Ordering by **wall-clock timestamps** → broken under clock drift.
- Assuming **global ordering** when you only need per-key → a throughput bottleneck for no benefit.
- Not having a **single source of sequence numbers** → two nodes assign overlapping numbers.
- Forgetting that **concurrent** events need a defined tie-break (you must pick one order).
- Confusing ordering with delivery: a consumer can receive events out of order (replay); you must *buffer and reorder by seq*.

## When To Use
- Per-key ordering when users observe events of one entity in sequence (chat rooms, feeds, per-user history).
- When a shared resource is updated by sequence (a counter, an append-only log).

## When NOT To Use
- Truly independent events with no ordering need.
- Where global total order is required AND throughput must be high — you'll need consensus ([[Consensus]]) which is a bottleneck.
- Metrics/presence where order is irrelevant.

## Related Concepts
[[Consistency Models]] · [[Consensus]] · [[Replication]] · [[Exactly-Once Delivery]] · [[Distributed Systems Fundamentals]]

## Case Study
The chat app assigns each message a **per-room sequence number** from an atomic room counter. Consumers buffer and apply in seq order, so a reply never renders before its question. The app does *not* use timestamps (clock drift across regions) and does not attempt global ordering (unnecessary). Replays are safe because consumers reorder by `room_id`+`seq` and dedupe by `message_id` ([[Idempotency]]). Ordering is scoped to what users actually observe: per-room.

## Quiz
<details>
<summary>Answer</summary>
Clocks drift and differ across machines, so two events' timestamps don't reliably indicate which happened first. Replaced by **sequence numbers from a single authoritative source** (leader/consensus log), or **logical/vector clocks** for causal order. These give a defined precedence independent of wall-clock time.
</details>

<details>
<summary>Answer</summary>
Events are partitioned by a key (e.g., `room_id`); within a key they're guaranteed to be in order, across keys they're unordered. It's enough because users observe one entity at a time (a room, a user) — ordering within that entity is what matters — and it avoids the throughput bottleneck of global ordering by serializing only *within* a key, not globally.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> The chat app must show messages in strict order per room, but messages can originate from different regions hitting different replicas, and two users can send "simultaneously." A teammate proposes "just add a timestamp and sort." Explain why that fails, and design an ordering scheme that (a) works across regions without a single global bottleneck, and (b) is replayable/idempotent.

<details>
<summary>Answer</summary>
Timestamps fail under clock skew ([[Ordering]]). Design: (1) assign each message a **monotonic per-room sequence number** from a **single authoritative source per room** (a room's writer/leader or an atomic per-room counter) — not from each replica, so concurrent sends resolve to a unique order; (2) consumers **buffer and apply in seq order**, dedupe by message ID (idempotency) so replay is safe; (3) **partition by room** so ordering is scoped per-room and there's no global bottleneck. If you need causal order across *related* messages from different rooms, add a parent reference/vector clock rather than global sort. The key: one authoritative per-key sequence source, not timestamps.
</details>

## Further Reading
- Lamport's "Time, Clocks, and the Ordering of Events".
- Kleppmann, *DDIA* chapter 5 (ordering) and chapter 9.

---
> [!info] Next
> [[Backpressure]] · Back to [[Software Architecture Roadmap]]
