---
title: "Circuit Breaker"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Graceful Degradation]]"
  - "[[Error Handling]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Graceful Degradation]]"
  - "[[Failure Modes]]"
  - "[[Retries and Timeouts]]"
  - "[[Alerts]]"
  - "[[SLO SLA SLI]]"
tags:
  - concept
  - resiliency
  - circuitbreaker
  - reliability
---

# Circuit Breaker

## Definition
The **circuit breaker** is a resilience pattern that **stops calls to a failing dependency** before they overwhelm it, and **recovers automatically** once it's healthy again. Like an electrical breaker, it has three states: **CLOSED** (normal — calls flow), **OPEN** (failure detected — calls fail fast without hitting the dependency), and **HALF-OPEN** (a trial probe to test recovery — a small number of calls let through). It exists to **prevent cascade failures**: when one dependency degrades, without a breaker every caller keeps hammering it, exhausting its capacity and its callers' — turning a small failure into a fleet-wide outage.

## Why It Exists
When a downstream dependency (a database, another microservice, a third-party API) starts failing or slowing, the **worst thing** callers can do is keep calling it. Each call waits (or retries), tying up the caller's threads and resources; the dependency gets *more* overloaded and fails even the calls it could have served; the caller's queue backs up; and the overload propagates up the chain — **cascading failure**. The circuit breaker solves two problems at once: (1) it **stops the futile work** immediately once the dependency is known-bad, freeing the caller to fail fast and (2) it **gives the dependency room to recover** and automatically re-enables traffic when it does. It turns "hammer the dead dependency" into "fail fast, fall back, probe, recover."

## Mental Model
Think of a **power-line circuit breaker in your home**:

- **CLOSED**: current flows normally (calls pass through to the dependency).
- A **fault** (repeated failures) **trips** the breaker → **OPEN**: the circuit is cut, no current flows (calls fail instantly or hit a fallback, never reaching the dependency).
- **HALF-OPEN**: after a cooldown, the breaker closes partway to let one "trial" through — if that one succeeds, the breaker **resets to CLOSED** (service restored); if it fails, it **re-trips OPEN**.

The rule: **fail fast when the dependency is broken, probe gently to find when it's better, and don't re-hammer it in between.**

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: failures >= threshold
    OPEN --> HALF_OPEN: cooldown elapses
    HALF_OPEN --> CLOSED: trial call succeeds
    HALF_OPEN --> OPEN: trial call fails
    OPEN --> [*]: fail fast / fallback
```

## How It Works
The breaker is placed **between a caller and a dependency** (client-side, wrapping the outbound call):
1. **CLOSED**: calls pass through. The breaker counts **failures** (errors, timeouts) over a window.
2. If failures cross a **threshold** (e.g. 5 consecutive, or >50% in a window), the breaker **trips OPEN**.
3. **OPEN**: for a **cooldown period**, all calls fail immediately (or route to a **fallback** / degrade, see [[Graceful Degradation]]). The dependency gets breathing room.
4. After the cooldown, the breaker moves to **HALF-OPEN** and allows a **single trial request**.
5. **Trial succeeds** → back to **CLOSED** (full traffic). **Trial fails** → back to **OPEN** (another cooldown).

The breaker is almost always paired with:
- **Timeouts** — so a slow dependency becomes a *failure* instead of a hang.
- **Fallbacks** — what the caller does when the breaker is OPEN (stale cache, degraded mode, fast-fail with honest error).
- **Retries** — but retries must *respect* the breaker (see Tradeoffs).

## Example
The chat app calls a text-moderation third-party API. When that API starts failing, without a breaker the chat API retries it 3× per message, its threads pile up, and message *sending* (which doesn't strictly need moderation) slows to a crawl. With a **breaker** on the moderation call, after a few failures it trips OPEN, the chat API **fails-fast to "unmoderated but sent"** (a chosen fallback) and messages keep flowing. When moderation is healthy again, the breaker's trial re-enables it. Moderation fails; the chat survives.

## Code Example
A minimal Python circuit breaker:

```python
import time, functools

