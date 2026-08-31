---
title: "Sharding"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Replication]]"
  - "[[Databases]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Replication]]"
  - "[[Ordering]]"
  - "[[Consistency Models]]"
  - "[[Message Queues]]"
tags:
  - concept
  - distributed-systems
---

# Sharding

> [!abstract] One-line summary
> **Sharding** splits a large dataset across many nodes by a **partition key**, so each node holds only a slice and can serve its slice independently — enabling scale beyond what a single database can hold, at the cost of cross-shard operations, hot spots, and painful rebalancing.

## Definition
**Sharding** (data partitioning) splits a dataset into **partitions (shards)**, each stored on a separate node, with a **partition key** deciding which shard holds each row. Unlike [[Replication]] (copies of the same data), sharding puts *different* data on different nodes. The goal: horizontal scaling of **storage and write throughput** — each shard handles a subset, so the whole system handles far more than one machine. 

## Why It Exists
Replication spreads *read* load but not *write* load or storage capacity — every replica still stores the full dataset. When the dataset (and its write volume) exceeds one node, you must split it. Sharding lets a database hold a dataset and write throughput that would be impossible on one machine, by ensuring each node owns a bounded slice. It exists because a single node has finite disk, memory, and write I/O.

## Mental Model
**A library split across several buildings by letter range.** Building A holds A–M, Building B holds N–Z. To find a book, you know *which building* by its letter — that's the **routing to the right shard by partition key**. Books are *not* copied (that's replication). A research question that spans both buildings (a cross-shard query) is expensive — you must visit both. And if one building becomes overloaded (all popular books are M's), it's a **hot spot**.

## How It Works

### Partition key selection
Every row has a **partition key**; the key decides the shard. Two main strategies:

**Range partitioning**
- Key ranges map to shards (e.g., user_id 0–10k → shard 1).
- Pros: **range queries** stay local (e.g., get all messages for a user); efficient for sequential access.
- Cons: **hot spots** — a single popular user/range overloads one shard; skewed keys.

**Hash partitioning**
- Hash the key, mod to shard (e.g., `shard = hash(user_id) % n`).
- Pros: **even distribution** — random keys spread evenly; no natural hot key.
- Cons: **range queries become scatter-gather** (must query all shards); no locality.

```mermaid
flowchart LR
    R[Router / client] -->|key=A| S1[(Shard 1: range A-M)]
    R -->|key=Z| S2[(Shard 2: range N-Z)]
    R -->|key in {A,Z}| Q[Cross-shard: scatter-gather]
```

### Routing
The client or a router maps a key to a shard using either:
- **Client-side routing** (app computes hash), 
- **Proxy/router** (a lookup layer), or
- **Database-native partitioning** (the DB routes internally).

### Rebalancing (the hard part)
When you add/remove shards or data grows unevenly, data must **move between shards**. With simple `hash(key) % n`, changing `n` remaps almost *every* key → massive data movement. Solution: **consistent hashing** — keys map to a ring and only a small neighborhood of shards is affected when nodes change.

### Hot spots
Hash balances *on average*, but a **single extremely hot key** (e.g., a celebrity user) still overloads its one shard. Mitigations: secondary sharding within the hot key, or splitting hot keys.

## Example
The chat app stores messages partitioned by `room_id`. All messages for one room live on the same shard, so "get recent messages for room X" is a **single-shard query** (local, fast). But cross-shard needs (e.g., "all messages across all rooms by user Alice") require scatter-gather across shards.

## Code Example
Consistent hashing to make rebalancing cheap:

```python
import hashlib, bisect
class ConsistentHash:
    def __init__(self, nodes, replicas=100):
        self.replicas = replicas
        self.ring = {}
        self.sorted_keys = []
        for node in nodes:
            for i in range(replicas):
                key = self._hash(f"{node}:{i}")
                self.ring[key] = node
                self.sorted_keys.append(key)
        self.sorted_keys.sort()

    def _hash(self, s):
        return zlib.crc32(s.encode())

    def get(self, key):
        h = self._hash(key)
        for ring_key in self.sorted_keys:
            if ring_key >= h:
                return self.ring[ring_key]
        return self.ring[self.sorted_keys[0]]  # wrap around

# Only a fraction of keys remap when a node is added/removed:
ch = ConsistentHash(["shard1","shard2","shard3"])
print(ch.get("room:42"))
```

The point: changing the ring's node set moves only the keys in the neighborhood, not `1/n` of all keys.

## Architecture Example
```mermaid
flowchart TB
    API[API] --> Router{Hash router}
    Router -->|user_id%3=0| S0[(Shard 0)]
    Router -->|%3=1| S1[(Shard 1)]
    Router -->|%3=2| S2[(Shard 2)]
    Router -->|cross-shard| Q[Scatter-gather]
```

## Tradeoffs
| Criterion | Range shard | Hash shard |
|-----------|-------------|------------|
| Distribution | Uneven (hot spots) | Even |
| Range queries | Fast (local) | Slow (scatter) |
| Rebalancing | Hard | Hard |
| Routing | Key→range lookup | hash(key)%n |
| Cross-shard ops | Needed sometimes | Common |

General: sharding improves **scale** (storage/write throughput) but hurts **complexity** — joins, transactions, and global ordering become cross-shard and expensive.

## Common Mistakes
- Sharding too early — for datasets a single node handles fine, sharding is pure complexity.
- Choosing a bad partition key (e.g., a key with few values → uneven/hot shards).
- `hash % n` rebalancing that moves all data on a scale-out.
- Cross-shard queries assumed cheap — scatter-gather is slow.
- Ignoring hot keys (a single celebrity key overloading one shard).
- Mixing "replication" and "sharding" — they solve different problems.

## When To Use
- Dataset or write throughput exceeds a single node.
- You have a natural partition key (tenant_id, user_id, room_id) with local queries.
- You've already maxed out replication (replication doesn't add storage).

