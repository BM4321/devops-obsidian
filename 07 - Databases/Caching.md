---
title: "Caching"
type: concept
stage: "4 - Databases"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Database Fundamentals]]"
  - "[[Redis]]"
  - "[[Indexes]]"
related:
  - "[[Redis]]"
  - "[[NoSQL]]"
  - "[[Graceful Degradation]]"
tags:
  - concept
---

# Caching

## Definition
Caching stores a **copy of frequently-accessed data** in a faster store (RAM/Redis) so repeated reads avoid a slower source (disk/PostgreSQL/network). A cache is an **optimization that holds derived, disposable data** — it is never the source of truth. Patterns: **cache-aside**, **read-through**, **write-through**, plus invalidation via **TTL**, delete-on-write, or events.

## Why It Exists
Reading the same hot data from a database on every request is wasteful and, at scale, the database becomes the bottleneck. The 80/20 rule — a small set of data gets most reads — means caching a fraction of data can eliminate the majority of DB load. Caching buys **latency** (sub-ms vs ms) and **capacity** (fewer DB hits, more headroom). It exists precisely because databases and backends are slower than the hot path demands.

## Mental Model
A cache is the **grocery list you keep on the fridge** instead of calling the store each time. It's fast to read, but it can go stale — someone may have changed the inventory since you wrote the list. So you (a) put an expiry on the list (TTL), (b) cross it off when you update the item (invalidation), and (c) never treat the list as the authoritative inventory (source of truth = the store). A cache that can go stale is a cache you trust *within a freshness bound*.

## How It Works

### Cache-aside (lazy load) — the most common
```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB
    App->>Cache: GET key
    alt cache hit
        Cache-->>App: value
    else cache miss
        Cache-->>App: null
        App->>DB: read row
        DB-->>App: value
        App->>Cache: SET key value EX 300
        App-->>App: return value
    end
```
App owns the logic: read cache, on miss read DB and populate. Disposable, simple, resilient. Risk: stampede on hot-key expiry.

### Read-through
The cache layer itself fetches from the store on miss and returns. Same shape as cache-aside but logic lives in the cache library, and the app always talks to the cache. Cleaner call sites; more code in the caching layer.

### Write-through
The cache is updated **in the write path** — every write goes to cache then DB (or cache+DB atomically). Stronger consistency, but: adds write latency, and you may write data you never read. Often combined with read-through for strong reads.

### Invalidation — the hard part
- **TTL:** expire after a bounded time; simplest, gives bounded staleness.
- **Delete-on-write:** when the DB row changes, delete the key; next read repopulates.
- **Write-through:** keep the cache current in the write path.
- **Async/event invalidation:** a change event triggers cache deletion across servers (see [[Message Queues]]).

## Code Example (cache-aside in Python)
```python
import redis, json, psycopg2
r = redis.Redis(host="localhost", decode_responses=True)

def get_room_meta(room_id, ttl=300):
    key = f"room:{room_id}:meta"
    hit = r.get(key)
    if hit is not None:
        return json.loads(hit)                      # cache hit
    # cache miss: read DB, populate, return
    val = db.fetchone("SELECT * FROM rooms WHERE id=%s", (room_id,))
    if val is None:
        return None
    r.setex(key, ttl, json.dumps(val))               # populate with TTL
    return val

def update_room(room_id, name):
    db.execute("UPDATE rooms SET name=%s WHERE id=%s", (name, room_id))  # write truth
    r.delete(f"room:{room_id}:meta")                 # delete cache -> next read repopulates
```
**Cache invalidation** happens via `r.delete` on the write. This avoids forever-stale reads.

## Cache stampede & thundering herd
When a hot key expires and thousands of requests miss at once, each hits the DB → overload. Mitigations:
- **Single-flight/coalescing:** one process repopulates; others wait for it.
- **Stale-while-revalidate:** serve the old value while refreshing in background.
- **Jittered TTL:** expire keys spread out, not in lockstep.
- **Early refresh:** refresh a key before its TTL reaches zero.

