---
title: "Backpressure"
type: concept
stage: "8 - Distributed Systems"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Message Queues]]"
  - "[[Retries and Timeouts]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[Message Queues]]"
  - "[[Retries and Timeouts]]"
  - "[[Pub-Sub]]"
  - "[[Event-Driven Architecture]]"
tags:
  - concept
  - distributed-systems
---

# Backpressure

> [!abstract] One-line summary
> **Backpressure** is a system's way of telling its producer "slow down — I can't keep up" so that the **consumer's rate limit propagates upstream** instead of letting queues overflow, memory balloon, or work silently drop.

## Definition
**Backpressure** is the mechanism by which the **slowness of a downstream consumer is communicated upstream to the producer**, so that work is not produced faster than it can be consumed. It's the distributed-systems analog of a **bounded buffer**: when the buffer (queue) fills, the producer must either slow down, block, or be told to stop — rather than the queue growing without bound. Without backpressure, an overloaded consumer causes unbounded memory growth, lost messages, and cascading failures.

## Why It Exists
A producer naturally wants to push work as fast as it can; a consumer processes at its own finite rate. If the producer's rate exceeds the consumer's (e.g., a traffic spike, or a downstream that gets slow), the *queue* (if unbounded) grows without limit until it OOMs, or (if it drops) you **silently lose messages**. Backpressure exists to make the *mismatch visible and safe*: it forces the producer to slow, so the system degrades gracefully rather than collapsing. It exists because **unbounded buffering is a hidden failure** — it feels fine until it's catastrophic.

## Mental Model
**A water tank with a narrow outlet pipe.** Water flows in faster than it drains. If the tank has no limit (unbounded), it overflows and floods (OOM). Backpressure is the **float valve** that closes the inlet when the tank is full — so the inflow matches the outflow. The alternative to a float valve is a tank with no lid that silently overflows (drop) or a lid that makes the pump stop (block). All three are backpressure strategies; the point is the inlet *must* respect the outlet's rate.

## How It Works

### Where the mismatch lives
- Producer → **queue/buffer** → consumer.
- The **bottleneck** is the consumer's processing rate.
- Backpressure makes the producer aware of that rate instead of queueing blindly.

### Strategies
| Strategy | Mechanism | Tradeoff |
|----------|-----------|----------|
| **Bounded queue + reject** | Queue has a max size; when full, producer gets an error/`full`. | Clear signal; producer must handle rejection (retry/backoff/return error). |
| **Bounded queue + block** | Producer *waits* (blocks) until there's room. | Backpressure exact; but producer is stuck, ties up threads. |
| **Load shedding / drop** | When overloaded, drop the *least-valuable* work (e.g., a stale notification), keep critical. | Preserves critical path; silently loses low-value work (must be acceptable). |
| **Window / flow control** | Producer is allowed only a bounded number of in-flight items; waits for acks. | The TCP-style approach; precise. |

```mermaid
flowchart LR
    P[Producer] -->|enqueue| Q[(Bounded queue)]
    Q -->|process| C[Consumer]
    Q -->|FULL signal| P
    Note over Q: when full -> reject / block / shed
```

### The TCP analog
TCP is the classic example of backpressure: the receiver advertises a **window**; the sender may not send more than the window. If the receiver is slow, the window shrinks and the sender waits. This prevents the network buffers from overflowing — a perfect model for message systems.

## Example
The chat app's notification worker is the consumer; the API is the producer. When a promotion generates millions of notification tasks, the worker can't keep up. Without backpressure the queue would grow to consume all memory. With a **bounded queue**, when it fills, the API gets a `queue-full` error and sheds the *low-value* marketing notification while keeping the *critical* "password reset" notification (prioritization + shedding).

## Code Example
A bounded queue that exposes backpressure to the producer:

```python
import threading, collections, time

class BoundedQueue:
    def __init__(self, max_size):
        self.max_size = max_size
        self.q = collections.deque()
        self.cond = threading.Condition()

    def put(self, item, timeout=1.0):
        """Reject (backpressure) if full after waiting a bit."""
        with self.cond:
            deadline = time.time() + timeout
            while len(self.q) >= self.max_size:
                remaining = deadline - time.time()
                if remaining <= 0:
                    raise QueueFull("producer must slow down")  # signal backpressure
                self.cond.wait(remaining)
            self.q.append(item)

    def get(self):
        with self.cond:
            while not self.q:
                self.cond.wait()
            return self.q.popleft()
```

