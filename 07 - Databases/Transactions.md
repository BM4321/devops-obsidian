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

## Explain It Yourself
> Without looking at the note, explain: "What does ACID stand for, and why is a transaction 'all-or-nothing'?" Then explain why a transaction alone does NOT prevent two users from reading the same row.

## Common Wrong Mental Models
- **Wrong:** "A transaction prevents race conditions between readers."
  **Correct:** Transactions guarantee **atomicity** (all-or-nothing), not **isolation** (how one transaction's changes appear to another). Isolation is a separate concern governed by isolation levels ([[Isolation Levels]]).
- **Wrong:** "If I never COMMIT, the transaction just sits there harmlessly."
  **Correct:** An open transaction holds its locks and MVCC versions indefinitely, blocking other transactions and growing bloat. Always COMMIT or ROLLBACK (in a `finally`/context manager).
- **Wrong:** "A transaction spans multiple databases/services."
  **Correct:** A local DB transaction is scoped to one database. Cross-database/service operations need distributed transactions or patterns like sagas/outbox — with real tradeoffs.
- **Wrong:** "Transactions are only about the database."
  **Correct:** They're about *consistency of state* under concurrency and failure — the same concern that drives idempotency and distributed patterns.

## Scenarios

### Scenario 1: "A partial write happened"
**Situation:** A message was inserted but the cursor update failed, leaving inconsistent state.

**Reasoning:** The two operations weren't in one transaction, or the transaction wasn't committed atomically.

**What you'd do:** Wrap both in a single transaction; COMMIT only if both succeed, ROLLBACK otherwise. This is the atomicity guarantee.

### Scenario 2: "A transaction is stuck and blocking others"
**Situation:** Other queries hang.

**Reasoning:** A long-open transaction holds locks/MVCC versions.

**What you'd do:** Find and close it (COMMIT/ROLLBACK); keep transactions short; set a statement/transaction timeout. See [[Concurrency Control]].

### Scenario 3: "I need to update two different databases atomically"
**Situation:** A transfer spans two DBs.

**Reasoning:** A local transaction can't span them. Use a distributed pattern (saga, outbox, two-phase commit) with explicit tradeoffs.

**What you'd do:** See the Senior Challenge below — this is a distributed-systems design problem, not a single-transaction one.

## Progressive Exercises
1. **Beginner:** Open a transaction, insert, and ROLLBACK; observe the row is gone.
2. **Intermediate:** Simulate a partial write (insert + failing update) and verify the transaction rolls back atomically.
3. **Advanced:** Reproduce a blocking transaction (open, don't commit) and observe other queries waiting; then close it.
4. **Engineering:** Design the transaction boundaries for a chat app's "send message + update cursor" and justify the atomicity/isolation choices.

## Reasoning Quiz
<details>
<summary>1. What does a transaction guarantee, and what does it NOT guarantee?</summary>
It guarantees atomicity (all-or-nothing) and durability (once committed). It does NOT by itself guarantee isolation between concurrent transactions — that's governed by isolation levels.
</details>

<details>
<summary>2. Why is an uncommitted transaction dangerous?</summary>
It holds locks and MVCC versions indefinitely, blocking other transactions and growing bloat, until it times out or aborts. Always close it.
</details>

<details>
<summary>3. Can a single local transaction span two databases? Why not?</summary>
No — a local transaction is scoped to one database. Cross-database operations need distributed patterns (saga, outbox, 2PC) with real tradeoffs.
</details>

<details>
<summary>4. Why does 'send message + update cursor' belong in one transaction?</summary>
So the two writes are atomic — either both happen or neither. Otherwise a crash mid-way leaves inconsistent state (message without cursor update, or vice versa).
</details>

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
