---
title: "Indexes"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Relational Databases]]"
  - "[[SQL]]"
  - "[[PostgreSQL]]"
related:
  - "[[Query Optimization]]"
  - "[[Schema Design]]"
  - "[[Caching]]"
tags:
  - concept
---

# Indexes

## Definition
An index is an auxiliary data structure that lets the database find rows for a query **without scanning the whole table**. PostgreSQL's default index is a **B-tree** that keeps keys sorted for fast lookups, range scans, and ordered output. Indexes speed up reads and slow down writes and cost disk space.

## Why It Exists
Without an index, answering "messages in room 5 after noon" means reading every row and testing it — a **sequential scan** O(n). For large tables that is unbearably slow. An index gives O(log n) lookup by organizing keys in a balanced tree. This is the single biggest lever for making a relational database fast, and most "slow query" problems are really "missing or bad index" problems.

## Mental Model
An index is the **table of contents** of a book. Without one, you read every page to find a topic (sequential scan). With one, you jump to the section by sorted order. A B-tree is like a filing cabinet with alphabetized tabs: you binary-search the tabs to find a range quickly. But every time you insert a page, you must re-file the tab — that's the write cost.

## How It Works (B-tree)
- A B-tree keeps keys in sorted order in pages, branching to keep depth ~log n.
- Lookup, range scan (`WHERE col > x AND col < y`), and `ORDER BY col` all use the tree's sorted order.
- Each index entry points to a table row (via a heap TID in PG).
- **Multicolumn indexes** sort by the first column, then the second — so they help only when the leading column is constrained.

```mermaid
flowchart TB
    Root[B-tree root ~page 100]
    Root --> I1[Internal page]
    Root --> I2[Internal page]
    I1 --> L1[Leaf: keys sorted + row pointers]
    I1 --> L2[Leaf]
    I2 --> L3[Leaf]
    I2 --> L4[Leaf]
    L1 --> Table[(Heap: actual rows)]
```
The tree narrows lookup to a leaf, then the row pointer fetches the data.

### Covering index
If the index stores the columns the query needs, the DB can answer **entirely from the index** without touching the table (an *index-only scan*). This is a big win: no heap fetch.

```sql
CREATE INDEX ON messages (room_id, created_at DESC) INCLUDE (user_id);
-- query selecting only room_id, created_at, user_id can be answered from index alone
```

## Example
The chat "recent messages in a room" query:
```sql
SELECT body FROM messages WHERE room_id = 5 ORDER BY created_at DESC LIMIT 50;
```
Without an index: scan all messages. With `(room_id, created_at DESC)`: the B-tree directly finds room 5's rows already sorted by time — fast.

## Code Example (creating and using an index)
```sql
CREATE INDEX idx_messages_room_created
  ON messages (room_id, created_at DESC);
```
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
cur = conn.cursor()
# Confirm the planner uses the index
cur.execute("EXPLAIN SELECT * FROM messages WHERE room_id=%s ORDER BY created_at DESC LIMIT 50", (5,))
for row in cur.fetchall():
    print(row)
# Look for 'Index Scan using idx_messages_room_created'
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Read performance | **Huge win** | O(log n) vs O(n) |
| Write performance | Slower | Each INSERT/UPDATE/DELETE must maintain every index |
| Storage | Costs disk/RAM | Each index is extra data + cache pressure |
| Planner | Needs stats | Wrong/missing index = slow query |
| Build time | Cost on big tables | Creating an index on 200M rows is heavy |

Every index is a **write-tax + storage cost** you pay for a **read benefit**. Unused indexes are pure waste.

## Common Mistakes
- Indexing a column that is never filtered — the write-tax with no benefit.
- **Indexing low-selectivity columns** (e.g., a `gender` column) — the tree still must read most rows; a scan can be faster. 
- **Composite index column order** — putting the wrong column first means the index can't be used for the actual filter.
- Indexing `status` when queries are mostly `status = 'active'` and 99% of rows are active (bad selectivity).
- Adding an index per query instead of designing for the dominant access path (index bloat).
- Forgetting that **expression/partial indexes** exist for exact needs (e.g., index `lower(email)`).

## When To Use
- On every **foreign key** (joins are index lookups).
- On columns used in `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN`, `UNIQUE`.
- A covering index for hot, narrow, read-heavy queries.

## When NOT To Use
- Low-selectivity columns where a scan is cheaper.
- Hot-write tables where write cost dominates (indexes are an overhead you didn't need).
- Small tables — the optimizer may rightly prefer a scan; the index is dead weight.
- When the query's predicate is a function of the column (use a functional index, or it won't apply).

## Related Concepts
[[Query Optimization]] · [[PostgreSQL]] · [[Schema Design]] · [[SQL]] · [[Caching]]

## Case Study
The chat app indexes `messages(room_id, created_at DESC)` so loading a room's history is a targeted range scan, and `room_members(room_id, user_id)` as the composite PK so "who's in a room" is immediate. The **covering index** avoids a heap fetch on the hot "recent messages with author IDs" path.

## Quiz
<details>
<summary>Why does every index slow down writes?</summary>
Each write must maintain the index: on insert, add the key to the tree; on update/delete, adjust it. More indexes = more per-write work and more memory for buffers. It's a permanent tax on every mutation in exchange for read speed.
</details>

<details>
<summary>Why does composite index column order matter?</summary>
A composite index sorts by the leading column first, then the next. It can serve queries using the leading column alone, but not a query that only filters on a trailing column. Put the most selective / most-commonly-filtered column first so the index is usable.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A query `WHERE lower(email) = 'a@b.com'` is slow despite an index on `email`. Explain why and fix it. Then discuss when a covering index is worth it.

<details>
<summary>Reference approach</summary>
The predicate applies a function (`lower()`) to the column, so a plain index on `email` is useless — the planner can't match the computed value to stored keys. Fix: a **functional/expression index** `CREATE INDEX ON users (lower(email))`. Covering indexes are worth it for hot, narrow, read-only queries where eliminating the table fetch matters and write volume is low enough that the extra INCLUDE columns don't hurt. Measure before adding.
</details>

## Further Reading
- PostgreSQL docs — *Indexes* chapter. 
- Use `EXPLAIN (ANALYZE)` to see whether the planner actually uses your index.

---
> [!info] Next
> [[Transactions]] · Back to [[Software Architecture Roadmap]]
