---
title: "Case Study — GitHub"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[Caching]]"
  - "[[Event-Driven Architecture]]"
  - "[[When Complexity Is Justified]]"
  - "[[ACID]]"
  - "[[Message Queues]]"
tags:
  - case-study
  - monolith
  - version-control
  - caching
  - events
---

# Case Study — GitHub

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of GitHub's internals.

**Primary pattern it teaches:** **a monolithic core with aggressive caching and an event-driven periphery.** GitHub is the strongest counterexample to "everything must be microservices" — it famously grew a large monolith and scaled it with write-behind caches and asynchronous event webhooks. It teaches *when complexity is justified* and *when a monolith plus caching is the right answer*.

## Known Facts
- GitHub's core is a large **Ruby on Rails monolith** — publicly documented (the "How GitHub uses GitHub" posts and engineering talks) and famously still a monolith after years at huge scale.
- **Git itself** is a distributed, immutable, content-addressed object store — a well-understood, documented model.
- Uses **MySQL** at its core and **Redis** heavily for caching — documented.
- GitHub Actions / webhooks / GraphQL are built on an **event-driven** model — webhooks are a documented product.
- **MariaDB/MySQL + Redis** caches for hot paths; the famous "database is a bottleneck" scaling story.

## Inferred Architecture
> [!note] Inference
> Reconstruction from public engineering talks (e.g., "How GitHub scales", RailsConf talks) and observable behavior.

- A **write-behind cache** layer in front of MySQL: hot reads (repo metadata, issue counts, permissions) are served from Redis, with writes applied to the cache and asynchronously persisted to the DB.
- An **event bus** (pub/sub) emits events (push, PR, issue) that drive webhooks, notifications, and background jobs — see [[Event-Driven Architecture]] and [[Message Queues]].
- Git's object store is kept **immutable and content-addressed**, which makes it easy to cache and replicate (blobs/snapshots are content-hashed).
- Monolith services are extracted **only when a clear boundary and pain justify it** — a deliberate, evidence-based approach.

## Educational Simplification
> [!note] Simplification
> Model GitHub as: **one large monolith owns the core domain (repos, users, issues, PRs). All hot reads hit a Redis cache, and writes go to the cache then asynchronously to MySQL. Any interesting action emits an event onto a bus that fans out to webhooks and background workers. Git objects are immutable content-addressed blobs, easy to cache and serve.** The real system has extracted microservices, but the monolith-plus-cache-plus-events shape is the transferable idea.

## Problem
Build a platform that:
- hosts **tens of millions of Git repositories** and serves massive web + API traffic;
- keeps the core **interaction model simple** (repos, users, issues, PRs) but layered with many features;
- triggers **external side effects** (webhooks, CI) off every meaningful action;
- must stay **fast on the read-heavy paths** developers hit constantly.

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Scale** | Millions of repos, huge read traffic |
| **Read latency** | Snappy on hot paths (repos, PRs) |
| **Consistency** | Correct for money/ownership; eventual OK for derived data |
| **Extensibility** | Third-party integrations via events |
| **Correctness** | Git objects immutable; ownership/perms accurate |
| **Availability** | High — developers depend on it |

## Architecture
```mermaid
flowchart LR
    W[Web / API] --> M[Monolith]
    M --> R[(Redis Cache)]
    M --> DB[(MySQL)]
    R --> DB
    M --> E[Event Bus / Pub-Sub]
    E --> WH[Webhooks]
    E --> J[Background Jobs]
    E --> N[Notifications]
    G[Git Service] -->|content-addressed blobs| OB[(Git Object Store)]
    OB --> W
    M --> G
```
*Simplified.* The monolith serves reads from Redis, writes go cache-first then asynchronously to MySQL; actions emit events to a bus; Git objects are immutable and cached.

## Data
- **MySQL** holds the relational core: users, repos, issues, PRs, permissions, orgs — ACID where ownership/correctness matters (see [[ACID]]).
- **Redis** caches hot reads (counts, statuses, permissions, repo metadata) — see [[Caching]].
- **Git object store** is **content-addressed and immutable**: a blob's address is its hash, so identical content deduplicates and is trivially cacheable/replicable.
- **Event log / derived data** (counts, timelines) is eventually consistent — fine to rebuild from events.

## Communication
- **Web/API → monolith:** synchronous request/response for reads and writes.
- **Monolith → Redis:** cache reads/writes, **write-behind** (ack fast, persist async).
- **Monolith → event bus:** every meaningful action emits an event (push, PR, issue) — an [[Event-Driven Architecture]].
- **Bus → webhooks/workers:** asynchronous fan-out for integrations, notifications, CI — decouples the fast path from side effects.

## Scaling
- **Cache-first scaling:** the monolith survives by serving most reads from Redis, dramatically offloading MySQL.
- **Asynchrony:** writes are applied to cache and queued; the DB catches up via background persistence — decouples throughput from DB write capacity.
- **Sharding MySQL** by repo/user where a single node can't hold it (see [[Sharding]]).
- **Horizontal app instances:** the monolith is stateless (state lives in Redis/MySQL/Git store), so it scales by adding instances.
- **Read-heavy + immutable Git objects** means CDN/edge caching of clone traffic offloads the origin.

## Reliability
- **Write-behind caching** risks losing in-cache-not-yet-persisted writes → GitHub uses it carefully with idempotent persistence (see [[Idempotency]]).
- **Event bus with retry + DLQ** so webhook/job failures can be redelivered.
- **Immutable Git objects** are inherently reliable: once written, never changed, easy to replicate and back up.
- **MySQL replication** for HA; Redis replication for cache resilience.

## Security
- **Permissions/ownership** are core relational data gated at the monolith.
- **Auth** (OAuth/tokens) and fine-grained repo/org permissions.
- **Webhooks as an attack surface:** must validate signatures to prevent forged events.
- **Secrets management** for CI/third-party tokens (see [[Secrets Management]]).

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Dev velocity | High | monolith = one codebase |
| Read performance | Excellent | cache-first |
| Consistency | Mix | ACID core, eventual derived |
| Complexity | Moderate | caching adds invalidation risk |
| Team scale | Hard | many teams, one repo |
| Deployment | Single path | monolithic deploy |

## Lessons
- **A monolith with a cache is often the right call** — GitHub's documented lesson: extract microservices only when a boundary is clear and pain is real (see [[When Complexity Is Justified]]).
- **Cache-first scaling offloads the DB dramatically** — the fastest way to scale reads is a cache in front, not a rewrite (see [[Caching]]).
- **Write-behind is a power tool with an asterisk:** it needs idempotent persistence and careful failure handling.
- **Emit events for every meaningful action** — it makes integrations, notifications, and analytics possible without coupling them to the request path.
- **Content-addressed immutability (Git's model) makes caching, dedup, and replication trivial** — a lesson that transfers to any blob/artifact store.

---
> [!info] Related
> [[Case Studies Index]] · [[Netflix Case Study]] · [[Slack Case Study]] · [[Stripe Case Study]]
