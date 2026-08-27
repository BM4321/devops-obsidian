---
title: "Multi-Device Synchronization"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[Message Delivery]]"
  - "[[Presence]]"
  - "[[Reconnection]]"
  - "[[Conflict Resolution]]"
related:
  - "[[Message Delivery]]"
  - "[[Presence]]"
  - "[[Reconnection]]"
  - "[[Offline Messaging]]"
  - "[[Conflict Resolution]]"
  - "[[Matrix]]"
tags:
  - concept
  - real-time
  - multi-device
  - synchronization
---

# Multi-Device Synchronization

## Definition
**Multi-device synchronization** is the problem of keeping the same user's state consistent across all their devices — phone, laptop, tablet — so that messages, read state, and presence converge, while each device is delivered messages independently and can be offline at different times. It's the intersection of delivery, presence, and conflict resolution applied per-device.

## Why It Exists
A user is not a single connection — they're a **set of devices**, each with its own connection, its own offline periods, and its own read state. The system must:

- **Deliver** each message to every device (per-device delivery).
- **Track** which devices exist (device registration).
- **Keep read state consistent** — reading on the phone should mark read on the laptop.
- **Handle devices offline at different times** — the phone may be offline while the laptop is online.
- **Reconcile conflicts** — two devices editing or reading simultaneously.

This is where real-time systems meet distributed-systems consistency (see [[Conflict Resolution]] and [[Matrix]]).

## Mental Model
Think of a **shared to-do list on a fridge** that everyone in the family syncs:

- Each family member (device) has their own copy.
- When one person checks off an item (reads a message), the change must **propagate** to the others.
- If two people edit at once, you need a rule to **reconcile** (last write wins, or merge).
- The fridge (server) is the **source of truth** that everyone syncs against.

The hard part isn't delivering — it's **convergence**: all devices must end up agreeing on the same state, even after offline edits and conflicts.

## How It Works

### 1. Device registration
Each device registers itself with a unique **device id** and a **push token** (for offline fallback):

```python
# on first launch, the device registers
{"type": "register", "device_id": "phone-abc123", "push_token": "fcm-token..."}
```

The server stores the device list per user. This enables per-device delivery and per-device presence.

### 2. Per-device delivery
A message is delivered to **each device** independently, and each device acks independently:

```mermaid
sequenceDiagram
    participant A as Sender
    participant S as Server
    participant P as Phone
    participant L as Laptop
    A->>S: send message
    S->>P: deliver (phone online)
    S->>L: deliver (laptop online)
    P-->>S: ack
    L-->>S: ack
    Note over S: message delivered to all devices
```

If one device is offline, the message is stored and delivered on that device's reconnect (see [[Offline Messaging]]).

### 3. Consistent read state
Read state must **converge** across devices. If the user reads on the phone, the laptop must also show the message as read. The read watermark (see [[Read Receipts]]) is stored **per user, not per device**, so all devices share it:

```python
# read watermark is per user per conversation
read:conv:42:user -> 100   # shared by all devices
```

When the phone advances the watermark, it's published; the laptop's server pushes the update so the laptop's UI reflects it.

### 4. E2EE implications
With **end-to-end encryption** (see [[Matrix E2EE]]), each device has its own keys. A message encrypted for the phone can't be read by the laptop unless it's encrypted for each device separately. So:

- Messages are **encrypted per device** (each device gets its own ciphertext).
- New devices need a way to get keys (key backup / verification).
- This complicates multi-device delivery — the server can't decrypt, so it must fan out per-device ciphertext.

### 5. Version / vector clocks
To reconcile concurrent changes (e.g. two devices editing, or read state racing), use **version clocks**:

- **Version numbers**: a monotonic counter per resource; last-write-wins.
- **Vector clocks**: a map of `{node: counter}` that captures causality, letting you detect concurrent edits and merge them.

For chat, the **server-assigned sequence number** per room is the ordering authority (see [[Message Delivery]]). For richer sync (edits, state), vector clocks let you detect and merge conflicts (see [[Conflict Resolution]]).

## Code Example

### FastAPI — per-device delivery with a shared read watermark

```python
import redis.asyncio as aioredis
from fastapi import FastAPI, WebSocket

app = FastAPI()
r = aioredis.from_url("redis://localhost:6379")

@app.websocket("/socket")
async def ws_endpoint(ws: WebSocket, user_id: str, device_id: str):
    await ws.accept()
    # register this device as online
    await r.sadd(f"user:{user_id}:online_devices", device_id)
    try:
        while True:
            payload = await ws.receive_json()
            if payload["type"] == "read":
                # read watermark is per USER, shared across devices
                await r.set(f"read:{payload['conv']}:{user_id}", payload["seq"])
                await r.publish(f"conv:{payload['conv']}", json.dumps({
                    "type": "read", "user": user_id, "seq": payload["seq"],
                }))
    finally:
        await r.srem(f"user:{user_id}:online_devices", device_id)
```

