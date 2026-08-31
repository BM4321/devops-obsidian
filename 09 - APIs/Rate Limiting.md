---
title: "Rate Limiting"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[Redis]]"
related:
  - "[[API Design]]"
  - "[[API Security]]"
  - "[[Redis]]"
tags:
  - concept
  - api
  - reliability
---

# Rate Limiting

> [!abstract] One-line summary
> Rate limiting caps how much traffic a client (or IP/tenant) can send in a time window — protecting your system from **abuse, bugs, and cost blowouts** by rejecting excess requests with a clear `429` response.

## Definition

Rate limiting is a control that enforces a **maximum request rate** per consumer (API key, user, IP, tenant) over a window. It exists to protect the producer's capacity, cost, and availability — not to be fair to a single client. The quota is expressed as *requests per window* (e.g. 100/min), and the two hard problems are **the algorithm** (how you count) and **distribution** (how you count across many nodes).

## Why It Exists

Three reasons, all about protecting the system:
1. **Abuse & DoS** — a bad actor or a runaway client can saturate your compute/DB and take the API down for everyone.
2. **Cost** — every request may hit a paid resource (compute, API calls, inference); a leak or a bug can burn money fast.
3. **Correctness & fairness** — one heavy tenant can starve others. Limiting guards overall availability.

The pain before: one client loops, latency spikes for all, cloud bill explodes, and there's no mechanism to say "slow down" politely — so the request either succeeds (bad) or gets a confusing 500.

## Mental Model

Think of a **nightclub capacity** or an **on-ramp metering light**. The system can serve X cars/minute. Rate limiting meters entry so demand can't exceed supply — it protects the venue (your backend), not the drivers. When the meter is red, you must wait (`Retry-After`), but you're not refused forever. The point isn't to punish one driver; it's to keep the whole road moving.

A better model for *algorithms*: the **token bucket** is a jar that refills at a steady drip and lets out one token per request; a **leaky bucket** is a bucket with a small drain — requests pour in and drip out at a fixed rate, smoothing bursts.

## How It Works

### Algorithms

| Algorithm | Mechanism | Behavior | Notes |
|-----------|-----------|----------|-------|
| **Token bucket** | A bucket holds up to `B` tokens; each request consumes 1; bucket refills at `r`/sec. | Allows **bursts up to B** then caps at `r`. | Most common; flexible burst+steady. |
| **Leaky bucket** | Requests go into a FIFO queue that drains at `r`/sec. | **Smooths** bursts entirely; no burst allowed. | In-flight latency can grow under sustained overload. |
| **Fixed window** | Count requests in calendar window (`minute 0–59`). | Simplest; **burst at boundary** (59 req at 0:59 + 59 at 1:00). | Cheap, crude. |
| **Sliding window** | Count over a rolling `[now - window, now]`. | Smooth, no boundary burst. | More state; often approximated. |
| **Sliding window log** | Exact log of every request timestamp. | Precise; no burst. | O(n) memory. |
| **Sliding window counter** | Hybrid of fixed window + weighted overlap. | Fast + smooth. | Good practical default. |

```mermaid
flowchart TD
    R[Request arrives] --> A{Algorithm}
    A -->|Token bucket| TB[Have ≥1 token?]
    TB -->|Yes| Allow[Allow; decrement]
    TB -->|No| Rej[Reject 429 + Retry-After]
    A -->|Fixed window| FW[In window count < limit?]
    FW -->|Yes| Allow
    FW -->|No| Rej
    A -->|Sliding window| SW[Rolling count < limit?]
    SW -->|Yes| Allow
    SW -->|No| Rej
    Rej --> Log[Log + return Retry-After]
```

### Distributed rate limiting with Redis
Because many API nodes share the load, counting must be **shared**, not per-node. Redis offers two primitives:

- **`INCR` + `EXPIRE`** for fixed/sliding windows — atomic increment with TTL.
- **`SETNX`/scripts** for distributed locks to guarantee atomicity.

