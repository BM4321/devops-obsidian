---
title: "Redis"
type: concept
stage: "4 - Databases"
difficulty: advanced
status: learning
prerequisites:
  - "[[Database Fundamentals]]"
  - "[[Caching]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Caching]]"
  - "[[NoSQL]]"
  - "[[Distributed Locks]]"
  - "[[Pub-Sub]]"
  - "[[Message Queues]]"
tags:
  - concept
---

# Redis

## Definition
Redis is an open-source, **in-memory data structure store** often used as a cache, message broker, and ephemeral state engine. It provides rich data structures (strings, hashes, lists, sets, sorted sets, streams), sub-millisecond latency, **TTL/expiry**, **eviction**, optional persistence (RDB snapshots + AOF), **Pub/Sub**, and single-threaded atomic command execution. It is *not* a durable source of truth by default.

## Why It Exists
Disks are slow; relational ACID is heavy. Redis exists to serve **hot, low-durability, high-churn data at sub-ms latency in memory**: caches, sessions, presence, rate-limit counters, real-time queues, and distributed coordination primitives. Its power comes from putting data in RAM and executing commands **atomically in a single thread**, so concurrent operations are serialized without locks. Its biggest trap is that people misuse it as a database and then lose data.

## Mental Model
Think of Redis as **a shared, very fast whiteboard that lives in RAM** at the center of many servers. Any server can read/write it instantly. It has clever "shapes" to write on: a string (a value), a hash (a record), a list (a queue), a set (a dedupe bag), a sorted set (a leaderboard). You can put expiry timestamps on anything and set rules for what to erase when memory fills. But it's a whiteboard — **if the power flickers, you must choose how much you want to persist**. The reliability you get is exactly what you configure, no more.

## How It Works — architecture

```mermaid
flowchart TB
    subgraph Clients
        S1[Server 1]
        S2[Server 2]
        S3[Server N]
    end
    subgraph Redis cluster
        M[Primary Redis]
        R1[Replica 1]
        R2[Replica 2]
    end
    S1 --> M
    S2 --> M
    S3 --> M
    M -->|async replication| R1
    M -->|async replication| R2
    M -->|RDB snapshot| DiskR[(RDB on disk)]
    M -->|AOF log| AOFD[(AOF append on disk)]
```

- **Single-threaded event loop:** every command is atomic; no locks between commands. Great for counters and Lua scripts, but one slow `KEYS *` or a huge `KEYS`/`SORT` blocks everyone.
- **In-memory:** data lives in RAM; the OS page cache and network path dominate latency.

### Persistence — the two knobs
| Mechanism | What | Durability | Cost | Use |
|-----------|------|-----------|------|-----|
| **RDB** (snapshot) | Periodic point-in-time dump of the dataset | Loses everything since last snapshot | Cheap, compact | Restart speed, snapshots |
| **AOF** (append-only log) | Log of every write command | Depends on `appendfsync` policy | More overhead | More durability |
| **RDB + AOF** | Snapshot + log | Recover to last command (if `everysec`) | Moderate | Production defaults |

> [!warning]
> **Redis persistence is a spectrum, not a guarantee.** With `appendfsync always` you approach durability but pay a huge fsync cost per write. Most setups use `everysec` and accept losing up to ~1s on a crash. If you truly cannot lose data, don't put it in Redis — put it in PostgreSQL and treat Redis as a cache of it.

### Eviction & TTL
- **TTL:** every key can expire (`SETEX`, `EXPIRE`). Expired keys are lazy-deleted on access + periodically swept.
- **Eviction** (`maxmemory` + `maxmemory-policy`) when RAM is full:
  - `noeviction` (default): reject writes once full — writes fail.
  - `allkeys-lru` / `volatile-lru`: evict least-recently-used keys (LRU) from all / only expiring keys.
  - `allkeys-lfu` / `volatile-lfu`: least-frequently-used.
  - `allkeys-random`: evict randomly.
  - `volatile-ttl`: evict keys closest to expiry.
- **Choosing the right policy matters:** LRU for caches, LFU for skewed access, `noeviction` for state you must keep (presence) — and watch for eviction churn.

## Data Structures (with examples)
| Type | Model | Best for | Example |
|------|-------|----------|---------|
| **String** | single value | counters, simple caches, tokens | `SET token:abc 1 EX 3600` |
| **Hash** | field:value map | a record / object | `HSET user:1 name alice online 1` |
| **List** | ordered list | queue/stack | `LPUSH queue x` `BRPOP` |
| **Set** | unique values | membership, dedupe | `SADD followers:{1} 2` |
| **Sorted set** | value + score, sorted | leaderboards, ranges | `ZADD scores 5.0 a` |
| **Streams** | append-only log w/ consumer groups | reliable fan-out, event log | `XADD` |
| **Pub/Sub** | fire-and-forget messages | ephemeral broadcast | `PUBLISH channel msg` |

