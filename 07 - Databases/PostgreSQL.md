---
title: "PostgreSQL"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Relational Databases]]"
  - "[[SQL]]"
  - "[[Transactions]]"
related:
  - "[[Concurrency Control]]"
  - "[[Isolation Levels]]"
  - "[[Indexes]]"
  - "[[Query Optimization]]"
tags:
  - concept
---

# PostgreSQL

## Definition
PostgreSQL (PG) is an open-source, ACID-compliant, relational DBMS. It is one of the most advanced and standards-compliant databases in existence, supporting SQL, JSON, full-text search, geospatial data (PostGIS), custom types, functions, triggers, extensions, and sophisticated concurrency control via **MVCC** (Multi-Version Concurrency Control).

## Why It Exists
Teams need a database that is (a) free, (b) standards-compliant and portable, (c) powerful enough for serious workloads, and (d) not a black box — you can dig into its internals and configure it. PostgreSQL is the "boring, reliable, expert" choice: it has been refined for decades, rarely surprises you, and handles anything from a hobby app to a large production system. It is often the safest default for a new system.

## Mental Model
PostgreSQL is a **very well-organized warehouse with a meticulous clerk**. Every document (row) is stored with version stamps. When a clerk reads, they see a consistent snapshot as of a point in time. When two clerks write the same record, the DB resolves it with versions rather than locks — a writer never blocks a reader. A **journal** (Write-Ahead Log) ensures nothing committed is ever lost. This is why PG is fast to read under write load and why it never silently loses committed data.

## How It Works — architecture

### Process model
PostgreSQL runs a **postmaster** (supervisor) process that spawns a dedicated **backend process** per client connection. Each connection is a process (not a thread), which is why connections are heavier than in MySQL — hence connection pooling is important.

```mermaid
flowchart TB
    Clients[API processes] --> Pool[(PgBouncer / connection pool)]
    Pool --> PM[Postmaster]
    PM --> B1[Backend process conn 1]
    PM --> B2[Backend process conn 2]
    PM --> B3[Backend process conn N]
    B1 --> Cache[Shared buffer cache]
    Cache --> Disk[(Data files)]
    B1 --> WAL[Write-Ahead Log]
    WAL --> Disk
```

### MVCC
Every transaction sees a **snapshot** of the database as of its start. Updates do not overwrite rows in place; they insert a **new version** and mark the old one dead. Readers following the old version never block and are never blocked. Old versions are reclaimed by **VACUUM**. This is the heart of PG's concurrency (see [[Concurrency Control]]).

### WAL
Every change is first written to the Write-Ahead Log (durable), then applied to data files lazily. On crash, PG replays the WAL. It is also the basis for **streaming replication** — replicas replay the same log.

## Features
- **Full SQL** with window functions, CTEs (`WITH`), `ON CONFLICT`, `RETURNING`.
- **JSONB** for semi-structured data inside a relational row.
- **Indexes:** B-tree (default), GiST, GIN, Hash, BRIN; partial and expression indexes.
- **Constraints:** PK, FK, CHECK, UNIQUE, NOT NULL, exclusion constraints.
- **Transactions & isolation:** full ACID, configurable isolation levels, `SERIALIZABLE` with SSI.
- **Extensions:** `uuid-ossp`, `pgcrypto`, `postgis`, `pg_stat_statements`.
- **Replication:** streaming physical replicas for read scaling/HA.
- **Procedural languages:** SQL, PL/pgSQL, Python, etc.

## Example
```sql
-- JSONB: mix relational and document data
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email text UNIQUE NOT NULL,
  profile jsonb
);

INSERT INTO users (email, profile)
VALUES ('alice@example.com', '{"theme":"dark","bio":"hello"}')
ON CONFLICT (email) DO NOTHING
RETURNING id;

SELECT profile->>'theme' AS theme FROM users WHERE email = 'alice@example.com';
```

## Code Example (Python)
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
conn.autocommit = False
cur = conn.cursor()
try:
    cur.execute(
        "INSERT INTO messages (room_id, user_id, body) VALUES (%s,%s,%s)",
        (5, 1, "hi"),
    )
    conn.commit()      # durable once committed
