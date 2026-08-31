---
title: "Consensus"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Leader Election]]"
  - "[[Replication]]"
related:
  - "[[Leader Election]]"
  - "[[Replication]]"
  - "[[Distributed Locks]]"
  - "[[Consistency Models]]"
tags:
  - concept
  - distributed-systems
---

# Consensus

> [!abstract] One-line summary
> **Consensus** is the distributed-systems problem of getting a group of nodes to **agree on a single value** (or an ordered sequence of values) despite crashes, delays, and network partitions — and it's the foundation under leader election, linearizable replication, and distributed locks, but it's **expensive** and often overkill.

## Definition
**Consensus** is the problem: a set of processes must **agree on a value** (or an ordered history of values) such that (a) all non-faulty processes eventually decide on the same value, and (b) the decided value was proposed by some process — even when nodes crash and the network partitions. The FLP theorem shows that, under purely asynchronous messaging, **no deterministic algorithm can guarantee reaching consensus**; practical algorithms (Raft, Paxos) assume a *partially synchronous* model and guarantee *safety* always and *liveness* eventually.

## Why It Exists
Leader election, replicated logs, and distributed locks all need a group to **agree on a fact**: who is the leader, what is the next log entry, who holds the lock. Without consensus, different nodes can disagree (split brain) and the system corrupts. Consensus gives you:
- **Linearizable** operations (a single total order, see [[Consistency Models]]).
- **Safe leader election** (exactly one leader).
- **Replicated state machines** — every replica applies the same commands in the same order, so they stay identical even if a node is told about a different order.

## Mental Model
**A room of six people who must agree on what day the meeting is.** They can pass notes (the network). Notes can be lost, delayed, and duplicated. They need a protocol such that even if some people are out or messages are slow, the whole room ends up agreeing on one day — and never "two days." Raft/Paxos are the tried-and-tested protocols for *this exact coordination*.

## How It Works

### Raft (designed for understandability)
- **Leader election:** one node is elected leader (as in [[Leader Election]]), renewed via heartbeats, with a **term** number.
- **Log replication:** the leader appends entries and sends them to followers; a write is *committed* only when a **majority** (quorum) has acknowledged it.
- **Safety:** a leader never overwrites a committed entry; elections only promote a node with the most complete log. This yields a single, agreed, ordered log.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower A
    participant F2 as Follower B
    C->>L: proposal "msg:42"
    L->>F1: append entry term T
    L->>F2: append entry term T
    F1-->>L: ack
    F2-->>L: ack   # majority (2/2 here) -> commit
    L-->>C: committed
    L->>F1: commit entry
    L->>F2: commit entry
```

### Paxos
An older, mathematically elegant protocol (prepare/promise/accept phases) that solves the same problem but is famously hard to implement correctly. Raft was designed to be more understandable while providing the same guarantees.

### The cost
Consensus requires **quorum (majority)**, so:
- Writes must reach a majority before committing → **higher latency** (a cross-region majority is slow).
- During a partition, the **minority side cannot commit** → availability drops (this is the CP choice in [[CAP Theorem]]).

## Example
A distributed **message ID counter** must be globally unique and monotonically increasing. Using consensus (a Raft log), the group agrees on each next number in order. Without consensus, two nodes might hand out the same ID.

## Code Example
Using a Raft-based service (etcd) for a linearizable counter:

```python
import etcd3
etcd = etcd3.client(host="node1,node2,node3")
# CAS: atomic compare-and-set ensures linearizable increments
def next_id():
    while True:
        val, _ = etcd.get("counter")
        new = int(val) + 1
        # only succeeds if no concurrent change -> linearizable
        if etcd.compare_and_swap("counter", val, str(new)):
            return new
```

The `compare_and_swap` on a consensus-backed store guarantees only one node commits each increment.

## Architecture Example
```mermaid
flowchart TB
    Client -->|write| Leader
    Leader -->|log entry| F1[Follower A]
    Leader -->|log entry| F2[Follower B]
    Leader -->|log entry| F3[Follower C]
    subgraph "Majority (quorum)"
        Leader
        F1
        F2
    end
