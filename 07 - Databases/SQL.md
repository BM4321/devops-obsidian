---
title: "SQL"
type: concept
stage: "4 - Databases"
difficulty: beginner
status: learning
prerequisites:
  - "[[Relational Databases]]"
related:
  - "[[PostgreSQL]]"
  - "[[Query Optimization]]"
tags:
  - concept
---

# SQL

## Definition
SQL (Structured Query Language) is the standard language for defining, querying, and manipulating relational data. It is **declarative**: you say *what* you want, and the DBMS's optimizer decides *how* to get it. Core statements: `SELECT` (read), `INSERT`/`UPDATE`/`DELETE` (write), `JOIN` (combine tables), `GROUP BY` (aggregate), and DDL (`CREATE`/`ALTER`).

## Why It Exists
Before SQL, you had to write imperative code to navigate data, tightly coupling your application to storage internals. SQL lets anyone (or any program) ask a question of the data — "which users sent more than 5 messages today?" — without specifying the access path. The DBMS independently chooses indexes and join strategies. This *data independence* is why relational systems have survived for decades.

## Mental Model
SQL is like **asking the data a question in plain-ish English**, and the database has a **smart tour guide** (optimizer) who picks the fastest route. You never tell it "open file X, read index Y, fetch pages Z." You say "give me the last 20 messages with author names," and the guide chooses index vs. sequential scan and join order.

## How It Works (statement families)

### SELECT — projection & selection
```sql
SELECT username, email FROM users WHERE active = true ORDER BY created_at DESC;
```
`SELECT` chooses columns, `WHERE` filters rows, `ORDER BY` sorts.

### JOIN — combine relations
```sql
-- inner join: only matching rows
SELECT u.username, m.body
FROM messages m
JOIN users u ON u.id = m.user_id
WHERE m.room_id = 5;
```
`LEFT JOIN` keeps all left rows (NULL for non-matching right side).

### GROUP BY / HAVING — aggregate
```sql
SELECT user_id, COUNT(*) AS msg_count
FROM messages
WHERE created_at > now() - interval '1 day'
GROUP BY user_id
HAVING COUNT(*) > 5
ORDER BY msg_count DESC;
```
`GROUP BY` buckets rows; `HAVING` filters groups (after aggregation), `WHERE` filters rows (before).

### INSERT / UPDATE / DELETE
```sql
INSERT INTO users (username, display_name) VALUES ('alice', 'Alice') RETURNING id;

UPDATE users SET display_name = 'Alicia' WHERE id = 1;

DELETE FROM messages WHERE id = 999;
```
`RETURNING` returns the affected row — handy to avoid a follow-up `SELECT`.

## Example (chat "recent messages with authors")
```sql
SELECT u.display_name, m.body, m.created_at
FROM messages m
JOIN users u ON u.id = m.user_id
WHERE m.room_id = :room_id
ORDER BY m.created_at DESC
LIMIT 50;
```
This reads messages newest-first, joining the author's display name. An index on `messages(room_id, created_at)` makes it fast (see [[Indexes]]).

## Code Example (Python with parameterized queries)
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
cur = conn.cursor()

# ALWAYS parameterize to avoid SQL injection.
cur.execute(
    "INSERT INTO messages (room_id, user_id, body) VALUES (%s, %s, %s) RETURNING id",
    (5, 1, "hello world"),
)
msg_id = cur.fetchone()[0]

# Parameterized query + LIMIT for pagination
cur.execute(
    "SELECT u.username, m.body FROM messages m JOIN users u ON u.id = m.user_id "
    "WHERE m.room_id = %s ORDER BY m.created_at DESC LIMIT %s OFFSET %s",
    (5, 50, 0),
)
rows = cur.fetchall()
conn.commit()  # commit the transaction (see Transactions)
```

## Architecture Example
SQL sits between the application and the DB engine. The app emits SQL; the engine optimizes and executes it.

```mermaid
flowchart LR
    App[App] --> Pool[(Conn pool)]
    Pool --> SQL[SQL statement]
    SQL --> Optimizer[Optimizer builds a plan]
    Optimizer --> Exec[Executes index/seq scans]
    Exec --> Result[Rows returned]
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | None (skill, not software) | Free to learn |
| Complexity | Medium | Joins/aggregates take practice |
| Performance | Good | Depends on index/plan quality |
| Expressiveness | High | Declarative questions, ad-hoc |
| Portability | Mostly | Dialects differ (PG, MySQL, SQLite) |
| Safety | High | SQL injection is the one big risk — parameterize |

## Common Mistakes
- **SQL injection** — interpolating values with f-strings instead of `%s` placeholders. Always parameterize.
- `WHERE` vs `HAVING` confusion (filter rows vs. filter groups).
- `SELECT *` where you only need columns — slower over the wire, harder to reason about.
- Missing `LIMIT` on big queries — returns entire tables.
- Putting `COUNT(*)` in a hot loop (one query per row) instead of one grouped query.
- `OR` / `!=` conditions that defeat index use.

## When To Use
- Reading/writing relational data in any app.
- Any time you need joins, aggregation, or transactions.
- Ad-hoc analysis of structured data.

## When NOT To Use
- As a replacement for program logic / full-tabular scans when a NoSQL or cache fits better (see [[NoSQL]], [[Redis]]).
- When the query complexity warrants a dedicated analytics engine at huge scale (warehouse).

## Related Concepts
[[Relational Databases]] · [[PostgreSQL]] · [[Query Optimization]] · [[Indexes]] · [[Transactions]] · [[Migrations]]

## Case Study
Chat history is fetched with the joined query above. Pagination uses `LIMIT/OFFSET` for simplicity or keyset pagination (`WHERE created_at < :cursor`) for performance at scale. The API layer never concatenates user input into SQL — it parameterizes, eliminating injection (see [[Security Fundamentals]]).

## Quiz
<details>
<summary>What is the difference between WHERE and HAVING?</summary>
WHERE filters individual rows before aggregation. HAVING filters groups after aggregation. So "WHERE COUNT(*) > 5" is invalid — that condition belongs in HAVING. Use WHERE for row filters, HAVING for group filters.
</details>

<details>
<summary>Why parameterize queries instead of string-interpolating values?</summary>
Parameterization sends the query structure separately from the values, so user input can never be interpreted as SQL — this eliminates injection attacks. It also lets the DB reuse a cached query plan.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A report needs "top 5 users per room by message count in the last 7 days." Write a single query using a window function, and explain why a row-per-user-per-room `GROUP BY` alone is not enough.

<details>
<summary>Reference approach</summary>
GROUP BY alone gives counts per user per room but not ranking. Use `ROW_NUMBER() OVER (PARTITION BY room_id ORDER BY msg_count DESC)` and keep rank <= 5 in an outer query. Window functions run after grouping and assign a rank within each partition — this is one round-trip and works correctly even when a user is in many rooms.
</details>

## Senior Engineer Challenge (advanced)
> [!challenge] Senior Challenge
> For the "recent messages" query, does `LIMIT/OFFSET` pagination stay fast past page 10? Design a keyset pagination and state the index it needs.

<details>
<summary>Reference approach</summary>
OFFSET re-scans and discards all previous rows each page, so it degrades O(n) with page depth. Keyset pagination uses `WHERE (created_at, id) < (:last_created, :last_id) ORDER BY created_at DESC LIMIT 50` with an index on `(room_id, created_at DESC, id)`. It reads only the window requested — stable, O(log n). The tradeoff: it breaks "jump to page 5" without a row number lookup.
</details>

---
> [!info] Next
> [[PostgreSQL]] · Back to [[Software Architecture Roadmap]]
