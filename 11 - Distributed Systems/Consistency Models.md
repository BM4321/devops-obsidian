---
title: "Consistency Models"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Replication]]"
  - "[[CAP Theorem]]"
related:
  - "[[CAP Theorem]]"
  - "[[Replication]]"
  - "[[Ordering]]"
  - "[[Distributed Locks]]"
tags:
  - concept
  - distributed-systems
---

# Consistency Models

> [!abstract] One-line summary
> A consistency model is the **contract** a system gives about what reads you can observe relative to writes — a spectrum from strict **linearizability** (total order, expensive) down to **eventual** (no order, cheap) — and choosing the right level is the central correctness/performance decision in a distributed system.

## Definition
A **consistency model** formally describes which orderings of operations a client may observe from a replicated or sharded store. It tells you: *if I write X then read, what am I guaranteed to see?* Models are ordered by strength — a stronger model guarantees more ordering (thus less divergence), at the cost of latency, availability, and throughput. The key models, strongest to weakest:

- **Strict / Linearizable:** every operation appears to take effect at a single point in time, and every read returns the most recent completed write. A global, total order consistent with real time.
- **Sequential:** operations are applied in *some* total order (same order for all clients), but that order need not match real time.
- **Causal:** if one operation *causally depends* on another, all clients see them in that order; unrelated (concurrent) operations may appear in any order.
- **Read-your-writes / session consistency:** a client always sees its own writes; often combined with monotonic reads and writes.
- **Eventual consistency:** with no further writes, all replicas converge to the same value eventually; order is not guaranteed in the meantime.

## Why It Exists
Writes and reads hit **multiple replicas**. If two clients read different replicas, they can see different values. Without a consistency model, no program can be written correctly — you'd have no idea what data you might observe. Models exist to give programmers a **contract**: "if you accept a weaker guarantee, the system is faster and more available; if you need this stronger guarantee, the system must do more work." Choosing the model is how you trade *correctness* for *latency/availability*.

## Mental Model
Think of **a whiteboard in two classrooms** being copied between teachers (replicas).
- **Linearizable:** everyone, in both rooms, must see the whiteboard in exactly the same state at the same time — teachers must sync before answering anything.
- **Causal:** a fact written because of another fact (the question spawned the answer) must appear in that order everywhere, but unrelated facts can appear in any order.
- **Read-your-writes:** each student always sees their *own* notes, but may not yet see a classmate's.
- **Eventual:** given time, both boards converge; for a while they differ.

The stronger the guarantee, the more synchronization between rooms — the slower and less available the system.

## How It Works

### Linearizable consistency
- Every operation has a **single instant** in real time where it "happens".
- Every read returns the value of the most recent write *before that instant*.
- Effectively: all operations are serialized into one total order matching real time.
- Implementation cost: usually requires **quorum reads/writes** or **consensus** (Raft/Paxos) on every operation — high latency, low availability during partition.

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant S as Single Log (consensus)
    A->>S: write x=1
    S-->>A: ok
    B->>S: read x
    S-->>B: 1   # linearizable: sees the write
```

### Causal consistency
- Only orders operations related by **causality** (happens-before).
- Implemented with **vector clocks** or **dependency tracking** to ensure causal order.
- More available than linearizable because concurrent, unrelated writes can happen on different replicas.

### Eventual consistency
- Replicas accept writes locally (AP), propagate asynchronously, converge. Reads may see stale data for a window.
- Simple and fast; requires conflict resolution on convergence.

### Read-your-writes (session consistency)
- A client that writes `x=1` and then reads `x` must see `1`.
- Achieved by **routing a client's reads to the replica that holds its writes** (session affinity / sticky sessions).

### The spectrum table

| Model | Ordering guarantee | Real-time? | Typical implementation | Cost |
|-------|-------------------|-----------|------------------------|------|
| Linearizable | Total order | Yes | Consensus/quorum | Highest |
| Sequential | Total order | No | Central serializer | High |
| Causal | Causal order | No | Vector clocks/deps | Medium |
| Read-your-writes | Own writes visible | N/A | Session routing | Low |
| Eventual | None, converges | No | Async replication | Lowest |

## Example
A chat room with two online users and a shared message list:
- If the list is **linearizable**, whichever message was written "first" in real time appears first for everyone; order never disagrees between Alice and Bob.
- If **causal**, Alice's reply to Bob's question always appears after Bob's question; but two unrelated "hello" and "what's up" can appear in different order to different readers.
- If **eventual**, Alice sees her message immediately; Bob might see it 200ms later on his nearest replica — acceptable for a chat UI.

## Code Example
Demonstrating that eventual reads can be stale, and that read-your-writes routing fixes your own visibility:

```python
class Replica:
    def __init__(self, name, writes=None):
        self.name = name
        self.data = dict(writes or {})

