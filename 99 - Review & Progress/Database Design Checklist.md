---
title: "Database Design Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Database Design Checklist

> [!tip] When to use
> Before writing the schema/migrations. See [[Schema Design]] and [[Migrations]].

## Model
- [ ] Entities map to the domain model (see [[Domain Model]])
- [ ] Primary keys chosen
- [ ] Foreign keys + relationships defined
- [ ] Normalization applied (avoid redundancy) — see [[Normalization]]

## Types & Constraints
- [ ] Appropriate data types (not all text)
- [ ] NOT NULL / defaults / check constraints as needed
- [ ] Enums vs check constraints decided

## Performance
- [ ] Indexes planned for query patterns — see [[Indexes]]
- [ ] No obvious slow queries (see [[Query Optimization]])

## Concurrency & Transactions
- [ ] Transactions used where multi-row consistency matters — see [[Transactions]]
- [ ] Isolation level chosen — see [[Isolation Levels]]

## Evolution
- [ ] Migrations are additive / reversible — see [[Migrations]]
- [ ] Backward-compatible change path planned

## Non-relational
- [ ] If NoSQL: is the schema-flexibility / scale need real? — see [[NoSQL]]
- [ ] Caching layer separated from durable store — see [[Caching]]

---
> [!info] Related
> [[Schema Design]] · [[Indexes]] · [[ACID]] · [[Checklists Index]]