A sliding-window counter in Redis: keep two buckets (current window + previous window) and compute a weighted count: `count = prev * overlap + curr`. This is the common, memory-light approach.

```mermaid
flowchart LR
    C[Client] --> LB[LB]
    LB --> N1[API node 1]
    LB --> N2[API node 2]
    N1 & N2 --> R[(Redis shared counters)]
    N1 & N2 --> App[Service]
```

### Response headers (the contract)
Standard headers let clients self-throttle:

```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 3
X-RateLimit-Reset: 1620000060
Retry-After: 5
```

`Retry-After` is the machine-readable "try again in N seconds."

## Example

Chat app: message sending is rate-limited per user to prevent a runaway client or a spam script from flooding a channel.

```
limit: 60 messages/min per user
on exceed: 429 Too Many Requests + Retry-After: 2
```

## Code Example

Python + Redis (token bucket):

```python
import time
import redis

r = redis.Redis()

class TokenBucket:
    def __init__(self, key, rate, capacity):
        self.key, self.rate, self.cap = key, rate, capacity

    def allow(self) -> bool:
        pipe = r.pipeline(transaction=True)
        now = time.time()
        # Lua script for atomicity: read tokens, refill, decrement if available
        script = """
            local tokens = tonumber(redis.call('GET', KEYS[1]) or ARGV[2])
            local last = tonumber(redis.call('GET', KEYS[1]..':t') or ARGV[3])
            tokens = math.min(ARGV[2], tokens + (ARGV[1] - last) * ARGV[4])
            redis.call('SET', KEYS[1]..':t', ARGV[1])
            if tokens >= 1 then
                redis.call('SET', KEYS[1], tokens - 1)
                return 1
            end
            redis.call('SET', KEYS[1], tokens)
            return 0
        """
        res = r.eval(script, 1, self.key, now, self.cap, now, self.rate)
        return bool(res)

bucket = TokenBucket("user:42:messages", rate=1, capacity=60)
if bucket.allow():
    # handle message
    pass
else:
    return {"error": "rate limited"}, 429
```

FastAPI — per-client-key rate limit + headers:

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
import redis, time

r = redis.Redis()
app = FastAPI()

@app.middleware("http")
async def rate_limit(request: Request, call_next):
    key = request.headers.get("x-api-key", request.client.host)
    rkey = f"rl:{key}"
    cur = r.incr(rkey)             # fixed window
    if cur == 1:
        r.expire(rkey, 60)
    if cur > 100:
        return JSONResponse(status_code=429, content={"error": "rate_limited"},
                            headers={"Retry-After": str(r.ttl(rkey))})
    resp = await call_next(request)
    resp.headers["X-RateLimit-Remaining"] = str(max(0, 100 - cur))
    return resp
```

## Architecture Example

Rate limiting is applied at the **entry** (gateway/API layer) so enforcement is early and cheap, with Redis as the shared counter:

```mermaid
flowchart LR
    C[Client] -->|429 / Retry-After| GW[Gateway / LB + Rate Limiter]
    GW -->|allowed| R[Redis counter]
    GW --> N1[API node 1]
    GW --> N2[API node 2]
    N1 & N2 --> SVC[Service]