### Code example (Python, using hash + sorted set for presence)
```python
import redis
r = redis.Redis(host="localhost", decode_responses=True)

# Presence: hash of user -> last-seen timestamp, expire the key after 60s
r.hset("presence", "alice", 12345)
r.expire("presence", 60)   # whole hash expires — resets on activity

# Leaderboard / top N: sorted set
r.zadd("leaders", {"alice": 99, "bob": 50})
print(r.zrevrange("leaders", 0, 4, withscores=True))
```
> [!warning] `expire` on a hash expires the *whole key*. For per-user presence, prefer a TTL per user field via `hset` + expire the field, or per-key. Getting TTL granularity wrong is a common Redis bug.

## Caching patterns (see [[Caching]] for the deep treatment)

### Cache-aside (lazy load)
```python
def get_user(user_id):
    key = f"user:{user_id}"
    val = r.get(key)
    if val is not None:
        return json.loads(val)
    val = db.query("SELECT * FROM users WHERE id=%s", (user_id,))  # miss
    if val is None:
        return None
    r.setex(key, 300, json.dumps(val))  # populate with TTL
    return val
```
Application reads cache, populates on miss, invalidates on write. Simple, resilient (cache is disposable), but has a **cache stampede** risk under a burst of misses.

### Read-through / write-through (library-managed)
The cache layer itself fetches from the store on miss (read-through) and writes both cache + store together (write-through). More code in the cache layer; stricter consistency; write-through adds write latency and can write data you never read.

### Cache invalidation
The eternal hard problem. Options:
- **TTL** — simplest, bounded staleness (the "good enough" default).
- **Delete on write** — invalidate the key when the DB row changes; next read repopulates.
- **Write-through** — keep cache updated in the write path.
- **Async invalidation via events** — a message triggers cache delete (see [[Message Queues]]).

> The classic bugs: (1) **cache as source of truth** — a restart returns old data, (2) **update the cache with a partial/incorrect value**, (3) **no invalidation** → forever-stale reads, (4) **cache stampede**.

### Cache stampede
When a hot key expires and thousands of requests simultaneously miss and each hits the DB → thundering herd. Mitigations: **request coalescing / single-flight** (one process repopulates, others wait), **stale-while-revalidate** (serve old value while refreshing), **jittered TTL** so keys don't expire in lockstep, or **early refresh** before TTL hits zero.

## Distributed caching & the split-brain trap
In a multi-server deployment, the cache must be **shared** (all servers see the same keys), or one server caches `user:5` while another has a stale copy → inconsistent reads. Use a shared Redis. But even shared, Redis is **not the source of truth**; PostgreSQL is. The cache can always be behind. This is the #1 consistency implication: **you get stale reads** by design, bounded by TTL/invalidation. If a read must be read-your-writes (a user sees their own latest message instantly), you must not serve it purely from a stale cache.

## Pub/Sub & Streams
- **Pub/Sub:** fire-and-forget broadcast to subscribers on a channel. **Not durable** — if a subscriber is down or slow, messages are **lost**. Good for presence/heartbeat, not for reliable delivery.
- **Streams:** an append-only, durable (to the extent Redis persists) log with **consumer groups** — each group tracks its own cursor, supports acknowledgments, redelivery, and replay. Use streams when you need to not-lose messages (see [[Message Queues]], [[Pub-Sub]]). If you need true durability + retention, consider a real queue/broker.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | RAM is expensive vs disk; must right-size |
| Complexity | Low–medium | Rich structures, easy API; subtle on persistence |
| Performance | Outstanding | sub-ms; single-thread atomic ops |
| Scalability | Vertical, then Redis Cluster | Cluster adds complexity; single-writer per key |
| Reliability | **Weak unless configured** | Volatile default; AOF/RDB + replicas needed |
| Consistency | Eventual on cache; can be stale | Never rely on it as source of truth |
| Operational burden | Medium | Persistence config, eviction, cluster ops, failure drills |

### Failure scenarios
- **Redis down/restart** → cache empties → **cache stampede** on the DB → DB overload → cascading failure. Mitigate with `maxmemory` headroom, replicas, connection timeouts, and **graceful degradation** (see [[Graceful Degradation]]).
- **Slow `KEYS *` / big `SORT`** → blocks the single thread → every request stalls. Avoid in prod; use `SCAN`.
- **Memory full with `noeviction`** → writes fail → the app may return errors if it treats cache as critical. Use eviction for caches, and treat cache failures as non-fatal.
- **Asynchronous replication lag** → a replica promoted during failover may have lost the latest writes → ephemeral state lost (acceptable) or inconsistent (bad if you treated it as truth).