```

## Tradeoffs
| Criterion | Notes |
|-----------|-------|
| Availability | Minority side loses writes during partition (CP) |
| Latency | Writes need a quorum → higher |
| Throughput | Serialized by a single leader → bounded |
| Safety | Very high (no split brain) |
| Complexity | High (protocol, membership, failure handling) |
| Ops | 3–5 nodes, careful upgrades |

## Common Mistakes
- Using consensus for everything — most workloads don't need global agreement.
- Confusing consensus with idempotency or with "just replicate" — replication alone doesn't agree on order.
- Expecting availability for the minority during a partition (it's inherently CP).
- Trying to implement Paxos yourself — use etcd, ZooKeeper, or a managed DB with a proven implementation.
- Believing consensus gives you linearizable *reads for free* — reads also need to go through the log.

## When To Use
- Single-writer semantics: a database that must serialize writes and be linearizable.
- Global leader election where split brain is catastrophic.
- Config/distributed locks, coordination services, feature-flag agreement.
- A replicated state machine that must not diverge.

## When NOT To Use
- High-throughput, high-latency workloads where a single leader is a bottleneck.
- Idempotent work that doesn't need global order — just use idempotency + replication.
- Anywhere you can accept eventual consistency and conflict resolution instead (cheaper).

## Related Concepts
[[Leader Election]] · [[Replication]] · [[Distributed Locks]] · [[Consistency Models]] · [[Distributed Systems Fundamentals]]

## Case Study
The chat app's **message store** uses Raft (via a managed cluster or etcd) to pick the write leader and to maintain a **single ordered log** of message IDs. When two users send simultaneously, the log gives a total order — the app can assign per-room order deterministically. When the leader fails, Raft elects a new one and commits from the majority's log, ensuring no acknowledged message is lost. The app limits consensus to the hot write path because consensus is too slow for the read-heavy fan-out.

## Explain It Yourself
> Without looking at the note, explain: "What does consensus give you, and why does it require a quorum?" Then explain why consensus is slow and why FLP limits what's possible.

## Common Wrong Mental Models
- **Wrong:** "Consensus is just 'everyone agrees'."
  **Correct:** Consensus gives a **single, agreed, total order** (the replicated log) — a specific, strong guarantee, not vague agreement. It's how a group agrees on one value/history.
- **Wrong:** "Consensus is fast."
  **Correct:** It requires a **quorum (majority)** to commit, so writes pay higher latency, the minority side of a partition can't progress (CP), and throughput is limited to the single leader.
- **Wrong:** "Consensus can always make progress."
  **Correct:** FLP shows that in a fully asynchronous network *no algorithm can guarantee* consensus. Real protocols assume a partially synchronous model and give up always-progress to guarantee they never disagree.
- **Wrong:** "Use consensus everywhere."
  **Correct:** Consensus is too slow for read-heavy paths. Limit it to the hot write path (e.g., the message log), not the fan-out.

## Scenarios

### Scenario 1: "Two users send messages simultaneously — what's the order?"
**Situation:** Concurrent sends need a total order.

**Reasoning:** Consensus (Raft) maintains a single ordered log, giving a total order.

**What you'd do:** Route writes through the consensus log; assign per-room order deterministically. See the Case Study above.

### Scenario 2: "The leader fails — are acknowledged writes lost?"
**Situation:** Leader crash.

**Reasoning:** Raft elects a new leader and commits from the majority's log, so no acknowledged message is lost.

**What you'd do:** Rely on the consensus log for durability; the new leader continues from the majority's committed state.

### Scenario 3: "Consensus is too slow for reads"
**Situation:** Read-heavy fan-out is slow through consensus.

**Reasoning:** Consensus is for the write path; reads don't need it.

**What you'd do:** Limit consensus to the hot write path; serve reads from replicas. See the Case Study above.

## Progressive Exercises
1. **Beginner:** Explain what consensus gives and why it needs a quorum.
2. **Intermediate:** Explain why two leaders can't both win a majority (pigeonhole).
3. **Advanced:** Explain FLP and why real protocols assume partial synchrony.
4. **Engineering:** Design where consensus is (and isn't) used in a chat app: message log yes, read fan-out no.

## Reasoning Quiz
<details>
<summary>1. How does consensus relate to linearizability and leader election?</summary>
Consensus gives a single, agreed, total order (the replicated log). Linearizability needs operations to have one global order matching real time — the consensus log provides exactly one serialization. Leader election needs all nodes to agree on who is leader; that agreement is itself a consensus decision. Both reduce to "the group must agree on one value/history."
</details>

<details>
<summary>2. Why is consensus slow, and what does FLP say?</summary>
Consensus requires a quorum (majority) to commit, so writes pay higher latency, the minority side of a partition cannot progress (CP), and throughput is limited to the single leader. FLP shows that in a fully asynchronous network no algorithm can guarantee consensus — so real protocols assume a partially synchronous model and give up always-progress to guarantee they never disagree.
</details>

<details>
<summary>3. Why limit consensus to the write path?</summary>
Consensus is too slow for read-heavy paths. Use it for the hot write path (e.g., the message log) and serve reads from replicas.
</details>

<details>
<summary>4. Why can't two leaders both win a majority?</summary>
Two majorities among the same set of nodes must intersect (share at least one node) — the pigeonhole principle. So it's impossible for two different nodes to both win a majority.
</details>

## Quiz
<details>
<summary>Answer</summary>
Consensus gives a **single, agreed, total order** (the replicated log). Linearizability needs operations to have one global order matching real time — the consensus log provides exactly one serialization. Leader election needs all nodes to agree on *who* is leader; that agreement is itself a consensus decision. Both reduce to "the group must agree on one value/history."
</details>

<details>
<summary>Answer</summary>
Consensus requires a **quorum (majority)** to commit, so writes pay higher latency, the minority side of a partition cannot progress (CP), and throughput is limited to the single leader. FLP shows that in a fully asynchronous network *no algorithm can guarantee* consensus — so real protocols assume a partially synchronous model and give up the ability to always make progress to guarantee they never disagree.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app wants a globally-monotonic, per-room message *ordering*. A teammate proposes "just add a consensus cluster and serialize every message through it." Another says "just use a UUID with a timestamp and sort." Evaluate both, and design what actually needs consensus (message identity/order) versus what does not (read fan-out, per-replica dedupe) in the hot path.

<details>
<summary>Answer</summary>
You need **per-room ordering** but *not* global total order for every read. Use consensus (Raft) or a single authoritative source (the room's write leader) to assign a **monotonic sequence number per room** — that's the small, correct consensus use. But reads/fan-out and per-replica dedupe do *not* need consensus; use idempotency + a message ID. A timestamp-based ordering is unsafe (no global clock). Routing every message through one global consensus serializes all rooms — a bottleneck; instead scope ordering to **per-room** (each room has its own sequence, cheap) and keep the consensus narrow.
</details>

## Further Reading
- Raft paper (Ongaro & Ousterhout, 2014).
- Paxos Made Simple (Lamport).
- Kleppmann, *DDIA* chapter 9.

---
> [!info] Next
> [[Distributed Locks]] · Back to [[Software Architecture Roadmap]]
