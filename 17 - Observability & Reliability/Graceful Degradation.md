---
title: "Graceful Degradation"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[SLO SLA SLI]]"
  - "[[Distributed Systems Fundamentals]]"
  - "[[Error Handling]]"
related:
  - "[[Circuit Breaker]]"
  - "[[Failure Modes]]"
  - "[[SLO SLA SLI]]"
  - "[[Alerts]]"
  - "[[Backend Architecture]]"
tags:
  - concept
  - resiliency
  - degradation
  - reliability
---

# Graceful Degradation

## Definition
**Graceful degradation** is designing a system to **fail softly** — when a dependency or component fails, the system reduces its *functionality* rather than its *availability*, continuing to serve the most important features with a clear, partial experience. Instead of an all-or-nothing outage (DB down ⇒ whole app dead), the app serves a degraded mode: read-only, stale data, reduced features, or a queued/waiting state — always with **honest messaging** to the user. It's the principle that a partially-working app beats a completely dead one.

## Why It Exists
No system is truly highly available; **dependencies fail** — the DB blips, Redis evicts, the queue backs up, a third-party API times out. If you let any single dependency take the whole service down, your availability is only as good as your weakest link, and every failure becomes a full outage. Graceful degradation **contains the blast radius**: the core experience keeps working, the secondary features get honest degradation, and your [[SLO SLA SLI]] — measured on the *core* user path — stays green when a *non-core* dependency fails. It's the mechanism that turns "a Redis outage" into "history search is slow for a while" instead of "the whole app is down."

## Mental Model
Think of a **smartphone in low-power mode**:

- **Full mode**: everything works — animations, background refresh, high brightness, all features.
- **Degraded mode**: the phone keeps the *essential* functions (calls, text, basic apps) but turns off the luxuries — dims the screen, kills background apps, throttles the CPU. The phone still works; it just does less, and it *tells you* ("Low Power Mode").

The phone doesn't die when the battery is low — it reduces scope to keep the critical stuff alive. The system should do the same: **when a dependency is weak, shed the non-essential work, keep the essential path serving, and be honest about what's degraded.**

```mermaid
flowchart LR
    U[User request] --> C{Core dependency healthy?}
    C -->|yes| Full[Full service]
    C -->|no| Deg[Enforce degraded mode]
    Deg --> Stale[Serve stale cache / read-only]
    Deg --> Reduce[Drop non-core features]
    Deg --> Queue[Queue writes / defer]
    Stale & Reduce & Queue --> OK[App still usable + honest message]
```

## How It Works
You apply degradation at **feature boundaries**, driven by dependency health:

