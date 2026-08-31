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

## Explain It Yourself
> Without looking at the note, explain: "What is a B-tree index, why does it make lookups O(log n), and why does composite index column order matter?" Then explain why a function applied to a column defeats a plain index.

## Common Wrong Mental Models
- **Wrong:** "An index is a copy of the table."
  **Correct:** An index is a separate, sorted structure (e.g., B-tree) mapping key values to row locations. It's not a copy of the data; it's a lookup structure.
- **Wrong:** "More indexes are always better."
  **Correct:** Each index costs **write overhead** (every insert/update must maintain it) and storage. Add indexes for real query patterns, not speculatively.
- **Wrong:** "An index on a column makes any query on it fast."
  **Correct:** A function applied to the column (`WHERE lower(email)=...`) defeats a plain index — the planner can't match the computed value to stored keys. Use a functional/expression index.
- **Wrong:** "Composite index column order doesn't matter."
  **Correct:** It sorts by the leading column first. It can serve queries on the leading column alone, but not a query filtering only on a trailing column. Put the most selective/commonly-filtered column first.

## Scenarios

### Scenario 1: "A query is slow despite an index on the column"
**Situation:** `WHERE lower(email) = 'a@b.com'` is slow with an index on `email`.

**Reasoning:** The `lower()` function means the planner can't use the plain index — it must compute `lower(email)` for every row.

**What you'd do:** Create a **functional index** `CREATE INDEX ON users (lower(email))`. See the Senior Challenge below.

### Scenario 2: "Writes got slower after adding indexes"
**Situation:** Inserts/updates degrade.

**Reasoning:** Every index must be maintained on each write. Too many indexes, or indexes not serving real queries, add write overhead.

**What you'd do:** Review which indexes are actually used (e.g., `pg_stat_user_indexes`); drop unused ones. Add indexes for measured query patterns, not speculation.

### Scenario 3: "The planner isn't using my index"
**Situation:** `EXPLAIN` shows a seq scan despite an index.

**Reasoning:** The planner may decide a seq scan is cheaper (small table, or the query returns a large fraction of rows), or the index can't serve the predicate (function, leading-column mismatch).

**What you'd do:** Use `EXPLAIN (ANALYZE)` to see the plan and row estimates; check the predicate matches the index; consider a covering index for hot narrow reads.

## Progressive Exercises
1. **Beginner:** Create a table, add an index, and use `EXPLAIN` to see the plan change from seq scan to index scan.
2. **Intermediate:** Create a composite index and test which queries use it (leading column vs trailing column).
3. **Advanced:** Reproduce the `lower(email)` problem and fix it with a functional index.
4. **Engineering:** Design the indexes for a chat app's hot queries (recent messages, user lookup) and justify each, considering write overhead.

## Reasoning Quiz
<details>
<summary>1. Why does a function on a column defeat a plain index?</summary>
The planner can't match the computed value (e.g., lower(email)) to the stored index keys, so it must scan. A functional/expression index on the computed value fixes it.
</details>

<details>
<summary>2. Why does composite index column order matter?</summary>
The index sorts by the leading column first. It serves queries on the leading column alone, but not queries filtering only on a trailing column. Put the most selective/commonly-filtered column first.
</details>

<details>
<summary>3. What's the cost of adding an index, and when is it not worth it?</summary>
Write overhead (every insert/update maintains it) and storage. Not worth it for speculative indexes, tiny tables, or write-heavy paths where the index isn't serving a real read pattern.
</details>

<details>
<summary>4. Why might the planner ignore an index and do a seq scan?</summary>
If the table is small, or the query returns a large fraction of rows (index would be slower than scanning), or the predicate can't use the index. Use EXPLAIN to see the actual decision.
</details>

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