def read_your_write(replicas, session_replica, key):
    # session_replica routes the user's own reads to the replica that holds their writes
    return replicas[session_replica].data.get(key)

replicas = { "us": Replica({"msg":"old"}), "eu": Replica({"msg":"old"}) }
# user writes on "us", then reads routed to "us":
replicas["us"].data["msg"] = "new"
print(read_your_write(replicas, "us", "msg", "msg"))   # 'new' — read-your-writes
# but a reader routed to "eu" still sees "old" until replication:
print(replicas["eu"].data["msg"])                      # 'old'  (eventual)
```

This is why read-your-writes requires routing, not just replication — a naive replica-global read can show you *your own* write missing.

## Architecture Example
```mermaid
flowchart LR
    U[User] -->|writes to primary| P[(Primary replica)]
    P -->|async replicate| R1[(Replica 1)]
    P -->|async replicate| R2[(Replica 2)]
    U -->|own reads always to P| P
    U2[Other user] -->|reads nearest| R1
    Note over P,R2: R1 may lag P briefly (eventual window)
```

The primary owns writes; the author's reads go to the primary (read-your-writes); everyone else may read a slightly-stale replica (eventual/strong enough for chat).

## Tradeoffs
| Criterion | Linearizable | Causal | Read-your-writes | Eventual |
|-----------|--------------|--------|------------------|----------|
| Correctness | Strongest | Strong | Focused | Weakest |
| Latency | Highest | Medium | Low | Lowest |
| Availability during partition | Lowest (CP) | Medium | Medium | Highest (AP) |
| Complexity | High (consensus) | Medium | Low | Low |
| Conflict resolution | Rarely | Sometimes | No | Always |
| Throughput | Lowest | Medium | High | Highest |

## Common Mistakes
- Assuming your DB's default model is linearizable — most are **per-key** linearizable or eventually consistent.
- Confusing "read-your-writes" with "linearizable" — read-your-writes is far weaker.
- Using wall-clock timestamps to sort (breaks causal guarantees).
- Designing for the strongest model "to be safe" and paying a throughput/availability tax you didn't need.
- Ignoring **session routing** — without it, a user may not even see their own write.

## When To Use
- **Linearizable:** money, locks, leader elections, global counters that must be exact.
- **Causal:** comments/replies, social graphs, feeds where order-of-causality matters.
- **Read-your-writes:** user profiles, chat, anything where a user must see their own action instantly.
- **Eventual:** metrics, cache, presence, recommendations, likes.

## When NOT To Use
- **Don't use eventual** for balances or idempotency-critical state (double-spend risk).
- **Don't use linearizable** everywhere — the latency tax is real; most workloads don't need total order.

## Related Concepts
[[CAP Theorem]] · [[Replication]] · [[Ordering]] · [[Distributed Locks]] · [[Consensus]] · [[Exactly-Once Delivery]]

## Case Study
The chat app uses **read-your-writes** for the author (their sent message appears instantly because reads are routed to the primary) and **eventual** for other users reading from nearest replicas. Message ordering per room uses **per-key ordering** (see [[Ordering]]) rather than global linearizability. If two users liked the same message, **causal** ordering might matter (whose like won), resolved with a deterministic merge. The consistency model was chosen *per data type*, not globally.

## Explain It Yourself
> Without looking at the note, explain: "Order the consistency models from strongest to weakest, and explain the cost of each." Then explain why read-your-writes requires routing the user's reads to the right replica.

## Common Wrong Mental Models
- **Wrong:** "Stronger consistency is always better."
  **Correct:** Consistency costs — linearizable needs consensus/quorum (highest latency, lowest availability); eventual needs only async replication (lowest cost). Choose per data type, not globally.
- **Wrong:** "Read-your-writes is the same as linearizable."
  **Correct:** Read-your-writes guarantees only that *your own* reads see *your own* writes (via routing). It says nothing about other clients or ordering relative to other writers. Linearizable guarantees a single global total order visible to all.
- **Wrong:** "Eventual consistency means 'eventually correct' with no caveats."
  **Correct:** It means replicas converge, but reads can be stale and ordering isn't guaranteed. You must handle stale reads and ordering per your needs.
- **Wrong:** "One consistency model for the whole system."
  **Correct:** Real systems choose a model **per data type/operation** — e.g., read-your-writes for the author, eventual for other users, causal for likes.

## Scenarios

### Scenario 1: "A user doesn't see their own sent message"
**Situation:** A user sends a message, then reads and it's missing.

**Reasoning:** Their read hit a lagging replica (read-your-writes violated).

**What you'd do:** Route the author's reads to the primary (or the replica holding their write). See the Case Study above.

### Scenario 2: "A refresh shows older data"
**Situation:** Refreshing returns older data than before.

**Reasoning:** Monotonic reads broken — reads hit different replicas at different lag.

**What you'd do:** Route a session's reads to a consistent replica, or wait for the lagging replica to catch up.

### Scenario 3: "A reply is read before its parent question"
**Situation:** Consistent prefix broken.

**Reasoning:** Reads hit replicas that received the reply but not the question.

**What you'd do:** Ensure related writes are ordered/co-located, or route reads to a replica that has the full prefix.

## Progressive Exercises
1. **Beginner:** Order the consistency models strongest → weakest.
2. **Intermediate:** Reproduce a read-your-writes violation and fix with routing.
3. **Advanced:** Reproduce monotonic-reads and consistent-prefix violations and fix each.
4. **Engineering:** Design the consistency model per data type for a chat app (author, other users, likes) and justify each.

## Reasoning Quiz
<details>
<summary>1. Order the consistency models from strongest to weakest, and the cost of each.</summary>
Strongest → weakest: linearizable > causal > read-your-writes > eventual. Cost increases with strength: linearizable needs consensus/quorum (highest latency, lowest availability); causal tracks dependencies; read-your-writes needs session routing; eventual needs only async replication.
</details>

<details>
<summary>2. Why does read-your-writes require routing the user's reads?</summary>
The user's own read must be served by the replica holding their latest write — you must route their reads to it, otherwise a foreign replica may be stale. It's weaker than linearizable because it guarantees nothing about other clients or ordering relative to other writers.
</details>

<details>
<summary>3. Why is 'stronger is always better' wrong?</summary>
Consistency costs latency and availability. Linearizable needs consensus/quorum; eventual needs only async replication. Choose per data type based on what each operation needs.
</details>

<details>
<summary>4. What does eventual consistency guarantee, and what doesn't it?</summary>
It guarantees replicas converge over time, but reads can be stale and ordering isn't guaranteed. You must handle stale reads and ordering per your needs.
</details>

## Quiz
<details>
<summary>Answer</summary>
Strongest → weakest: linearizable > causal > read-your-writes > eventual. Cost increases with strength: linearizable needs consensus/quorum (highest latency, lowest availability); causal tracks dependencies (medium); read-your-writes needs only session routing (low); eventual needs only async replication (lowest cost).
</details>

<details>
<summary>Answer</summary>
Because the user's own read must be served by the replica holding their latest write — you must *route* that user's reads to it, otherwise a foreign replica may be stale. It's weaker than linearizable because it guarantees nothing about *other* clients or about the order relative to other writers; linearizable guarantees a single global total order visible to all.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> The chat app wants each user to see their sent message instantly (read-your-writes), other users to see messages in causal order (a reply must follow its question), and the room *member count* to be eventually consistent. Design a scheme that gives each channel its right model and explain where you need sequence numbers, vector clocks, or routing — and what breaks if you pick the wrong model.

<details>
<summary>Answer</summary>
Per channel: (1) **read-your-writes** — route the author's reads to the replica that holds their write (session affinity); (2) **causal order** — attach a vector clock or dependency reference to each message so a consumer doesn't render a reply before its parent; (3) **eventual** — member counts are CRDT/async with LWW merge, tolerant of staleness. You need sequence numbers for per-key ordering and vector clocks for causality. The risk of a wrong model: choosing linearizable for member count burns latency for no correctness need; choosing eventual for reply ordering lets a reply render before its question; skipping session routing lets a user not see their own message.
</details>

## Further Reading
- Kleppmann, *DDIA* chapter 9 — consistency models in depth.
- Herlihy & Wing — linearizability (the formal definition).

---
> [!info] Next
> [[Replication]] · Back to [[Software Architecture Roadmap]]
