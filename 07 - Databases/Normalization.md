---
title: "Normalization"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Relational Databases]]"
  - "[[Schema Design]]"
related:
  - "[[Schema Design]]"
  - "[[SQL]]"
tags:
  - concept
---

# Normalization

## Definition
Normalization is the process of structuring tables to **eliminate redundant data and update anomalies** by applying a series of normal forms. 1NF, 2NF, and 3NF are the practical baseline. The goal is that each fact is stored exactly once, so there is no possibility of the same fact disagreeing with itself in two rows.

## Why It Exists
If the same fact lives in many rows, it **can diverge** — a user's phone number stored in 100 order rows becomes 100 places to update and 99 chances to be wrong. Normalization removes that by ensuring a fact exists in exactly one place; anything derived is looked up with a join. This is not about elegance — it is about **guaranteeing consistency** and avoiding update/insert/delete anomalies.

## Mental Model
Think of normalization as **de-duplicating your filing system**. Instead of writing "Alice's email" on every one of her 500 files, you create one "Alice" card and refer to it everywhere by ID. If Alice changes her email, you update one card. The cost: to read a file you sometimes have to cross-reference two cards (a join). Normalization trades *lookup simplicity* for *consistency*.

## How It Works

### 1NF — Atomic values, no repeating groups
Each column holds a single value; no lists or arrays in one cell.

```sql
-- Violates 1NF: one cell holds a list
SELECT * FROM users;
-- id | name | phone_numbers
-- 1  | Ali  | 555-0000,555-1111   <- BAD
```
Fix: split into a `user_phones` table with one row per phone.

### 2NF — 1NF + no partial dependency on a composite key
Non-key columns must depend on the **entire** composite key, not part of it.

```sql
-- composite PK (room_id, user_id); role depends on BOTH, fine.
-- but "room_owner" depends only on room_id -> violates 2NF
```
Fix: move room-level facts into `rooms`.

### 3NF — 2NF + no transitive dependency (non-key → non-key)
Non-key columns must not depend on other non-key columns.

```sql
-- user_id -> department_id -> department_name  (transitive)
```
Fix: move `department_name` into a `departments` table.

## Example (start denormalized → 3NF)
```sql
-- BAD: everything in one table
CREATE TABLE message_log (
  id, user_id, username, email, room_id, room_name, body, created_at
);
-- username/email depend on user_id (2NF), room_name on room_id -> violations
```
```sql
-- GOOD (3NF)
CREATE TABLE users     (id, username, email);
CREATE TABLE rooms     (id, name);
CREATE TABLE messages  (id, user_id FK, room_id FK, body, created_at);
```
Reconstruct the denormalized view with a JOIN.

## Code Example (reconstructing a normalized view)
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
cur = conn.cursor()
# The normalized tables, joined to give a denormalized result.
cur.execute("""
    SELECT u.username, r.name, m.body
    FROM messages m
    JOIN users u ON u.id = m.user_id
    JOIN rooms r ON r.id = m.room_id
    WHERE m.id = %s
""", (1,))
print(cur.fetchone())
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Free (design discipline) | No software cost; joins are the cost |
| Complexity | More tables, more joins | Joins cost CPU + time at scale |
| Performance | Good, but joins add cost | Hot read paths may need denormalization |
| Consistency | **High** (the whole point) | Single source of truth, no divergence |
| Update/insert cost | Lower | One place to update per fact |
| Read cost | Higher | Must join to reconstruct |

## Common Mistakes
- **Over-normalizing** to 4NF/5NF where the theoretical purity buys nothing but joins.
- **Denormalizing early** before measuring a real bottleneck.
- Believing normalization "always hurts performance" — wrong; a normalized schema often *helps* because it reduces write overhead and index bloat.
- Storing a fact in two places "just in case" — that is how data diverges.

## When To Use
- Default for relational schemas: normalize to 3NF first.
- Whenever correctness/consistency matters more than shaving a join.
- Multi-tenant, shared, editable data.

## When NOT To Use (denormalize deliberately)
- Extremely hot read paths measured to be the bottleneck — cache the joined result (see [[Caching]]).
- Read-mostly data where writes are rare and consistency risk is low (e.g., product catalog snapshots).
- When the join cost at scale outweighs the value of single-sourcing — but prove it first.

## Related Concepts
[[Schema Design]] · [[Relational Databases]] · [[SQL]] · [[Caching]] · [[Indexes]]

## Case Study
The chat app stores `username` only in `users`, never in `messages`. When Alice renames, one UPDATE fixes all history. If we'd denormalized her name into every message, a rename would be a mass update and a failure risk. Messages reference `user_id` and join — slightly more work at read, guaranteed consistency.

## Quiz
<details>
<summary>What anomaly does 3NF directly prevent?</summary>
It prevents update anomalies (change a fact once), insertion anomalies (can't store a fact without a parent row), and deletion anomalies (deleting a parent deletes child facts). Specifically 3NF removes transitive dependencies where one non-key column depends on another, so you never update the same fact in two places.
</details>

<details>
<summary>What is the actual cost of normalization?</summary>
Joins. To reconstruct a normalized view you must join tables. This adds read-time CPU and planning. The benefit is write-side correctness and single-source consistency. You pay read cost to buy write correctness.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat shows "unread count per room" on every screen. Computing it by a `COUNT(*)` join per request is slow. Propose a normalization-aware design and a denormalization that is *safe* and discuss invalidation.

<details>
<summary>Reference approach</summary>
Normalized truth: an `unread_messages(user_id, room_id, last_read_id)` table. Denormalize a *cached aggregate* `unread_count` on that table or in Redis, but treat it as a cache, not truth. Update it transactionally with message insert, or recompute on read miss. The danger: the denormalized count can drift from the normalized truth. Safe denormalization = keep the canonical source (the read cursor) and derive the count, or recompute it asynchronously and reconcile. Never let the denormalized value be the only copy (see [[Caching]]).
</details>

## Further Reading
- *Database Design for Mere Mortals* — normalization chapter, the clearest practical explanation.

---
> [!info] Next
> [[Indexes]] · Back to [[Software Architecture Roadmap]]
