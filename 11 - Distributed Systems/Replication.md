---
title: "Replication"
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
  - "[[Leader Election]]"
  - "[[Exactly-Once Delivery]]"
tags:
  - concept
  - distributed-systems
---

# Replication

> [!abstract] One-line summary
> Replication keeps **copies of the same data on multiple nodes** to survive failures, spread read load, and reduce latency — and every replication scheme is defined by *where writes are allowed*, *how they propagate*, and *how conflicts are resolved*.

## Definition
**Replication** means keeping identical copies of a dataset on several nodes (replicas). The central question is **how to handle writes**: propagate them to all replicas such that the copies stay consistent (per the chosen [[Consistency Models]]). The two main families:

- **Leader-based (primary-replica / single-writer):** one node accepts writes; followers apply them in order; readers hit any replica.
- **Leaderless (multi-leader / quorum):** any node accepts writes; writes go to a quorum of nodes.

## Why It Exists
- **Durability / fault tolerance:** if one machine dies, another still has the data.
- **Read scalability:** distribute read load across replicas (read-mostly workloads).
- **Latency / geo-distribution:** put a replica near users in each region.
- **Availability:** keep serving while a node is down.

Replication exists because a single copy is a **single point of failure** and a single network path for all reads. The pain: a one-node store means downtime = data unavailability and a hard throughput ceiling.

## Mental Model
**A physical newspaper that's duplicated to print plants in different cities.** There's one master edition (the leader) that sets the content; it ships copies to printing plants (replicas). Plants can take a few minutes to receive the edition — a reader in a far city might read yesterday's paper for a short while (replication lag). If a plant burns down, others still print (durability). If you allowed each plant to edit the paper and send changes (leaderless), two plants could edit the same story differently and you'd need a rule for whose version wins (conflict resolution).

## How It Works

### Leader-based (single-writer, most common)
```mermaid
sequenceDiagram
    participant W as App (writer)
    participant R as App (reader)
    participant L as Leader (primary)
    participant F1 as Follower (replica 1)
    participant F2 as Follower (replica 2)
    W->>L: write x=1
    L-->>W: ok (sync or async)
    L->>F1: replicate log
    L->>F2: replicate log
    R->>F2: read x
    F2-->>R: value (maybe stale)
```
- Writers hit the **leader only**; followers apply the same **write log/stream** in order.
- Readers can hit any follower (spreads read load) — but they may lag (see [[Consistency Models]]).

### Synchronous vs asynchronous replication
- **Synchronous:** leader waits for a follower to acknowledge before replying to the writer. Strong durability, but the follower is now in the write path — if it's slow, writes stall.
- **Asynchronous:** leader replies immediately; followers catch up. Fast, but a leader crash right after acknowledging can **lose acknowledged writes** (because the follower never got them) — causing data loss that the client was told succeeded.

This is the central durability tradeoff in replication.

### Replication lag
Asynchronous followers lag behind the leader by some time. Consequences (all real bugs):
- **Read-your-writes** violated for a reader hitting a lagging follower.
- **Monotonic reads** broken — a user reads, refreshes, sees *older* data (went backwards in time).
- **Consistent prefix** broken — a reply read before its question.

### Leaderless / quorum replication
Writes go to `w` nodes; reads require `w + r > n` (where `n` = total) to guarantee at least one **up-to-date** node is read. This is the basis of systems like Dynamo/Cassandra. Conflicts can arise (concurrent writes to different nodes) and must be resolved (last-write-wins, CRDTs, version vectors).

## Example
A chat app's message history: primary DB (leader) receives inserts; read replicas in other regions sync asynchronously. If a user's own read routes to the primary (read-your-writes), they see instantly; a distant reader might be milliseconds stale.

## Code Example
Simulating async lag and read-your-writes routing:

```python
import time
class Replica:
    def __init__(self, name, data=None):
        self.name = name
        self.data = data or {}
        self.log = []
    def append(self, key, val):
        self.data[key] = val
        self.log.append((key, val))
        return val

leader = Replica("leader")
follower = Replica("follower")

leader.append("msg:1", "hello")          # writer -> leader
# async replication lag: follower not yet updated
print(follower.data.get("msg:1", "MISSING"))   # MISSING (lag)
# replicate now:
follower.append("msg:1", leader.log[-1][1])
print(follower.data.get("msg:1"))              # 'hello'
```

This is why a distributed store must either route the author to the leader or wait for sync before acknowledging.

## Architecture Example
```mermaid
flowchart TB
    W[App writer] --> L[(Leader/primary)]
    R[App reader] -->|own writes| L
    R -->|other reads| F1[(Follower 1)]
    R -->|other reads| F2[(Follower 2)]
    L -->|async/sync log| F1
    L -->|async/sync log| F2
    F1 --> F1r[Read-only replicas]
```

## Tradeoffs
| Criterion | Sync replication | Async replication | Leaderless |
|-----------|------------------|-------------------|------------|
| Durability | High (no acked loss) | Risk on crash | Configurable |
| Write latency | Higher | Low | Medium (quorum) |
| Read availability | Depends | High | High |
| Consistency | Strong | Lag window | Quorum-based |
| Conflict resolution | Not needed | Not needed | Needed |
| Complexity | Medium | Low | High |

## Common Mistakes
- Using async replication for data that must be durable-and-instantly-visible (data loss window on leader crash).
- Expecting reads on a follower to be read-your-writes without routing.
- Not handling replication lag → stale reads, monotonicity bugs.
- Forgetting conflict resolution in leaderless/multi-master → divergent writes.
- Assuming replication = instant; it's always async (or sync with cost).

