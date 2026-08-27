---
title: "Query Optimization"
type: concept
stage: "4 - Databases"
difficulty: advanced
status: learning
prerequisites:
  - "[[SQL]]"
  - "[[Indexes]]"
  - "[[PostgreSQL]]"
related:
  - "[[Indexes]]"
  - "[[Schema Design]]"
  - "[[PostgreSQL]]"
  - "[[Caching]]"
tags:
  - concept
---

# Query Optimization

## Definition
Query optimization is the process of making slow SQL fast: using `EXPLAIN` to read the query plan, aligning indexes with predicates and joins, and rewriting queries so the planner picks an efficient strategy. The DBMS's **planner/optimizer** chooses a plan (index vs. sequential scan, join order, join method) from cost estimates; your job is to give it good statistics, useful indexes, and queries it can optimize.

## Why It Exists
A relational DB is declarative: it can execute a query many ways. Without the optimizer, you'd hand-pick access paths. The optimizer picks a plan from cost estimates, but its estimates depend on **statistics** and **indexes** you maintain. When a query is slow, it's usually one of: a missing index, stale statistics, a query shape the optimizer can't handle, or an inefficient join. Reading the plan turns "it's slow" into a specific fix.

## Mental Model
The query is a **map**; the optimizer is a **GPS** that picks the fastest route based on a traffic report (statistics). If the traffic report is stale (stale statistics) or the roads are missing (no index), it picks a terrible route. `EXPLAIN` shows you the route it chose. Your job is to keep the map accurate (ANALYZE) and build the roads (indexes) it needs — not to hand it a detour.

## How It Works

### Read the plan
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT m.body
FROM messages m
WHERE m.room_id = 5
ORDER BY m.created_at DESC
LIMIT 50;
```
Look for:
- **Scan type:** `Index Scan` (good) vs `Seq Scan` (reads whole table — fine for small tables, bad for big).
- **Join type:** `Nested Loop`, `Hash Join`, `Merge Join` — choose the one matching the data and index.
- **Rows estimate vs actual** — big discrepancy = stale stats.
- **`Index Only Scan`** — the index alone answers the query (covering index, fastest).

### Common fixes
1. **Missing index** on the filtered/joined column (see [[Indexes]]).
2. **Stale statistics** → run `ANALYZE` so the planner estimates correctly.
3. **Non-sargable predicate** — a function on the column defeats the index.
4. **Wrong join** — force or rewrite so a Hash/Nested loop fits.

## Example — slow to fast
```sql
-- SLOW: seq scan over 200M rows
SELECT * FROM messages WHERE room_id = 5 ORDER BY created_at DESC LIMIT 50;
```
```sql
-- FAST: create an index on the predicate + sort
CREATE INDEX ON messages (room_id, created_at DESC);
```
Now `EXPLAIN` shows an `Index Scan` on `room_id` returning sorted rows with `LIMIT` stopping early.

## Code Example (Python driving optimization)
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
cur = conn.cursor()

cur.execute("EXPLAIN (ANALYZE, BUFFERS) SELECT body FROM messages WHERE room_id=%s ORDER BY created_at DESC LIMIT 50", (5,))
for row in cur.fetchall():
    print(row[0])

# If you see 'Seq Scan' and table is huge, add:
# CREATE INDEX ON messages (room_id, created_at DESC);
```

## CTEs and joins
- **CTEs (`WITH`)** can be inlined or materialized; in PG 12+ they're usually inlined. A CTE used once is often just readability — check the plan.
- **Join ordering** matters; the optimizer reorders based on stats. Missing stats → poor join order.

```sql
WITH recent AS (
  SELECT id, user_id, body, created_at
  FROM messages
  WHERE room_id = 5
  ORDER BY created_at DESC
  LIMIT 50
)
SELECT u.display_name, r.body
FROM recent r JOIN users u ON u.id = r.user_id;
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Indexes + tuning, no hardware |
| Complexity | Medium | Needs EXPLAIN fluency |
| Performance | Very high impact | Often 100x–10000x on hot paths |
| Scalability | Enables scale | Without it, scaling = throwing hardware |
| Reliability | Low risk | Indexes need careful maintenance |

## Common Mistakes
- Adding indexes blindly without `EXPLAIN` → write-tax with no benefit.
- `SELECT *` pulling unnecessary columns (can force heap scans).
- **Function on a column** (`WHERE lower(email)=...`) defeating the index → use functional index.
- Ignoring **stale statistics** — a plan is only as good as its estimate.
- Optimizing a query that runs once in a batch, ignoring the hot 1%.
- Premature index churn — adding and dropping indexes chasing noise.

## When To Use
- Any query measured (not guessed) to be slow.
- Hot read paths, joins, aggregations over large tables.
- Before throwing hardware or a cache at a problem.

## When NOT To Use
- Micro-optimizing cold, rare queries.
- When a **cache** ([[Caching]]) is the right fix for a repeated hot read rather than an index.
- When the real bottleneck is schema shape — fix the schema first ([[Schema Design]]).

## Related Concepts
[[Indexes]] · [[SQL]] · [[PostgreSQL]] · [[Schema Design]] · [[Caching]]

## Case Study
The chat "recent messages" query was slow because it did a sequential scan. Adding `(room_id, created_at DESC)` and confirming with `EXPLAIN ANALYZE` turned it into an index-only range scan. Later, when per-room history became hot, a Redis cache absorbed most reads and only the cache-miss path hit PostgreSQL.

## Quiz
<details>
<summary>What does a 'Seq Scan' vs 'Index Scan' tell you?</summary>
A sequential scan reads the whole table row-by-row — O(n), fine for small tables, catastrophic for large ones. An index scan uses the B-tree to target rows by predicate, O(log n). If you see a Seq Scan on a big table for a selective predicate, you likely need an index.
</details>

<details>
<summary>Why do stale statistics cause slow queries?</summary>
The optimizer chooses the plan from *estimated* row counts. If statistics are stale, it may guess "this filter matches 1 row → use a nested loop + index" when actually it matches a million rows → the plan is wrong and slow. `ANALYZE` refreshes statistics.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A dashboard query joins 5 tables and takes 40s. Explain your step-by-step debugging order and when you'd stop and instead cache the result.

<details>
<summary>Reference approach</summary>
(1) Run `EXPLAIN ANALYZE` to see the actual plan and where time goes. (2) Find the biggest estimated-vs-actual discrepancy and refresh statistics/ANALYZE. (3) Add indexes on the join/filter predicates identified as Seq Scans on large tables. (4) If the data is read-only/rarely-changing, materialize the result or cache it ([[Caching]]) instead of re-running an expensive query each time. Stop optimizing when (a) the plan is already optimal and the cost is inherent data volume, or (b) the query is a repeated hot path where caching gives 1000x for free. Don't micro-optimize a 40s batch query someone runs twice a day — cache or accept it.
</details>

## Further Reading
- PostgreSQL docs — *EXPLAIN* and *Performance Tips*.
- *Understanding EXPLAIN* by Bertens & van Hees — the canonical practical guide.

---
> [!info] Next
> [[Migrations]] · Back to [[Software Architecture Roadmap]]