### Client (Dart/Flutter) — register device and sync read state

```dart
class SyncClient {
  final String deviceId = 'phone-${DateTime.now().millisecondsSinceEpoch}';

  void register() {
    ws.add(jsonEncode({'type': 'register', 'device_id': deviceId}));
  }

  void markRead(int convId, int seq) {
    // shared watermark — all devices converge on this
    ws.add(jsonEncode({'type': 'read', 'conv': convId, 'seq': seq}));
  }
}
```

## Architecture Example

```mermaid
flowchart LR
    P[Phone] -->|WS| S1[WS server 1]
    L[Laptop] -->|WS| S2[WS server 2]
    T[Tablet] -->|WS| S1
    S1 -->|device registry| R[(Redis)]
    S2 -->|device registry| R
    S1 -->|read watermark| R
    S2 -->|read watermark| R
    R -->|pub/sub sync| S1
    R -->|pub/sub sync| S2
```

- **Device registry** and **read watermark** live in Redis (shared across servers).
- **Pub/sub** propagates read/sync updates to all of the user's devices, wherever they're connected.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Consistency | Eventually consistent | devices converge, not instant |
| Delivery | Per-device | each device acks independently |
| Read state | Shared | per-user watermark, not per-device |
| E2EE | Complex | per-device encryption, key management |
| Conflict handling | Needed | version/vector clocks for concurrent edits |
| Storage | Per-device state | device registry, per-device delivery state |

## Common Mistakes
- **Treating the user as one connection** — must deliver per device.
- **Per-device read state** — read on the phone doesn't sync to the laptop.
- **No device registration** — can't do per-device delivery or push.
- **Ignoring E2EE** — per-device encryption breaks naive fan-out.
- **No conflict resolution** — concurrent edits/reads cause divergence.
- **Not handling devices offline at different times** — each device resyncs independently.

## When To Use
- Any system where a user has multiple devices: chat, collaboration, note-taking, document editing.

## When NOT To Use
- Single-device systems (no sync needed).
- When per-device state isn't meaningful (server-to-server).

## Related Concepts
- [[Message Delivery]] — per-device delivery and acks.
- [[Presence]] — per-device presence feeds device lists.
- [[Reconnection]] — each device reconnects and resyncs independently.
- [[Offline Messaging]] — per-device offline delivery.
- [[Conflict Resolution]] — reconciling concurrent device changes.
- [[Matrix]] — a real protocol built around devices, rooms, and sync.

## Case Study
**Chat application.** Alice is logged in on her phone, laptop, and tablet. A message arrives; the server delivers it to all three devices, each acking independently. The phone is offline, so its copy is stored and delivered on reconnect. Alice reads the message on her phone; the read watermark advances to seq 100 and is published, so her laptop and tablet show it as read. If Alice edits a shared note on two devices at once, a vector clock detects the conflict and merges them (see [[Conflict Resolution]]). With E2EE, the message is encrypted separately for each device, and a new device must verify and receive keys. This is exactly the model [[Matrix]] implements with its device-based sync and E2EE.

## Quiz
<details>
<summary>1. Why must delivery be per-device rather than per-user?</summary>
Because each device has its own connection, its own offline periods, and its own ack. A message delivered to the phone isn't delivered to the laptop. Per-device delivery tracks each device's state independently so every device gets the message.
</details>

<details>
<summary>2. Why is the read watermark stored per user rather than per device?</summary>
So read state converges across devices. If the user reads on the phone, the laptop must also show it as read. A per-user watermark is shared by all devices, so reading on one device propagates to the others.
</details>

<details>
<summary>3. How does end-to-end encryption complicate multi-device delivery?</summary>
With E2EE, each device has its own keys, so a message must be encrypted separately for each device (per-device ciphertext). The server can't decrypt, so it must fan out per-device ciphertext, and new devices need a key-distribution/verification mechanism.
</details>

> [!challenge] Senior Engineer Challenge
> A user has 4 devices. They read a conversation on their phone while simultaneously reading the same conversation on their laptop, and both devices are offline at different times. Design the read-state synchronization so both devices converge to the same watermark without the user seeing messages as "unread" on one device after reading on another. Then extend it: the user edits a shared document on two devices offline, producing conflicting edits. How do vector clocks detect the conflict, and what merge strategy do you choose?

---
> [!info] Next
> [[Scaling WebSocket Servers]] · Back to [[Software Architecture Roadmap]]
