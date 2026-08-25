---
title: "LAB — Simulate Database Failure"
type: lab
stage: "8 - Reliability"
difficulty: medium
status: pending
prerequisites:
  - "[[PostgreSQL]]"
  - "[[Observability & Reliability]]"
  - "[[Graceful Degradation]]"
  - "[[Observability]]"
  - "[[Backend Engineering]]"
related:
  - "[[Observability & Reliability]]"
  - "[[Graceful Degradation]]"
  - "[[PostgreSQL]]"
  - "[[Observability]]"
tags:
  - lab
  - reliability
  - database
  - failure
---

# LAB — Simulate Database Failure

> [!abstract] Objective
> Kill the database and watch what happens to your app. You'll observe how it degrades, find the failure modes, and design graceful degradation so a DB outage degrades the experience instead of crashing the whole service.

## Prerequisites
- [[PostgreSQL]] — the dependency you're failing.
- [[Observability & Reliability]] — failure modes and recovery.
- [[Graceful Degradation]] — serving something useful when a dependency is down.
- [[Observability]] — seeing the failure.
- [[Backend Engineering]] — the app you're hardening.

## Goal
Build: a FastAPI app that degrades gracefully when PostgreSQL is down — returning cached or degraded responses instead of 500s, with clear signals.

## Requirements
- [ ] Observe the app's behavior when the DB is down.
- [ ] Identify which endpoints fail and how.
- [ ] Add a circuit breaker or timeout so the app doesn't hang.
- [ ] Serve a degraded (cached/stale) response for reads.
- [ ] Reject or queue writes with a clear error.
- [ ] Log and expose the degraded state.

## Step-by-Step

### Step 1: Baseline
Run your app with the DB up. Confirm reads and writes work.

### Step 2: Kill the database
```bash
docker stop db
# or: sudo systemctl stop postgresql
```

### Step 3: Observe the failure
```bash
curl -i http://localhost:8000/notes/1
```
Note the behavior: does it hang, return 500, or crash? Check the logs.

### Step 4: Add a timeout and circuit breaker
```python
import asyncio
from fastapi import HTTPException

async def db_fetch(note_id: str):
    try:
        return await asyncio.wait_for(real_db_fetch(note_id), timeout=2)
    except asyncio.TimeoutError:
        raise HTTPException(503, "database unavailable")
```

### Step 5: Serve stale cache on failure
```python
async def get_note(note_id: str):
    try:
        note = await db_fetch(note_id)
        await cache_set(note_id, note)      # refresh cache on success
        return note
    except HTTPException:
        stale = await cache_get(note_id)    # fall back to stale cache
        if stale:
            return {**stale, "stale": True}
        raise HTTPException(503, "database unavailable")
```

### Step 6: Handle writes
Reject writes with a clear, retryable error instead of a generic 500:
```python
@app.post("/notes")
async def create(note: NoteIn):
    try:
        return await db_create(note)
    except HTTPException:
        raise HTTPException(503, "database unavailable, try again later")
```

### Step 7: Expose the degraded state
Add a `/health` endpoint that reports dependency status:
```python
@app.get("/health")
async def health():
    db_ok = await check_db()
    return {"status": "degraded" if not db_ok else "ok", "db": db_ok}
```

### Step 8: Restore and verify recovery
```bash
docker start db
```
Confirm the app recovers without a restart.

## Deliverables
- A documented account of how the app behaved with the DB down.
- Timeouts and a circuit breaker on DB calls.
- Stale-cache fallback for reads.
- Clear errors for writes.
- A `/health` endpoint reporting DB status.

## Verification
- [ ] With the DB down, reads return stale data (marked stale) instead of 500.
- [ ] Writes return 503 with a clear message, not a hang or crash.
- [ ] Requests don't hang beyond the timeout.
- [ ] `/health` reports `degraded` when the DB is down.
- [ ] Restarting the DB restores full function without restarting the app.

## Stretch Goals
- Add a real circuit breaker that opens after N failures and half-opens to probe.
- Add a retry with backoff for writes.
- Add a read replica so reads survive a primary failure.

## Common Pitfalls
- No timeout — the app hangs on a dead DB.
- No fallback — a DB outage takes down reads that could be served stale.
- Generic 500s — no signal about what failed.
- No health signal — you can't tell the DB is down.
- Assuming recovery requires a restart.

## Reflection Questions
- What's the difference between a timeout and a circuit breaker?
- When is serving stale data worse than failing?
- How do you know the DB is back before resuming writes?

---
> [!info] Related
> [[LAB — Simulate Redis Failure]] · [[LAB — Add Monitoring]] · [[Observability & Reliability]]
