---
title: "Ride-Sharing System Design"
type: practice
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[High Availability Design]]"
  - "[[Consistency Models]]"
related:
  - "[[System Design Practice Index]]"
  - "[[High Availability Design]]"
  - "[[Consistency Models]]"
  - "[[Capacity Estimation]]"
tags:
  - practice
  - system-design
  - rideshare
  - geospatial
---

# Ride-Sharing System Design — Exercise

> [!exercise] Exercise
> Design a **ride-sharing** service: riders request a ride at a location; nearby available drivers are matched; driver and rider track each other's live location until pickup. Target **1M DAU**, **100k concurrent active drivers**, and peak **10k ride requests/sec** in a dense city. Matching must be near-instant and geo-aware.

## Scenario

A geospatial, high-availability, real-time matching system. The hard parts: **indexing moving points** (drivers move constantly — a traditional DB index can't serve "nearest driver" fast), **matching** (assign the right driver), and **live location streaming** (both parties track position for the whole trip). It must survive a zone failure ([[High Availability Design]]) without stranding riders.

## Requirements (confirm)

- **Functional:** rider requests ride → match a driver → live tracking → complete + payment (see [[Payment System Design]]).
- **Scale:** 100k active drivers, 10k requests/s peak, live location updates from every driver several/sec.
- **NFRs:** **matching latency** low; **freshness** of location (stale driver location = bad match); **availability** (can't lose the ability to match in a surge); **durability** of trips.

> [!hint] Hint
> The classic mistake is "store driver locations in a database and query `WHERE distance < X`" — that's O(n) over all drivers and can't keep up with 100k drivers moving 1/sec. You need a **geospatial index** (grid / geohash / a spatial tree) that can answer "nearest driver to this point" in O(log) or O(grid-cell). Think of the city as a **grid of buckets**; the live location service updates the bucket a driver is in. And the *match* decision lives in a fast, in-memory layer — not the durable DB.

## Expected reasoning

You should: keep **live driver location in a fast in-memory layer** (Redis with a geospatial index, or a grid of buckets) fed by high-frequency updates, **not** in the durable DB; the **matching service** queries the spatial index for the nearest candidate drivers, applies business rules (rating, surge, distance), picks one, atomically **claims** the driver (so two riders don't get the same driver); the durable **trip record** (origin, destination, driver, price) goes to the DB; **live tracking** is a separate real-time stream per trip. Handle **HA**: the location index and matching service run multi-AZ (replicated) so a zone loss doesn't strand riders. Estimate the location-update rate (100k drivers × ~1 Hz = ~100k/s) and the request rate.

## Evaluation criteria

- [ ] Stored live driver location in a **spatial index / in-memory grid**, not a plain DB table.
- [ ] Designed **matching** to claim a driver atomically (no double-assignment).
- [ ] Estimated the live-update rate (drivers × Hz) and request peak.
- [ ] Designed **multi-AZ availability** so a lost zone doesn't strand riders.
- [ ] Separated the ephemeral live-location plane from the durable trip record.
- [ ] Covered a failure (location service degraded, driver vanishes).

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** 100k drivers moving constantly, 10k requests/s peak; matching must be near-instant; a zone loss must not strand riders.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Active drivers | 100k |
> | Location updates | 100k × ~2 Hz ≈ **200k updates/s** |
> | Ride requests | 10k/s peak |
> | Trips/day | ~a few million |
> | Trip records | durable in DB (small rows) |
>
> **Bottleneck:** **live, geographically-indexed location at 200k updates/s** — the read/write of "who's near here right now." That's the dominant problem.
>
> **Design:**
> - **Live location index (in-memory, geographic):** drivers report position; a **grid / geohash / spatial index in Redis** stores `driver_id → current cell`, updated ~2 Hz. This is **ephemeral** (not durable; drivers without a fresh update are simply not matchable).
> - **Matching service:** on a ride request, look up nearby *cells* → candidate drivers; filter by rating/surge/type; **atomically claim** the driver (a `CAS`/`SET NX` on `driver_id → status=booked`), preventing two riders from taking the same driver. Emit an offer to the rider + driver.
> - **Durable trip:** once accepted, write the **trip record** (origin, dest, driver, rider, fare) to PostgreSQL — the durable source of truth.
> - **Live tracking (trip phase):** a real-time stream per trip updates both rider and driver position for the ride; this is separate from the *matching* index and is ephemeral.
> - **HA:** the **location index and matching service run multi-AZ ([[High Availability Design]])** — an in-memory layer is replicated so a lost zone doesn't strand riders. The *trip* DB is replicated for durability.
> - **Failure:** driver location goes stale → treat as unavailable (don't match); a driver drops mid-trip → trip record persists, rider notifies, reassign or refund; a zone loss → failover of the match/location layer to the healthy zone.
>
> ```mermaid
> flowchart TB
>     DRV[Drivers] -->|~200k upd/s| LOC[(In-memory geo index / grid)]
>     RID[Rider requests] --> MATCH[Matching service]
>     MATCH -->|nearest cells| LOC
>     MATCH -->|atomic claim| CLAIM[(Driver claim store)]
>     MATCH --> TRIP[(Trip record DB)]
>     MATCH --> STREAM[Live trip tracking stream]
> ```

<details>
<summary>Why the in-memory geo index, not a DB table (one-liner)</summary>
200k location updates/s with "find nearest driver" on every request can't be served by a disk table that scans all drivers. An in-memory grid/geohash index answers "nearest cell → drivers" in O(small) and absorbs 200k/s writes, and it's *ephemeral* — you don't need to persist "driver was at (x,y) at 12:00:01" unless you choose to log it.
</details>

## Quiz

<details>
<summary>1. Why can't a normal indexed database table serve the "nearest driver" query?</summary>
A B-tree index serves exact/range lookups on a *static* key, not "give me all points within radius of a moving point at 200k updates/s." Each request would require a **spatial scan** over potentially all drivers, and the DB would also need to absorb 200k updates/s. A spatial index (grid/geohash) stores *which cell each driver is in* so "nearest" is a small cell lookup, and it lives in memory where 200k/s updates and fast reads are natural.
</details>

<details>
<summary>2. Why must matching "atomically claim" the driver, and what happens if you don't?</summary>
Without an atomic claim, two concurrent riders could each read "driver D is available" and both book them — a **double-assignment**. An atomic claim (`SET NX`/CAS on the driver) ensures only one rider wins; the loser is matched elsewhere. The DB "trip record" and the in-memory claim must agree, so the claim is the *in-memory* gate and the durable trip confirms it.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> In a dense city at rush hour, the "nearest available driver" is too far, and surge pricing is set **per-cell**. Meanwhile the *location index* runs in memory across several nodes and you must decide **which node answers a request**. (1) Design how you **shard the location index** (by geohash region) and how the matching service **finds the right shard** without asking every shard. (2) Explain the **surge-pricing** flow and its consistency requirement (is it "needs to be exact"?). (3) Name the failure: a city block's shard goes down — what happens, and how do you fail over without stranding riders?

<details>
<summary>Reference reasoning</summary>
(1) **Shard the location index by geohash region** — each shard owns the drivers in a geographic zone. Matching resolves the request's cell → the owning shard → queries only that shard (one hop), not all. The shard key is geography, so "nearest" stays local to a shard. (2) Surge pricing is a **per-region business signal, not a money-correctness invariant** — it needs to be *consistent enough* to not wildly mismatch (no rider vs. driver see wildly different multipliers), but it's not a transaction; recompute on a small interval and accept it's eventually-consistent. Do **not** put surge in the critical matching transaction. (3) If a region's shard dies, you **fail over** to its replica in another AZ (the index is replicated for HA); a *briefly stale* location during failover is acceptable — you simply don't match until it recovers, or you fall back to a coarse region. The key: since location is **ephemeral**, you never *lose* a durable thing — a dead shard only delays matching in that area, and failover restores it. The durable trip (already recorded) is unaffected.
</details>

## Further Reading
[[High Availability Design]] · [[Capacity Estimation]] · [[Consistency Models]] · [[Payment System Design]]

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
