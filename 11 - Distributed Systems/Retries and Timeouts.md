---
title: "Retries and Timeouts"
type: concept
stage: "8 - Distributed Systems"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Distributed Systems Fundamentals]]"
  - "[[Idempotency]]"
  - "[[Message Queues]]"
related:
  - "[[Idempotency]]"
  - "[[Backpressure]]"
  - "[[Exactly-Once Delivery]]"
  - "[[Message Queues]]"
tags:
  - concept
  - distributed-systems
---

# Retries and Timeouts

> [!abstract] One-line summary
> Because a **timeout** is always a guess, **retries** are how distributed systems recover from transient failures — but naive retries cause **retry storms** that make things worse, so you need **exponential backoff**, **jitter**, **bounded attempts**, and **idempotency** — and **circuit breaking** when the target is down.

## Definition
**Timeouts** are the client's guess at "how long to wait before assuming the call failed." **Retries** re-send a request after a timeout because the failure might have been transient. The discipline of retry design decides *when*, *how often*, and *how fast* to retry, and combines it with **idempotency** so retries are safe and **backoff/jitter** so retries don't amplify a failing system.

## Why It Exists
In a network, you **cannot distinguish** a lost message, a dead server, or a slow server (see [[Distributed Systems Fundamentals]]). The only honest response is to try again. Retries exist because transient failures are common (a brief network blip, a paused process, a temporary 503) and often resolve in milliseconds — abandoning on the first failure would cause false outages. But retries must be *disciplined*: uncoordinated, aggressive retries from many clients can turn a small incident into a **retry storm** that collapses the whole system.

## Mental Model
**Knocking on a door.** If nobody answers, you might knock again (retry). But if you knock *rapidly, forever*, with all your friends also knocking, you'll make the problem worse (the person can't get to the door). So you knock, **wait a bit, knock again, wait longer** (exponential backoff), and add a little randomness (jitter) so you're not all knocking in sync. And you knock with a **pencil behind your ear recording that this was your message** — so if the person already heard it once, you don't shout it again (idempotency).

## How It Works

### Retry anatomy
- **Attempt:** try the call.
- **Timeout:** wait; on expiry, treat as failure.
- **Retry with backoff:** wait `delay`, try again.
- **Backoff growth:** `delay = base * 2^attempt` (exponential).
- **Jitter:** add randomness so many clients don't retry in lockstep (`delay = random(0, base * 2^attempt)` — "full jitter").
- **Bounded attempts / max retries:** stop after N tries.
- **Circuit breaker:** after repeated failures, *stop trying* for a cooldown window, fail fast.

```mermaid
flowchart TD
    A[call] --> S{ok?}
    S -->|yes| Done[return]
    S -->|no| B{attempts < max?}
    B -->|yes| W[wait backoff + jitter] --> A
    B -->|no| Breaker[circuit open? ]
    Breaker -->|open| FF[fail fast, no retry]
    Breaker -->|closed| A
```

### The retry storm
If the target is overloaded, every client retrying at the same cadence hits it together — a synchronized **thundering herd**. Backoff + jitter spread the retries out. Circuit breakers stop hammering a dead system.

### Idempotency — the non-negotiable
Every retried request must be **idempotent** (see [[Idempotency]]). If not, a retry after a successful-but-lost response duplicates the side effect.

## Example
The chat app calls an external **push notification provider**. It's occasionally slow/throttled. The app retries with exponential backoff and jitter, caps at 5 attempts, and because the notification send is idempotent by message ID, a retry that actually succeeded the first time doesn't double-send.

## Code Example
Retry with exponential backoff, full jitter, and idempotency:

```python
import random, time

def retry_with_backoff(fn, attempts=5, base=0.5, cap=8, idem_key=None):
    for attempt in range(attempts):
        try:
            return fn(idempotency_key=idem_key)   # idempotent call
        except TransientError:
            if attempt == attempts - 1:
                raise
            # full jitter: random delay in [0, base*2^attempt]
            delay = random.uniform(0, min(cap, base * (2 ** attempt)))
            time.sleep(delay)
    raise SystemExit("all retries exhausted")
```

