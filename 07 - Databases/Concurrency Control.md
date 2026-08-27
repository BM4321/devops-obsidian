---
title: "Concurrency Control"
type: concept
stage: "4 - Databases"
difficulty: advanced
status: learning
prerequisites:
  - "[[Isolation Levels]]"
  - "[[Transactions]]"
  - "[[PostgreSQL]]"
related:
  - "[[ACID]]"
  - "[[Isolation Levels]]"
  - "[[Transactions]]"
tags:
  - concept
---

# Concurrency Control

## Definition
Concurrency control is how a DBMS lets many transactions run at once without corrupting each other. The two broad strategies are **pessimistic locking** (prevent conflicts with locks) and **optimistic concurrency** (assume no conflict, detect and retry). PostgreSQL's core mechanism is **MVCC** — each transaction sees a consistent snapshot while writers create new versions of rows rather than overwriting in place.

## Why It Exists
Databases are shared. Without control, two transactions updating the same row lose updates, and one transaction reading while another writes reads torn data. Concurrency control decides the balance between **correctness** (no lost updates, consistent snapshots) and **concurrency** (how much parallel work proceeds without blocking or aborting). Getting it wrong corrupts data; being overly pessimistic kills throughput.

## Mental Model
Imagine a team editing the same spreadsheet. 
- **Pessimistic locking:** before editing a cell, you lock it; others wait. Safe but slow — everyone queues.
- **Optimistic control:** everyone edits their own copy, then on save the system checks "did someone else change this cell since you started?" If yes, your save is rejected and you retry. Fast but more aborts.
- **MVCC:** readers read the version of the spreadsheet as of when they started looking; a writer creates a new version. Readers and writers never block each other. On commit, the new version becomes the visible one.

## How It Works

### MVCC (PostgreSQL)
- Each transaction gets a **snapshot** (which row versions it can see).
- `UPDATE` creates a **new version** of the row, marking the old one dead; it does not overwrite in place.
- Readers see their snapshot version; writers append new versions.
- `VACUUM` recycles dead versions when no transaction can see them anymore.
- **Readers never block writers; writers never block readers** — only writers of the *same row* can block each other (via row locks).

```mermaid
flowchart LR
    subgraph Timeline
        T1[Txn A start] --> W1[UPDATE row v1 -> v2]
        T2[Txn B start]
        W2[UPDATE row -> v3]
    end
    V1[(v1)] --> SnapshotA[Txn A sees v1]
    V2[(v2)] --> SnapshotB[Txn B sees v2]
    V3[(v3)] --> Head[Committed head v3]
    V1 -.->|vacuumed later| Dead[(dead version)]
```

### Pessimistic vs Optimistic
| | Pessimistic (locks) | Optimistic (versions/checks) |
|---|---|---|
| Conflict rate | High → lots of blocking | Low conflict → best |
| Conflict rate | High | High → many aborts/retries |
| Latency | Blocked wait | Immediate attempt, then retry |
| Starvation | Possible (lock contention) | Rare |
| Typical | Row locks, SELECT FOR UPDATE | MVCC, version columns |

## Code Example — optimistic concurrency (version check)
```sql
-- add a version column
ALTER TABLE users ADD COLUMN version int NOT NULL DEFAULT 0;

UPDATE users SET email = 'new@x.com', version = version + 1
WHERE id = 1 AND version = 3;   -- only if it hasn't changed since you read v3

-- if 0 rows affected -> someone else changed it; reload and retry
```
```python
cur.execute(
    "UPDATE users SET email=%s, version=version+1 WHERE id=%s AND version=%s",
    (new_email, uid, expected_version),
)
if cur.rowcount == 0:
    raise OptimisticLockError("conflict, retry")
```

### Pessimistic — SELECT ... FOR UPDATE
```python
# Lock the row so no other transaction can modify it until we COMMIT
cur.execute("SELECT id, balance FROM accounts WHERE id=%s FOR UPDATE", (1,))
balance = cur.fetchone()[1]
cur.execute("UPDATE accounts SET balance=%s WHERE id=%s", (balance - 10, 1))
conn.commit()
```

## Tradeoffs
| Criterion | Pessimistic | Optimistic / MVCC |
|-----------|-------------|-------------------|
| Correctness | Strong, obvious | Strong, needs retry |
| Concurrency | Lower (blocking) | Higher (no reader-writer block) |
| Latency | Waits on contention | Retries on conflict |
| Implementation | Lock manager | Versioned rows + vacuum |
| Operational | Lock contention diagnosis | Bloat/vacuum management |

## Common Mistakes
- Using pessimistic locks where optimistic would do → unnecessary blocking.
- Optimistic retry without handling the "0 rows" case → silent lost update.
- Forgetting MVCC bloat: long-open transactions prevent vacuum and bloat the table.
- Reading with `SELECT` then writing with no locking → lost update (use atomic UPDATE or optimistic version).
- Deadlocks: two transactions lock rows in different order → the DB aborts one; app must retry.

## When To Use
- **Optimistic:** read-mostly workloads, low write contention, mobile/offline edits.
- **Pessimistic:** high write contention on few rows, where retries are expensive or unacceptable (reserving a scarce resource).

## When NOT To Use
- Pessimistic locking in high-concurrency read-heavy systems (over-blocks).
- Optimistic where conflicts are frequent and retries expensive.

## Related Concepts
[[Isolation Levels]] · [[Transactions]] · [[ACID]] · [[PostgreSQL]] · [[Caching]]

## Case Study
Chat messages in PostgreSQL use MVCC: thousands of concurrent sends to a room are writes on distinct rows, so they rarely contend; readers streaming history are never blocked by new writes. The app-level "unread count" uses an atomic UPDATE (no read-then-write) to avoid lost updates under concurrency.

## Quiz
<details>
<summary>Why does MVCC let readers and writers not block each other?</summary>
Because a write creates a new row version instead of modifying the existing one. A reader holds a snapshot of older versions, so it keeps reading valid data while a writer appends a new version. Only when both want to *write the same row* does a conflict (lock/version conflict) occur.
</details>

<details>
<summary>What is the main cost of MVCC, and what handles it?</summary>
Old versions accumulate as dead rows, bloating the table. PostgreSQL's VACUUM recycles dead versions no longer visible to any transaction. If autovacuum can't keep up (or long transactions hold snapshots open), the table bloats and index lookups slow down.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A seat-booking service has ~20 seats and high concurrency. With MVCC/Read Committed, two users read "1 seat left," both reserve, both commit — overbooking. Design a solution using the fewest moving parts, then discuss what you'd do at 10x traffic.

<details>
<summary>Reference approach</summary>
Cheapest correct fix: a single atomic guarded update — `UPDATE seats SET status='reserved' WHERE id=? AND status='available'` and check `rowcount==1`; MVCC + unique/conditional guarantees only one wins, no SELECT needed. Or `SELECT ... FOR UPDATE` + check remaining. At 10x traffic on a few hot seats, you can (1) add an in-memory/Redis reservation hold with TTL, decrementing a Redis counter atomically, and (2) keep PostgreSQL as the durable truth via the atomic UPDATE. Redis absorbs the burst; PG reconciles. The overbooking must be impossible at the durable layer — never let the cache be the source of truth ([[Caching]]).
</details>

## Further Reading
- PostgreSQL docs — *Concurrency Control* chapter (MVCC internals, lock modes).

---
> [!info] Next
> [[Query Optimization]] · Back to [[Software Architecture Roadmap]]
