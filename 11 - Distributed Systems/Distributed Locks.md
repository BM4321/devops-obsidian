---
title: "Distributed Locks"
type: concept
stage: "8 - Distributed Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Consensus]]"
  - "[[Leader Election]]"
related:
  - "[[Consensus]]"
  - "[[Leader Election]]"
  - "[[Idempotency]]"
  - "[[Replication]]"
tags:
  - concept
  - distributed-systems
---

# Distributed Locks

> [!abstract] One-line summary
> A **distributed lock** lets only one process hold exclusive access to a resource **across machines** — but it's notoriously tricky because crashes, network delays, and clock drift break the simple "acquire/release" model, and the robust fix is a **fencing token**.

## Definition
A **distributed lock** is a mechanism that ensures **mutual exclusion** (only one process holds the lock at a time) across multiple processes running on different machines. It's used to protect shared resources (a database row, a job, an external API) that cannot tolerate concurrent access. The hard part: you can't rely on shared memory, and the lock owner can **crash, be slow, or be partitioned** — so you must handle **lease expiry**, **fencing**, and **safe release**.

## Why It Exists
On a single machine, locks use shared memory. Across machines there is no shared memory, so you need a **shared coordination service** (Redis, ZooKeeper, etcd) to represent the lock. Distributed locks exist to prevent **concurrent execution of unsafe operations** (e.g., two schedulers charging the same account) when processes run on separate hosts. They're a stronger guarantee than *retries/idempotency* — they prevent the race in the first place, whereas idempotency only repairs the duplicate after the fact.

## Mental Model
**A single public restroom key** shared by many offices. Only the person holding the key can enter the restroom; others wait or check back. Now imagine the key-holder **walks away mid-use without returning it** (crash) or is in a building with no phone service (partition). You need a rule: after some time, the key is considered returned (lease expiry), but if the old holder later returns with a "stale" key, you must recognize it's no longer valid — that's the **fencing token**.

## How It Works

### The naive (Redis SETNX) lock
- Acquire: `SET key token NX PX 30000` (set if not exists, expire in 30s).
- Work; release: delete only if the value matches your token.
- TTL/lease handles crashes (the lock auto-releases).

### Why it's still tricky ("Distributed Locks with Redis" problem)
The lock relies on Redis being available and on **accurate timing**, which is not guaranteed:
- **GC pause / slow processing:** the lock holder pauses (GC, network), the lock expires, another process acquires it and starts working → two processes hold the lock.
- **Redis failover:** lock stored on a primary that fails; a replica (without the lock) becomes primary; a second process acquires the lock → two holders.
- **Clock issues:** if using time-based expiry, skewed clocks break leases.

### The robust fix: fencing tokens
Every lock grant includes a **monotonic fencing token** (increasing number). The process must send this token with its operation, and the **protected resource rejects any operation with a stale token**. Even if two processes "hold the lock," only the one with the newest token can act.

```mermaid
sequenceDiagram
    participant P1 as Process 1
    participant LS as Lock service
    participant R as Resource (has fencing check)
    participant P2 as Process 2
    P1->>LS: acquire
    LS-->>P1: token=1
    P1->>R: write(token=1)
    Note over P1: GC pause! lock expires
    P2->>LS: acquire
    LS-->>P2: token=2
    P2->>R: write(token=2) # accepted (newest)
    P1->>R: write(token=1) # REJECTED (stale)
```

### Correctness vs performance
- **Correctness locks:** the resource must *enforce* the token. This is real mutual exclusion.
- **Performance locks** (rate limits, caching): a rare accidental double is tolerable; the naive lock is fine and cheaper.

## Mental Model
**A numbered hall pass.** Only the student holding the pass may use the lab. The teacher issues passes with increasing numbers. If a student is slow (GC) and loses the pass, a new student gets pass #2. When the slow student finally tries to use the lab with their stale pass #1, the lab staff checks the number and **turns them away** — because #2 is newer. The fencing token is that number; the lab staff is the resource that enforces it.

## Example
The chat app has a **"purge deleted rooms" job** that must run on only one worker globally. A distributed lock (or leader election) ensures one worker runs it. If the job is merely performance-oriented (reindexing), a rare double-run is fine (performance lock). If the job decrements a money-like counter, it must be a correctness lock with fencing.

## Code Example
Safe release (only the holder deletes) + token:

