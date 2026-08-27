---
title: "Isolation Levels"
type: concept
stage: "4 - Databases"
difficulty: advanced
status: learning
prerequisites:
  - "[[ACID]]"
  - "[[Transactions]]"
  - "[[PostgreSQL]]"
related:
  - "[[Concurrency Control]]"
  - "[[ACID]]"
  - "[[Transactions]]"
tags:
  - concept
---

# Isolation Levels

## Definition
An isolation level controls **how much concurrent transactions can interfere with each other** — specifically which anomalies are allowed. From weakest to strongest: **Read Uncommitted**, **Read Committed**, **Repeatable Read**, **Serializable**. Each is a trade between correctness (fewer anomalies) and concurrency (more parallelism / fewer aborts).

## Why It Exists
Full isolation (every transaction as if alone) is expensive — it requires heavy locking and kills concurrency. Most workloads don't need perfection; they need a *defined* amount of interference. Isolation levels let you pick the sweet spot: "I'm okay seeing slightly stale data, but not partially-written data" (Read Committed) vs. "I need no races at all" (Serializable). The choice is a **correctness vs. throughput** trade.

## Mental Model
Think of two readers and a writer sharing a book.
- **Read Uncommitted:** a reader can read a page the writer is still scribbling on — messy, possibly torn.
- **Read Committed:** a reader only sees pages the writer has *finished* and sealed (committed), but each read may see a different snapshot.
- **Repeatable Read:** a reader takes one snapshot and sees the same book the whole transaction — no surprise edits mid-read, but new pages (phantoms) can still appear.
- **Serializable:** as if the reader and writer each had the whole book to themselves, one after the other — zero interference, at the cost of conflicts.

## The Anomalies
| Anomaly | Description | Allowed by |
|---------|-------------|------------|
| **Dirty read** | Read a row another transaction has *modified but not yet committed*; if it rolls back you saw data that never existed. | Read Uncommitted |
| **Non-repeatable read** | Within one transaction, the same `SELECT` returns different rows because another transaction committed an update in between. | Read Committed (allowed), Read Uncommitted |
| **Phantom read** | A query's *set of rows* changes because another transaction inserted/removed rows matching the predicate mid-transaction. | Repeatable Read (may still allow), Read Committed |
| **Lost update / write skew** | Two transactions read the same value and each write based on stale reads → one clobbers the other. | Below Serializable |

## How It Works (in PostgreSQL)
- PostgreSQL's default is **Read Committed**.
- It implements isolation with **MVCC** ([[Concurrency Control]]) and configurable levels.

```mermaid
flowchart TB
    subgraph Levels
        RU[Read Uncommitted] --> RC[Read Committed]
        RC --> RR[Repeatable Read]
        RR --> S[Serializable]
    end
    subgraph Anomaly cost increases downward
        S
    end
    subgraph Concurrency increases upward
        RU
    end
    RU -->|"dirty reads allowed"| RC -->|"non-repeatable allowed"| RR -->|"phantoms mostly prevented"| S
```

## Example — non-repeatable read
```sql
-- Transaction A
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM accounts WHERE id=1;   -- reads 100
-- meanwhile transaction B commits: UPDATE accounts SET balance=50 WHERE id=1;
SELECT balance FROM accounts WHERE id=1;   -- now reads 50 (non-repeatable!)
COMMIT;
```
With **REPEATABLE READ**, the second read still returns 100 because A holds a snapshot.

## Code Example
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
conn.isolation_level = psycopg2.extensions.ISOLATION_LEVEL_SERIALIZABLE
cur = conn.cursor()
cur.execute("UPDATE accounts SET balance=balance-10 WHERE id=%s", (1,))
cur.execute("UPDATE accounts SET balance=balance+10 WHERE id=%s", (2,))
try:
    conn.commit()
except psycopg2.errors.SerializationFailure:
    conn.rollback()   # serializable conflict — retry the whole transaction
```

## Tradeoffs
| Level | Correctness | Concurrency/Perf | Typical use |
|-------|-------------|------------------|-------------|
| Read Uncommitted | Weakest | Highest | Rarely used (dirty reads rarely wanted) |
| Read Committed | Good (no dirty) | High | Default; most apps |
| Repeatable Read | Strong (no non-repeatable) | Medium | Reporting, money where you must not re-read differently |
| Serializable | Strongest | Lowest (aborts) | Money, invariants you cannot tolerate breaking |

## Common Mistakes
- Thinking "transaction" = "isolated." A transaction alone isn't enough — you must pick the isolation level for the race you're guarding against.
- Using **Read Uncommitted** for correctness-critical data — you can read data that never existed.
- Ignoring serialization **failures**: under Serializable, the DB aborts a conflicting transaction and you must **retry**, not assume it committed.
- Choosing Serializable blindly — it adds aborts and contention you may not need.
- Building a money transfer with Read Committed and no re-check, enabling lost updates.

## When To Use
- **Read Committed:** default; most read-mostly apps.
- **Repeatable Read:** when a transaction must see a stable snapshot (reports, counts, wallets).
- **Serializable:** when a *set* of statements must be totally consistent and race-free (transfers, seat booking).

## When NOT To Use
- Serializable where it's overkill (plain CRUD reads) — you pay aborts.
- Read Uncommitted for almost anything except exotic long-running loads.

## Related Concepts
[[Concurrency Control]] · [[ACID]] · [[Transactions]] · [[PostgreSQL]]

## Case Study
The chat app: sending a message uses **Read Committed** (the default) — fine, since a message insert doesn't need to read stable state. But **booking seats** (or preventing over-committing) needs **Serializable** or an explicit lock: two users must not both book the last seat. There, Read Committed would allow both to read "1 seat left" and both commit — a lost update. Serializable aborts one, and the app retries.

## Quiz
<details>
<summary>What anomaly does Read Committed still allow, and is it usually acceptable?</summary>
Non-repeatable reads — within one transaction, a re-read may return a different value if another transaction committed a change in between. It's usually acceptable for ordinary CRUD because each read sees a consistent committed state. It's NOT acceptable where a transaction must compute something (counts, balances) from a stable view — that needs Repeatable Read.
</details>

<details>
<summary>Why does Serializable cause aborts, and what must the app do?</summary>
When two transactions run that could interfere, the DB serializes one and aborts the other with a serialization failure. The app must catch this and **retry the transaction** — Serializable correctness depends on you retrying. Ignoring the exception means silently losing work.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A chat room shows a live "unread count per user." Two users and a burst of messages mean concurrent transactions update counts. Under Read Committed with a read-then-write pattern, explain the lost-update race and design a correct counter with the minimum isolation.

<details>
<summary>Reference approach</summary>
The naive "read count, add N, write count" in Read Committed is a classic lost update: two readers both read 100, each writes 105, final 105 instead of 110. Fixes: (1) an atomic `UPDATE unread SET count = count + N WHERE ...` (no read-then-write, safe under Read Committed); or (2) Repeatable Read/Serializable with a retry; or (3) optimistic version-check and retry. Prefer the atomic single-statement UPDATE — it avoids the race at the lowest isolation cost. For high-churn presence, push it to Redis counters ([[Redis]]) with the DB as the reconciliation truth.
</details>

## Further Reading
- PostgreSQL docs — *Transaction Isolation* chapter, the authoritative anomaly table.

---
> [!info] Next
> [[Concurrency Control]] · Back to [[Software Architecture Roadmap]]
