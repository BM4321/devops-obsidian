---
title: "Migrations"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Schema Design]]"
  - "[[PostgreSQL]]"
  - "[[SQL]]"
related:
  - "[[Schema Design]]"
  - "[[PostgreSQL]]"
tags:
  - concept
---

# Migrations

## Definition
A migration is a versioned, sequential change to the database schema (and sometimes data) — `CREATE TABLE`, `ALTER TABLE ADD COLUMN`, `CREATE INDEX`, backfills — recorded so every environment (dev, staging, prod) evolves in the same order and can be replayed or rolled back. Migration tooling tracks which migrations have been applied and runs the rest.

## Why It Exists
Production databases contain **real data you cannot afford to lose**. You can't just edit a schema in a GUI and hope. Migrations make schema evolution **reproducible, reviewable, and safe**: each change is a reviewed, versioned script; applying it is a known step with a defined forward and (ideally) backward path. This turns "schema drift between environments" and "oops I deleted a column in prod" into "we ran the same reviewed migration everywhere."

## Mental Model
Migrations are **commits for your database schema**. Git tracks code; migrations track the schema. Each migration is a numbered file (e.g., `0003_add_messages_room_index.sql`). The tool records which have run. Rolling out = applying the pending ones in order. Like commits, they should be small, atomic, and reviewable — not one giant "recreate everything" blob.

## How It Works
- A migration file has `up` (apply) and often `down` (revert) SQL.
- A `schema_migrations` (or `alembic_version`) table records the current version.
- Tools: **Alembic** (Python/SQLAlchemy), **Flyway**, **Prisma Migrate**, ORM-based `makemigrations` (Django).

```mermaid
flowchart LR
    V0[version 0: empty] --> V1[0001 create users]
    V1 --> V2[0002 create messages]
    V2 --> V3[0003 add index]
    V3 --> V4[0004 add read_cursor column]
    subgraph Applied[Applied]
        V0 V1 V2 V3
    end
    V4 -.-> Pending[Pending in prod]
```

## Example (Alembic)
```bash
alembic init migrations
alembic revision --autogenerate -m "add messages room index"
alembic upgrade head
```
```python
# migrations/versions/abc123_add_index.py
def upgrade():
    op.create_index("ix_messages_room_created", "messages", ["room_id", "created_at"])

def downgrade():
    op.drop_index("ix_messages_room_created")
```

## Additive changes — the key to no-downtime
The safest migrations are **additive**: adding columns, tables, indexes. They don't break old code. Schema changes that require rewrites (renaming a column, changing a type, backfilling) need a **multi-step expand-contract** strategy:

1. **Expand:** add the new column/tables, keep old ones. Backfill data.
2. **Migrate:** deploy code that reads/writes both.
3. **Contract:** when safe, drop the old column/table.

```sql
-- Phase 1: additive, safe
ALTER TABLE messages ADD COLUMN body_new text;
UPDATE messages SET body_new = body;   -- backfill

-- Phase 3 (after deploy): remove old
ALTER TABLE messages DROP COLUMN body;
```

## Code Example (Python backfill in a migration)
```python
def upgrade():
    op.add_column("messages", sa.Column("search_vec", sa.String()))
    conn = op.get_bind()
    conn.execute("UPDATE messages SET search_vec = lower(body)")

def downgrade():
    op.drop_column("messages", "search_vec")
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium (time) | But saves downtime/incidents |
| Complexity | Medium | Expand-contract for breaking changes |
| Reliability | High | Replayable, reviewable, reversible |
| Operational burden | Medium | Migration strategy, locking, backfills |
| Risk | Contained | Additive = low risk; rewrites = high risk |

## Common Mistakes
- **Dropping a column immediately** in prod without the expand-contract pattern → breaks running code.
- Auto-generating migrations and **running without review** → subtle index/backfill bugs.
- **Backfilling a huge table** in one long transaction → locks + bloat; batch it.
- Adding a column with `NOT NULL` **no default** on a populated table → fails.
- Not having a `down` migration / no rollback path.
- Running migrations on prod manually instead of via CI.

## When To Use
- Every schema change. Migrations are the standard, non-negotiable mechanism for schema evolution.
- Additive changes, backfills, index creation, and multi-step renames.

## When NOT To Use
- Not for ad-hoc data fixes that bypass review (still a migration, just reviewed).
- Avoid destroying data as a "migration" — that's a one-way door; prefer additive + contract.

## Related Concepts
[[Schema Design]] · [[PostgreSQL]] · [[SQL]] · [[Deployment Strategies]]

## Case Study
The chat app's `messages` table needs a `room_id + created_at` index for the hot query. The team adds it as an additive migration, checks it applies cleanly in staging, then applies to prod — no downtime. Later, renaming `body` to `body_new` follows expand-migrate-contract so old servers keep working during rolling deploy.

## Quiz
<details>
<summary>Why must migrations be versioned and run in order?</summary>
So every environment evolves identically and reproducibly. The tool tracks the current version and applies only pending migrations in order, matching dev/staging/prod. Without it, environments drift apart and prod changes are un-reviewed, manual edits.
</details>

<details>
<summary>What is the expand/contract pattern and when do you need it?</summary>
For breaking schema changes (rename, drop, backfill): expand (add new + keep old), migrate (deploy code that handles both), contract (drop old after safe). You need it when a change would break the currently-deployed code during a rolling update — e.g., removing a column old servers still read.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You must add `NOT NULL` column `account_id` to a `messages` table with 100M rows and a busy prod. Design the migration with the least downtime and risk.

<details>
<summary>Reference approach</summary>
Never `ADD COLUMN account_id bigint NOT NULL` on a populated table — it locks and rewrites. Instead: (1) add the column as **nullable** (additive, no lock); (2) backfill in **batches** (e.g., 10k rows) to avoid one giant transaction/lock and bloat; (3) after backfill, add the `NOT NULL` constraint with `VALIDATE` (a quick metadata-only lock) — e.g. `ADD CONSTRAINT ... CHECK (account_id IS NOT NULL) NOT VALID` then `VALIDATE CONSTRAINT`; (4) add a non-blocking index on it if queried. Run each as a separate reviewed migration. This avoids holding the whole table locked.
</details>

## Further Reading
- Alembic / Flyway docs — the two main tooling families.
- *Expand and Contract* pattern (brandur's posts) — the definitive no-downtime approach.

---
> [!info] Next
> [[NoSQL]] · Back to [[Software Architecture Roadmap]]
