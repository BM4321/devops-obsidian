---
title: "Routing and Middleware"
type: concept
stage: "3 - Backend Engineering"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[Request Lifecycle]]"
related:
  - "[[Authentication]]"
  - "[[Logging]]"
tags:
  - concept
---

# Routing and Middleware

## Definition
**Routing** maps an incoming HTTP method + path to a specific handler function. **Middleware** is a chain of functions that run *around* the handler to handle cross-cutting concerns (auth, logging, CORS, rate limiting) without duplicating code in every endpoint.

## Why It Exists
Without routing, every endpoint would be a giant `if/else` on the path. Without middleware, cross-cutting concerns would be copy-pasted into every handler — and you'd inevitably forget one. Both exist to keep the request path declarative and DRY.

## Mental Model
Routing is a **lookup table**: `(method, path) → handler`. Middleware is an **onion**: a request passes through each layer on the way in, and the response passes back out through the same layers in reverse. The handler is the onion's center.

```mermaid
flowchart LR
    R[Request] --> CORS[CORS]
    CORS --> LOG[Logging]
    LOG --> AUTH[Auth]
    AUTH --> RATE[Rate Limit]
    RATE --> H[Handler]
    H --> RATE2[Rate Limit]
    RATE2 --> AUTH2[Auth]
    AUTH2 --> LOG2[Logging]
    LOG2 --> CORS2[CORS]
    CORS2 --> RES[Response]
```

## How It Works

### Routing
- The router matches on **method** and **path**, and can extract **path parameters** (`/conversations/{id}` → `id`).
- **Query params** and **body** are parsed separately, not part of the route match.
- Route order matters: more specific routes should be declared before catch-alls, or the router may match the wrong one.

### Middleware chain
- Middleware runs **before** the handler (pre-processing: auth, rate limit) and **after** (post-processing: logging the status, adding headers).
- Ordering is critical: auth must run before the handler, CORS must run early so preflight responses are correct, logging should wrap everything to capture the full picture.
- Middleware can **short-circuit**: reject a request (401, 429) before it ever reaches the handler.

## Example
`POST /conversations` with a JWT: CORS checks the origin → logging starts a timer → auth verifies the token → rate limit checks the bucket → handler creates the conversation → response flows back out, logging records status + duration.

## Code Example
```python
from fastapi import FastAPI, Request, HTTPException
from starlette.middleware.cors import CORSMiddleware
from starlette.middleware.base import BaseHTTPMiddleware

app = FastAPI()

# CORS: must be early so preflight OPTIONS works
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_methods=["*"],
    allow_headers=["*"],
)

# Custom middleware: logging + timing
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    duration = time.perf_counter() - start
    logger.info("request", method=request.method, path=request.url.path,
                status=response.status_code, duration_ms=round(duration * 1000))
    return response

# Routing with a path param
@app.get("/conversations/{conversation_id}")
async def get_conversation(conversation_id: int):
    return {"id": conversation_id}
```

## Architecture Example
In a chat app, middleware handles: **CORS** (browser clients), **auth** (verify JWT on every protected route), **rate limiting** (per-user message send limits), and **logging** (correlation ID + timing). The handlers stay thin — they only do business logic, because the cross-cutting concerns are already handled by the chain.

## Tradeoffs
| Approach | Pros | Cons |
|----------|------|------|
| Framework middleware | Declarative, built-in, battle-tested | Less control over exact ordering/behavior |
| Custom middleware | Full control, app-specific | Easy to get ordering wrong, easy to block the event loop |
| Per-handler decorators | Explicit per-route | Easy to forget, duplicates logic |

## Common Mistakes
- **Wrong ordering:** auth after CORS is fine, but rate limiting after the handler means you never actually limit.
- **Blocking I/O in middleware:** a sync DB call in async middleware freezes the event loop.
- **Catch-all routes shadowing specific ones.**
- **Leaking internals:** middleware that logs full request bodies (may contain secrets/PII).
- **Not short-circuiting:** letting an unauthenticated request reach the handler.

## When To Use
- Use routing for every endpoint — it's the standard mechanism.
- Use middleware for anything that applies to *many* routes uniformly: auth, logging, CORS, rate limiting, request IDs.

## When NOT To Use
- Don't put **business logic** in middleware — it should be in services.
- Don't use middleware for a concern that only applies to one endpoint — put it in the handler.
- Don't add heavy middleware that runs on every request if only some routes need it (use route-level dependencies instead).