## When Redis is appropriate
- Caching hot reads (profiles, recent messages) to protect PostgreSQL (see [[Caching]]).
- **Ephemeral high-churn state**: presence, typing indicators, online device lists.
- Counters/rate limiting (`INCR`), leaderboards (sorted sets), session store.
- Pub/Sub fan-out for presence across servers (see [[ADR-004 — Redis for Presence]]).
- Distributed locks (with care — see [[Distributed Locks]]).

## When Redis is NOT appropriate
- **Durable source of truth** — you will lose committed data. Use PostgreSQL.
- Large data that fits memory poorly — RAM is costly; disk/column store is cheaper.
- Relational joins, ad-hoc querying, secondary indexes — Redis is not a query DB.
- Reliable messaging/queues requiring durability guarantees — use streams carefully or a real broker.
- The only copy of anything you can't afford to lose.

## Common Mistakes
- **Treating Redis as a database** (source of truth) → data loss on restart.
- **No persistence config** and assuming it survives restart.
- **No eviction policy** → OOM / eviction of data you didn't want evicted.
- **Blocking commands in prod** (`KEYS *`) stalling the single thread.
- **Expiring a hash clears the whole key** — mis-scaled TTL granularity.
- **Cache stampede** on hot keys without single-flight or jitter.
- Ignoring **failure** — treating cache as must-have so a Redis outage becomes an outage.
- Cache-as-source-of-truth in a read-your-writes scenario.

## Related Concepts
[[Caching]] · [[NoSQL]] · [[Distributed Locks]] · [[Pub-Sub]] · [[Message Queues]] · [[Distributed Systems Fundamentals]] · [[Presence]]

## Case Study
The chat app uses Redis for **presence** (hash of user→TTL, with expiry), **pub/sub** fan-out between WebSocket servers ([[ADR-004 — Redis for Presence]]), and **caching** of hot profiles / room lists. PostgreSQL is the durable source of truth; if Redis dies, the app falls back to "presence unknown" and serves reads from PostgreSQL with degraded freshness. Messages never live in Redis — losing a message is a data-loss incident.

## Explain It Yourself
> Without looking at the note, explain: "Why is Redis single-threaded, what's the biggest operational consequence, and why is it not a durable source of truth by default?" Then explain the cache-aside pattern and why the DB must survive a full cache wipe.

## Common Wrong Mental Models
- **Wrong:** "Redis is a database you can rely on for durability."
  **Correct:** Redis is primarily an **in-memory cache/store**. RDB/AOF persistence is best-effort; you can lose data. For data you can't afford to lose, keep it in PostgreSQL and treat Redis as a cache.
- **Wrong:** "Redis is fast, so I can run any command."
  **Correct:** Redis is single-threaded — a slow command (`KEYS *`, huge `SORT`) **blocks all other commands** on that instance. Use `SCAN` and small ops.
- **Wrong:** "A cache is just a performance optimization; it can't cause bugs."
  **Correct:** Caches introduce **staleness, stampedes, and split-brain** across servers. A cache that's the only route to data is a single point of failure. The DB must survive a full cache wipe.
- **Wrong:** "Redis can be the source of truth for presence."
  **Correct:** Presence is ephemeral (TTL-expiring) and Redis is fine for it, but it's not durable truth. Messages must never live only in Redis — losing them is a data-loss incident.

## Scenarios

### Scenario 1: "Redis is suddenly slow / all clients stall"
**Situation:** Every Redis command hangs.

**Reasoning:** A slow command is blocking the single thread — likely `KEYS *`, a huge `SORT`, or a large value operation.

**What you'd do:** Check `SLOWLOG`; stop the offending command; use `SCAN` instead of `KEYS *`. Never run `KEYS *` on hot production Redis.

### Scenario 2: "Two app servers show different cached data (split-brain)"
**Situation:** Server A and B return different values for the same key.

**Reasoning:** Each server has its own in-memory cache, so they diverge.

**What you'd do:** Move the cache to a **shared Redis** so all servers read the same keys; use cache-aside with **delete-on-write** invalidation; keep PostgreSQL as truth. See the Senior Challenge above.

### Scenario 3: "A hot key expires and the DB collapses (stampede)"
**Situation:** A burst of requests all miss the cache and hit the DB.

**Reasoning:** Cache stampede — a hot key expired and everyone repopulated at once.

**What you'd do:** Single-flight/coalescing, stale-while-revalidate, jittered TTL, or refresh-before-expiry. The DB must survive a full cache wipe.

### Scenario 4: "Redis restarted and everything is cold"
**Situation:** After a restart, all cache misses hit the DB.

**Reasoning:** Redis lost its in-memory data (or RDB is stale).

**What you'd do:** Accept the cold start (the DB must handle it), or use AOF for faster recovery. This is why the DB must survive a cache wipe.