## When To Use
- Any database you need to survive a node failure.
- Read-heavy workloads that benefit from replica read scaling.
- Multi-region latency reduction.

## When NOT To Use
- Very small single-node workloads where replication adds complexity for no scale need.
- When strict linearizable durability is needed and async is unacceptable.

## Related Concepts
[[Consistency Models]] · [[Consensus]] · [[Leader Election]] · [[Ordering]] · [[Exactly-Once Delivery]]

## Case Study
The chat app's message store is a leader-based Postgres cluster with async replicas in each region. Writes go to the leader; the author's reads route to the leader (read-your-writes); other users read nearest replicas (bounded staleness). Because async replication can momentarily lose the last acknowledged write if the leader crashes, the app logs every message into a queue *before* relying on it, giving an independent durability path.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between synchronous and asynchronous replication, and what is the 'acknowledged-but-lost' risk?" Then explain the three read anomalies async replication can cause.

## Common Wrong Mental Models
- **Wrong:** "Replication is only for read scaling."
  **Correct:** Replication also provides **durability** (survive a node loss) and **availability** (failover). Read scaling is one benefit, not the only one.
- **Wrong:** "Async replication never loses data."
  **Correct:** If the leader crashes after committing but before followers sync, acknowledged writes are lost — the "acknowledged-but-lost" risk. Sync replication avoids this but puts followers in the write path.
- **Wrong:** "Replicas are always up to date."
  **Correct:** Async replicas lag; reads can be stale. This causes read-your-writes, monotonic-reads, and consistent-prefix violations unless you route/wait.
- **Wrong:** "Replication and sharding are the same."
  **Correct:** Replication copies the *same* data to multiple nodes (durability/read scale); sharding splits *different* data across nodes (storage/write scale). Systems typically do both.

## Scenarios

### Scenario 1: "A user doesn't see their own write"
**Situation:** A user writes, then reads from a lagging replica and doesn't see it.

**Reasoning:** Read-your-writes violated.

**What you'd do:** Route the author's reads to the primary (or wait for the replica). See the Case Study above.

### Scenario 2: "A refresh returns older data"
**Situation:** Monotonic reads broken.

**Reasoning:** Reads hit replicas at different lag.

**What you'd do:** Route a session's reads to a consistent replica, or wait for the lagging replica.

### Scenario 3: "A reply is read before its parent question"
**Situation:** Consistent prefix broken.

**Reasoning:** A replica received the reply but not the question.

**What you'd do:** Ensure related writes are ordered/co-located, or route reads to a replica with the full prefix.

## Progressive Exercises
1. **Beginner:** Explain the difference between sync and async replication.
2. **Intermediate:** Reproduce a read-your-writes violation and fix with routing.
3. **Advanced:** Reproduce the acknowledged-but-lost scenario and design a durability path (e.g., a queue before relying on the DB).
4. **Engineering:** Design the replication strategy for a chat app: leader-based, async replicas, read routing, and an independent durability path.

## Reasoning Quiz
<details>
<summary>1. What's the difference between synchronous and asynchronous replication?</summary>
Synchronous waits for followers to ack before replying (stronger durability, but followers are in the write path and can stall writes). Asynchronous replies immediately (fast, but if the leader crashes after committing before followers sync, acknowledged writes are lost).
</details>

<details>
<summary>2. What are the three read anomalies async replication can cause?</summary>
Read-your-writes violated (reader hits a lagging follower and doesn't see their own write), monotonic reads broken (refresh returns older data), and consistent prefix broken (a reply is read before its parent question). All are fixed by routing, sync-on-write, or waiting for the lagging replica.
</details>

<details>
<summary>3. Why is replication about more than read scaling?</summary>
It provides durability (survive a node loss) and availability (failover), not just read scaling. Read scaling is one benefit.
</details>

<details>
<summary>4. What's the difference between replication and sharding?</summary>
Replication copies the same data to multiple nodes (durability/read scale). Sharding splits different data across nodes by a partition key (storage/write scale). Systems typically do both — each shard has replicas.
</details>

## Quiz
<details>
<summary>Answer</summary>
Synchronous waits for followers to ack before replying (stronger durability, but followers are in the write path and can stall writes). Asynchronous replies immediately (fast, but if the leader crashes after committing but before followers sync, acknowledged writes are lost). The async risk is "acknowledged-but-lost" data.
</details>

<details>
<summary>Answer</summary>
1) Read-your-writes violated (reader hits a lagging follower and doesn't see their own write). 2) Monotonic reads broken (refresh returns older data). 3) Consistent prefix broken (a reply is read before its parent question). All are fixed by routing, sync-on-write, or waiting for the lagging replica to catch up.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> The chat app writes a message and immediately displays it to the author. A second user in the same region reads from a follower and sometimes doesn't see the new message, and occasionally a refresh shows an *older* message count. Diagnose the replication-lag failures and design a solution that guarantees the author always sees their write and monotonic reads, without routing *all* reads to the leader.

<details>
<summary>Answer</summary>
The author must be routed to the leader (read-your-writes via session affinity) or the write path must be sync. For monotonic reads for other users, route each user to a **single, consistent replica for the duration of their session** (session pinning) so they never jump between a more-advanced and a lagging replica. Optionally add causal/prefix ordering (sequence numbers) so a reply never renders before its parent. You keep availability by not sending *all* reads to the leader — only the author's and only once per session pin.
</details>

## Further Reading
- Kleppmann, *DDIA* chapter 5 — replication.
- DynamoDB paper (leaderless / quorum replication).

---
> [!info] Next
> [[Sharding]] · Back to [[Software Architecture Roadmap]]