class CircuitBreaker:
    def __init__(self, fail_threshold=5, cooldown=10.0):
        self.fail_threshold = fail_threshold
        self.cooldown = cooldown
        self.failures = 0
        self.state = "CLOSED"       # CLOSED | OPEN | HALF_OPEN
        self.opened_at = 0.0

    def allow_call(self):
        if self.state == "OPEN":
            if time.time() - self.opened_at >= self.cooldown:
                self.state = "HALF_OPEN"      # allow one trial
                return True
            return False                      # fail fast
        if self.state == "HALF_OPEN":
            return True                        # the single trial
        return True                            # CLOSED - normal

    def record_success(self):
        self.failures = 0
        self.state = "CLOSED"

    def record_failure(self):
        if self.state == "HALF_OPEN":
            self.state = "OPEN"
            self.opened_at = time.time()
            return
        self.failures += 1
        if self.failures >= self.fail_threshold:
            self.state = "OPEN"
            self.opened_at = time.time()

def with_breaker(cb):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(*a, **k):
            if not cb.allow_call():
                raise ServiceUnavailable("dependency down")   # fail fast / fallback
            try:
                result = fn(*a, **k)
                cb.record_success(); return result
            except Exception:
                cb.record_failure(); raise
        return wrapper
    return deco

cb = CircuitBreaker(fail_threshold=5, cooldown=10.0)

@with_breaker(cb)
def moderate(text): ...   # third-party call
```
The caller catches `ServiceUnavailable` and routes to a **fallback** (send unmoderated + flag), so the feature degrades instead of the whole request failing.

## Architecture Example
```mermaid
flowchart LR
    API[Chat API] -->|1| CB[(Circuit breaker)]
    CB -->|CLOSED - forward| Dep[Moderation service]
    CB -->|OPEN/HALF-OPEN - fail fast| Fallback[Fallback: send unmoderated + alert]
    Dep -. down .-> CB
    CB -. alert .-> Alert[Alert - moderation degraded]
    Dep -->|recover - trial ok| CB