## Progressive Exercises
1. **Beginner:** Use `redis-cli` to SET/GET/INCR and observe atomicity.
2. **Intermediate:** Implement cache-aside for a read path; add delete-on-write invalidation.
3. **Advanced:** Reproduce a cache stampede (hot key + concurrent misses) and fix with single-flight + jittered TTL.
4. **Engineering:** Design the Redis usage for a chat app: presence (TTL), pub/sub fan-out, and caching — with PostgreSQL as truth and a defined fallback if Redis dies.

## Reasoning Quiz
<details>
<summary>1. Why is Redis single-threaded, and what's the biggest consequence?</summary>
Single-threading makes every command atomic (no locks for INCR/Lua), giving high throughput. The cost: a slow command blocks all other commands on that instance, stalling every client.
</details>

<details>
<summary>2. Why is Redis not a durable source of truth by default?</summary>
It's in-memory; RDB/AOF persistence is best-effort (you can lose data since the last snapshot/fsync). For data you can't afford to lose, keep it in PostgreSQL and treat Redis as a cache.
</details>

<details>
<summary>3. What is a cache stampede and how do you stop it?</summary>
A hot key expires and a burst of requests all miss and hit the DB. Mitigations: single-flight/coalescing, stale-while-revalidate, jittered TTL, or refresh-before-expiry.
</details>

<details>
<summary>4. Why must the database survive a full cache wipe?</summary>
Because the cache is an optimization, not a source of truth. If the cache is the only route to data, a cache failure (restart, eviction, stampede) becomes an outage. The DB must be able to serve all reads.
</details>

## Quiz
<details>
<summary>Why is Redis single-threaded, and what's the biggest operational consequence?</summary>
Single-threading makes every command **atomic** — no locks are needed for `INCR` or Lua scripts, giving high throughput. The cost: any slow command (a `KEYS *` scan, a huge `SORT`) **blocks all other commands** on that Redis for its duration, stalling every client. Prefer `SCAN` and small ops; never run `KEYS *` on a hot production Redis.
</details>

<details>
<summary>Redis is not durable by default — how do RDB and AOF differ in what you can lose?</summary>
RDB snapshots periodically capture the dataset; you lose everything written since the last snapshot. AOF logs every write; with `appendfsync=everysec` you lose at most ~1 second on a crash, with `always` near-zero but huge fsync cost. Neither is a true DB-grade durability — for data you can't afford to lose, keep it in PostgreSQL and treat Redis as a cache.
</details>

<details>
<summary>What is a cache stampede and how do you stop it?</summary>
When a hot key expires and a burst of requests all miss simultaneously and each hits the DB, overloading it. Mitigations: single-flight/request coalescing (one repopulates, others wait), stale-while-revalidate, jittered TTL so keys expire spread out, or refresh before expiry. This protects the DB from a thundering herd on cache expiry.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You deploy a second app server. Suddenly users see stale presence/typing across the two servers. Diagnose, and then design the caching/presence architecture that keeps the cache consistent across multiple servers without making Redis the source of truth.

<details>
<summary>Reference approach</summary>
Problem: an **in-memory, per-server cache** means server A caches `user:9` while server B has a stale copy — split brain. Fix: move presence/cache to a **shared Redis** so all servers read the same keys, and make presence purely ephemeral (TTL-expiring) so it's not a durable source of truth. For cached *reads* of PostgreSQL data, keep PostgreSQL as truth, use cache-aside with **delete-on-write** invalidation on the server that mutates, and accept bounded staleness from the others — or use a single writer per key / pub/sub invalidation to propagate. Consistency requirement: never let the cache be the only copy; a read-your-write read must consult truth or accept a defined staleness bound.
</details>

## Senior Engineer Challenge (advanced)
> [!challenge] Senior Challenge
> Your cache holds the 1000 hottest chat rooms. During a spike, the top rooms' keys expire together and the DB collapses. Design a resilient cache-eviction-and-refresh strategy.

<details>
<summary>Reference approach</summary>
Combine: (1) **jittered TTL** so the top rooms don't expire in lockstep; (2) **single-flight/coalescing** so only one request per key repopulates (others wait, protecting the DB); (3) **stale-while-revalidate** — serve the old value while a background job refreshes, so no request blocks; (4) **LRU/LFU eviction with headroom** so you never thresh, and monitor `maxmemory`; (5) a **fallback to PostgreSQL** on cache miss so the cache is an optimization, not a single point of failure. The architecture guarantee: the DB must survive a full cache wipe, so the cache must never be the only route to the data.
</details>

## Further Reading
- Redis official docs — *Persistence*, *Eviction*, *Data types*, *Redis Streams*.
- Redis in Action (Josiah L. Carlson) — the classic on caching/patterns.

---
> [!info] Next
> [[Caching]] · Back to [[Software Architecture Roadmap]]
