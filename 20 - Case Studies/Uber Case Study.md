---
title: "Case Study — Uber"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[Sharding]]"
  - "[[Event-Driven Architecture]]"
  - "[[Message Queues]]"
  - "[[Idempotency]]"
  - "[[Ride-Sharing System Design]]"
tags:
  - case-study
  - geo
  - dispatch
  - events
  - realtime
---

# Case Study — Uber

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Uber's internals.

**Primary pattern it teaches:** **geospatial sharding + event-driven matching.** Uber is the case study for "how do you match millions of riders to drivers in realtime, where proximity is the defining constraint, and where events (driver moves, rider requests, trip states) drive the whole system?"

## Known Facts
- Uber's core problem is **real-time matching of riders to drivers based on location** — the defining product behavior, documented.
- Uses a **geo-index** of driver locations (historically a grid/hash-based indexing system) — Uber has published engineering posts about geo-indexing and matching.
- Dispatch/matching is **event-driven** — documented in Uber engineering posts.
- Operates a huge **microservices** ecosystem on a large infrastructure.
- **Trip lifecycle** (request → accept → pickup → in-trip → complete) is a core state machine, documented.

## Inferred Architecture
> [!note] Inference
> Reconstruction from Uber's public engineering blog and observable product behavior.

- **Geospatial sharding:** the world is divided into geographic regions/cells; each driver belongs to the cell containing them, so a matching query only looks at nearby cells rather than all drivers globally (see [[Sharding]] and the [[Ride-Sharing System Design]] practice).
- **Driver location updates** stream in as high-frequency **events**; riders request as events; a **matching service** scores candidate driver↔rider pairs (distance, ETA, price) and offers the best.
- **Ride state machine** is persisted and advanced by events; failures retry with [[Idempotency]] so a request isn't matched twice.
- **Pricing (surge)** reacts to supply/demand events in a region.

## Educational Simplification
> [!note] Simplification
> Model Uber as: **the world is divided into geo cells. Drivers continuously report location events into the system. A rider request enters its cell; the matcher scores nearby candidate drivers and offers the best one. Each trip is a persisted state machine driven by events. The hot path is "find who's near me fast," solved by geo-sharding so you only scan the local cell.** The real system has pricing, ETA models, and many services, but geo-sharded + event-driven matching is the transferable idea.

## Problem
Build a ride-hailing service that:
- **matches riders to drivers in seconds** based on proximity;
- handles **location updates from millions of moving drivers**;
- manages the **lifecycle of millions of concurrent trips**;
- reacts to **surges in demand** by region in realtime.

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Latency** | Match in seconds; accept quickly |
| **Geospatial** | "Who's near me" must be fast, not global scan |
| **Event volume** | High-frequency driver location updates |
| **Consistency** | A trip must not be double-matched |
| **Scale** | Millions of drivers, cities worldwide |
| **Realtime** | Live state updates |

## Architecture
```mermaid
flowchart LR
    R[Rider App] -->|request| G[Gateway]
    D[Driver App] -->|location events| G
    G --> I[Ingest]
    I --> Q[(Location Event Queue)]
    Q --> Geo[Geo-Sharded Driver Index]
    Geo --> Match[Matching Service]
    R --> Match
    Match --> Offer[Offer / Acceptance]
    Offer --> Trip[Trip State Machine]
    Trip --> E[Event Bus]
    E --> N[Notifications]
    E --> Price[Surge Pricing]
    E --> Pay[Payments]
```
*Simplified.* Driver locations stream through an event queue into a geo-sharded index; a rider request is matched to nearby drivers; accepted matches become trips driven by a persisted state machine.

## Data
- **Driver location** is the hot, high-churn data — held in a **geo-index sharded by region/cell** in memory (see the [[Ride-Sharing System Design]] practice and [[Redis]]-class stores), not durable relational DB.
- **Trips** are durable **state machines** with an explicit lifecycle; the current state is authoritative.
- **Riders/drivers/accounts** are relational (users, ratings, balances).
- **Geo cells** are the natural shard key: all data about a region lives together, making "who's near" a local lookup.

## Communication
- **Event-driven throughout** (see [[Event-Driven Architecture]]): location updates, rider requests, and trip-state transitions are events flowing through [[Message Queues]]/[[Pub-Sub]].
- **Matching is a request/reply on the local geo shard**, not a global scan.
- **Location stream ingestion** uses [[Backpressure]] — millions of high-frequency updates must be buffered and processed, not dropped.
- **Idempotency on requests:** a match/accept must be idempotent so retries don't double-book (see [[Idempotency]]).

## Scaling
- **Geo-shard by cell:** each shard only indexes its region's drivers → "find nearby" is O(cell size), not O(global) (see [[Sharding]]).
- **Add cells/servers as regions grow:** geo-sharding scales horizontally and naturally.
- **Event queue buffering:** location updates are write-heavy; a queue smooths bursts and decouples ingest from matching.
- **Stateless matchers** behind the geo index; scale by adding matcher instances.

## Reliability
- **Persisted trip state machine:** the trip's current state is recoverable; events rebuild it.
- **Idempotent matching:** retries are safe; no double-match or double-charge.
- **Backpressure on location streams:** if matchers fall behind, the queue holds events rather than dropping or overloading.
- **Redundant geo index replicas:** losing a cell's index is recoverable from the event stream / driver heartbeats.

## Security
- **AuthN/Z** per app; drivers/riders verified.
- **Location privacy:** location data is sensitive and access-controlled.
- **Payments** are a separate, high-integrity subsystem (see [[Stripe Case Study]]).
- **Abuse/fraud detection** on riders, drivers, and payments.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Match latency | Excellent | geo-local lookup |
| Scalability | Excellent | geo-sharding |
| Event volume | High | needs queues/backpressure |
| Consistency | Critical | idempotent matching |
| State complexity | High | per-trip state machines |
| Location privacy | Sensitive | must protect |

## Lessons
- **Pick a shard key that makes your hot query local:** Uber shards by geo so "who's near me" stays local — choose the key that matches your dominant query (see [[Sharding]]).
- **Stream high-frequency state (locations) through a queue with [[Backpressure]], not direct writes** to the hot path.
- **Model long-running work (a trip) as an explicit persisted state machine** driven by events — it makes failure and recovery tractable.
- **Idempotency is essential whenever retries can double-apply** (matching, payments) — see [[Idempotency]].
- **Event-driven + state machine** is the durable pattern for anything with a lifecycle and external side effects (see [[Event-Driven Architecture]]).

---
> [!info] Related
> [[Case Studies Index]] · [[Stripe Case Study]] · [[WhatsApp Case Study]] · [[YouTube Case Study]]
