---
title: "LAB — Simulate Redis Failure"
type: lab
stage: "8 - Reliability"
difficulty: medium
status: pending
prerequisites:
  - "[[Redis]]"
  - "[[Observability & Reliability]]"
  - "[[Graceful Degradation]]"
  - "[[Caching]]"
  - "[[Observability]]"
related:
  - "[[Redis]]"
  - "[[Observability & Reliability]]"
  - "[[Graceful Degradation]]"
  - "[[Caching]]"
tags:
  - lab
  - reliability
  - redis
  - failure
---

# LAB — Simulate Redis Failure

> [!abstract] Objective
> Kill Redis and watch what happens. Redis is a cache and a queue, so its failure should degrade the app — not crash it. You'll observe the failure modes, make Redis calls fail fast, and design graceful degradation so the app keeps serving from the source of truth.

## Prerequisites
- [[Redis]] — the dependency you're failing.
- [[Observability & Reliability]] — failure modes and recovery.
- [[Graceful Degradation]] — serving through a cache outage.
- [[Caching]] — what the cache is for.
- [[Observability]] — seeing the failure.

## Goal
Build: a FastAPI app that degrades gracefully when Redis is down — reads fall through to the DB, rate limiting and pub/sub degrade, and the app never crashes.

## Requirements
- [ ] Observe the app's behavior when Redis is down.
- [ ] Make Redis calls fail fast (short timeout), not hang.
- [ ] Reads fall through to the DB when the cache is down.
- [ ] Rate limiting degrades safely (fail-open or fail-closed by design).
- [ ] Pub/sub and background jobs degrade without crashing.
- [ ] Log and expose the degraded state.

## Step-by-Step

### Step 1: Baseline
Run your app with Redis up. Confirm caching, rate limiting, and pub/sub work.

### Step 2: Kill Redis
```bash
docker stop redis
# or: redis-cli shutdown
```

### Step 3: Observe the failure
```bash
curl -i http://localhost:8000/notes/1
```
Note whether it hangs, 500s, or crashes. Check the logs.

### Step 4: Fail fast on Redis calls
```python
import redis.asyncio as aioredis

r = aioredis.from_url("redis://localhost:6379", socket_connect_timeout=1, socket_timeout=1)
```

### Step 5: Fall through to the DB on cache miss
```python
async def get_note(note_id: str):
    try:
        cached = await r.get(f"note:{note_id}")
        if cached:
            return json.loads(cached)
    except Exception:
        pass   # Redis down -> skip cache, go to DB
    return await db_fetch(note_id)   # source of truth
```

### Step 6: Decide rate-limit behavior
Choose deliberately: fail-open (allow when Redis is down) or fail-closed (reject). Document the choice:
```python
async def rate_limit(key: str):
    try:
        count = await r.incr(f"rl:{key}")
        await r.expire(f"rl:{key}", 60)
        if count > 10:
            raise HTTPException(429, "rate limited")
    except Exception:
        pass   # fail-open: don't block users because the limiter is down
```

### Step 7: Degrade pub/sub and jobs
Wrap the pub/sub loop and job enqueue so a Redis outage doesn't crash the worker:
```python
async def publish(channel: str, data: dict):
    try:
        await r.publish(channel, json.dumps(data))
    except Exception:
        log.warning("redis down, message not published")   # degrade, don't crash
```

### Step 8: Expose the degraded state
```python
@app.get("/health")
async def health():
    redis_ok = await check_redis()
    return {"status": "degraded" if not redis_ok else "ok", "redis": redis_ok}
```

### Step 9: Restore and verify recovery
```bash
docker start redis
```
Confirm the cache and rate limiting recover without an app restart.

## Deliverables
- A documented account of how the app behaved with Redis down.
- Fail-fast Redis calls (no hangs).
- Reads that fall through to the DB.
- A documented fail-open/fail-closed decision for rate limiting.
- A `/health` endpoint reporting Redis status.

## Verification
- [ ] With Redis down, reads still return data from the DB.
- [ ] Requests don't hang beyond the timeout.
- [ ] The app doesn't crash when Redis is down.
- [ ] `/health` reports `degraded` when Redis is down.
- [ ] Restarting Redis restores caching and rate limiting without an app restart.

## Stretch Goals
- Add a circuit breaker around Redis calls.
- Add a local in-memory fallback cache for the outage window.
- Add a Redis Sentinel or cluster for high availability.

## Common Pitfalls
- No timeout — the app hangs on a dead Redis.
- Treating Redis as the source of truth — reads fail when it's down.
- No fallback — a cache outage takes down the whole app.
- Failing closed on rate limiting without thinking — blocks all users.
- A pub/sub loop that crashes the worker when Redis is down.

## Reflection Questions
- Why should a cache outage never take down reads?
- When would you fail-closed on rate limiting?
- How is degrading on Redis failure different from degrading on DB failure?

---
> [!info] Related
> [[LAB — Simulate Database Failure]] · [[LAB — Add Redis]] · [[Observability & Reliability]]
