---
title: "LAB — Add Redis"
type: lab
stage: "5 - Databases"
difficulty: medium
status: pending
prerequisites:
  - "[[Redis]]"
  - "[[Caching]]"
  - "[[PostgreSQL]]"
  - "[[Backend Engineering]]"
related:
  - "[[Redis]]"
  - "[[Caching]]"
  - "[[Pub-Sub]]"
  - "[[Rate Limiting]]"
tags:
  - lab
  - database
  - redis
  - caching
---

# LAB — Add Redis

> [!abstract] Objective
> Add Redis to a FastAPI app for caching, rate limiting, and pub/sub. You'll learn the data structures (strings, hashes, sorted sets, streams), TTLs, and cache invalidation — and understand when Redis is the right tool and when it isn't.

## Prerequisites
- [[Redis]] — the data structures and commands.
- [[Caching]] — TTLs, invalidation, cache-aside.
- [[PostgreSQL]] — the source of truth you're caching.
- [[Backend Engineering]] — the app layer.

## Goal
Build: a FastAPI app that uses Redis for a cache-aside read path, a rate limiter, and a pub/sub channel.

## Requirements
- [ ] Connect to Redis from FastAPI.
- [ ] Cache-aside: read from cache, fall back to DB, populate cache with a TTL.
- [ ] Invalidate the cache on writes.
- [ ] A rate limiter using a Redis counter with TTL.
- [ ] A pub/sub channel for a simple notification.
- [ ] Graceful behavior when Redis is down.

## Step-by-Step

### Step 1: Setup
```bash
mkdir redis-app && cd redis-app
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]" redis
# start Redis: redis-server
```

### Step 2: Connect
```python
import redis.asyncio as aioredis
from fastapi import FastAPI

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379", decode_responses=True)
```

### Step 3: Cache-aside read
```python
import json

async def get_note(note_id: str):
    cached = await r.get(f"note:{note_id}")
    if cached:
        return json.loads(cached)          # cache hit
    note = await db_fetch(note_id)         # cache miss -> DB
    if note:
        await r.set(f"note:{note_id}", json.dumps(note), ex=60)  # populate, TTL 60s
    return note
```

### Step 4: Invalidate on write
```python
async def update_note(note_id: str, body: dict):
    await db_update(note_id, body)
    await r.delete(f"note:{note_id}")      # invalidate, don't try to update cache
```

### Step 5: Rate limiter
```python
from fastapi import HTTPException

async def rate_limit(key: str, limit: int = 10, window: int = 60):
    pipe = r.pipeline()
    pipe.incr(f"rl:{key}")
    pipe.expire(f"rl:{key}", window)
    count, _ = await pipe.execute()
    if count > limit:
        raise HTTPException(429, "rate limited")
```

### Step 6: Pub/sub
```python
import asyncio

async def publish(channel: str, data: dict):
    await r.publish(channel, json.dumps(data))

async def subscribe_loop(channel: str):
    pubsub = r.pubsub()
    await pubsub.subscribe(channel)
    async for msg in pubsub.listen():
        if msg["type"] == "message":
            print("received:", msg["data"])
```

### Step 7: Handle Redis being down
Wrap Redis calls in try/except and fall back to the DB so a Redis outage degrades, not crashes:
```python
try:
    cached = await r.get(f"note:{note_id}")
except Exception:
    cached = None   # Redis down -> go straight to DB
```

## Deliverables
- A working cache-aside read path with TTL and invalidation.
- A rate limiter.
- A pub/sub channel.
- A short note on your invalidation strategy and Redis-down behavior.

## Verification
- [ ] First read of a note hits the DB; the second hits the cache (log both).
- [ ] Updating the note invalidates the cache; the next read is fresh.
- [ ] Exceeding the rate limit returns 429.
- [ ] A published message is received by the subscriber.
- [ ] Stopping Redis degrades reads to the DB instead of erroring.

## Stretch Goals
- Use a sorted set for a leaderboard or recent-messages list.
- Use a Redis stream for message history.
- Add a distributed lock with `SET NX EX`.

## Common Pitfalls
- No TTL — stale data forever.
- Updating the cache on write instead of invalidating — consistency bugs.
- Treating Redis as the source of truth — it's a cache.
- Not handling Redis outages — the app crashes when the cache dies.
- Cache stampede — many requests miss at once and hammer the DB.

## Reflection Questions
- When is cache-aside better than write-through?
- How do you keep the cache consistent with the DB?
- What data should never go in Redis?

---
> [!info] Related
> [[LAB — Add Background Jobs]] · [[LAB — Simulate Redis Failure]] · [[Redis]]
