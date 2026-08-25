---
title: "LAB — Add Background Jobs"
type: lab
stage: "3 - Backend"
difficulty: medium
status: pending
prerequisites:
  - "[[Backend Engineering]]"
  - "[[Background Jobs]]"
  - "[[Redis]]"
  - "[[Message Queues]]"
related:
  - "[[Background Jobs]]"
  - "[[Message Queues]]"
  - "[[Redis]]"
  - "[[Idempotency]]"
tags:
  - lab
  - backend
  - background-jobs
  - queues
---

# LAB — Add Background Jobs

> [!abstract] Objective
> Move slow, non-request work out of the request path and into background jobs: a task queue, a worker, retries with backoff, and idempotency. You'll learn why you never do email-sending or image-processing inline in a request handler.

## Prerequisites
- [[Backend Engineering]] — the app layer.
- [[Background Jobs]] — the patterns (queues, workers, retries).
- [[Redis]] — the queue backend.
- [[Message Queues]] — producer/consumer semantics.

## Goal
Build: a FastAPI app that enqueues jobs to a Redis-backed queue (RQ or Celery), a worker that processes them, with retries, backoff, and idempotent handlers.

## Requirements
- [ ] A job queue backed by Redis.
- [ ] A worker process that consumes jobs.
- [ ] Enqueue a job from a request handler and return immediately.
- [ ] Retries with exponential backoff on failure.
- [ ] Idempotent job handlers (safe to run twice).
- [ ] Observability: job status and failure logging.

## Step-by-Step

### Step 1: Setup
```bash
mkdir jobs && cd jobs
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]" redis rq
# start Redis: redis-server
```

### Step 2: Define a job
Create `jobs.py`:
```python
import time

def send_welcome_email(user_id: str):
    time.sleep(2)   # simulate slow work
    print(f"email sent to {user_id}")
```

### Step 3: Enqueue from a request
```python
from fastapi import FastAPI
from redis import Redis
from rq import Queue

app = FastAPI()
conn = Redis()
q = Queue(connection=conn)

@app.post("/users")
def create_user(user_id: str):
    # ... persist user ...
    q.enqueue("jobs.send_welcome_email", user_id)   # return immediately
    return {"ok": True}
```

### Step 4: Run a worker
```bash
rq worker
```
The worker picks up `send_welcome_email` and runs it in the background.

### Step 5: Retries with backoff
```python
q.enqueue("jobs.send_welcome_email", user_id,
          retry=Retry(max=3, interval=[5, 15, 45]))   # exponential backoff
```

### Step 6: Idempotency
Make the handler safe to run twice — e.g. check a flag before sending:
```python
def send_welcome_email(user_id: str):
    if conn.sismember("emailed", user_id):
        return   # already done, skip
    time.sleep(2)
    print(f"email sent to {user_id}")
    conn.sadd("emailed", user_id)
```

### Step 7: Job status
```python
job = q.enqueue("jobs.send_welcome_email", user_id)
print(job.get_status())   # queued / started / finished / failed
```

## Deliverables
- A working queue + worker setup.
- A job enqueued from a request that returns immediately.
- Retries with backoff and an idempotent handler.
- A short note on what you'd move to a job and why.

## Verification
- [ ] `POST /users` returns immediately (doesn't block for 2s).
- [ ] The worker logs the email send shortly after.
- [ ] A failing job is retried with increasing delays.
- [ ] Running the job twice sends the email only once.
- [ ] Job status transitions queued → started → finished.

## Stretch Goals
- Add a dead-letter queue for permanently failed jobs.
- Add a job dashboard (RQ Dashboard).
- Use Celery with a beat schedule for periodic jobs.

## Common Pitfalls
- Doing slow work inline in the request — blocks the user.
- No retries — transient failures lose jobs.
- Non-idempotent handlers — a retry double-sends.
- No backoff — a failing job hammers the system.
- Losing jobs on worker crash — no persistence.

## Reflection Questions
- What's the difference between a queue and a pub/sub channel?
- Why must job handlers be idempotent?
- How do you handle a job that fails permanently?

---
> [!info] Related
> [[LAB — Add Redis]] · [[LAB — Build a REST API]] · [[Background Jobs]]