except Exception:
    conn.rollback()    # discard partial work
```
Use a **connection pool** (e.g., `psycopg_pool` or PgBouncer) — PG's per-process model makes raw connections expensive.

## Architecture Example
PostgreSQL is the durable **source of truth**; Redis caches hot reads; replicas absorb read load.

```mermaid
flowchart LR
    API[API] --> PG[Primary PG]
    PG --> Replica[Read replica]
    API --> Replica
    API --> Redis[(Redis cache)]
    PG --> Backup[(Backups / WAL archive)]
```
Writes go to the primary; heavy read traffic can hit replicas; backups derive from WAL.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Free software, any hardware |
| Complexity | Medium–high | Tuning, vacuum, connection model |
| Performance | Excellent | Reads/writes strong; needs indexing/tuning |
| Scalability | Vertical then replicas, then sharding | Single-writer primary is a bottleneck at scale |
| Reliability | Very high | ACID, WAL, point-in-time recovery |
| Flexibility | High | JSONB + extensions cover many non-relational needs |
| Operational burden | Medium | Backups, vacuum, monitoring, upgrades |

## Common Mistakes
- **Connection leak / exhaustion** — one connection per request with no pool. Use a pool.
- Forgetting **VACUUM** / autovacuum tuning → bloat and transaction ID wraparound.
- Single-writer assumption breaks at very high write scale — that's fine for most apps.
- Using PG for hot ephemeral cache workloads (a cache is Redis's job).
- Ignoring `EXPLAIN` when a query is slow.
- Not taking backups / not testing restore ([[Backups]]).

## When To Use
- Default choice for most relational needs: any durable, queryable data.
- Strong consistency, transactions, joins, ad-hoc reporting required.
- You want JSON plus SQL, full-text, or geospatial.

## When NOT To Use
- Sub-ms hot reads where Redis is better.
- Massive, unstructured, append-only telemetry at extreme write scale (wide-column store).
- Extremely large social-graph traversal workloads (graph DB) or exotic schemaless needs at scale.

## Related Concepts
[[SQL]] · [[Transactions]] · [[ACID]] · [[Isolation Levels]] · [[Concurrency Control]] · [[Indexes]] · [[Query Optimization]] · [[Migrations]] · [[Redis]]

## Case Study
The chat app's messages live in PG. Message inserts are transactions; the `room_id + created_at` index serves the "recent messages" query; a read replica + Redis cache protects the primary from report load; the WAL enables point-in-time restore and (later) streaming replication. PG is the durable source of truth (see [[ADR-001 — PostgreSQL vs MongoDB]]).

## Explain It Yourself
> Without looking at the note, explain: "How does PostgreSQL's MVCC let readers not block writers, and why does the process-per-connection model make connection pooling important?" Then explain what the WAL is and why it matters for both durability and replication.

## Common Wrong Mental Models
- **Wrong:** "PostgreSQL uses row-level locks for reads."
  **Correct:** Reads use **MVCC snapshots** — a reader sees a consistent snapshot and never blocks on writes. Locks are for conflicting *writes*, not reads.
- **Wrong:** "A connection is cheap, so open one per request."
  **Correct:** PG uses a **process per connection** (backend process), which is memory/scheduling-expensive. Thousands of connections exhaust resources — use a pool.
- **Wrong:** "VACUUM is optional."
  **Correct:** MVCC leaves dead row versions; without VACUUM/autovacuum you get bloat and, worse, **transaction ID wraparound** which can stop the database. It's essential.
- **Wrong:** "PostgreSQL is a single-writer system, so it can't scale."
  **Correct:** It scales vertically, then with read replicas, then sharding. The single-writer primary is a bottleneck only at very high write scale — fine for most apps.

## Scenarios

### Scenario 1: "A query that was fast is now slow"
**Situation:** A query on a growing table degrades.

**Reasoning:** Likely a missing index, or the query plan changed, or table bloat from MVCC.

**What you'd do:** Use `EXPLAIN ANALYZE` to see the plan; add an index for the hot filter/join; check bloat and VACUUM. See [[Query Optimization]] and [[Indexes]].

### Scenario 2: "The database runs out of connections"
**Situation:** The app gets "too many connections."

**Reasoning:** PG's process-per-connection model means each connection is expensive; the app likely opens one per request without pooling.

**What you'd do:** Add a connection pool (PgBouncer or app-level pool), cap connections, and reuse them. This is the standard fix.

### Scenario 3: "A transaction is stuck / deadlock"
**Situation:** Two transactions block each other.

**Reasoning:** Conflicting writes with locks can deadlock; PG detects and aborts one. Or a long transaction holds locks.

**What you'd do:** Keep transactions short, access rows in a consistent order, and handle deadlock errors with retry. See [[Concurrency Control]] and [[Transactions]].

### Scenario 4: "I need to scale reads"
**Situation:** Read load exceeds the primary.

**Reasoning:** Add a **read replica** that replays the WAL; route reads to it, writes to the primary.

**What you'd do:** Set up streaming replication; point read-only queries at the replica. See [[Replication]].

## Progressive Exercises
1. **Beginner:** Connect to a PG database, create a table, insert/query, and observe MVCC (two sessions, one uncommitted write, the other reads the old snapshot).
2. **Intermediate:** Use `EXPLAIN ANALYZE` on a slow query; add an index and observe the plan change.
3. **Advanced:** Simulate a deadlock and observe PG aborting one transaction; fix the ordering.
4. **Engineering:** Design a PG deployment for a chat app: schema, indexes, connection pooling, read replicas, and backup strategy.

## Reasoning Quiz
<details>
<summary>1. Why do readers not block writers in PostgreSQL?</summary>
MVCC: each transaction sees a snapshot, and updates create new row versions instead of overwriting in place. Readers of older snapshots read old versions without needing locks on data being written. Conflicting writers may block, but reads never block on writes.
</details>

<details>
<summary>2. Why is connection pooling so important for PostgreSQL?</summary>
PG uses a process-per-connection model, so thousands of connections are expensive in memory and scheduling. A pool reuses a small fixed set of connections across many requests, avoiding churn and exhaustion.
</details>

<details>
<summary>3. What is the WAL and what two things does it enable?</summary>
The Write-Ahead Log records every change durably before data files are updated. It enables crash recovery (replay) and streaming replication (replicas replay the same log).
</details>

<details>
<summary>4. Why is VACUUM essential, and what happens without it?</summary>
MVCC leaves dead row versions. Without VACUUM/autovacuum you get table bloat and, critically, transaction ID wraparound, which can halt the database. It's a required maintenance operation.
</details>

## Quiz
<details>
<summary>Why do readers not block writers in PostgreSQL?</summary>
MVCC: every transaction sees a snapshot, and updates create new row versions instead of overwriting in place. Readers of older snapshots read old versions; they don't need locks on data being written, and writers don't need to block readers. Conflicting *writers* may still block, but reads are never blocked by writes.
</details>

<details>
<summary>Why does a connection pool matter so much for PostgreSQL?</summary>
PG uses a process-per-connection model (backend process per client), so opening thousands of connections is expensive in memory and scheduling. A pool reuses a small fixed set of connections across many requests, avoiding connection churn and resource exhaustion.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat's `messages` table hits 200M rows. Writes are fine, but "recent messages in a room" queries slow down and the table is 500GB. Decide between indexing, table partitioning, and sharding, and justify what you'd do first.

<details>
<summary>Reference approach</summary>
Start with indexing the hot query path — an index on `(room_id, created_at DESC, id)` usually makes "recent messages" O(log n) regardless of total size. That alone may fix it. Then consider **native partitioning** by `created_at` (monthly ranges) so each partition is small, old partitions can be dropped/archived cheaply, and the MVCC bloat is contained. Avoid **sharding** (distribution across machines) until a single node's storage or write throughput is the hard limit — it multiplies operational complexity (cross-shard joins, keyspace routing). Progressive approach: index → partition → only then shard, and only if measured demand requires it.
</details>

## Further Reading
- PostgreSQL official docs — the *Architecture* and *Performance Tuning* chapters.
- *PostgreSQL: Up and Running* (Korry Douglas) — practical operational depth.

---
> [!info] Next
> [[Schema Design]] · Back to [[Software Architecture Roadmap]]
