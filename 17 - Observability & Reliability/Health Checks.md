---
title: "Health Checks"
type: concept
stage: "14 - Observability & Reliability"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Load Balancer]]"
  - "[[Backend Architecture]]"
  - "[[Reverse Proxy]]"
related:
  - "[[Load Balancer]]"
  - "[[Reverse Proxy]]"
  - "[[Metrics]]"
  - "[[Alerts]]"
  - "[[Deployment Strategies]]"
tags:
  - concept
  - health
  - reliability
  - loadbalancer
---

# Health Checks

## Definition
**Health checks** are lightweight endpoints a service exposes so the **load balancer / ingress / orchestrator** can decide whether the service can receive traffic. There are two distinct kinds with very different purposes:

- **Liveness** — "is this process alive and not stuck/deadlocked? If not, kill and restart it." (`/livez` / `/health/live`)
- **Readiness** — "is this instance *ready to serve* traffic right now (dependencies up, warmed up)? If not, stop sending it traffic." (`/readyz` / `/health/ready`)

Mixing the two is one of the most common and dangerous reliability mistakes.

## Why It Exists
A load balancer or orchestrator must decide **routing** and **lifecycle** without human intuition. Health checks turn "is this instance okay?" into a **machine-decidable signal**. Liveness drives **restarts** (deadlock, OOM, hung process). Readiness drives **routing** (still warming up, dependency down, draining). Getting these right is what lets a fleet **self-heal**: a broken instance is pulled from traffic and replaced, a warming one isn't flooded, and a deploy drains cleanly — all automatically.

## Mental Model
Think of a **restaurant kitchen's two signs**:

- **Liveness** = "is the kitchen staff alive and on their feet?" If they collapsed, you call in a new shift (restart). It's binary: the process exists and isn't stuck.
- **Readiness** = "is the kitchen actually ready to serve tables *now*?" If the ovens (DB) are down or prep (warm-up) isn't done, you stop seating new tables (pull traffic) — but you don't fire the staff; you wait and re-check.

The rule: **kill on liveness failure; reroute on readiness failure.**

## How It Works
```mermaid
flowchart TB
    LB[Load balancer / ingress] -->|GET /healthz every N sec| A1[Instance]
    LB -->|GET /healthz| A2[Instance]
    LB -->|GET /healthz| A3[Instance]
    A1 -->|200| LB
    A2 -->|503| LB
    A3 -. no response .-> LB
    LB -->|routes to ready only| Ready[Ready instances]
    style A2 fill:#f88
    style A3 fill:#f88
```
- The LB hits each instance's endpoint on an interval.
- **200** = healthy (for that kind of check). **Anything else (503, timeout, non-2xx)** = unhealthy.
- The LB stops routing **readiness**-unhealthy instances and/or triggers **restart** for liveness-unhealthy ones (in Kubernetes, restart is done by the kubelet; in a bare LB, you rely on autoscaling replacement).

## Liveness vs readiness
| Criterion | Liveness | Readiness |
|-----------|----------|-----------|
| Question | Is the process alive/non-deadlocked? | Can it actually serve now? |
| Action on failure | Restart / kill | Remove from rotation (drain) |
| Checks | Process running, no deadlock | DB reachable, cache warmed, pool connected |
| Cost / risk | Minimal work; must be cheap & fast | Can be heavier; must return fast |
| Failing it | Dangerous: causes restart loops | Safe: just no traffic |

**Critical rule**: a readiness check that is *slow* can stall a deploy (instance marked not-ready and never promoted). A liveness check that fails during a normal transient dependency hiccup causes a **restart loop**. Keep liveness checks *superficial* (is the process breathing), and put real dependency checks in *readiness*.

## What each endpoint should check
- **Liveness (`/livez`)**: the process is alive, main loop responsive, not in a deadlock/OOM. *Not* whether the DB is reachable.
- **Readiness (`/readyz`)**: can this instance accept work — DB reachable, Redis up, connection pools initialized, caches warmed, migrations done, upstream (queue) reachable.

If a **liveness** check depends on a flaky DB, a temporary DB blip will restart every healthy instance simultaneously → **massive cascading restart**. That's the canonical health-check failure.

## Example
The chat API's `/health/live` just returns 200 if the process is up and serving HTTP. `/health/ready` does a fast, time-boxed `SELECT 1` against PostgreSQL, a `PING` to Redis, and returns 503 if either fails. The load balancer only routes to instances whose readiness passes; Kubernetes restarts any whose liveness fails.

## Code Example
FastAPI health endpoints (fast, dependency-limited):