The `QueueFull` exception is the **backpressure signal**: the producer must retry-with-backoff ([[Retries and Timeouts]]), shed the item, or block — it must *not* keep pushing.

## Architecture Example
```mermaid
flowchart TB
    P[Producer/API] -->|push with bounded budget| Q[(Bounded queue)]
    Q --> C[Consumer/worker]
    C --|rate limits| Q
    Q --|FULL -> backpressure| P
    P -->|shed low-value / retry| P
```

## Tradeoffs
| Strategy | Throughput | Loss | Latency | Complexity |
|----------|-----------|------|---------|------------|
| Bounded+reject | High | Producer handles | Bounded | Medium |
| Block | Lower | None | Higher | Low |
| Shed/drop | High | Some (by design) | Low | Medium |
| Flow control | Matched | None | Medium | High |

## Common Mistakes
- **Unbounded queue** → hidden OOM, then sudden crash.
- **Silently dropping** without telling anyone → data loss that isn't noticed until it matters.
- **No signal to the producer** — it keeps pushing at full speed into a full buffer.
- Retrying a shed item in a **tight loop** (a retry storm, see [[Retries and Timeouts]]).
- Assuming the consumer can always catch up — underestimating rate mismatch.

## When To Use
- Producer rate can exceed consumer rate (essentially always at scale).
- Queues/buffers in message processing, streaming, reactive systems.
- Anywhere a bounded buffer exists — you must decide what happens at the limit.

## When NOT To Use
- Where work is critical and you must **never drop** — then use flow control (block) rather than shedding, and size the buffer accordingly.
- For synchronous request/response with no buffering — there's no queue to backpressure.

## Related Concepts
[[Message Queues]] · [[Retries and Timeouts]] · [[Pub-Sub]] · [[Event-Driven Architecture]] · [[Distributed Systems Fundamentals]]

## Case Study
The chat app's notification pipeline is a **bounded queue** in front of the push provider. When the provider slows, the queue fills; the bounded queue rejects new notifications, sending the producer a `queue-full`. The producer **prioritizes**: it sheds low-value "marketing" notifications and retries critical ones with backoff. Because the queue is bounded, a provider outage degrades the *producer* (rejection) instead of ballooning memory. This is backpressure — the provider's slowness propagates all the way upstream and becomes visible.

## Quiz
<details>
<summary>Answer</summary>
Backpressure communicates the consumer's slowness back to the producer so production rate matches consumption. An unbounded queue *appears* to make backpressure unnecessary — the producer never has to slow — but it silently accumulates until the process OOMs. The buffer is a hidden memory leak; backpressure (bounded buffer + reject/block/shed) keeps the system within bounds and makes overload visible.
</details>

<details>
<summary>Answer</summary>
1) **Bounded queue + reject**: full queue returns an error to the producer — clear, simple, producer must handle (retry/shed). 2) **Bounded queue + block**: producer waits — no loss, but ties up the producer. 3) **Load shedding/drop** — drop low-value work, keep critical — preserves throughput for the important path. Choose reject when the producer can retry, block when no loss is acceptable, and shed when some work is optional.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> The chat app has an unbounded queue in front of the notification worker. After a traffic spike, memory usage balloons and the process crashes; upon restart, the full queue is replayed, the crash repeats — a crash-loop. Your teammate says "just make the queue durable" and another says "just drop when full." Design a backpressure strategy that avoids the crash-loop, keeps critical notifications, and recovers the backlog without hammering the provider.

<details>
<summary>Answer</summary>
The unbounded queue IS the bug. Fix: (1) make the queue **bounded** and the producer **shed low-value** work when full (keep critical), so memory never balloons; (2) apply **flow control** on the producer rate (it shouldn't enqueue faster than the consumer can process — throttle); (3) on startup, don't replay the whole backlog at once — **rate-limit/prioritize** draining and let backpressure throttle it; (4) combine with a **circuit breaker** on the provider so a down provider fails fast rather than crashing; (5) move permanently-failing work to a **DLQ**. The combination of bounded buffer + shedding + producer throttling + breaker prevents the crash-loop and degrades gracefully.
</details>

## Further Reading
- Reactive Streams specification / RxJava backpressure.
- Kleppmann, *DDIA* chapter 11 (flow control).

---
> [!info] Next
> [[Conflict Resolution]] · Back to [[Software Architecture Roadmap]]
