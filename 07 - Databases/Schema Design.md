---
title: "Schema Design"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Relational Databases]]"
  - "[[Normalization]]"
related:
  - "[[SQL]]"
  - "[[Migrations]]"
  - "[[PostgreSQL]]"
  - "[[Indexes]]"
tags:
  - concept
---

# Schema Design

## Definition
Schema design is the process of turning a **domain model** (entities, their attributes, and their relationships) into a set of **tables, columns, keys, and constraints** that correctly and efficiently store the data. It is the translation from "how the business thinks about the world" into "how the database stores it."

## Why It Exists
A bad schema is a tax you pay forever: queries get complicated, data becomes inconsistent, and migrations become scary. A good schema makes correctness automatic (constraints enforce it), queries fast (keys and indexes align with access patterns), and evolution manageable (clear separation of concerns). Because schemas are hard to change after data arrives, design time up front is among the highest-leverage engineering effort there is.

## Mental Model
Schema design is **writing down the nouns and verbs of your business and drawing arrows between them**. Every noun (user, room, message) becomes a table. Every arrow (a user sends a message) becomes a foreign key. You are literally modeling the domain. The ER (Entity-Relationship) diagram is the blueprint before the tables exist.

## How It Works

### 1. Identify entities → tables
Each distinct noun becomes a table. Don't model process or adjectives as tables.

### 2. Add attributes → columns
Each column stores one atomic fact with the smallest appropriate data type.

### 3. Decide keys
- **Primary key (PK):** a unique, non-null identifier. Integer identity or UUID (see tradeoffs below).
- **Foreign keys (FK):** link related tables, enforce integrity.

### 4. Classify relationships
- **1:N** (one user → many messages): put the FK on the "many" side.
- **N:N** (user ↔ room membership): a **join table** with a composite key.

### 5. Normalize (see [[Normalization]]) then denormalize only on evidence.

### ER Diagram (chat domain)
```mermaid
erDiagram
    USERS {
        uuid id PK
        varchar username UK
        varchar email UK
        varchar display_name
        timestamp created_at
    }
    ROOMS {
        uuid id PK
        varchar name UK
        uuid owner_id FK
    }
    ROOM_MEMBERS {
        uuid room_id PK,FK
        uuid user_id PK,FK
        varchar role
        timestamp joined_at
    }
    MESSAGES {
        uuid id PK
        uuid room_id FK
        uuid user_id FK
        text body
        timestamp created_at
    }
    USERS ||--o{ MESSAGES : "authors"
    ROOMS ||--o{ MESSAGES : "contains"
    USERS ||--o{ ROOM_MEMBERS : "joins"
    ROOMS ||--o{ ROOM_MEMBERS : "has"
```
This diagram is a blueprint: every box becomes a `CREATE TABLE`, every line a foreign key.

## Example
Design the `messages` table:
- PK: `id uuid`
- FK: `room_id → rooms.id`, `user_id → users.id`
- Data: `body text`, `created_at timestamptz`
- Constraints: `body NOT NULL`, FK `ON DELETE CASCADE`

```sql
CREATE TABLE messages (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  room_id    uuid NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
  user_id    uuid NOT NULL REFERENCES users(id),
  body       text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON messages (room_id, created_at DESC);
```

## Code Example (Python, defining schema in ORM)
```python
from sqlalchemy import Column, UUID, Text, DateTime, ForeignKey
from sqlalchemy.orm import declarative_base, relationship

Base = declarative_base()

class Message(Base):
    __tablename__ = "messages"
    id = Column(UUID, primary_key=True, server_default=text("gen_random_uuid()"))
    room_id = Column(UUID, ForeignKey("rooms.id", ondelete="CASCADE"), nullable=False)
    user_id = Column(UUID, ForeignKey("users.id"), nullable=False)
    body = Column(Text, nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=text("now()"))
```
The ORM lets you design the schema in code and migrate it ([[Migrations]]).

