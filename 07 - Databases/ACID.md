---
title: "ACID"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Transactions]]"
  - "[[PostgreSQL]]"
related:
  - "[[Isolation Levels]]"
  - "[[Concurrency Control]]"
  - "[[Transactions]]"
tags:
  - concept
---

# ACID

## Definition
ACID is a set of guarantees a DBMS provides for transactions:
- **Atomicity** — a transaction is all-or-nothing.
- **Consistency** — a transaction takes the database from one valid state to another (constraints hold).
- **Isolation** — concurrent transactions do not see each other's uncommitted work; they behave as if run one at a time.
- **Durability** — once committed, the change survives crashes.

## Why It Exists
Without ACID, concurrent and failing operations corrupt data in ways that are invisible and unrecoverable. ACID turns "concurrent, crashy, error-prone writes" into a **predictable contract**: if a transaction commits, its effects are durable and consistent; if it fails, nothing happened. This is why a single database can safely be the source of truth for money, messages, and bookings — correctness is guaranteed by the engine, not re-implemented per app.

## Mental Model
ACID is like the **rules of a well-run bakery**:
- **Atomicity:** a batch of donuts is either fully boxed or thrown out — never a half-box.
- **Consistency:** no box ever has a donut and a non-donut; every box obeys the recipe (constraints).
- **Isolation:** two bakers work as if in separate kitchens — their half-finished batches never mix.
- **Durability:** once a box is sealed and shipped, it survives the truck crash and is still there next morning.

## How It Works
```mermaid
flowchart LR
    BEGIN --> Statements[Statements modify rows]
    Statements --> Commit{COMMIT}
    Statements --> Abort{ROLLBACK / failure}
    Commit --> Durable[Atomic apply + WAL flush -> durable]
    Rollback --> Discard[Discard all changes]
    Durable --> Visible[Becomes visible to others atomically]
```

- **Atomicity** implemented by the engine: log the intent (WAL) and apply all-or-nothing; ROLLBACK discards.
- **Consistency** is enforced by constraints (PK, FK, CHECK) the app declared — the DB refuses invalid states.
- **Isolation** via MVCC/locking ([[Concurrency Control]]); controlled by isolation levels ([[Isolation Levels]]).
- **Durability** via the Write-Ahead Log flushed to disk before the commit is acknowledged.

## Code Example
```sql
BEGIN;
INSERT INTO orders (id, user_id, total) VALUES (1, 1, 50);
INSERT INTO order_items (order_id, product_id) VALUES (1, 99);
COMMIT;  -- atomic, durable, consistent (FK holds), isolated from others
```
```python
conn.autocommit = False
cur.execute("INSERT INTO orders ...")
cur.execute("INSERT INTO order_items ...")
conn.commit()  # durability: WAL flushed before ack
```

## Tradeoffs
| Guarantee | Cost | When relaxed |
|-----------|------|--------------|
| Atomicity | WAL / undo overhead | Distributed systems (2PC/sagas) |
| Consistency | Constraints must be enforced | NoSQL often skips DB-level FK/CHECK |
| Isolation | Locks / MVCC versions | Lower isolation levels trade correctness for concurrency |
| Durability | fsync to disk | `synchronous_commit=off` trades safety for speed |

The cost of ACID is **throughput and latency**: every commit needs a durable fsync, and strong isolation needs locking/snapshots. This is why ACID is worth it for source-of-truth data and too heavy for ephemeral caches.

## Common Mistakes
- Believing ACID "just works" without configuring `fsync`/synchronous commit sensibly.
- Treating "consistent" as meaning "all nodes agree in a cluster" — ACID consistency is about *constraints*, not *distribution*.
- Assuming a NoSQL store provides ACID — most relax one or more guarantees.
- Ignoring isolation and then being surprised by races — ACID includes isolation, but the *level* is your choice.

## When To Use
- Source-of-truth business data (orders, messages, accounts).
- Anywhere partial/corrupt state is unacceptable.
- As the default for a new system's primary store.

## When NOT To Use
- Ephemeral caches and presence — you don't need durability, atomicity, or isolation for "who's online."
- High-throughput event streams where relaxing consistency buys scale and the data is not critical to survive.
- Distributed systems that can't span one node — ACID within a single node, but cross-node you must relax or coordinate.

## Related Concepts
[[Transactions]] · [[Isolation Levels]] · [[Concurrency Control]] · [[PostgreSQL]] · [[Caching]]

## Case Study
The chat app's message insert is an ACID transaction. **Atomicity** ensures the message and the read-cursor update commit together. **Consistency** ensures FK validity (the message's room/user exist). **Isolation** means two simultaneous sends to the same room don't corrupt each other. **Durability** means a committed message survives the server crashing. If we used Redis for messages, we'd lose durability — a non-negotiable for chat history.

## Quiz
<details>
<summary>What does "consistency" mean in ACID?</summary>
It means a transaction transforms the database from one *valid* state to another — all declared constraints (PK, FK, CHECK) hold before and after. It is about within-database integrity, NOT about nodes agreeing in a distributed cluster (that's the "C" in CAP, a different concept).
</details>

<details>
<summary>Why is durability expensive?</summary>
Durability requires writing the transaction to the Write-Ahead Log and fsyncing it to disk (a synchronous I/O flush) before acknowledging COMMIT. Disk sync latency is far slower than memory, so it adds per-commit latency. You can trade durability for speed (e.g., `fsync_commit=off`) but then lose the guarantee.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A product owner wants to move chat *messages* into a NoSQL store because "it's faster and ACID is overkill." Explain why ACID is or isn't negotiable here, and under what conditions you'd accept the move.

<details>
<summary>Reference approach</summary>
Chat messages are durable, multi-user, ordered, and must not be lost — durability and consistency are non-negotiable for a source of truth. The *speed* concern is almost always a read-path/caching or index problem, not an ACID problem; dropping ACID to gain speed often trades correctness for a caching win. Move to a NoSQL store only if a measured requirement (massive horizontal write scale, flexible schema) genuinely outweighs the loss of transactions/joins, and even then provide your own durability and consistency guarantees — which usually costs more than you save. The proper move is: keep messages in ACID PostgreSQL, add a cache/read replica, and reserve NoSQL for workloads that truly need it (see [[NoSQL]], [[Caching]]).
</details>

---
> [!info] Next
> [[Isolation Levels]] · Back to [[Software Architecture Roadmap]]
