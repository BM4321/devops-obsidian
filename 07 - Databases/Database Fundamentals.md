---
title: "Database Fundamentals"
type: concept
stage: "4 - Databases"
difficulty: beginner
status: learning
prerequisites:
  - "[[Backend Engineering]]"
related:
  - "[[Relational Databases]]"
  - "[[PostgreSQL]]"
  - "[[NoSQL]]"
tags:
  - concept
---

# Database Fundamentals

## Definition
A **database** is an organized collection of data with a schema (implicit or explicit) that is stored persistently and queried on demand. A **DBMS** (Database Management System) is the software that manages one or more databases: it handles storage, indexing, concurrent access, transactions, crash recovery, and the query language. The two are not the same thing — PostgreSQL is a DBMS; the `users` table inside it is a database.

## Why It Exists
Before databases, applications owned their own files. Every service reinvented the same hard problems: how to persist data, how to look it up fast, how to keep concurrent writers from corrupting each other, and how to survive a crash without losing a customer's data. A DBMS centralizes those concerns so the application does not have to. It turns "I hope my file isn't corrupted" into "the database guarantees my data is consistent and recoverable."

## Mental Model
Think of a DBMS as a **post office** and a database as **one postman's route**. The route defines which addresses exist and what kinds of mail they can receive (the schema). The post office provides the shared machinery: sorting (indexes), a single trusted sequence of deliveries (transactions), and recovery when the truck crashes (WAL + crash recovery). Your application writes a letter (a query) and trusts the post office to deliver it correctly even when a thousand other trucks are on the same roads.

## How It Works
A DBMS is a stack of components, each solving one hard problem:

```mermaid
flowchart TB
    Client[Client app / connection pool] --> Parser[Query parser]
    Parser --> Planner[Query planner / optimizer]
    Planner --> Executor[Executor]
    Executor --> Cache[Buffer / page cache]
    Cache --> Disk[(Disk storage / tablespaces)]
    Executor --> WAL[Write-Ahead Log]
    WAL --> Disk
    Cache --> Disk
```

- **Parser & planner:** parse SQL, validate it, and choose a plan (index scan vs. seq scan, join order).
- **Buffer/page cache:** keeps recently used pages in memory so hot reads skip disk.
- **Storage engine:** lays data out in pages/blocks, maintains indexes, and appends.
- **Write-Ahead Log (WAL):** every mutation is first logged durably, then applied. On crash, replay the log. This is why "committed" data survives a power cut.
- **Concurrency control:** lets many clients read/write at once without corruption (see [[Concurrency Control]]).

## Storage vs In-Memory
| Criterion | Disk-backed (PostgreSQL) | In-memory (Redis) |
|-----------|--------------------------|-------------------|
| Durability | WAL → survives restart/crash | Default volatile; durable only with AOF/RDB snapshots |
| Capacity | Terabytes on disk | RAM-bound (costly) |
| Speed | ~ms, bound by disk I/O | ~sub-ms |
| Best for | Source of truth, large data, complex queries | Hot caches, ephemeral state, counters, pub/sub |
| Failure | Recovers last committed state | Restart loses data unless persistence configured |

## Code Example
```python
# Your app talks to the DBMS; the DBMS talks to disk.
# Client-side: a connection pool lets many requests share few DB connections.
import psycopg2

conn = psycopg2.connect("dbname=chat host=localhost user=app")
cur = conn.cursor()
cur.execute("SELECT id, username FROM users WHERE room_id = %s", (42,))
rows = cur.fetchall()
```
```sql
-- The database speaks SQL; the DBMS parses and executes it.
CREATE DATABASE chat;  -- creates a database managed by the DBMS
```

## Architecture Example
A typical chat app has:
- **PostgreSQL** for durable users, rooms, messages.
- **Redis** for ephemeral presence/cache (see [[Redis]]).
- A **connection pool** in the API to avoid one DB connection per request.

```mermaid
flowchart LR
    API[FastAPI] --> Pool[(Connection pool)]
    Pool --> PG[(PostgreSQL source of truth)]
    API --> Redis[(Redis cache / presence)]
```

The API reads/writes through the DBMS, never touching files directly.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low–medium | One server for small apps; managed DB is a monthly cost |
| Complexity | Medium | Schema, migrations, indexes are ongoing effort |
| Performance | Good | Indexes + tuning; hard problems at scale |
| Scalability | Vertical first, then horizontal | Replicas and sharding add operational cost |
| Reliability | High | ACID, WAL, replication, backups |
| Operational burden | Medium | Backups, patching, monitoring, migration upkeep |
| Dev experience | Good | SQL is portable, tooling mature |

## Common Mistakes
- Confusing "DBMS" with "the data itself" (e.g., saying "PostgreSQL" when you mean "the users table").
- Not using a **connection pool**, causing connection exhaustion under load.
- Believing a database is infinitely durable by default — you still need backups and replication.
- Using an in-memory store for durable data that you cannot afford to lose.

## When To Use
- You have durable, queryable, multi-user data you must not lose.
- You need consistency, transactions, joins, or the ability to answer ad-hoc questions.
- You expect concurrency and want the DBMS to handle it safely.

## When NOT To Use
- Data fits in memory and must be read at microsecond latency — that's a cache, not a DB.
- Your data is a raw blob/log stream better served by object storage or a message queue.
- You need massive write throughput of unstructured events — a wide-column store may fit better.

## Related Concepts
[[Relational Databases]] · [[PostgreSQL]] · [[NoSQL]] · [[Redis]] · [[Caching]] · [[Migrations]]

## Case Study
The chat app's `messages` table lives in PostgreSQL because losing a message is unacceptable. When a user sends a message, the API runs a transaction: insert the row, update the last-seen cursor. The WAL guarantees that if the server crashes mid-write, either both happen or neither does. Meanwhile, presence lives in Redis, which is fine to lose.

## Quiz
<details>
<summary>What is the difference between a database and a DBMS?</summary>
A DBMS is the software that manages storage, concurrency, transactions, and recovery. A database is the organized collection of data (schemas, tables, rows) that the DBMS manages. PostgreSQL = DBMS; the `chat` schema = database.
</details>

<details>
<summary>Why does "committed" data survive a power outage?</summary>
The DBMS writes to the Write-Ahead Log before applying the change, and only marks the transaction committed after the log entry is durably on disk. On restart it replays the log, so any committed change is reconstructed even if the data pages weren't flushed yet.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat service is writing 50k messages/sec and PostgreSQL is saturated, and someone proposes "just use Redis for everything." Design a layered storage architecture that keeps messages durable but meets throughput, and justify each layer's role. Think before reading the reference.

<details>
<summary>Reference approach</summary>
Keep PostgreSQL as durable source of truth. Buffer high-throughput writes with an append-only message queue / batching worker that drains into PG, so PG writes are batched and not hit per-message. Serve recent-message reads from a Redis cache/inbox so the DB isn't hit on the read path. Acknowledge to the client only after the message is durably queued. Redis never becomes the source of truth for messages — it only accelerates reads and absorbs write bursts. The hard part is consistency between the cache and DB (see [[Caching]]) and ordering/duplicates (see [[Message Queues]], [[Idempotency]]).
</details>

## Further Reading
-  *Designing Data-Intensive Applications* (Kleppmann) — the definitive treatment of storage engines, replication, and partition of databases.

---
> [!info] Next
> [[Relational Databases]] · Back to [[Software Architecture Roadmap]]
