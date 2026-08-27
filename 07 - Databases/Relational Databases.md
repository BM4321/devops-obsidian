---
title: "Relational Databases"
type: concept
stage: "4 - Databases"
difficulty: beginner
status: learning
prerequisites:
  - "[[Database Fundamentals]]"
related:
  - "[[SQL]]"
  - "[[PostgreSQL]]"
  - "[[Normalization]]"
  - "[[Schema Design]]"
tags:
  - concept
---

# Relational Databases

## Definition
A relational database stores data in **tables** (relations), each a set of **rows** sharing the same **columns**. Tables are linked by **keys** — a primary key uniquely identifies a row, a foreign key references a row in another table. The relational model is based on **set theory and predicate logic**: queries treat tables as relations and combine them with joins.

## Why It Exists
Pre-relational models (flat files, hierarchical trees) forced developers to hard-code how data was physically linked. If the link changed, you rewrote code. The relational model separates **what** the data is from **how** it is stored or accessed. You declare relationships with keys, and the DBMS figures out the fastest way to resolve them. This made data **independent of the application**, giving us ad-hoc queries, integrity, and maintainability at a scale that flat files could not reach.

## Mental Model
A table is a **spreadsheet**, but with discipline: every row is a record, every column a single fact, and no two rows are identical (primary key). Tables are linked like **cross-referenced filing cabinets** — a `message` row holds a pointer to its `room` and `user`. You never copy the whole room name into every message; you reference the room by ID and **join** when you need the name.

## How It Works
- **Relations & schemas:** A schema is the set of tables, columns, and constraints describing the shape of the data. A table is a relation: a set of tuples (rows) over a fixed set of attributes (columns).
- **Keys:**
  - **Primary key (PK):** uniquely identifies a row; not null, unique.
  - **Foreign key (FK):** a column that references a PK in another table, enforcing referential integrity.
  - **Candidate/surrogate keys:** natural (business) vs. synthetic (auto-increment/UUID).
- **Relational algebra / SQL:** SELECT (projection), FROM/JOIN (product + restriction), WHERE (selection), GROUP BY (aggregation). This gives us a powerful, composable query language ([[SQL]]).
- **Integrity rules:** PK uniqueness, FK referential integrity (e.g., `ON DELETE CASCADE`), NOT NULL, CHECK constraints.

```mermaid
erDiagram
    USERS ||--o{ MESSAGES : "author"
    ROOMS ||--o{ MESSAGES : "contains"
    USERS {
        int id PK
        varchar username
    }
    ROOMS {
        int id PK
        varchar name
    }
    MESSAGES {
        int id PK
        int user_id FK
        int room_id FK
        text body
        timestamp created_at
    }
```

## Example
A `user` writes many `message`s in a `room`. The relational design separates these entities so each fact is stored once, not duplicated.

## Code Example
```sql
-- A room, its users, and recent messages joined together
SELECT u.username, m.body, m.created_at
FROM messages m
JOIN users u ON u.id = m.user_id
JOIN rooms r ON r.id = m.room_id
WHERE r.name = 'general'
ORDER BY m.created_at DESC
LIMIT 20;
```
```python
import psycopg2
conn = psycopg2.connect("dbname=chat host=localhost user=app")
cur = conn.cursor()
cur.execute("""
    SELECT u.username, m.body
    FROM messages m JOIN users u ON u.id = m.user_id
    WHERE m.room_id = %s ORDER BY m.created_at DESC LIMIT 20
""", (5,))
for name, body in cur.fetchall():
    print(name, body)
```

## Architecture Example
A relational DB is the **system of record** for business entities. Services read/write it via SQL, and it provides the integrity and transaction guarantees applications lean on.

```mermaid
flowchart LR
    S1[Order Service] --> DB[(Relational DB)]
    S2[User Service] --> DB
    S3[Reporting] --> DB
    DB --> Replica[(Read replica)]
    Replica --> Analytics[Analytics]
```
Multiple services share one source of truth; read replicas absorb analytics load.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low–medium | Standard hardware, mature tooling |
| Complexity | Medium | Schema and joins are a skill to master |
| Performance | Good | Tuned indexes; scale-out is hard |
| Scalability | Vertical then sharded | Horizontal sharding adds a lot of complexity |
| Reliability | High | ACID, WAL, replication |
| Flexibility | Rigid schema | Schema changes require migrations |
| Consistency | Strong | ACID is the reason to choose relational |

## Common Mistakes
- Putting a full entity in a single flat column (unnormalized) and storing comma-separated values instead of a relation.
- Forgetting foreign keys → orphaned rows and corrupt references.
- Using an auto-increment PK everywhere without thinking about collision/merge and exposure (see UUID vs integer).
- Naming columns inconsistently, making joins confusing.
- Over-joining to retrieve one row (normalization without reconsideration).

## When To Use
- Data has clear structure and relationships (users, orders, messages).
- You need consistency, joins, transactions, or ad-hoc reporting.
- Multi-user concurrent updates to shared data.

## When NOT To Use
- Schema-free, highly varied or nested documents that change shape frequently (→ document store).
- Massive append-heavy event/telemetry streams (→ wide-column or queue).
- Need extreme horizontal write scale where joins are rare and consistency is relaxed (→ NoSQL, careful).
- Pure in-memory hot reads that must be sub-ms (→ Redis).

## Related Concepts
[[SQL]] · [[PostgreSQL]] · [[Normalization]] · [[Schema Design]] · [[ACID]] · [[NoSQL]]

## Case Study
The chat app stores `users`, `rooms`, and `messages` relationally. Messages join users to render the username and join rooms to scope a conversation. The relational model makes the "load last 50 messages of a room with author names" query a single, indexable JOIN. Referential integrity means a message never references a deleted user accidentally.

## Quiz
<details>
<summary>Why do we split one "message with author name" into two tables and join?</summary>
So the username exists exactly once (single source of truth) rather than being copied into every message. If a user changes their display name, one update fixes all history. A join re-assembles the view on demand. This is normalization — removing redundancy and update anomalies.
</details>

<details>
<summary>What does a foreign key buy you?</summary>
It enforces referential integrity: the DB refuses a message that references a non-existent user (or, with ON DELETE CASCADE, removes children when the parent goes). It also records the relationship so the optimizer can plan efficient joins.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You must model a chat app where a user can belong to many rooms and a room can have many users. A naive model is a `room_members` join table. Justify why that is correct, and design the DDL with the right keys and constraints for 10 million members.

<details>
<summary>Reference approach</summary>
Use a many-to-many join table `room_members(room_id, user_id, role, joined_at)` with a composite primary key `(room_id, user_id)` and a covering index for "rooms a user is in" (`(user_id, room_id)`). Add FK `ON DELETE CASCADE` so removing a room clears membership. Use the join table because membership is its own fact with attributes (role, joined_at) and is 3NF-normalized. Composite index ordering matters: `(room_id, user_id)` serves "who's in a room" fastest; `(user_id, room_id)` serves "which rooms is a user in" fastest — pick by your dominant query, or keep both if measured.
</details>

## Further Reading
- C.J. Date, *An Introduction to Database Systems* — the theoretical foundation of the relational model.

---
> [!info] Next
> [[SQL]] · Back to [[Software Architecture Roadmap]]
