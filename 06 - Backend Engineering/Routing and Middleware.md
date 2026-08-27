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
