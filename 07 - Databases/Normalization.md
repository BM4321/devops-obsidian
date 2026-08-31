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

## Explain It Yourself
> Without looking at the note, explain: "What is normalization, what anomalies does it prevent, and what is its actual cost?" Then explain why storing `username` in `messages` is a denormalization anti-pattern.

## Common Wrong Mental Models
- **Wrong:** "Normalization is about making the schema 'correct' in the abstract."
  **Correct:** It's about **preventing update/insertion/deletion anomalies** — ensuring each fact is stored once so you never update the same fact in two places. It's a correctness tool, not a style preference.
- **Wrong:** "Normalization is free."
  **Correct:** Its cost is **joins** — reconstructing a normalized view requires joining tables, adding read-time CPU and planning. You pay read cost to buy write correctness.
- **Wrong:** "Denormalization is always wrong."
  **Correct:** Denormalization is a deliberate tradeoff for read performance, done *after* you understand the consistency cost. It's a decision, not a mistake — but it must be justified.
- **Wrong:** "More normalization is always better."
  **Correct:** Over-normalization can make reads painfully slow. Normalize for correctness, then denormalize deliberately where measured read patterns demand it.

## Scenarios

### Scenario 1: "Renaming a user requires updating thousands of rows"
**Situation:** `username` is stored in every message; a rename is a mass update.

**Reasoning:** This is a denormalization anti-pattern — the fact is duplicated, causing update anomalies.

**What you'd do:** Store `username` only in `users`; reference `user_id` in `messages` and join. One UPDATE fixes all history. See the Case Study above.

### Scenario 2: "A query needs many joins and is slow"
**Situation:** A heavily normalized schema makes a hot read slow.

**Reasoning:** Normalization costs joins. For a hot, read-heavy path, denormalization may be justified.

**What you'd do:** Measure first. If the join is the bottleneck, consider a denormalized read model (or a covering index / materialized view) — deliberately, with the consistency tradeoff understood.

### Scenario 3: "I can't store a fact without a parent row"
**Situation:** An insertion anomaly — you can't record something because a required parent doesn't exist.

**Reasoning:** This is a normalization problem (the schema forces a dependency).

**What you'd do:** Re-examine the schema; the fact may belong in its own table or the dependency may be wrong.

## Progressive Exercises
1. **Beginner:** Take a denormalized table (username in messages) and normalize it; observe the join needed to reconstruct.
2. **Intermediate:** Identify update/insertion/deletion anomalies in a given schema and fix them.
3. **Advanced:** Deliberately denormalize a hot read path and measure the read speedup vs the write/consistency cost.
4. **Engineering:** Design the schema for a chat app (users, messages, rooms) normalized for correctness, and decide where (if anywhere) denormalization is justified.

## Reasoning Quiz
<details>
<summary>1. What anomalies does normalization prevent?</summary>
Update anomalies (change a fact once), insertion anomalies (can't store a fact without a parent), and deletion anomalies (deleting a parent deletes child facts). 3NF removes transitive dependencies so you never update the same fact in two places.
</details>

<details>
<summary>2. What is the actual cost of normalization?</summary>
Joins — reconstructing a normalized view requires joining tables, adding read-time CPU and planning. You pay read cost to buy write correctness.
</details>

<details>
<summary>3. Why is storing username in every message an anti-pattern?</summary>
It duplicates the fact, so a rename becomes a mass update and a failure risk. Store it once in users and reference user_id, joining when needed.
</details>

<details>
<summary>4. When is denormalization justified?</summary>
When a measured, hot read path is bottlenecked by joins and you accept the consistency cost (bounded staleness, more complex writes). It's a deliberate tradeoff, not a default.
</details>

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