## Related Concepts
[[Request Lifecycle]] · [[Authentication]] · [[Logging]] · [[Backend Architecture]]

## Case Study
A chat app added a rate-limit middleware *after* the auth middleware but *before* the handler — correct. But they also added a logging middleware that serialized the full request body to JSON. Under load, the event loop blocked on JSON serialization of large message bodies, and P95 latency spiked. Fix: log only method, path, status, and duration — never the body. Latency returned to normal.

## Explain It Yourself
> Without looking at the note, explain: "What is middleware, and why does ordering matter?" Then explain why CORS middleware must run before auth middleware.

## Common Wrong Mental Models
- **Wrong:** "Middleware ordering doesn't matter."
  **Correct:** Ordering is critical — each middleware wraps the next. CORS must run before auth (preflight OPTIONS has no token); rate limiting needs auth to identify the user; logging should be cheap.
- **Wrong:** "Middleware is just for cross-cutting concerns like logging."
  **Correct:** It's the right place for auth, rate limiting, CORS, request-size caps, and correlation IDs — but it's also a place to introduce latency if you do heavy work (e.g., serializing bodies).
- **Wrong:** "Logging the request body is harmless."
  **Correct:** Serializing large bodies in a logging middleware blocks the event loop and can leak sensitive data. Log method, path, status, duration — never the body.
- **Wrong:** "All middleware should run for every request."
  **Correct:** Some middleware (e.g., CORS preflight handling) is cheap and universal; others (auth) may be skipped for public routes. Design ordering and scope deliberately.

## Scenarios

### Scenario 1: "CORS preflight is rejected"
**Situation:** Browser requests fail with a CORS error.

**Reasoning:** Auth middleware runs before CORS, so the preflight OPTIONS (no token) is rejected.

**What you'd do:** Run CORS before auth so preflight is answered correctly. See the Quiz above.

### Scenario 2: "Rate limiting doesn't work per-user"
**Situation:** Rate limiting can't identify the user.

**Reasoning:** Rate-limit middleware runs before auth, so it can't see the user identity.

**What you'd do:** Order auth before rate limiting so the limiter can key on the authenticated user.

### Scenario 3: "P95 latency spiked after adding logging"
**Situation:** A logging middleware serializes the full request body.

**Reasoning:** JSON serialization of large bodies blocks the event loop.

**What you'd do:** Log only method, path, status, and duration — never the body. See the Case Study above.

## Progressive Exercises
1. **Beginner:** Add a logging middleware and observe the request/response flow.
2. **Intermediate:** Add CORS + auth middleware and verify preflight works (CORS before auth).
3. **Advanced:** Reproduce the body-serialization latency spike and fix it.
4. **Engineering:** Design the middleware ordering for a chat API (CORS, JWT auth, per-user rate limiting, logging with correlation IDs, request-size cap) and justify each position.

## Reasoning Quiz
<details>
<summary>1. Why must CORS middleware run before auth middleware?</summary>
CORS must answer browser preflight OPTIONS requests, which carry no auth token. If auth ran first, it would reject the preflight and the browser would never send the real request.
</details>

<details>
<summary>2. Why must auth run before per-user rate limiting?</summary>
The rate limiter needs the user identity to key on. If it runs before auth, it can't identify the user and can only do IP-based limiting.
</details>

<details>
<summary>3. Why is logging the request body a bad idea?</summary>
Serializing large bodies blocks the event loop (latency) and can leak sensitive data. Log method, path, status, and duration only.
</details>

<details>
<summary>4. What breaks if you swap CORS and auth middleware?</summary>
Preflight OPTIONS (no token) gets rejected by auth, so the browser never sends the real request — CORS errors everywhere.
</details>

## Quiz
<details>
<summary>Why must CORS middleware generally run before auth middleware?</summary>
Because CORS must respond correctly to browser preflight `OPTIONS` requests, which carry no auth token. If auth ran first, it would reject the preflight and the browser would never send the real request.
</details>

> [!challenge]
> Senior Engineer Challenge: Design a middleware ordering for a chat API that needs CORS, JWT auth, per-user rate limiting, request logging with correlation IDs, and a request-size cap. Justify the exact order and explain what breaks if you swap any two adjacent layers.

---
> [!info] Next
> [[Validation]] · Back to [[Software Architecture Roadmap]]