## Consistency implications
A cache introduces **staleness** by design. The key rule: **cache is never the source of truth.** Any read that must be read-your-writes (a user seeing their own latest message instantly) must either bypass the cache, use write-through, or accept a defined staleness bound. Under no circumstances should a cache be the only copy of critical data — if the cache is wiped (restart, eviction) the DB must still have everything.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Latency | Big win (sub-ms) | Reads near-instant |
| DB load | Big reduction | Fewer queries on hot path |
| Cost | Medium | RAM/cache infra, invalidation engineering |
| Complexity | Medium | Stale data, invalidation, stampede |
| Consistency | Weaker | Staleness window |
| Reliability | Adds a failure point | Cache outage must not break app |
| Operational | Medium | Eviction policy, monitoring, failure drill |

## Common Mistakes
- **Cache as source of truth** → data loss/incorrect reads on restart.
- **No TTL / no invalidation** → forever-stale data.
- **No eviction policy** → OOM or evicting critical data.
- **Caching un-frequent or un-query-worthy data** — caching data that isn't hot wastes RAM.
- **Cache stampede** unhandled on hot keys → DB collapse.
- **Ignoring cache failure** — treating cache as critical so an outage = app outage (should degrade gracefully).
- **Caching too broadly** (whole tables) instead of targeted hot data.
- **Write-through to a cache of an unread value** — wasted write cost.

## When To Use
- Hot read paths measured to be DB-bound (profiles, room lists, recent messages).
- Read-heavy workload where a small hot set dominates.
- To protect the DB from spikes (e.g., viral content).

## When NOT To Use
- Write-heavy or one-off reads — caching a rarely-read value adds complexity for nothing.
- Data that must be read-your-writes/strongly consistent without a staleness bound.
- Very small datasets — just index them.
- Where the cache would be the only copy and loss is unacceptable.

## Related Concepts
[[Redis]] · [[NoSQL]] · [[Graceful Degradation]] · [[Indexes]] · [[Message Queues]]

## Case Study
The chat app caches room metadata and recent message lists in Redis (cache-aside + TTL). On a message insert, the app **deletes** the affected cache keys so the next read repopulates. If Redis is down, the app reads from PostgreSQL with degraded freshness ([[Graceful Degradation]]) — the cache is an optimization, never a single point of failure, and never the source of truth for messages.

## Quiz
<details>
<summary>What is the difference between cache-aside and write-through?</summary>
Cache-aside: the app reads cache, on miss reads the DB and populates; writes go to the DB and invalidate the cache. Write-through: the cache is updated in the write path alongside the DB (cache then DB). Cache-aside is simpler/more resilient (cache disposable) but has more miss-work; write-through keeps the cache current but adds write latency and complexity.
</details>

<details>
<summary>How do you avoid a cache stampede on a hot key?</summary>
Single-flight (one request repopulates, others wait), stale-while-revalidate (serve old value, refresh in background), jittered TTL (keys expire spread out), or early refresh before TTL hits zero. This stops the DB from being overwhelmed by a burst of simultaneous misses.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat caches recent messages in Redis. A user's sent message doesn't appear instantly on their device. Diagnose whether this is a staleness bug or an expected cache semantics, and design the fix without making Redis the source of truth.

<details>
<summary>Reference approach</summary>
This is a **read-your-writes consistency** problem. If the sent-message read path serves only from cache, the user may read a stale cache before their write propagated/invalidation ran. Fix: (1) ensure the write invalidates the cache key synchronously in the same request, and/or (2) serve the user's own latest messages from PostgreSQL (truth) on that path, or use a short-TTL or a read-through with write-through for that key. The invariant: **a user must read their own committed write** — the cache can serve others with bounded staleness, but not the author's own latest write. Never rely on the cache to be current for the author of a mutation.
</details>

## Further Reading
- Redis docs and *Redis in Action* — cache-aside and invalidation patterns.
- *Designing Data-Intensive Applications* — caching and read-your-writes semantics.

---
> [!info] Next
> [[API Design]] · Back to [[Software Architecture Roadmap]]