1. **Detect the dependency failure** (via [[Circuit Breaker]], health checks, timeouts, errors).
2. **Choose the fallback for the affected feature** — from the modes below.
3. **Communicate** — show the user an honest degraded state, not a generic error.
4. **Recover** — when the dependency heals, return to full mode (often automatically via the circuit breaker's half-open probe).

## Degraded modes
| Mode | What you do | Tradeoff |
|------|-------------|----------|
| **Read-only** | Disable writes, serve reads | Users can view but not change; avoids data loss/corruption |
| **Stale data** | Serve last-known-good cache | Data may be old; risks inconsistency |
| **Reduced features** | Turn off non-core (search, recommendations, notifications) | Core path survives; some features absent |
| **Fallback provider** | Use a secondary dependency/third-party | May be lower-quality/costlier |
| **Queue / defer** | Buffer writes, process when dependency returns | Latency grows; eventual consistency |
| **Circuit-break** | Stop calling a failing dependency (see [[Circuit Breaker]]) | Feature unavailable but system stable |

**Designing it means choosing *in advance*** which features are essential (must never degrade) and which can degrade, and *what each degraded state looks like* — not improvising during an incident.

## Example
The chat app's history search depends on an external search service. When that service fails, the app doesn't 500 — it **falls back to a simple Redis-backed recent-message scan** (stale/reduced mode) and shows a banner "Search is limited right now." Meanwhile, sending new messages (the core path) keeps working at full speed because it doesn't touch the search dependency. Availability holds; only the search feature degrades.

## Code Example
A Python feature gate that degrades on dependency failure:

```python
import redis, time

cache = redis.Redis(...)
SEARCH_FALLBACK = True   # feature flag: allow fallback

def search_history(user_id, query):
    try:
        return external_search(user_id, query)      # primary
    except SearchUnavailable:
        if not SEARCH_FALLBACK:
            raise
        # degraded mode: serve stale / recent from cache
        recent = cache.lrange(f"recent:{user_id}", 0, 50)
        return local_filter(recent, query)            # reduced result
    finally:
        pass

# call site: be honest with the user
try:
    results = read_history(user_id, query)
    resp = {"results": results, "degraded": False}
except SearchUnavailable:
    results = stale_recent(user_id)
    resp = {"results": results, "degraded": True}   # UI shows a banner
```
The app never 500s on search — it serves a degraded (stale/recent) result and *tells the client* it's degraded.

## Architecture Example
```mermaid
flowchart TB
    API[Chat API] --> Core[(Core: PostgreSQL - always up)]
    API --> Search[Search engine]
    API --> Notify[Notification service]
    API --> CB[Circuit breaker]
    CB --> Search
    CB --> Notify
    Search -. fail .-> CB
    CB -. open .-> Fallback[Stale-cache fallback]
    Notify -. fail .-> CB2[CB notify - drop notifications silently]
    API --> User[User - honest degraded messaging]
```
Non-core dependencies are wrapped in circuit breakers with fallbacks; the core path (API + PostgreSQL) is kept intact and always serves. When a dependency trips, the app degrades that *feature* instead of the whole system.

## Tradeoffs
| Decision | Fail hard (no degradation) | Graceful degradation |
|----------|---------------------------|----------------------|
| Availability | 0 during failure | Partial — core stays up |
| User experience | Error/dead app | Honest, reduced experience |
| Complexity | Low | Medium (fallbacks, flags, CB) |
| Correctness | Simple (fail is fail) | Risk of stale/wrong data |
| Risk | One dependency kills all | Must design degraded states |

The balance: **availability of core vs correctness of degraded features**. Degraded data must be *labelled as such* — serving silently-stale data as if fresh is worse than failing.

## Common Mistakes
- **No plan for degradation** — everything depends on everything, so one failure kills all. Decide core vs non-core up front.
- **Serving stale/wrong data as if it's fresh** — honesty about degraded state is mandatory.
- **Degrading the core path too** — always keep the user's primary action (e.g. send message) resilient.
- **No circuit breaker** — a failing dependency is hammered repeatedly, cascading (see [[Circuit Breaker]]).
- **Silent degradation with no signal** — the team must know when a feature degraded (via [[Alerts]]), or you lose the core to a quietly-lowered bar.
- **Over-degrading for a momentary blip** — don't disable features on a 100ms hiccup; use thresholds.

## When To Use
- **Any system with external dependencies** (DB, cache, third-party, queue) — you cannot guarantee their uptime.
- **User-facing products** where availability matters more than feature completeness.
- **Core-path protection** — keep the essential action working even when periphery fails.

## When NOT To Use
- **Where degraded behavior is worse than none** (e.g. trading) — correct hard-fail beats wrong data. There, fail fast and loudly, not softly.
- **Very small systems** where the complexity of fallbacks outweighs the (unlikely) benefit.
- **When a dependency is truly mandatory for correctness** — you can't degrade `money transfer` into "approximate."

## Related Concepts
- [[Circuit Breaker]] — the mechanism that stops a failing dependency and enables the fallback.
- [[Failure Modes]] — the failure categories you're designing degradation against.
- [[SLO SLA SLI]] — degradation keeps the core SLI within budget.
- [[Alerts]] — signal when a feature is degraded.
- [[Error Handling]] — the error paths that surface degraded states.

## Case Study
The chat app had a hard dependency on its search index; when the index container died, the *entire* API returned 500 for history endpoints — effectively the whole product appeared down, and the on-call got burned. The team redesigned: **history = core, search = degradable**. They wrapped search in a **circuit breaker** and added a **stale-cache fallback** (recent messages from Redis) plus a **banner** and an **alert** when the fallback engages. Now an index failure means "search shows recent only + a banner," while sending and reading messages stay fast. The SLO (based on message send) stayed green; only the search feature degraded. The lesson: **decide which dependencies are core and which can degrade, then build the degraded mode *before* the outage** — so a peripheral failure stays peripheral.

## Quiz
<details>
<summary>1. What is graceful degradation and why does it improve availability?</summary>
Graceful degradation is designing a system so that when a dependency/component fails, it reduces *functionality* (degraded mode) instead of *availability* — serving a read-only, stale, or reduced-feature experience rather than a dead app. It improves availability because a system's uptime is otherwise limited by its weakest dependency; with degradation, a failure in a non-core dependency no longer takes the whole system down, only that feature.
</details>

<details>
<summary>2. Name several degraded modes and when you'd use each.</summary>
Read-only (stop writes to prevent corruption), stale data (serve a cache when the source is down), reduced features (disable non-core: search, notifications), fallback provider (use an alternative source), defer/queue (buffer writes for later), and circuit-break (stop calling the failing dependency). Choose based on what's safe and valuable: preserve the core action, shed the rest, and always be honest about the degraded state.
</details>

<details>
<summary>3. Why must a degraded system be honest about its degraded state, and what's the risk if it isn't?</summary>
Because serving *silently degraded* data — stale results, missing features, unconfirmed writes — is worse than a clear failure: it produces incorrect behavior users treat as real, damaging trust and correctness. The system must label degraded results, show a banner, and log/alert that a feature degraded, so (a) users understand the reduced experience and (b) the team can detect and fix the degraded dependency. Otherwise "degradation" becomes a quiet source of bugs.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's real-time gateway depends on the message store (PostgreSQL). During a DB outage, all messages queue and nothing delivers — effectively the chat is down. Design the degraded modes for this system: what must never degrade, how the gateway behaves during the DB outage (queue, read-only, stale), and how you'd use a circuit breaker and health checks to decide when to degrade and when to restore — without ever serving data as if it were real.

<details>
<summary>Reference approach</summary>
A senior answer designs around the essential core and honesty:
1. **Never-degrade core**: the ability to *read* existing messages must survive — so read from a **replica / cached copy** (stale mode), and the gateway keeps a recent-messages cache so history remains viewable during the write-path outage.
2. **Writes during DB outage = deferred/queued, and *labeled* "pending"**: message POST is queued to a durable buffer (or the gateway holds it) and marked "not delivered yet"; the UI shows "pending" rather than the false "sent." Do NOT accept-and-lie.
3. **Circuit breaker on the DB dependency**: after consecutive failures, the breaker opens so the gateway stops hammering a down DB (avoiding a cascade), and the health check routes around it; the gateway serves the degraded path (read cache, queue writes). When the DB recovers, the breaker's half-open probes and reopens to full.
4. **Restore discipline**: on healing, flush the queued writes (with idempotency), clear the "pending" markers, and return to full — with the circuit breaker gating the transition so you don't bounce.
5. **Honesty + signal**: the app shows the degraded state (a "some messages pending" banner), and alerts page when degradation engages so the team fixes the DB. The senior point: the *core read path must degrade to a cached/replica mode, writes become explicit pending, and the circuit breaker + health checks automate entering and leaving the degraded mode.*
</details>

---
> [!info] Next
> [[Circuit Breaker]] · Back to [[Software Architecture Roadmap]]