```

## Tradeoffs

- **Algorithm choice:** token bucket allows bursts (good UX) but allows spikes; leaky bucket smooths but adds latency under overload; fixed window is cheap but has boundary bursts.
- **Strictness vs UX:** strict limits protect you but frustrate legit bursty users; too loose lets abuse through.
- **Distributed state vs scale:** Redis is a shared dependency and a hot path — its failure (if not handled) can reject/allow everything.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Redis is cheap |
| Complexity | Medium | Algorithm + distribution |
| Performance | Low overhead | One Redis call per request |
| Scalability | High | Keyed by consumer; shared store |
| Reliability | Medium-High | Must degrade safely if Redis down |
| Security | High | Blocks abuse/DoS at the door |
| Operational burden | Medium | Monitoring + tuning limits |
| Dev experience | Medium | Good headers make clients work well |

## Common Mistakes

- **Per-node limits only** → the limit is actually N× bigger; abuse slips through.
- **No `Retry-After`** → clients retry immediately, fighting the limiter and wasting work.
- **Enforcing after the expensive work** → the request already hit the DB.
- **Rejecting with 500** instead of 429 → clients treat it as a server bug and retry harder.
- **Including the limit in a 429 body but not the header** → unreliable clients ignore it.
- **Fixed window with giant bursts at boundaries** (59+59) being misread as "twice the limit."
- **Redis as a single point of failure** — must fail open/closed deliberately.

## When To Use

- Public/external APIs (abuse protection is mandatory).
- Any endpoint that hits a paid/expensive resource (DB, third-party API, compute).
- Multi-tenant services where one tenant can starve others.
- Chat app message-send, search, and auth endpoints.

## When NOT To Use

- Rare, low-traffic internal microservices with trusted callers (rate limiting is still useful, but lower priority).
- Where a real **dedicated compute / dead-letter / backpressure** mechanism is more appropriate than rejecting.
- Where `429` would break a long-lived legitimate batch and a **queue** is the right answer instead.

## Related Concepts
[[API Security]] · [[Redis]] · [[Caching]] · [[Circuit Breaker]] · [[Graceful Degradation]] · [[Backend Architecture]]

## Case Study

The chat app's send path once let a single misconfigured bot fire thousands of `POST /messages` — latency for all users spiked and the message table ballooned. The fix:

1. **Per-user token bucket** (60 msg/min) at the API layer, with Redis as the shared counter so it holds across many nodes.
2. **`429 + Retry-After` headers** so the mobile client backs off, and **client_msg_id** (see [[Idempotency]]) made the retry safe.
3. Redis failure **fails open** (allow) briefly to avoid a global outage — a deliberate tradeoff of availability over strict limiting.
4. Monitoring: `X-RateLimit-Remaining` surfaced in dashboards; alerted when any tenant hits 429 repeatedly (signals an abuse/bug).

The result: one bad client could no longer take down the shared channel, and legitimate bursty users were unaffected within quota.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between token bucket and leaky bucket rate limiting, and why must rate-limit state be shared (Redis) rather than per-node?" Then explain what a 429 response should tell the client.

## Common Wrong Mental Models
- **Wrong:** "Rate limiting is just about blocking abusive clients."
  **Correct:** It's also about **protecting shared resources** (DB, downstream APIs) from overload, and about **fairness** across clients. It's a reliability and cost-control mechanism, not just security.
- **Wrong:** "Per-node in-memory rate limiting is fine."
  **Correct:** In a multi-node deployment, each node has its own counter, so a client can exceed the limit by spreading requests across nodes. State must be **shared** (Redis) and atomic.
- **Wrong:** "All rate-limiting algorithms are the same."
  **Correct:** Token bucket allows bursts up to capacity; leaky bucket smooths bursts (adds latency); fixed window has boundary bursts; sliding window is smoother but more state. Choose by your burst/overload needs.
- **Wrong:** "A 429 just means 'try again later'."
  **Correct:** The response should include `Retry-After` so the client knows when to retry, and the client should respect it (backoff) rather than hammering.

## Scenarios

### Scenario 1: "One client is taking down the shared channel"
**Situation:** A bad client floods the API, degrading everyone.

**Reasoning:** No per-client rate limit — one client consumes shared resources.

**What you'd do:** Add per-client rate limiting (token bucket) so one client can't exceed quota, protecting the shared channel. See the Case Study above.

### Scenario 2: "Rate limiting doesn't work across multiple servers"
**Situation:** A client exceeds the limit by hitting different nodes.

**Reasoning:** Per-node in-memory counters don't share state.

**What you'd do:** Move rate-limit state to a **shared Redis** with atomic operations (e.g., INCR + TTL).

### Scenario 3: "Legitimate bursty users are being blocked"
**Situation:** A user's burst is rejected even though their average is fine.

**Reasoning:** A fixed-window or strict-rate limiter rejects bursts.

**What you'd do:** Use a **token bucket** (allows bursts up to capacity) so legitimate bursts pass within quota.

## Progressive Exercises
1. **Beginner:** Implement a fixed-window rate limiter and observe boundary bursts.
2. **Intermediate:** Implement a token bucket and verify it allows bursts up to capacity.
3. **Advanced:** Move rate-limit state to Redis (INCR + TTL) and verify it works across multiple nodes.
4. **Engineering:** Design the rate-limiting strategy for a public API: algorithm, per-client quotas, shared state, and 429/Retry-After semantics.

## Reasoning Quiz
<details>
<summary>1. Name the rate-limiting algorithms and the key tradeoff of each.</summary>
Token bucket (bursts up to capacity, then caps at rate), leaky bucket (smooths bursts, adds latency under overload), fixed window (simple but boundary bursts), sliding window/log (smooth, more state), sliding window counter (fast + smooth approximation).
</details>

<details>
<summary>2. Why must rate-limit state be in Redis, not per-node?</summary>
Per-node in-memory counters don't share state, so a client can exceed the limit by spreading requests across nodes. Shared Redis with atomic ops enforces a global limit.
</details>

<details>
<summary>3. Why is rate limiting a reliability mechanism, not just security?</summary>
It protects shared resources (DB, downstream APIs) from overload and ensures fairness across clients — preventing one client from degrading service for everyone.
</details>

<details>
<summary>4. What should a 429 response include, and why?</summary>
A `Retry-After` header so the client knows when to retry, and the client should respect it with backoff rather than hammering.
</details>

## Quiz

<details>
<summary>1. Name the algorithms for rate limiting and the key tradeoff of each.</summary>
Token bucket (allows bursts up to capacity, then caps at rate), leaky bucket (smooths bursts, adds latency under overload), fixed window (simple but boundary bursts), sliding window/log (smooth, more state), sliding window counter (fast + smooth approximation).

</details>

<details>
<summary>2. Why must rate-limit state be in Redis and not per-node in-memory?</summary>
Because requests are load-balanced across many nodes. Per-node counters let a client exceed the global limit by spreading across nodes (N× too much). A **shared Redis** counter enforces a single global quota regardless of which node serves the request.

</details>

<details>
<summary>3. A fixed-window limit of "100/min" lets a client send 199 in a single minute (e.g. 99 at 14:59 + 100 at 15:00). Why, and how do you fix it?</summary>
Fixed windows are calendar-aligned, so a client can **burst across the boundary** into two windows. Fix: a **sliding window** (weighted counter over `[now-60s, now]`) or a token bucket, so the count is measured over a true rolling minute.

</details>

<details>
<summary>4. What headers should a rate-limited response carry, and why does `Retry-After` matter?</summary>
`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` (seconds). `Retry-After` tells a well-behaved client exactly when to retry, preventing a **retry-storm** that makes the overload worse.

</details>

<details>
<summary>5. If Redis (your rate-limiter store) goes down, should you fail open or closed? What's the tradeoff?</summary>
This is an explicit availability vs strictness decision. **Fail open** (allow requests, temporarily unlimited) avoids an outage but allows a possible abuse spike during the failure. **Fail closed** (reject all) protects capacity but causes a total outage. Most systems **fail open briefly** and degrade to a secondary local limiter. There's no right answer — you must *decide* deliberately.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> The chat app must rate-limit **two dimensions simultaneously**: per-user message sends (60/min) *and* per-conversation global rate (to stop a single conversation being spammed by many users). Both share the Redis store. 
> Design the key space, the algorithm, and the failure behavior. Consider: multi-dimension limits interact (a per-user limiter and a per-conversation limiter both must pass); which dimension you apply first; what happens to `Retry-After` when *two* limits return different backoffs; whether you can cache/optimize the Redis round-trips (e.g. Lua atomic eval over both keys); and how you test burst + boundary behavior. Write the design with Lua scripts and the edge cases.

---
> [!info] Next
> [[API Security]] · Back to [[Software Architecture Roadmap]]
