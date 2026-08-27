---
title: "Typing Indicators"
type: concept
stage: "9 - Real-Time Systems"
difficulty: intermediate
status: learning
prerequisites:
  - "[[WebSocket Connections]]"
  - "[[Presence]]"
related:
  - "[[WebSocket Connections]]"
  - "[[Presence]]"
  - "[[Message Delivery]]"
tags:
  - concept
  - real-time
  - ephemeral
---

# Typing Indicators

## Definition
A **typing indicator** is an ephemeral, real-time signal that a user is currently composing a message. It's a transient "is typing..." state that appears and disappears, distinct from durable messages. It's the canonical example of **ephemeral events** — high-frequency, low-value, loss-tolerant data.

## Why It Exists
Typing indicators improve the user experience: they signal that a response is coming and reduce the awkwardness of a silent pause. But they're fundamentally different from messages:

- **Ephemeral**: the state is transient — "is typing" only matters *right now*.
- **High-frequency**: every keystroke could trigger an update.
- **Loss-tolerant**: if a typing update is lost, nobody cares — the next one will arrive.

So typing indicators must be **throttled** (don't send on every keystroke), **TTL-based** (auto-expire if the user stops), and **not over-engineered** (don't persist them, don't guarantee delivery).

## Mental Model
Think of **watching someone type in a shared document**:

- You see "Alice is typing..." appear.
- If Alice pauses, the indicator **disappears after a moment** (TTL).
- You don't need to know *every* keystroke — just that she's actively composing.
- If the indicator flickers or is slightly delayed, it's fine — it's ephemeral.

The indicator is a **lease**, like presence: it appears on activity and expires if activity stops. It's not a durable record.

## How It Works

### 1. Ephemeral events
Typing indicators are **at-most-once** delivery (see [[Message Delivery]]): fire and forget, no ack, no retry, no persistence. If it's lost, the next update covers it.

### 2. Throttling
Don't send on every keystroke. The client **throttles** — send a "typing" event at most every few seconds, or only when the user pauses:

```dart
// Flutter: send a typing event at most every 2 seconds
Timer? _typingTimer;
void onKeystroke() {
  if (_typingTimer == null) {
    ws.add(jsonEncode({'type': 'typing', 'conv': convId}));
    _typingTimer = Timer(const Duration(seconds: 2), () => _typingTimer = null);
  }
}
```

### 3. TTL
The server (or client) sets a TTL on the "is typing" state. If no new typing event arrives within the TTL, the indicator expires:

```python
# server: typing state expires after 5s of no activity
await r.set(f"typing:{conv}:{user}", "1", ex=5)
```

The recipient shows "is typing..." while the state is live, and hides it when it expires.

### 4. When not to over-engineer
Typing indicators are the **poster child for not over-engineering**:
- Don't persist them (they're transient).
- Don't guarantee delivery (at-most-once is fine).
- Don't add acks or retries.
- Don't build complex ordering.
- Don't store history.

The whole feature is a few lines: throttle on the client, TTL on the server, publish to the room.

## Code Example

### FastAPI — publish typing with TTL

```python
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")

@app.websocket("/typing")
async def typing(ws: WebSocket, conv: str, user: str):
    await ws.accept()
    while True:
        payload = await ws.receive_json()
        if payload["type"] == "typing":
            # set a short TTL; expires if the user stops typing
            await r.set(f"typing:{conv}:{user}", "1", ex=5)
            # publish so other participants see it live
            await r.publish(f"conv:{conv}", json.dumps({
                "type": "typing", "user": user,
            }))
```

### Client (Dart/Flutter) — throttle and auto-hide

```dart
// show "is typing" when a typing event arrives
// hide it after 5s if no more typing events arrive
Timer? _hideTimer;
void onTyping(dynamic data) {
  setState(() => typingUser = data['user']);
  _hideTimer?.cancel();
  _hideTimer = Timer(const Duration(seconds: 5), () {
    setState(() => typingUser = null);
  });
}
```

## Architecture Example

```mermaid
flowchart LR
    A[Alice] -->|WS| S1[WS server]
    S1 -->|typing event| R[(Redis pub/sub)]
    R -->|fan-out| S2[Bob's server]
    S2 -->|typing event| B[Bob]
    Note over R: typing state has a 5s TTL
```

- Typing events are **published** (at-most-once) and **fanned out** via Redis.
- The **TTL** bounds the "is typing" state.
- No persistence, no acks, no history.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Very low | a few bytes, throttled |
| Reliability | At-most-once | loss is acceptable |
| Persistence | None | ephemeral by design |
| Complexity | Minimal | throttle + TTL + publish |
| UX value | High | signals responsiveness |
| Over-engineering risk | High | easy to over-build |

## Common Mistakes
- **Sending on every keystroke** — floods the network; throttle.
- **No TTL** — "is typing" never disappears if the user stops.
- **Persisting typing events** — they're ephemeral; don't store them.
- **Adding acks/retries** — at-most-once is fine; don't guarantee delivery.
- **Building ordering/history** — over-engineering a transient signal.
- **Not handling the hide case** — the indicator must auto-hide on TTL expiry.

## When To Use
- Chat and messaging to signal active composition.
- Collaboration tools ("X is editing...").

## When NOT To Use
- When the signal isn't valuable enough to justify the traffic.
- For anything that must be durable or guaranteed — use a real message.

## Related Concepts
- [[WebSocket Connections]] — the transport for ephemeral events.
- [[Presence]] — typing is a finer-grained, ephemeral form of presence.
- [[Message Delivery]] — typing uses at-most-once delivery.

## Case Study
**Chat application.** When Alice starts typing, her client sends a throttled "typing" event (at most every 2s). The server sets a 5s TTL on `typing:conv:alice` and publishes it; Bob's client shows "Alice is typing...". If Alice pauses, no new event arrives, the TTL expires, and Bob's client hides the indicator after 5s. If a typing event is lost, the next one covers it — nobody notices. The feature is a few lines of code and deliberately not over-engineered: no persistence, no acks, no history. The same pattern powers "X is editing..." in collaborative documents.

## Quiz
<details>
<summary>1. Why are typing indicators delivered at-most-once rather than at-least-once?</summary>
Because they're ephemeral and loss-tolerant. If a typing event is lost, the next one arrives and covers it — nobody cares. Adding acks and retries would add cost and complexity for no benefit.
</details>

<details>
<summary>2. Why is throttling necessary, and how does it work?</summary>
Without throttling, every keystroke would send an event, flooding the network. The client sends a "typing" event at most every few seconds (e.g. a timer that resets), so the server gets a steady but bounded stream of updates.
</details>

<details>
<summary>3. What role does the TTL play, and what happens if it's missing?</summary>
The TTL bounds the "is typing" state — if no new event arrives within the TTL, the indicator expires and disappears. Without a TTL, the indicator would stay "typing..." forever after the user stops, because there's no explicit "stopped typing" event.
</details>

> [!challenge] Senior Engineer Challenge
> You're asked to add typing indicators to a chat app with 1M concurrent users. A naive implementation sends a typing event on every keystroke. Design the throttling and TTL strategy so the feature works without flooding Redis or the network. Estimate the event rate at peak, decide the throttle interval and TTL, and explain how you'd handle the case where a user types continuously for 10 minutes. What's the maximum sustained publish rate to Redis, and is it acceptable?

---
> [!info] Next
> [[Security Fundamentals]] · Back to [[Software Architecture Roadmap]]
