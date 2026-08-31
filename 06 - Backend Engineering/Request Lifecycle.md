---
title: "Request Lifecycle"
type: concept
stage: "3 - Backend Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[Backend Architecture]]"
related:
  - "[[Routing and Middleware]]"
  - "[[Background Jobs]]"
tags:
  - concept
  - concurrency
---

# Request Lifecycle

## Definition
The complete path a single request takes from the moment it arrives on a network socket until the response bytes are written back — including the concurrency model that decides *how* many such paths can run at once.

## Why It Exists
You cannot tune what you cannot see. Most latency problems are not "the database is slow" but "we blocked the event loop" or "we ran N+1 queries." Understanding the lifecycle tells you where time is actually spent, where to add caching, and why async frameworks behave the way they do.

## Mental Model
Think of the request as a package moving down a conveyor belt. Each station (socket, server, router, middleware, handler, service, repository) does a small job and hands the package on. The belt can be **one worker moving one package at a time** (blocking/thread-per-request) or **many packages in flight with workers switching between them** (async/event loop). The total time is the sum of each station's work plus any waiting.

## How It Works

### The full path
```mermaid
flowchart LR
    S[Client] -->|TCP bytes| SOCK[Socket]
    SOCK -->|parse HTTP| SRV[Server/ASGI]
    SRV -->|dispatch| ROUTE[Router]
    ROUTE -->|match path| MW[Middleware chain]
    MW -->|pass through| HAND[Handler]
    HAND -->|call| SVC[Service]
    SVC -->|query| REPO[Repository]
    REPO --> DB[(Database)]
    DB -->|rows| REPO
    REPO -->|domain objects| SVC
    SVC -->|result| HAND
    HAND -->|serialize| MW
    MW -->|response| SRV
    SRV -->|write bytes| SOCK
    SOCK -->|TCP bytes| S
```

1. **Socket:** the OS accepts the TCP connection; the kernel buffers bytes. This is where backpressure and connection limits live.
2. **Server (ASGI/WSGI):** parses the HTTP request into a structured object (method, path, headers, body). In FastAPI this is Uvicorn.
3. **Routing:** matches the path + method to a handler function.
4. **Middleware:** cross-cutting concerns run before and after the handler (see [[Routing and Middleware]]).
5. **Handler:** the endpoint function; parses params, calls services, serializes the response.
6. **Service:** orchestrates business logic and transactions.
7. **Repository:** the only layer that talks to the database.
8. **Response:** the reverse path, serialized and written back to the socket.

### Concurrency models
- **Thread-per-request (WSGI, e.g. Flask/Gunicorn sync):** each request gets a thread. Simple, blocking-friendly, but threads are heavy (memory + context switches) and don't scale to thousands of concurrent connections.
- **Event loop / async (ASGI, e.g. Uvicorn + FastAPI):** one (or few) threads run an event loop that multiplexes many I/O operations. When a handler `await`s I/O, the loop moves on to another task. Great for I/O-bound work; terrible if you block the loop with CPU work or sync I/O.

### Where time is spent
- **Network I/O:** waiting for the client or the database — usually the biggest chunk.
- **Serialization/deserialization:** JSON in/out.
- **Business logic:** CPU work in the handler/service.
- **Database round-trips:** each query is a network hop; N+1 queries multiply latency.
- **Queueing:** waiting behind other requests (scheduler, connection pool).

## Example
A `GET /conversations/42/messages` request: Uvicorn accepts the socket → parses HTTP → router matches to `get_messages` → auth middleware verifies the JWT → handler calls `conversation_service.list_messages` → repository runs one indexed query → rows serialize to JSON → response written back. Total wall time ≈ 1 DB round-trip + JSON + overhead.

## Code Example
```python
# FastAPI: the async path is explicit
from fastapi import FastAPI, Depends

app = FastAPI()

@app.get("/conversations/{conversation_id}/messages")
async def get_messages(conversation_id: int, db: Session = Depends(get_db)):
    # await here lets the event loop serve OTHER requests while we wait on I/O
    rows = await db.execute(
        select(Message).where(Message.conversation_id == conversation_id)
    )
    return rows.scalars().all()
```

**The trap:** if `db.execute` were a *blocking* call (sync driver), the event loop would freeze for the whole query — every other request stalls. That's why async frameworks need async drivers.

## Architecture Example
A chat app: the request lifecycle for sending a message is short (validate → insert → return 201), but the *fan-out* to other connected clients is long and blocking. So the handler does the fast DB write on the request path and hands the slow fan-out to a background worker (see [[Background Jobs]]). The lifecycle of the *request* stays fast; the lifecycle of the *message delivery* is decoupled.

## Tradeoffs
| Model | Pros | Cons |
|-------|------|------|
| Thread-per-request | Simple, blocking code, familiar | Heavy per-connection, poor at high concurrency |
| Async/event loop | Scales to many connections, low overhead | Easy to block accidentally, harder to reason about, needs async drivers |
| Process-per-request | Isolation | Very heavy, rarely used today |

