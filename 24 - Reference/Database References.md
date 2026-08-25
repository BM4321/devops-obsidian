---
title: "Database References"
type: reference
related:
  - "[[PostgreSQL]]"
  - "[[Redis]]"
  - "[[SQL]]"
  - "[[Database Fundamentals]]"
tags:
  - reference
  - databases
---

# Database References

> [!abstract] What this covers
> The authoritative sources for the databases used in this vault (PostgreSQL, Redis) plus the SQL standard and the one book that ties data engineering together. Consult these when designing schemas, tuning queries, or choosing a data model.

## Core References

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| PostgreSQL Official Docs | https://www.postgresql.org/docs/ | The complete, current manual: SQL syntax, data types, indexing, transactions, and configuration. The single most reliable source for anything PostgreSQL — consult before any schema or query decision. |
| Redis Docs | https://redis.io/docs/ | Official documentation for data structures, commands, persistence, and clustering. Essential for the caching and queue work in the Distributed Systems stage. |
| SQL Standard (ISO/IEC 9075) | https://www.iso.org/standard/76583.html | The formal SQL standard. Rarely read cover-to-cover, but the authoritative reference for what "standard SQL" actually means versus vendor extensions. |
| Designing Data-Intensive Applications (Kleppmann) | https://martin.kleppmann.com/ | The definitive book on data systems: storage engines, replication, partitioning, transactions, and consistency. Not a reference manual but the mental model for *why* databases work the way they do. |

## Supplementary

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| PostgreSQL Wiki | https://wiki.postgresql.org/ | Community-maintained deep dives and performance notes beyond the manual. Good for real-world tuning patterns. |
| Redis University | https://university.redis.com/ | Free structured courses on Redis data structures and patterns. Useful when moving from "knows commands" to "designs with Redis." |

## When to Consult

- **Designing a schema:** PostgreSQL docs for types, constraints, and normalization guidance.
- **Tuning a slow query:** PostgreSQL docs on `EXPLAIN`, indexes, and configuration.
- **Choosing a cache or queue:** Redis docs on data structures and eviction.
- **Deciding between relational and NoSQL:** Kleppmann's book for the tradeoff framework.

## Related

- [[PostgreSQL]] · [[Redis]] · [[SQL]] · [[Database Fundamentals]] · [[NoSQL]] · [[Query Optimization]]