## Data types — choose the smallest correct type
| Data | Recommended type | Avoid |
|------|------------------|-------|
| Identifier | UUID or BIGSERIAL | VARCHAR with random content |
| Text | TEXT/VARCHAR(n) only if needed | TEXT when VARCHAR limit is real |
| Date/time | `timestamptz` (UTC) | `timestamp` without tz, string dates |
| Money | NUMERIC/INT cents | FLOAT (rounding) |
| Boolean | BOOLEAN | VARCHAR 'Y'/'N' |
| Large blob | Postgres `bytea` or object storage | BASE64 strings in DB |

## Tradeoffs — natural vs surrogate keys
| Approach | Pros | Cons |
|----------|------|------|
| Auto-increment BIGSERIAL | Compact, fast index | Predictable/enumerable; merge & export collisions |
| UUID (v4/v7) | Global uniqueness, no enumeration, easy merges | Larger index, more storage, less cache-friendly |
| Natural key (email) | Human-meaningful | Changes, not guaranteed unique, long |

**Rule of thumb:** default to a surrogate primary key; use natural keys as `UNIQUE` constraints.

## Tradeoffs (schema design overall)
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium (up-front) | Design saves huge downstream cost |
| Complexity | Medium | Constraint + key decisions compound |
| Performance | High impact | Keys/indexes drive query speed |
| Scalability | Medium | Bad schema is the #1 scaling killer |
| Reliability | High | Constraints prevent corrupt data |
| Flexibility | Rigid | Hard to change after launch → design well |

## Common Mistakes
- **No foreign keys** → referential integrity is DIY and silently breaks.
- **Wrong key type** — huge VARCHAR PKs that bloat indexes, or enumerable IDs exposed in APIs.
- **Storing lists in a comma-separated string** instead of a proper relation/join table.
- **Ignoring the dominant access pattern** — designing for storage, not for how it will be read.
- **VARCHAR(255)** by reflex — matching real constraints, not defaults.
- Skipping the ER diagram and modeling directly in SQL.
- Single-table "everything" design that collapses the domain.

## When To Use
- Any relational system. Schema design is not optional — even NoSQL has (implicit) schemas.
- When the domain has clear entities and relationships that must stay consistent.

## When NOT To Use (heavy formal schema)
- Rapidly evolving, deeply nested, heterogenous documents (document store).
- Purely ephemeral key-value (Redis).
- When the schema would be thrown away by fast-changing requirements — but still model lightly.

## Related Concepts
[[Normalization]] · [[Relational Databases]] · [[PostgreSQL]] · [[Migrations]] · [[Indexes]] · [[SQL]]

## Case Study
The chat app's schema: `users`, `rooms`, `room_members` (N:N), `messages`. Choosing `room_id + created_at` as the message access pattern drove the index. `ON DELETE CASCADE` on `room_id` cleans messages when a room is deleted. The composite membership PK `(room_id, user_id)` prevents duplicate memberships at the DB level.

## Explain It Yourself
> Without looking at the note, explain: "How do you model 1-to-many and many-to-many relationships in a relational schema, and why does the foreign key go on the 'many' side?" Then explain when you'd choose UUID over an auto-increment integer primary key.

## Common Wrong Mental Models
- **Wrong:** "A 1-to-many relationship can put the key on either side."
  **Correct:** The foreign key must go on the **many** side. Each "many" row points at its one parent; putting it on the "one" side would require a list (violating atomic values and unenforceable).
- **Wrong:** "A many-to-many relationship is modeled with a foreign key on one table."
  **Correct:** It needs a **junction/join table** (e.g., `room_members`) with composite keys referencing both sides.
- **Wrong:** "Auto-increment integers are always the best primary key."
  **Correct:** Integers are compact/cache-friendly but enumerable and collision-prone on merge. UUIDs give global uniqueness and non-enumerability at the cost of size/locality. Choose by need.
- **Wrong:** "Schema design is just about tables and columns."
  **Correct:** It's about modeling relationships, choosing keys, and designing indexes around the *access patterns* — the queries that will actually run.

## Scenarios