## Common Mistakes
- Blocking the event loop with sync I/O or CPU-heavy work (kills all concurrency).
- Using a sync DB driver in an async handler.
- N+1 queries: one query per row instead of one joined query.
- Serializing large payloads on the request path.
- Not setting timeouts, so a slow upstream holds a worker forever.

## When To Use
- **Async:** I/O-bound APIs, many concurrent connections (chat, streaming, proxies).
- **Thread-per-request:** simple CRUD, CPU-bound work, or when you can't use async drivers.

## When NOT To Use
- Don't force async for CPU-bound work — it won't help and adds complexity.
- Don't use async if your whole stack (ORM, drivers, libraries) is sync; the blocking calls will negate the benefit.

## Related Concepts
[[Routing and Middleware]] · [[Background Jobs]] · [[Backend Architecture]] · [[HTTP]]

## Case Study
A chat app's `POST /messages` endpoint was slow under load. Profiling showed the handler was doing a blocking DB write *and* a blocking WebSocket fan-out on the request path. Fix: (1) switched to an async DB driver so the event loop stayed free, (2) moved fan-out to a background worker, (3) added a connection pool with timeouts. P95 latency dropped from 800ms to 40ms, and concurrent connections scaled 10x.

## Explain It Yourself
> Without looking at the note, explain: "Walk through the full lifecycle of a request from the client to the database and back." Then explain why a blocking DB call inside an async handler stalls *all* concurrent requests.

## Common Wrong Mental Models
- **Wrong:** "The request lifecycle is just the handler function."
  **Correct:** It spans the full path: client → network → reverse proxy → routing → middleware → handler → service → DB → response. Latency hides in any of these, not just the handler.
- **Wrong:** "A blocking call in an async handler only affects that request."
  **Correct:** The event loop is a single thread. A blocking call stalls *all* concurrent requests, because the loop can't switch to other tasks while blocked.
- **Wrong:** "The request path is where all work should happen."
  **Correct:** Slow, non-critical work (fan-out, notifications) should move **off the request path** to background workers, so the response isn't delayed by it.
- **Wrong:** "Connection pools are optional."
  **Correct:** Without pooling, each request opens a connection (expensive, especially for PostgreSQL's process-per-connection model), causing latency and exhaustion. Pool with timeouts.

## Scenarios

### Scenario 1: "The endpoint is slow under load"
**Situation:** `POST /messages` degrades under concurrency.

**Reasoning:** The handler does blocking DB writes and blocking fan-out on the request path.

**What you'd do:** Use an async DB driver, move fan-out to a background worker, and add a connection pool with timeouts. See the Case Study above.

### Scenario 2: "One slow request stalls everything"
**Situation:** A single slow handler blocks all concurrent requests.

**Reasoning:** A blocking call in an async handler blocks the single-threaded event loop.

**What you'd do:** Make the handler non-blocking (async I/O); move blocking work off the loop. Never block the event loop.

### Scenario 3: "The response is delayed by non-critical work"
**Situation:** Notifications/fan-out slow the response.

**Reasoning:** Non-critical work is on the request path.

**What you'd do:** Move it to a background worker/queue so the response returns fast. See [[Background Jobs]].

## Progressive Exercises
1. **Beginner:** Trace a request end-to-end (client → proxy → app → DB) and identify each hop.
2. **Intermediate:** Instrument an endpoint and find the top latency contributors (network, DB, serialization, queueing).
3. **Advanced:** Reproduce the blocking-call-stalls-all problem and fix with async I/O.
4. **Engineering:** Design the request path for a chat app's message send, moving non-critical work off the path and adding pooling/timeouts.

## Reasoning Quiz
<details>
<summary>1. Why does a blocking DB call inside an async handler stall all concurrent requests?</summary>
The event loop is a single thread. When a handler blocks on sync I/O, the loop can't switch to other tasks, so every in-flight request waits for that one call.
</details>

<details>
<summary>2. Why should non-critical work move off the request path?</summary>
So the response isn't delayed by it. Fan-out, notifications, and other slow work belong in background workers/queues, keeping the request path fast.
</details>

<details>
<summary>3. Why is a connection pool important, and what happens without it?</summary>
Without pooling, each request opens a connection (expensive, especially for PG's process-per-connection model), causing latency and exhaustion. A pool reuses connections with timeouts.
</details>

<details>
<summary>4. Where can latency hide in a request lifecycle besides the handler?</summary>
Network, reverse proxy, routing, middleware, serialization, DB queries, and queueing. Instrument the full path to find the real bottleneck.
</details>

## Quiz
<details>
<summary>Why does a blocking DB call inside an async FastAPI handler stall *all* concurrent requests, not just that one?</summary>
Because the event loop is a single thread. When a handler blocks on sync I/O, the loop cannot switch to other tasks, so every in-flight request waits for that one call to finish.
</details>

> [!challenge]
> Senior Engineer Challenge: Instrument a real endpoint and identify where the top 3 latency contributors are (network, DB, serialization, queueing). Then propose a change that removes the *largest* one from the request path — and justify why it's safe under concurrent load.

---
> [!info] Next
> [[Routing and Middleware]] · Back to [[Software Architecture Roadmap]]
