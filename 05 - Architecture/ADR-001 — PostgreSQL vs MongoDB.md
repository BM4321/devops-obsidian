---
title: "ADR-001 — PostgreSQL vs MongoDB"
type: architecture-decision-record
status: accepted
date: 2026-01-01
related:
  - "[[ADR Index]]"
tags:
  - adr
---

# ADR-001 — PostgreSQL vs MongoDB for App Data

## Context
The chat application must store users, conversations, memberships, messages, and read-receipts. Requirements: strong integrity for relational data (memberships, one-sender-per-message), transactional multi-row updates (e.g., moving messages, membership changes), and moderate-to-high write volume for messages. Team is a single developer (me), already learning PostgreSQL for the curriculum. Budget is a single VPS; operational simplicity matters.

## Decision
Use **PostgreSQL** as the primary relational store. Use **Redis** for hot presence/pub-sub (see [[ADR-004 — Redis for Presence]]), not as the durable store.

## Alternatives Considered
- **MongoDB:** schemaless, easy horizontal scaling, JSON documents. Rejected because: chat data is strongly relational (conversations, members, messages, receipts with constraints); transactions across documents are more awkward; schema-flexibility is a low priority since the domain is well understood; PostgreSQL gives transactions, constraints, and JSONB anyway when flexible shapes are needed.
- **SQLite:** too limited for a server serving concurrent connections.

## Reasoning
- The domain (conversations, memberships, messages, receipts) is naturally relational with strong invariants → ACID transactions in PostgreSQL match it.
- PostgreSQL offers JSONB, full-text search, and later extensions if needs change, preserving flexibility without a second store.
- Operational simplicity: one well-understood database; a known bottleneck to tackle (see [[ADR-001 — PostgreSQL vs MongoDB]] reasoning in challenges) rather than two systems.

## Tradeoffs
- **Gained:** ACID integrity, relational joins, mature tooling, one store to operate.
- **Given up:** schemaless flexibility, trivial horizontal sharding at write scale.
- **Accepted:** will need [[Sharding]] or reads scaling later at high volume — a PostgreSQL-proven problem.

## Consequences
- Schema migrations via SQL tooling (see [[Migrations]]).
- Message history and receipt writes must be designed for write throughput (indexing, partitioning).
- Future scaling focused on PG (replication, read replicas, partitioning) before considering a NoSQL addition.

## Status
**Accepted** — 2026-01-01.

---
> [!info] Related
> [[Databases]] · [[Relational Databases]] · [[PostgreSQL]] · [[Redis]] · [[ADR Index]]
