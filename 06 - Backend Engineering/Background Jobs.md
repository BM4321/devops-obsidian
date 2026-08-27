---
title: "Background Jobs"
type: concept
stage: "3 - Backend Engineering"
difficulty: advanced
status: learning
prerequisites:
  - "[[Request Lifecycle]]"
  - "[[Message Queues]]"
related:
  - "[[Message Queues]]"
  - "[[Background Jobs]]"
  - "[[Error Handling]]"
tags:
  - concept
  - concurrency
---

# Background Jobs

## Definition
Work that is **decoupled from the request path** and executed asynchronously — either immediately (queued task) or on a schedule (cron job) — by a separate worker process, rather than blocking the HTTP response.

## Why It Exists
Some work is too slow, too heavy, or too unreliable to run inside a request: sending emails, generating thumbnails, fanning out messages to thousands of clients, processing uploads. If you do this on the request path, the client waits and the event loop blocks. Background jobs move this work off the critical path so requests stay fast and responsive.

## Mental Model
The request path is a **fast checkout lane**; background jobs are the **warehouse** that does the heavy lifting after you've paid. You hand the order (a job) to the warehouse (a queue), get your receipt (the response) immediately, and the warehouse processes it whenever it can. If the warehouse is busy, orders wait in line (the queue).

## How It Works

### Queues and workers
- A **task queue** (Celery, RQ, Dramatiq) holds jobs. A **worker** process pulls jobs off the queue and executes them.
- The queue is backed by a broker (Redis, RabbitMQ) — see [[Message Queues]].
- **Scheduled jobs** (cron) run at fixed times: cleanup, reports, retries.

### Why off the request path
- Slow work (seconds) would make the client wait and tie up a worker/event loop.
- Unreliable work (external APIs) can fail and retry without failing the request.
- Heavy work (CPU, large data) shouldn't block the event loop.

### Idempotency and retries
- Jobs can fail and be retried. The job must be **idempotent** — running it twice has the same effect as once — or you'll double-send emails, double-charge, double-insert.
- Use a job ID / idempotency key to deduplicate.

## Example
A user sends a message to a 10,000-member channel. The request path just inserts the message and returns 201. A background job then fans out the message to all 10,000 connected clients. The sender gets an instant response; the fan-out happens in the background.

## Code Example
```python
# Using RQ (Redis Queue) — simple task queue
from redis import Redis
from rq import Queue
from rq.decorators import job

redis = Redis.from_url(settings.redis_url)
queue = Queue(connection=redis)

@job("default", connection=redis)
def fan_out_message(conversation_id: int, message_id: int):
    # runs in a WORKER process, not the request
    for client in get_connected_clients(conversation_id):
        client.send(message_id)

@app.post("/messages")
async def send_message(body: SendMessage):
    message = conversation_service.insert(body)   # fast DB write on request path
    fan_out_message.delay(body.conversation_id, message.id)  # enqueue, return immediately
    return {"id": message.id, "status": "queued"}
```

**Idempotency:** if the worker retries `fan_out_message`, it must not send the message twice to the same client. Use a per-client dedup key (e.g., `delivered:{client_id}:{message_id}`).

## Architecture Example
A chat app uses a task queue for: message fan-out, email notifications, thumbnail generation, and scheduled cleanup jobs. The request path only does fast DB writes. Workers scale independently of API instances. Failed jobs retry with exponential backoff; idempotency keys prevent duplicates. The queue broker (Redis) is the decoupling point between the API and the workers.

## Tradeoffs
| Approach | Pros | Cons |
|----------|------|------|
| In-request (sync) | Simple, immediate | Blocks request, slow, no retry |
| Task queue (Celery/RQ) | Decoupled, retryable, scalable | Extra infra (broker), eventual consistency |
| Scheduled (cron) | Predictable | Not for on-demand work |

## Common Mistakes
- **Doing slow work on the request path** — defeats the purpose.
- **Non-idempotent jobs** — retries cause duplicates.
- **No retry/backoff** — transient failures lose jobs.
- **No dead-letter handling** — poisoned jobs block the queue forever.
- **Blocking the event loop in a worker** that's actually async.
- **Losing jobs on worker crash** without a durable queue.

## When To Use
- Use background jobs for slow, heavy, or unreliable work that doesn't need to block the response.
- Use scheduled jobs for periodic maintenance (cleanup, reports, retries).

## When NOT To Use
- Don't use a background job for work the client must see the result of immediately.
- Don't use a queue when a simple synchronous call suffices (over-engineering).
- Don't use a non-durable in-memory queue if job loss is unacceptable.

## Related Concepts
[[Message Queues]] · [[Background Jobs]] · [[Error Handling]] · [[Request Lifecycle]]

## Case Study
A chat app's `POST /messages` to a large channel blocked for seconds while it fanned out to thousands of clients, causing timeouts and event-loop stalls. Fix: the handler now inserts the message and enqueues a fan-out job, returning 201 immediately. A pool of workers processes fan-out with retries and per-client idempotency keys. P95 latency for sending dropped from 3s to 30ms, and the system now scales by adding workers.

## Quiz
<details>
<summary>Why must a background job be idempotent, and what happens if it isn't?</summary>
Because jobs can fail and be retried. If a job isn't idempotent, a retry re-applies its side effect — double-sending an email, double-inserting a row, double-charging. Idempotency (via a job ID or dedup key) ensures retries have the same effect as the original run.
</details>

> [!challenge]
> Senior Engineer Challenge: Design a background-job system for a chat app that must (a) fan out a message to 10,000 clients without blocking the request, (b) survive worker crashes without losing or duplicating jobs, and (c) retry transient failures with backoff. Specify the queue/broker, idempotency mechanism, retry policy, and dead-letter handling.

---
> [!info] Next
> [[Database Fundamentals]] · Back to [[Software Architecture Roadmap]]