The jitter ensures many concurrent callers don't retry in sync; the key makes each retry safe.

## Architecture Example
```mermaid
sequenceDiagram
    participant C as Client A
    participant C2 as Client B
    participant S as Service
    C->>S: call -> 503
    C2->>S: call -> 503
    Note over C,S: many clients retry -> storm
    Note over S: overloaded
    C->>C: backoff+jitter
    C2->>C2: backoff+jitter
    C->>S: retry (staggered)
```

## Tradeoffs
| Criterion | Aggressive retries | Conservative |
|-----------|--------------------|--------------|
| Recover transient | Better | Worse |
| Risk storm | High | Low |
| Latency | Higher | Lower |
| Idempotency needed | Yes | Yes |

## Common Mistakes
- **No jitter** → synchronized thundering herd, amplifying an outage.
- **No backoff** → hammering with constant-rate retries.
- **Unbounded retries** → indefinite churn.
- **Non-idempotent retries** → duplicate side effects.
- **Retrying into a dead service** without a circuit breaker.
- **Immediate retry** without any delay when the failure is load-related.

## When To Use
- Transient, recoverable errors (timeouts, 503, connection reset).
- Networking flakiness / brief pauses.
- With **idempotency**, backoff, jitter, and a cap.

## When NOT To Use
- Permanent errors (4xx client errors) — retrying wastes work.
- The target is known to be down — open a circuit breaker and fail fast.
- Non-idempotent operations (unless you add a dedupe key).
- Where latency is more critical than success (a retry of a real-time read may return too late).

## Related Concepts
[[Idempotency]] · [[Backpressure]] · [[Exactly-Once Delivery]] · [[Message Queues]] · [[Distributed Systems Fundamentals]]

## Case Study
The chat app's notification worker calls a push provider. It retries with exponential backoff + jitter and a max of 5, idempotent by message ID. During a provider outage, the circuit breaker opens — the worker stops retrying immediately (fail fast) and lets the queue accumulate rather than hammering the provider. This protects both the provider and the app's own workers from a retry storm, and the DLQ catches permanently-failing messages for later inspection.

## Quiz
<details>
<summary>Answer</summary>
Without jitter, many clients failing simultaneously retry at the *same* cadence — a synchronized thundering herd that re-hits the failing service all at once, amplifying the outage. Jitter adds randomness to the delay, spreading retries over time so the service recovers rather than being hammered in lockstep.
</details>

<details>
<summary>Answer</summary>
Because a retry may be sent *after* the first attempt actually succeeded but its response was lost. Without idempotency, the retry re-applies the side effect (double charge, double send). An idempotency key ensures the retry is recognized and has no effect — making retries safe.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> During an outage of the push provider, every chat notification worker retries simultaneously. The system now spends more time retrying than doing work, and the provider's queue is maxed out. Design a complete retry + protection strategy (backoff, jitter, circuit breaker, and where backpressure applies) that lets the system recover gracefully without dropping important notifications.

<details>
<summary>Answer</summary>
(1) Apply **exponential backoff + full jitter** so workers don't retry in lockstep. (2) Use a **circuit breaker** on the provider: once it fails repeatedly, open the circuit and fail fast — don't retry at all until a cooldown; on half-open, allow a single probe to test recovery. (3) Apply **backpressure** at the producer: bound the worker queue so it rejects/sheds load rather than growing unboundedly, since the provider can't absorb more work anyway. (4) Keep retries **idempotent** and move permanently-failed messages to a **DLQ** to inspect. (5) Ensure the retry budget is **per-message and bounded**. The goal: stop amplifying the provider's pain (breaker + backpressure) while never silently dropping a notification that still matters.
</details>

## Further Reading
- AWS Architecture Blog — "Exponential Backoff and Jitter".
- Netfix Hystrix / Resilience4j circuit-breaker docs.

---
> [!info] Next
> [[Ordering]] · Back to [[Software Architecture Roadmap]]
