---
title: "LAB — Design a PostgreSQL Schema"
type: lab
stage: "5 - Databases"
difficulty: medium
status: pending
prerequisites:
  - "[[PostgreSQL]]"
  - "[[Schema Design]]"
  - "[[SQL]]"
  - "[[Normalization]]"
related:
  - "[[PostgreSQL]]"
  - "[[Schema Design]]"
  - "[[Normalization]]"
  - "[[Indexes]]"
  - "[[Migrations]]"
tags:
  - lab
  - database
  - postgresql
  - schema
---

# LAB — Design a PostgreSQL Schema

> [!abstract] Objective
> Design and create a normalized PostgreSQL schema for a chat app — users, conversations, memberships, messages, and read receipts — with a Mermaid ER diagram, proper indexes, and versioned migrations. You'll demonstrate you can turn a feature set into a sound relational model, not just dump tables.

## Prerequisites
- [[PostgreSQL]] — the database and its types.
- [[Schema Design]] — modeling entities and relationships.
- [[SQL]] — DDL and queries.
- [[Normalization]] — eliminating redundancy.

## Goal
Build: a chat-app schema with users, conversations, memberships, messages, and read receipts, plus an ER diagram, indexes, and a migration script.

## Requirements
- [ ] Tables for users, conversations, memberships, messages, read_receipts.
- [ ] Correct primary/foreign keys and constraints.
- [ ] Normalized to at least 3NF (no redundant data).
- [ ] A Mermaid ER diagram of the schema.
- [ ] Indexes on the columns used in hot queries.
- [ ] A versioned migration script (up/down).

## Step-by-Step

### Step 1: Setup
```bash
# start postgres, then:
createdb chat
psql chat
```

### Step 2: Design the ER diagram
```mermaid
erDiagram
    USERS {
        uuid id PK
        text username UK
        text email UK
        text password_hash
        timestamptz created_at
    }
    CONVERSATIONS {
        uuid id PK
        text type
        text name
        timestamptz created_at
    }
    MEMBERSHIPS {
        uuid id PK
        uuid user_id FK
        uuid conversation_id FK
        timestamptz joined_at
    }
    MESSAGES {
        uuid id PK
        uuid conversation_id FK
        uuid sender_id FK
        text body
        bigint seq
        timestamptz created_at
    }
    READ_RECEIPTS {
        uuid id PK
        uuid user_id FK
        uuid conversation_id FK
        bigint last_read_seq
        timestamptz updated_at
    }
    USERS ||--o{ MEMBERSHIPS : "joins"
    CONVERSATIONS ||--o{ MEMBERSHIPS : "has"
    CONVERSATIONS ||--o{ MESSAGES : "contains"
    USERS ||--o{ MESSAGES : "sends"
    USERS ||--o{ READ_RECEIPTS : "reads"
    CONVERSATIONS ||--o{ READ_RECEIPTS : "tracks"
```

### Step 3: Create the tables
```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE users (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    username      text NOT NULL UNIQUE,
    email         text NOT NULL UNIQUE,
    password_hash text NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE conversations (
    id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    type       text NOT NULL CHECK (type IN ('direct', 'group')),
    name       text,
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE memberships (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    conversation_id uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    joined_at       timestamptz NOT NULL DEFAULT now(),
    UNIQUE (user_id, conversation_id)
);

CREATE TABLE messages (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    sender_id       uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    body            text NOT NULL,
    seq             bigint NOT NULL,
    created_at      timestamptz NOT NULL DEFAULT now(),
    UNIQUE (conversation_id, seq)
);

CREATE TABLE read_receipts (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    conversation_id uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    last_read_seq   bigint NOT NULL DEFAULT 0,
    updated_at      timestamptz NOT NULL DEFAULT now(),
    UNIQUE (user_id, conversation_id)
);
```

### Step 4: Add indexes for hot queries
```sql
-- fetch a conversation's messages in order
CREATE INDEX idx_messages_conversation_seq ON messages (conversation_id, seq);
-- find a user's conversations
CREATE INDEX idx_memberships_user ON memberships (user_id);
-- find a conversation's members
CREATE INDEX idx_memberships_conversation ON memberships (conversation_id);
```

### Step 5: Write a versioned migration
Create `migrations/001_init.sql` (up) and `migrations/001_init.down.sql` (down) so the schema can be applied and rolled back. Track applied versions in a `schema_migrations` table.

### Step 6: Seed and query
```sql
INSERT INTO users (username, email, password_hash) VALUES ('alice', 'a@x.com', 'hash');
INSERT INTO conversations (type, name) VALUES ('group', 'devops');
-- add members, send a message, mark it read
```

## Deliverables
- A Mermaid ER diagram.
- A migration script (up and down) that creates and drops the schema.
- Indexes justified by the queries they serve.
- A short note on your normalization decisions.

## Verification
- [ ] `psql -f migrations/001_init.sql` runs without errors.
- [ ] `\dt` shows all five tables.
- [ ] Foreign keys reject orphaned rows (insert a message with a bad conversation_id fails).
- [ ] `EXPLAIN` on the message-fetch query uses `idx_messages_conversation_seq`.
- [ ] The down migration drops all tables cleanly.

## Stretch Goals
- Add a `deleted_at` soft-delete column and partial index.
- Add a trigger to auto-increment `seq` per conversation.
- Add a migration for a new column and test the up/down round-trip.

## Common Pitfalls
- Skipping normalization — storing the sender's name on every message.
- No index on `(conversation_id, seq)` — message fetch is a full scan.
- Missing `ON DELETE` behavior — orphaned rows or blocked deletes.
- No `UNIQUE` on `(conversation_id, seq)` — duplicate sequence numbers.
- Migrations that can't be rolled back.

## Reflection Questions
- Why is `(conversation_id, seq)` a good composite key for messages?
- What would you denormalize if reads got slow, and why?
- How do read receipts avoid storing one row per message per user?

---
> [!info] Related
> [[LAB — Add Redis]] · [[LAB — Build a Real-Time Chat]] · [[PostgreSQL]]
