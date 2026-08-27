---
title: "Read Receipts"
type: concept
stage: "9 - Real-Time Systems"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Message Delivery]]"
  - "[[WebSocket Connections]]"
related:
  - "[[Message Delivery]]"
  - "[[Multi-Device Synchronization]]"
  - "[[Reconnection]]"
  - "[[Offline Messaging]]"
tags:
  - concept
  - real-time
  - read-receipts
---

# Read Receipts

## Definition
A **read receipt** is a signal that a recipient has **seen** a message, distinct from merely having received it. It answers "did they actually read it?" and is modeled as a per-message, per-user (or per-device) state that the system tracks and propagates to other participants.

## Why It Exists
Delivery tells you a message *arrived*; read receipts tell you a message was *seen*. This matters for:

- **User experience**: "Delivered" vs "Read" (the double-checkmark problem).
- **Social pressure / expectations**: knowing someone saw your message.
- **Business logic**: support tickets, SLA responses, "seen by" in collaboration.

Read receipts are a **higher-level, user-facing** concept layered on top of the delivery/ack machinery. They're also a **privacy** decision — many apps let users disable them.

## Mental Model
Think of **delivery vs. reading a letter**:

- **Delivered** = the courier dropped the letter in your mailbox (the ack).
- **Read** = you actually opened and read it (the read receipt).

The mailbox (delivery) and the act of reading are different events. A read receipt is the system knowing you opened the envelope. In chat, "delivered" is the ack; "read" is a separate, later event that flips the message's state.

## How It Works

### What to model
A read receipt is state on a message: `{message_id, user_id, read_at}`. The question is **granularity**:

- **Per-message, per-user**: each user has a read state for each message. Most precise, most storage.
- **Per-conversation watermark**: "user X has read up to message seq N" — a single number per user per conversation. Much cheaper, and sufficient for most chat UIs (it implies all messages ≤ N are read).

The **watermark** model is the common choice: store `last_read_seq` per user per conversation, and derive per-message read state from it.

### The scale of updates
Read receipts are **high-frequency, low-value** events. Every time a user scrolls, the read watermark advances. If you broadcast every read update to every participant, you flood the system. So:

- **Throttle / batch**: send read updates at most every few seconds, or when the user pauses.
- **Aggregate**: "Alice read up to message 42" is one update, not 42 updates.
- **Don't persist every micro-update**: persist the watermark, not each scroll position.

### Persistence vs ephemeral
- **Ephemeral**: read state is derived from the current watermark and can be recomputed. Good for live "is typing / has read" indicators.
- **Persistent**: the watermark is stored (Redis/DB) so it survives reconnect and is consistent across devices. Needed for "read" to be meaningful after the fact.

The watermark is **persistent**; the live "just read" notification is **ephemeral** (published, not stored per-event).

### Ordering with messages
Read receipts must be **ordered relative to messages**. A read receipt for message 42 implies messages 1–42 are read. So the receipt is tied to the **message sequence number**, not a timestamp. This keeps it consistent with the message ordering (see [[Message Delivery]]).

```mermaid
sequenceDiagram
    participant A as Alice
    participant S as Server
    participant B as Bob
    A->>S: send msg (seq 42)
    S->>B: deliver msg 42
    B-->>S: ack (delivered)
    B->>S: read watermark = 42
    S->>A: "Bob read up to 42"
    Note over A: Alice sees "Read"
```

## Code Example

### FastAPI — store and publish a read watermark

```python
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")

def read_key(conv: str, user: str) -> str:
    return f"read:{conv}:{user}"

@app.websocket("/read")
async def read_receipt(ws: WebSocket, conv: str, user: str):
    await ws.accept()
    while True:
        payload = await ws.receive_json()
        if payload["type"] == "read":
            seq = payload["seq"]
            # persist the watermark
            await r.set(read_key(conv, user), seq)
            # publish so other participants get a live update
            await r.publish(f"conv:{conv}", json.dumps({
                "type": "read", "user": user, "seq": seq,
            }))
```

### Client — throttle read updates

```dart
// Flutter: only send a read update when the user pauses, not on every scroll
Timer? _readTimer;
void onScroll(int visibleSeq) {
  _readTimer?.cancel();
  _readTimer = Timer(const Duration(milliseconds: 800), () {
    ws.send(jsonEncode({'type': 'read', 'seq': visibleSeq}));
  });
}
```