```
The breaker sits in front of every fragile dependency; on trip it fails fast to a fallback and alerts, and auto-recovers via the trial probe.

## Tradeoffs
| Criterion | With breaker | Without |
|-----------|-------------|---------|
| Downstream load | Stop when failing | Keep hammering (worse) |
| Availability of caller | Core survives | Collapses with dependency |
| Complexity | Medium | None |
| False trip risk | May fail-fast a recovering dependency | — |
| When | Fragile/many dependencies | Trivial single dependency |

**Interaction with retries** — the classic tension: **retries make the situation worse when a dependency is down**, so you must:
- **Never retry across an open breaker** (fail fast instead).
- **Limit retries with backoff** and **only retry idempotent** operations.
- **Trip the breaker on retry-exhaustion**, so you don't retry a dead dependency forever.

### Tuning: trip fast vs trip slow
| Decision | Aggressive breaker (trip fast) | Conservative (trip slow) |
|----------|-------------------------------|---------------------------|
| Protect caller | Excellent | Slower |
| False trips | Higher (transient blip trips) | Lower |
| Fail-fast fallback use | More | Less |
| Downstream recovery | Faster (breathes) | Delayed |

The balance: **trip fast enough to protect the fleet, but with hysteresis so a transient blip doesn't knock out a healthy dependency.** Tune thresholds and cooldowns to observed behavior.

## Common Mistakes
- **No breaker** on fragile dependencies → cascade failures.
- **Retrying inside the breaker** → the retry defeats the breaker and re-hammers the dependency.
- **Trip threshold too low** → a single transient blip trips the breaker and degrades the feature unnecessarily.
- **Trip threshold too high / no cooldown** → no real protection.
- **No fallback** → when OPEN, the caller still fails hard instead of degrading.
- **No alerting** → a trip is silent; you don't know the dependency is down.
- **Shared vs per-key** — one breaker for all keys can trip globally; consider keyed/partitioned breakers.

## When To Use
- **Any call to an external / slow / flaky dependency** (third-party API, another microservice, database under load).
- **When a dependency failure would cascade** to many callers or consumers.
- **With a fallback** — breaker + graceful degradation is a matched pair.
- **Where fail-fast beats hang-and-queue** — protecting request threads and latency.

## When NOT To Use
- **When the dependency is truly mandatory and there is no fallback** — the breaker still prevents a cascade, but be clear: an open breaker means the *feature* is down, so don't pretend it's fine.
- **Single monolithic call with no cross-service cascade risk** — low value.
- **When you need every call to be attempted** (e.g. some critical write) — a breaker would block it; consider careful thresholds.

## Related Concepts
- [[Graceful Degradation]] — the fallback behavior a breaker triggers.
- [[Failure Modes]] — cascading failure is the specific mode the breaker prevents.
- [[Retries and Timeouts]] — must be combined carefully (don't retry an open breaker).
- [[Alerts]] — trip the breaker and alert.
- [[SLO SLA SLI]] — the breaker keeps the caller's core SLI green.

## Case Study
The chat app's "send message" path called a moderation API. When the moderation API had an incident, without a breaker the chat app's workers hung waiting for moderation, the send path slowed to a crawl, and messages stopped delivering — a *third-party* outage had taken down the *entire* chat. The team wrapped the moderation call in a **circuit breaker** (fail threshold 5, cooldown 10s, with a **fallback** to send-unmoderated-and-queue for later moderation) and added **timeouts** so slow moderation became a fast trip. During the next moderation incident, the breaker tripped OPEN, the app failed-fast to the fallback, messages kept flowing, and an **alert** told the team moderation was degraded. The lesson: **the circuit breaker decouples your uptime from a dependency's** — a broken third-party stops degrading the whole system and merely degrades one feature.

## Explain It Yourself
> Without looking at the note, explain: "What are the three states of a circuit breaker and what does each do?" Then explain how a circuit breaker prevents cascading failure.

## Common Wrong Mental Models
- **Wrong:** "A circuit breaker is just a timeout."
  **Correct:** A timeout limits one call's wait; a circuit breaker is a **state machine** (CLOSED/OPEN/HALF-OPEN) that stops calling a failing dependency entirely, giving it a cooldown to recover and enabling automatic recovery.
- **Wrong:** "A circuit breaker is only for third-party APIs."
  **Correct:** It's for any dependency that can fail or degrade — databases, queues, other services. It decouples your uptime from a dependency's.
- **Wrong:** "Without a breaker, a slow dependency just slows that one call."
  **Correct:** Without a breaker, every caller keeps calling/retrying a failing dependency, tying up threads, overloading it further, and propagating the overload up the chain — **cascading failure**.
- **Wrong:** "A breaker should fail hard with no fallback."
  **Correct:** A **fallback** (e.g., send-unmoderated-and-queue) lets the feature degrade gracefully instead of failing entirely.

## Scenarios

### Scenario 1: "A third-party outage takes down the whole chat"
**Situation:** A moderation API incident hangs the send path.

**Reasoning:** No breaker — callers keep waiting on the failing dependency.

**What you'd do:** Wrap the call in a circuit breaker with a fallback and timeouts. See the Case Study above.

### Scenario 2: "A slow dependency ties up all workers"
**Situation:** A slow DB/API saturates threads.

**Reasoning:** No breaker — callers keep calling and retrying.

**What you'd do:** Add a breaker so it trips OPEN and callers fail-fast, freeing resources for the healthy path.

### Scenario 3: "I want the feature to degrade, not fail"
**Situation:** A dependency is down but the feature should keep working.

**Reasoning:** A fallback lets the feature degrade gracefully.

**What you'd do:** Provide a fallback (e.g., queue for later) and alert that the dependency is degraded.

## Progressive Exercises
1. **Beginner:** Explain the three breaker states.
2. **Intermediate:** Wrap a dependency call in a circuit breaker with a fallback.
3. **Advanced:** Reproduce a cascading failure and show how the breaker contains it.
4. **Engineering:** Design the circuit breaker strategy for a chat app's dependencies (moderation, DB, queue).

## Reasoning Quiz
<details>
<summary>1. What are the three states of a circuit breaker and what does each do?</summary>
CLOSED: normal, all calls forward to the dependency. OPEN: after a failure threshold, calls fail-fast (or use a fallback) without reaching the dependency, giving it a cooldown to recover. HALF-OPEN: after the cooldown, a single trial call is allowed to test health — success resets to CLOSED, failure re-trips to OPEN. The state machine prevents hammering a failing dependency while enabling automatic recovery.
</details>

<details>
<summary>2. How does a circuit breaker prevent cascading failure?</summary>
When a dependency fails, without a breaker every caller keeps calling (and retrying) it, tying up threads, further overloading the already-degraded dependency, and propagating the overload up the chain — cascading. The breaker trips OPEN so callers stop the futile load immediately (fail fast / fallback), the dependency stops being overwhelmed and can recover, and the caller's resources are freed to serve the healthy path. It contains the failure to one dependency instead of the fleet.
</details>

<details>
<summary>3. Why is a circuit breaker more than a timeout?</summary>
A timeout limits one call's wait; a breaker is a state machine that stops calling a failing dependency entirely, gives it a cooldown, and enables automatic recovery — preventing the futile load that causes cascading failure.
</details>

<details>
<summary>4. Why is a fallback important?</summary>
It lets the feature degrade gracefully (e.g., queue for later) instead of failing entirely when a dependency is down, decoupling your uptime from the dependency's.
</details>

## Quiz
<details>
<summary>1. What are the three states of a circuit breaker and what does each do?</summary>
CLOSED: normal, all calls forward to the dependency. OPEN: after a failure threshold, calls fail-fast (or use a fallback) without reaching the dependency, giving it a cooldown to recover. HALF-OPEN: after the cooldown, a single trial call is allowed to test health — success resets to CLOSED, failure re-trips to OPEN. The state machine prevents hammering a failing dependency while enabling automatic recovery.
</details>

<details>
<summary>2. How does a circuit breaker prevent cascading failure?</summary>
When a dependency fails, without a breaker every caller keeps calling (and retrying) it, tying up threads, further overloading the already-degraded dependency, and propagating the overload up the chain — cascading. The breaker trips OPEN so callers stop the futile load immediately (fail fast / fallback), the dependency stops being overwhelmed and can recover, and the caller's resources are freed to serve the healthy path. It contains the failure to one dependency instead of the fleet.
</details>

<details>
<summary>3. How do retries and circuit breakers interact, and why can retries be dangerous?</summary>
Retries amplify load: if a dependency is down, retrying it multiplies the very calls that are failing, deepening the overload. So: retry only **idempotent** calls with **backoff**, never retry *past an open breaker* (fail fast), and let retry-exhaustion **trip** the breaker. The breaker and retry work together — retries are bounded and gentle, and once the breaker trips, you stop retrying and degrade. Retrying an open breaker is the classic footgun.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat's text-moderation breaker keeps tripping on short transient blips, knocking out moderation unnecessarily — but when moderation genuinely dies, you want the chat to survive. Meanwhile someone added a 5× retry on the moderation call that bypasses the breaker, causing a second outage. Design the correct configuration: thresholds, timeouts, cooldowns, how retries integrate, and how you'd distinguish "transient blip" from "real outage" so the fallback engages only when it should.

<details>
<summary>Reference approach</summary>
A senior answer balances sensitivity and protection:
1. **Filter what counts as a failure** — a *transient blip* (a single timeout that succeeds on retry) should not trip the breaker. Count **consecutive failures** or a **failure ratio over a window** (e.g. trip when >50% of calls fail over 30s), and require a small **consecutive-failure count** so one flake doesn't knock the feature out. This separates "blip" from "outage."
2. **Put the breaker around the retry loop, not per retry** — the retry (with backoff, e.g. 3× on idempotent call) is *inside*, but the breaker is the outer gate: if OPEN, do NOT retry — fail fast. Once retry-exhaustion occurs, record it to the breaker. That fixes the 5×-retry-bypasses-breaker bug.
3. **Timeouts are essential** — a slow dependency is a hidden hang; bound every call (e.g. 2s) so slow becomes fast-fail and trips the breaker.
4. **Config the states**: threshold tuned to a window, a cooldown (e.g. 10s) to let the dependency breathe, HALF_OPEN with a single trial, and a fallback (degraded moderation) when OPEN.
5. **Alert + metrics** — trip the breaker triggers an alert; track open/closed transitions so you see blip vs outage over time. The senior point: **the breaker's job is to convert a slow/failing dependency into a fast, contained, degraded response — so tune failure detection to real outages, bound timeouts, put retries *inside* and never past the breaker, and make open/closed an observable, alerted state.**
</details>

---
> [!info] Next
> [[Failure Modes]] · Back to [[Software Architecture Roadmap]]
