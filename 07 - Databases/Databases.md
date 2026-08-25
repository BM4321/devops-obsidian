---
title: "Databases"
type: stage-index
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Backend Engineering]]"
  - "[[Software Architecture Roadmap]]"
related:
  - "[[Software Design]]"
  - "[[Distributed Systems Fundamentals]]"
tags:
  - index
  - stage
---

# STAGE 4 — Databases

> [!abstract] Goal
> Design and query a **correct, performant schema**. You will learn what a database is, why relational models are powerful, how PostgreSQL works under the hood (transactions, isolation, MVCC, indexes, query planning), and when a non-relational store or a cache is the right call. By the end you can model a domain, reason about performance, and evolve a schema safely.

**Prerequisite:** [[Backend Engineering]] (Stage 3).

---

## The Chat-App Case Study (Stage 4 lens)

The recurring chat application is our through-line. In this stage we build its **data layer** — the foundation every other stage sits on.

- **Users** and **messages** are durable, relational, multi-user consistent data → **PostgreSQL**.
- **Presence**, **typing indicators**, and **online device lists** are high-churn, low-durability, ephemeral state → **Redis** (see [[ADR-004 — Redis for Presence]]).
- **Hot, read-heavy data** (profiles, user lists) is **cached** in Redis to protect PostgreSQL.

Key questions you must answer by the end of this stage:
1. How do I model users, rooms, and messages so queries are correct and fast?
2. How do I keep concurrent writes consistent without corrupting state (transactions, ACID)?
3. How do I make the "load recent messages for a room" query fast at scale (indexes, query plans)?
4. How do I evolve the schema after launch without downtime (migrations)?
5. Where does Redis belong and where does it not? (see [[Redis]], [[Caching]])

> [!note] Principle
> **Durable truth lives in PostgreSQL. Ephemeral convenience lives in Redis. A cache is never the source of truth.** This single rule guides every database decision in the chat app.

## Learning Objectives

By the end you can:
- Explain what a database is, and the difference between a DBMS and a database, and between storage and in-memory ([[Database Fundamentals]]).
- Explain the relational model, keys, and why it is powerful ([[Relational Databases]]).
- Write correct SQL for queries, joins, grouping, and mutations ([[SQL]]).
- Describe PostgreSQL's architecture, MVCC, and feature set, and when it is appropriate ([[PostgreSQL]]).
- Design a sound schema from a domain model (entities → tables, keys, data types) ([[Schema Design]]).
- Apply normalization to 3NF and know when to deliberately denormalize ([[Normalization]]).
- Use indexes intelligently: what they accelerate, what they cost, and their pitfalls ([[Indexes]]).
- Use transactions and explain ACID guarantees and their price ([[Transactions]], [[ACID]]).
- Choose an isolation level by understanding the anomalies it prevents and the concurrency it sacrifices ([[Isolation Levels]], [[Concurrency Control]]).
- Read a query plan and fix a slow query ([[Query Optimization]]).
- Evolve a schema safely with migrations ([[Migrations]]).
- Distinguish document, key-value, wide-column, and graph stores, and know when each is right ([[NoSQL]]).
- Use Redis for caching, presence, and pub/sub, and understand its failure modes ([[Redis]], [[Caching]]).

## Notes

- [[Database Fundamentals]]
- [[Relational Databases]]
- [[SQL]]
- [[PostgreSQL]]
- [[Schema Design]]
- [[Normalization]]
- [[Indexes]]
- [[Transactions]]
- [[ACID]]
- [[Isolation Levels]]
- [[Concurrency Control]]
- [[Query Optimization]]
- [[Migrations]]
- [[NoSQL]]
- [[Redis]]
- [[Caching]]

## Labs

- [[LAB — Design a PostgreSQL Schema]] — model the chat domain (users, rooms, messages), apply normalization, add indexes, and prove your plan with `EXPLAIN`.

## Project

- Extends [[Project 3 — Production-Style Backend API]]: add the PostgreSQL schema for users/rooms/messages, transactions for message insertion, a migration strategy, and a Redis-backed cache/presence layer. Optional stretch: a Redis pub/sub fan-out.

## Final Assessment

You are ready for Stage 5 (API Design) if you can:
- [ ] Draw an ER diagram for a chat domain and turn it into normalized tables.
- [ ] Write SQL with joins, grouping, and aggregation without looking anything up.
- [ ] Explain ACID and pick an isolation level for a given scenario with justification.
- [ ] Use `EXPLAIN` to find why a query is slow and fix it with an index or rewrite.
- [ ] Design and apply a migration without downtime, and know how to roll back.
- [ ] Justify when PostgreSQL, a NoSQL store, and Redis are each the right or wrong choice.
- [ ] Explain the chat app's durable-vs-ephemeral split and why Redis is not the source of truth.

## Quiz (quick self-check)

<details>
<summary>Why is PostgreSQL the source of truth for messages but Redis holds presence/typing state?</summary>
Messages are durable, multi-user, and must be consistently recovered — PostgreSQL's durability (ACID) and relational integrity guarantee this. Presence/typing is high-churn, low-durability ephemeral state; losing it is acceptable, so the in-memory speed and flexibility of Redis is the right trade. If you lost messages on a Redis restart you'd have a data-loss incident; if you lose "who's typing" you just re-render. Correctness and durability belong in PostgreSQL; speed and ephemerality belong in Redis.
</details>

<details>
<summary>What does it mean to "normalize" a schema and what does it cost?</summary>
Normalization removes redundant data and update anomalies by splitting tables into related ones (up to 3NF). It costs join complexity — queries must join to reconstruct a row — but removes the risk of writing the same fact in two places and having them diverge. You normalize by default and denormalize only when measurement shows a hot read that joins too often to tolerate.
</details>

---
> [!info] Next
> [[API Design]] · Back to [[Software Architecture Roadmap]]