## Architecture Example

```mermaid
flowchart LR
    A[Alice] -->|WS| S1[WS server]
    B[Bob] -->|WS| S2[WS server]
    S1 -->|read watermark| R[(Redis)]
    S2 -->|read watermark| R
    S1 -->|publish read| R
    S2 -->|publish read| R
    R -->|fan-out read update| S1
    R -->|fan-out read update| S2
```

- The **watermark** lives in Redis (shared, persistent).
- Read updates are **published** so all participants' servers push live updates.
- Per-message read state is **derived** from the watermark.

## Tradeoffs
| Criterion | Per-message | Watermark |
|-----------|-------------|-----------|
| Precision | Exact per message | Approximate (implies ≤ N read) |
| Storage | High (per msg × per user) | Low (one number per user per conv) |
| Update cost | High (every read) | Low (only when watermark advances) |
| Complexity | Higher | Lower |
| Use case | Precise "seen by" | Most chat UIs |

## Common Mistakes
- **Broadcasting every read update** — floods the system; throttle and batch.
- **Persisting every micro-update** — store the watermark, not each scroll.
- **Tying read to timestamp instead of sequence** — breaks ordering with messages.
- **Ignoring privacy** — read receipts are a privacy feature; allow disabling.
- **Not handling multi-device** — a read on one device should sync to others (see [[Multi-Device Synchronization]]).
- **Confusing delivered with read** — they're different events with different semantics.

## When To Use
- Chat and messaging where "seen" matters.
- Collaboration tools ("seen by", "last viewed").
- Support/SLA systems where response visibility matters.

## When NOT To Use
- When privacy is paramount and users expect no read tracking.
- For ephemeral, high-frequency events where read state is meaningless (typing indicators).
- When the cost of tracking per-message read state isn't justified — use a watermark.

## Related Concepts
- [[Message Delivery]] — read receipts build on delivery acks.
- [[Multi-Device Synchronization]] — read state must sync across a user's devices.
- [[Reconnection]] — read watermarks must be resynced on reconnect.
- [[Offline Messaging]] — read state for messages delivered while offline.

## Case Study
**Chat application.** Bob receives Alice's message (seq 42) and the server acks it as "delivered." When Bob opens the conversation, his client sends a read watermark update `{seq: 42}`. The server persists it in Redis and publishes it; Alice's client shows "Read" under her message. If Bob scrolls to message 50, the watermark advances to 50 and Alice sees "Read" move. Bob's read state is stored per conversation, so when he reconnects on another device, the watermark resyncs and he doesn't re-read old messages. The same pattern powers "seen by" in collaboration tools and "last viewed" in document editors.

## Quiz
<details>
<summary>1. What's the difference between a delivery ack and a read receipt?</summary>
A delivery ack confirms a message *arrived* at the recipient's device. A read receipt confirms the recipient *saw* it — a separate, later event. "Delivered" is the ack; "Read" is the read receipt.
</details>

<details>
<summary>2. Why is a per-conversation watermark usually better than per-message read state?</summary>
A watermark stores one number per user per conversation ("read up to seq N"), which implies all messages ≤ N are read. It's far cheaper in storage and updates than tracking read state per message per user, and it's sufficient for most chat UIs.
</details>

<details>
<summary>3. Why must read receipts be tied to the message sequence number rather than a timestamp?</summary>
Because a read receipt for message 42 implies messages 1–42 are read. Tying it to the sequence number keeps it consistent with message ordering, so the "read" state advances correctly with the message stream rather than drifting with wall-clock time.
</details>

> [!challenge] Senior Engineer Challenge
> A user has 5,000 unread messages across 3 devices. They open the app on their phone and scroll to the bottom, reading all 5,000. Design the read-receipt update so that (a) you don't send 5,000 read events, (b) the other participants see "read" update promptly, (c) the phone, laptop, and tablet all converge to the same read state, and (d) you don't overload Redis with writes. What's the watermark update strategy, and how do you handle the case where the user reads on two devices simultaneously?

---
> [!info] Next
> [[Reconnection]] · Back to [[Software Architecture Roadmap]]