## When NOT To Use
- Dataset fits on one node comfortably — sharding adds pain for nothing.
- Workload needs many cross-shard transactions/queries — those become slow.
- You can't choose a good partition key.

## Related Concepts
[[Replication]] · [[Ordering]] · [[Databases]] · [[Consistency Models]] · [[Message Queues]]

## Case Study
The chat app shards messages by `room_id`: all of a room's history lives on one shard, so reading a room is a local query and writes are single-shard (no cross-shard transaction). It *doesn't* shard globally for cross-user searches — those are done in a search index, not the sharded message store. This keeps the hot path local and avoids scatter-gather on the critical path.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between replication and sharding, and why does changing the shard count force a rebalance?" Then explain why consistent hashing minimizes the keys that move.

## Common Wrong Mental Models
- **Wrong:** "Replication and sharding are the same."
  **Correct:** Replication copies the *same* data to multiple nodes (durability/read scale). Sharding splits *different* data across nodes by a partition key (storage/write scale). Systems typically do both — each shard has replicas.
- **Wrong:** "Sharding is free."
  **Correct:** It adds complexity: cross-shard queries (scatter-gather), cross-shard transactions, and rebalancing when nodes change. Only shard when a single node's storage or write throughput is the hard limit.
- **Wrong:** "Changing the shard count is cheap."
  **Correct:** Changing `n` remaps almost every key's target, forcing a global rebalance. Consistent hashing only remaps the small neighborhood of nodes adjacent to an added/removed node.
- **Wrong:** "Shard by whatever column is convenient."
  **Correct:** The partition key must match your hot access pattern. Sharding by `room_id` keeps a room's history local; a bad key causes hot spots and scatter-gather.

## Scenarios

### Scenario 1: "A room's history is split across shards"
**Situation:** Reading a room requires querying many shards.

**Reasoning:** The partition key doesn't match the access pattern.

**What you'd do:** Shard by `room_id` so all of a room's history lives on one shard — local reads, single-shard writes. See the Case Study above.

### Scenario 2: "One shard is a hot spot"
**Situation:** A popular key overloads one shard.

**Reasoning:** The partition key concentrates traffic.

**What you'd do:** Choose a key that distributes load evenly; handle hot keys (e.g., split or replicate the hot key). See the *Hot spots* section above.

### Scenario 3: "Adding a node causes a massive rebalance"
**Situation:** Adding a shard moves almost all data.

**Reasoning:** Naive `key % n` remaps everything.

**What you'd do:** Use **consistent hashing** so adding a node moves only ~1/N of keys. See the Quiz above.

## Progressive Exercises
1. **Beginner:** Explain the difference between replication and sharding.
2. **Intermediate:** Choose a partition key for a chat app and justify it (room_id).
3. **Advanced:** Reproduce the rebalance problem and fix with consistent hashing.
4. **Engineering:** Design the sharding strategy for a chat app: partition key, hot-spot handling, and when sharding is (and isn't) justified.

## Reasoning Quiz
<details>
<summary>1. What's the difference between replication and sharding?</summary>
Replication copies the same data to multiple nodes (durability/read scale). Sharding splits different data across nodes by a partition key (storage/write scale). A system typically does both — each shard has replicas.
</details>

<details>
<summary>2. Why does changing the shard count force a rebalance, and how does consistent hashing help?</summary>
Changing `n` remaps almost every key's target, forcing a global rebalance. Consistent hashing places keys on a ring and only remaps the small neighborhood of nodes adjacent to an added/removed node — so adding a node moves only ~1/N of keys.
</details>

<details>
<summary>3. Why must the partition key match the access pattern?</summary>
So the hot path is local. Sharding by room_id keeps a room's history on one shard (local reads, single-shard writes); a bad key causes hot spots and scatter-gather.
</details>

<details>
<summary>4. When is sharding justified?</summary>
Only when a single node's storage or write throughput is the hard limit. It adds cross-shard query/transaction and rebalancing complexity, so don't shard prematurely.
</details>

## Quiz
<details>
<summary>Answer</summary>
Replication copies the *same* data to multiple nodes (for durability and read scale). Sharding splits *different* data across nodes by a partition key (for storage and write scale). A system typically does both: each shard has replicas.
</details>

<details>
<summary>Answer</summary>
Because changing `n` remaps almost every key's target, forcing a global rebalance. Consistent hashing places keys on a ring and only remaps the small neighborhood of nodes adjacent to an added/removed node — so adding a node moves only ~1/N of keys instead of nearly all.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> The chat app shards by `room_id`. A viral room with 1M members overloads its single shard (hot spot), and the product also wants a "search all my messages across rooms" feature that currently requires scatter-gather across every shard. Design a sharding scheme that (a) distributes the hot room's load and (b) makes the cross-room search efficient without breaking the local "get this room" query.

<details>
<summary>Answer</summary>
For (a): **secondary sharding of the hot key** — detect the hot room, split it into sub-partitions (e.g., by time or by member-bucket) so its load spreads, keeping routing metadata that maps the room to its sub-shards. For (b): use a **search index** (Elasticsearch) populated asynchronously from the message stream, so "my messages across rooms" queries the index, not the shard store via scatter-gather. The shard store keeps single-room locality; the index serves cross-room search. You trade sharding complexity and eventual-consistency of the index for removing the hot spot and the scatter-gather cost. Do NOT move the room to a random shard or you lose room locality.
</details>

## Further Reading
- Kleppmann, *DDIA* chapter 6 — partitioning (sharding).
- Consistent hashing (Karger et al., 1997).

---
> [!info] Next
> [[Leader Election]] · Back to [[Software Architecture Roadmap]]