```python
import redis, uuid
r = redis.Redis()
TOKEN = str(uuid.uuid4())   # unique per acquisition attempt
def acquire(key, ttl_ms=30000):
    if r.set(key, TOKEN, nx=True, px=ttl_ms):
        return TOKEN          # we are the holder
    return None
def release(key, token):
    # Lua: delete only if value == our token (safe release)
    lua = """
    if redis.call('get', KEYS[1]) == ARGV[1] then
        return redis.call('del', KEYS[1])
    else return 0 end"""
    return r.eval(lua, 1, key, token)
```

The **fencing token** would be a monotonic number from the lock service; the resource must reject stale tokens. Redis alone can't enforce the resource-side check.

## Architecture Example
```mermaid
flowchart TB
    P1[Worker A] -->|acquire token=5| LS[(Lock service)]
    P2[Worker B] -->|acquire token=6| LS
    LS -->|token=5| P1
    LS -->|token=6| P2
    P1 -->|write with token 5| RES[Resource w/ fencing]
    P2 -->|write with token 6| RES
    RES -->|rejects token < 6| P1
```

## Tradeoffs
| Criterion | Notes |
|-----------|-------|
| Safety | Only as good as fencing enforcement on the resource |
| Availability | Lock service is a dependency; failover can allow double |
| Latency | One round-trip to lock service |
| Performance vs correctness | Decide which you actually need |
| Ops | Managing the lock service (Redis/etcd) |

## Common Mistakes
- No **fencing tokens** — trusting "the lock was held" when a stale holder still acts.
- Ignoring GC pause / lease expiry — believing the holder never outlives its lock.
- No **safe release** — deleting a lock you no longer own (delete someone else's lock).
- Using a performance lock where you need a correctness lock.
- Relying on wall-clock in the lock service.
- Not testing failover (Redis primary dies, lock lost/duplicated).

## When To Use
- Mutual exclusion across machines for a **performance** reason (dedupe, throttle).
- Leader election-ish roles (though [[Leader Election]]/[[Consensus]] is safer).
- Short critical sections where a rare double-run is tolerable (performance).

## When NOT To Use
- **Correctness-critical** mutual exclusion where you can't make the resource enforce fencing.
- Where consensus/leader election is the more honest tool (single-writer stores).
- Idempotent workloads — prefer [[Idempotency]] over locking.

## Related Concepts
[[Consensus]] · [[Leader Election]] · [[Idempotency]] · [[Distributed Systems Fundamentals]]

## Case Study
The chat app uses a **distributed lock** to ensure only one "recompute room member counts" job runs. It's a *performance* lock — a double-run recomputes the same counts idempotently, so fencing is optional. But for the "deduplicate gift-redemption" job, the app uses a **correctness** lock: the resource (the ledger) enforces a fencing token so a stale holder can never double-redeem.

## Quiz
<details>
<summary>Answer</summary>
During a GC pause the holder stops responding long enough for the lock's TTL to expire and another process to acquire it — now two processes "hold" the lock. A TTL alone can't fix this because timing isn't reliable. The fix is a **fencing token**: a monotonic number the resource uses to reject any operation from a stale holder, regardless of who "holds" the lock.
</details>

<details>
<summary>Answer</summary>
Safe release deletes the lock only if the value still equals your token. A naive `del key` can delete a lock that has already been **re-acquired by another process** (because the token changed), releasing the other process's lock and allowing a third to acquire — a double-holder. Comparing-then-deleting (CAS/`eval`) prevents this.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A teammate proposes using a Redis distributed lock to guarantee a "generate a unique promo code, deduct from balance, and write it" operation runs exactly once per user. Explain whether the lock is enough, what happens on a GC pause or Redis failover, and design the correct solution for *guaranteed* exactly-once behavior.

<details>
<summary>Answer</summary>
A naive Redis lock is NOT enough for this correctness-critical operation: a GC pause/lease expiry or Redis failover can allow two holders, and a single-holder lock doesn't guarantee the *write* isn't duplicated. Correct design: (1) make the operation **idempotent** with a **dedupe key** (the promo request ID) stored in a transactional store — retries are safe ([Idempotency]); (2) enforce ordering/exclusion at the **resource** (a transactional row with a unique key / a fenced ledger) so a duplicate write is rejected by the data layer, not the lock; (3) use a fencing token if you keep the lock. The lock only reduces concurrent runs; the *resource* must enforce exactly-once. Prefer a transactional DB constraint (unique key) over a distributed lock for true correctness.
</details>

## Further Reading
- Kleppmann, "How to do distributed locking" (2016).
- Martin Kleppmann's fencing token discussion in *DDIA*.

---
> [!info] Next
> [[Message Queues]] · Back to [[Software Architecture Roadmap]]