### Scenario 1: "I need to model users in many rooms"
**Situation:** A user can be in many rooms; a room has many users.

**Reasoning:** This is many-to-many — it needs a junction table.

**What you'd do:** Create `room_members(room_id, user_id)` with a composite PK `(room_id, user_id)` to prevent duplicate memberships at the DB level. See the Case Study above.

### Scenario 2: "Deleting a room leaves orphaned messages"
**Situation:** Messages remain after a room is deleted.

**Reasoning:** The FK from messages to rooms needs a delete behavior.

**What you'd do:** Use `ON DELETE CASCADE` on `room_id` so messages are cleaned up when a room is deleted.

### Scenario 3: "I need IDs that are safe to merge across databases"
**Situation:** Data from multiple sources must be combined without collisions.

**Reasoning:** Auto-increment integers collide on merge.

**What you'd do:** Use **UUID** primary keys for global uniqueness. See the Quiz above.

## Progressive Exercises
1. **Beginner:** Model a 1-to-many (users → messages) and a many-to-many (users ↔ rooms) relationship; verify the FK placement.
2. **Intermediate:** Add `ON DELETE CASCADE` and verify cleanup; test the composite PK prevents duplicates.
3. **Advanced:** Compare integer vs UUID primary keys for a given workload (size, index locality, merge safety).
4. **Engineering:** Design the full schema for a chat app (users, rooms, members, messages) with keys, FKs, and indexes driven by access patterns.

## Reasoning Quiz
<details>
<summary>1. Why must a 1-to-many relationship put the FK on the many side?</summary>
Each "many" row points at its one parent. Putting it on the "one" side would require a list of keys, violating atomic values and unenforceable. So messages.user_id references users.id.
</details>

<details>
<summary>2. How do you model many-to-many, and how do you prevent duplicates?</summary>
With a junction table (room_members) and a composite primary key (room_id, user_id), which prevents duplicate memberships at the DB level.
</details>

<details>
<summary>3. When should you use UUID instead of an auto-increment integer PK?</summary>
When you need global uniqueness across databases (merge/export safe), non-enumerable IDs for security, or offline client ID generation. Integers are more compact/cache-friendly but enumerable and collision-prone on merge.
</details>

<details>
<summary>4. Why should schema design be driven by access patterns?</summary>
Because indexes and even table structure exist to serve the queries that will actually run. Designing around access patterns (e.g., room_id + created_at for recent messages) makes the schema performant, not just 'correct'.
</details>

## Quiz
<details>
<summary>When should you use UUID instead of an auto-increment integer primary key?</summary>
When you need global uniqueness across databases (merge/export safe), non-enumerable IDs for security/obscurity, or offline client ID generation. Integers are more compact and cache-friendly but enumerable and collision-prone on merge. Default: UUID for modern distributed apps; integer where compactness and index locality matter most.
</details>

<details>
<summary>Why must a 1-to-many relationship put the foreign key on the "many" side?</summary>
The "many" rows each need to point at their one parent. If you put it on the "one" side, a single parent would need to hold many keys (a list) — which violates atomic values and cannot be enforced. So `messages.user_id` (many side) references `users.id` (one side).
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A chat user can edit messages, and you must keep both the current text and an audit of every previous version. Model this without breaking the "recent messages" query, and justify the tradeoffs.

<details>
<summary>Reference approach</summary>
Keep `messages.body` as the current text (fast, indexable) and add a `message_revisions(id, message_id FK, body, edited_at)` table storing each prior version for audit. The hot "recent messages" query reads `messages` only, unchanged. Revision history is a separate, append-only table — cheap to write, rarely read, and can be pruned/archived later. Tradeoff: two tables and an extra write per edit, but it keeps the primary access path fast and history recoverable. Alternative (single table storing all versions) would pollute the hot table with audit rows and slow the main query.
</details>

## Further Reading
- *Database Design for Mere Mortals* (Michael J. Hernandez) — practical, step-by-step normalization.

---
> [!info] Next
> [[Normalization]] · Back to [[Software Architecture Roadmap]]