```python
from fastapi import FastAPI
from fastapi.responses import JSONResponse

app = FastAPI()

@app.get("/health/live")
def live():
    # Superficial: is this process alive and answering?
    return JSONResponse({"status": "ok"})

@app.get("/health/ready")
def ready():
    # Real readiness: can we actually serve?
    try:
        db.ping(timeout=0.2)          # short timeout!
        redis.ping()
    except Exception as e:
        return JSONResponse({"status": "not_ready", "reason": str(e)}, status_code=503)
    return JSONResponse({"status": "ready"})
```
Key: the readiness checks have **short timeouts** so a broken dependency fails fast (doesn't hang the probe) and the LB quickly routes around the instance.

## Architecture Example
```mermaid
flowchart TB
    Ingress[Ingress / LB] -->|probe| InstA[API A ready]
    Ingress -->|probe| InstB[API B warming]
    InstA --> DB[(DB)] 
    InstB -. not ready yet .-> DB
    Kube[Orchestrator] -->|liveness| InstA
    Kube -->|liveness restart if dead| InstB
    InstA --> App[serves users]
    InstB -.->|ready after warm-up| App
```
A/B style: a newly deployed instance starts, passes liveness (alive) but reports not-ready until its caches and pools are warm; only then does the ingress route traffic to it — a clean **rolling deploy**.

## Tradeoffs
| Criterion | Cheap check | Deep check |
|-----------|-------------|-----------|
| False negatives (healthy pulled) | Low | Higher |
| Catches dependency failure | No | Yes |
| Restart-loop risk | Low | High if deep in liveness |
| Deploy confidence | Lower | Higher |

The balance: **deep enough to reflect real readiness, shallow enough to never cause a restart loop or a stuck deploy.**

## Common Mistakes
- **Using readiness where you need liveness** — a down dependency pulls the instance from rotation but never restarts it, leaving it draining forever instead of healing. The instance should either be restarted (liveness) or self-recover.
- **Using liveness where you need readiness** — a flaky DB blip restarts every instance simultaneously = cascading outage.
- **Deep, blocking liveness checks** — the probe itself hangs, timing out, causing false liveness failures.
- **No dependency check in readiness** — the instance reports ready while the DB is down and immediately serves errors.
- **Ignoring the probe's timeout** — a check with no timeout can hang the health endpoint and falsely kill the instance.
- **Only checking `200` and not the body/status semantics** — returning 200 for a readiness that actually failed hides the problem.

## When To Use
- **Every instance behind a load balancer / orchestrator** — this is the routing signal, not optional.
- **Before any rolling deploy/scale** — readiness gives a warm-up gate so new instances don't get flooded before they're ready.
- **To auto-heal** — liveness lets the orchestrator restart dead processes and pull broken ones.

## When NOT To Use
- **For pure monitoring/alerting of dependencies** — that's [[Metrics]] and [[Alerts]], not a health endpoint.
- **For exposing detailed internal state to end users** — health endpoints are for the platform, not the customer; keep them cheap and internal.

## Related Concepts
- [[Load Balancer]] — the primary consumer of readiness for routing.
- [[Reverse Proxy]] — where health checks can be defined (Nginx).
- [[Metrics]] — health is a binary signal; metrics give the trend/depth.
- [[Alerts]] — a persistent not-ready state should alert, not just reroute.
- [[Graceful Degradation]] — a readiness failure is one form of failing softly (withdraw from traffic).

## Case Study
The chat app's `/healthz` bundled the DB check into **liveness**. During a 90-second PostgreSQL failover, every API instance failed its liveness probe, the orchestrator restarted them *all* at once, and the fleet thrashed into a **restart cascade** that turned a 90s blip into a 20-minute outage. The fix: split into **`/livez` (superficial)** and **`/readyz` (DB+Redis with short timeouts)**. Now a DB blip makes instances not-ready (drained of traffic) but not dead (no restart), and when the DB returns they pass readiness and rejoin. The lesson: **the difference between liveness and readiness is the difference between a restarted and a graceful outage** — get the association right.

## Quiz
<details>
<summary>1. What is the difference between liveness and readiness, and the action on each failure?</summary>
Liveness asks "is the process alive and not stuck?" — failure triggers a **restart/kill** (self-heal dead code). Readiness asks "is it ready to serve traffic now (dependencies up, warmed)?" — failure just **drains it from routing** (no restart). Liveness is superficial and cheap; readiness checks real dependencies. Mixing them up causes restart loops or stuck instances.
</details>

<details>
<summary>2. Why must a liveness check be cheap and not depend on flaky external services?</summary>
Because the action on liveness failure is a restart. If liveness checks the DB and the DB briefly blips, every instance fails liveness and the whole fleet restarts simultaneously — a cascading, self-inflicted outage that multiplies a short blip. Liveness must only confirm the process is breathing. Real dependency checks belong in readiness, whose failure is just "drain traffic," which is safe.
</details>

<details>
<summary>3. What should a readiness check do for a service that must warm its cache and connect its pools before serving?</summary>
It should not report ready until warm-up completes: connect the DB/Redis pools, prime the cache, ensure the queue is bounded, then return 200; return 503 with a short timeout otherwise. This gives a rolling-deploy gate — the load balancer routes to the instance only once it's genuinely ready, avoiding a flooded-under-warm-up and instantly-servicing-error. Once warmed and passing, it joins traffic.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You observe that after every deploy your instances appear in the LB briefly, then 503 for the first ~30 seconds while they warm up, and one in twenty instances never recovers and needs manual restarts. Design liveness and readiness endpoints (what each checks, with timeouts) and describe how the orchestrator and load balancer should use them to fix the cold-start problem and the stuck-instance problem.

<details>
<summary>Reference approach</summary>
A senior answer:
1. **Readiness must gate warm-up** — the instance must NOT report ready until its cache is warmed and pools are connected; the health check itself must include "is the warm-up complete?" rather than merely "are dependencies reachable." Short timeouts so the probe returns fast.
2. **Slow-start / deploy gate** — the LB/orchestrator delays routing new instances for a **grace/warmup period** and marks them ready only when readiness returns 200 *continuously* for a minimum window (avoid routing on a single passing probe during a flaky first second).
3. **Liveness stays superficial** — only process-alive, never dependencies — so the transient warm-up or a DB blip never triggers a restart cascade.
4. **Distinguish "warming" from "broken"** — a truly stuck instance (hung during init) should fail a *liveness*-style deeper check after the warmup deadline; Kubernetes LivenessProbe with `failureThreshold` and a **startupProbe** (a grace period for slow starts, before liveness kicks in) is the canonical solution. The senior point: **readiness gates traffic, liveness gates restart, and a startup probe separates "still warming" from "hung."**
</details>

---
> [!info] Next
> [[SLO SLA SLI]] · Back to [[Software Architecture Roadmap]]
