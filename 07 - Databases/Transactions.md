---
title: "Transactions"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Relational Databases]]"
  - "[[SQL]]"
related:
  - "[[ACID]]"
  - "[[Isolation Levels]]"
  - "[[Concurrency Control]]"
  - "[[PostgreSQL]]"
tags:
  - concept
---

# Transactions

## Definition
A transaction is a **unit of work that either happens entirely or not at all**. In SQL you start with `BEGIN`, do operations, then end with `COMMIT` (make durable) or `ROLLBACK` (discard everything). Transactions bundle multiple statements so the database treats them as one atomic, all-or-nothing operation.

## Why It Exists
Real applications rarely do one write in isolation. Sending a chat message touches several rows: insert the message, update a cursor, update an unread count. If the server crashes mid-way, you must not be left with "message exists but cursor was never advanced." Transactions give you a **commit point**: either all of it is applied or none of it. Without transactions, crashes and concurrent writers produce half-finished, inconsistent state that is extremely hard to repair.

## Mental Model
A transaction is like **depositing a check and withdrawing cash at an ATM in one step** — you would never want the "deposit" to succeed and the "withdraw" to fail, or vice versa. The machine (DB) guarantees both happen together, or neither. `COMMIT` is "make it permanent"; `ROLLBACK` is "pretend it never happened."

## How It Works
- `BEGIN` (or `START TRANSACTION`) opens a transaction.
- Statements run against a snapshot; changes are not visible to others yet (isolation).
- `COMMIT` makes the changes durable and visible atomically.
- `ROLLBACK` undoes all statements in the transaction.

```mermaid
sequenceDiagram
    participant C as Client
    participant DB as Database
    C->>DB: BEGIN
    C->>DB: UPDATE balance SET v = v - 10 WHERE id=1
    C->>DB: UPDATE balance SET v = v + 10 WHERE id=2
    C->>DB: COMMIT   (or ROLLBACK)
    Note over DB: On COMMIT: all durable, visible at once.
    Note over DB: On ROLLBACK: both updates discarded.
```

## Example
```sql
BEGIN;
UPDATE accounts SET balance = balance - 10 WHERE id = 1;
UPDATE accounts SET balance = balance + 10 WHERE id = 2;
COMMIT;
```
If the second update fails, `ROLLBACK` restores account 1 to its original balance — the transfer never happens partially.

## Code Example (Python)
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
cur = conn.cursor()
try:
    conn.autocommit = False
    cur.execute("UPDATE accounts SET balance = balance - 10 WHERE id = %s", (1,))
    cur.execute("UPDATE accounts SET balance = balance + 10 WHERE id = %s", (2,))
    conn.commit()                 # make it permanent
except Exception:
    conn.rollback()               # undo everything, safe
    raise
```

## Architecture Example
In a chat app, "deliver a message" is a transaction across rows: insert the message, update the room's last-message pointer, and bump unread counts — all or nothing. PostgreSQL guarantees this with WAL ([[PostgreSQL]]) and ACID ([[ACID]]).

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | None (built-in) | Free to use |
| Performance | Holds locks/versions | Long transactions increase contention |
| Complexity | Medium | Must manage BEGIN/COMMIT/ROLLBACK boundaries |
| Reliability | High | The reason data isn't corrupted |
| Scalability | Can bottleneck | Long-lived locks reduce concurrency |

Long-running transactions are harmful: they hold locks/versions and can bloat MVCC. Keep transactions short.

## Common Mistakes
- **Forgetting COMMIT** — the transaction stays open, holding locks and blocking others.
- **Committing too often** (one autocommit per statement) — loses atomicity across multi-step work.
- **Long transactions** holding locks while doing slow work (e.g., a network call inside the transaction).
- Not handling exceptions → a failed statement leaves the transaction in an aborted state, and subsequent statements fail until ROLLBACK.
- Believing a transaction magically fixes **all** concurrency issues — it guarantees atomicity, not isolation (see [[Isolation Levels]]).

## When To Use
- Any multi-row update that must be all-or-nothing.
- Financial, messaging, booking — anything where partial success is data corruption.
- Combinations of insert/update/delete that must be consistent.

## When NOT To Use
- Read-only reporting queries (no need for a write transaction).
- Long-running batch over huge data that would hold locks too long (use smaller batches).
- Where you need to relax atomicity deliberately (rare; usually a mistake).

## Related Concepts
[[ACID]] · [[Isolation Levels]] · [[Concurrency Control]] · [[PostgreSQL]] · [[SQL]]

## Case Study
A chat "send" is one transaction: insert the message row and update the recipient's last-read cursor. If the insert succeeds but the cursor update fails, the whole thing rolls back — no inconsistent state. In production, this protects against partial writes when the DB or app crashes mid-request.

## Quiz
<details>
<summary>What happens if you never call COMMIT or ROLLBACK?</summary>
The transaction stays open and holds its locks and MVCC versions indefinitely, blocking other transactions and growing bloat. Eventually it may time out and abort. Always close the transaction: COMMIT or ROLLBACK, in a `finally`/context manager if possible.
</details>

<details>
<summary>Does a transaction prevent two users from both reading the same row? </summary>
No. Transactions guarantee atomicity (all-or-nothing), not isolation (how one transaction's changes appear to another). Isolation is a separate concern governed by isolation levels ([[Isolation Levels]]). Transactions alone don't stop race conditions.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You need to deduct from account A and credit account B, but they might be in different databases or services. A single local DB transaction can't span them. Design how to make the distributed transfer safe, and name the tradeoff.

<details>
<summary>Reference approach</summary>
A single DB transaction can't span separate stores; you need distributed coordination. Options: (1) two-phase commit (2PC) via a coordinator — guarantees atomicity but is slow and needs a coordinator failure recovery; (2) an outbox pattern + idempotent consumers with a compensating rollback (saga) — eventually consistent, no global lock, but only eventually consistent and requires compensating steps on failure. The tradeoff: strong atomicity (2PC, lower availability, complexity) vs. eventual consistency (saga, higher availability, more code). Choose based on whether the failure window of a saga is acceptable (see [[Distributed Systems Fundamentals]], [[Message Queues]]).
</details>

---
> [!info] Next
> [[ACID]] · Back to [[Software Architecture Roadmap]]
