---
title: "Challenge — Users Lose Connectivity for 30 Minutes"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Offline Messaging]]"
  - "[[Reconnection]]"
  - "[[Message Delivery]]"
tags:
  - challenge
  - offline
  - sync
  - push
---

# Challenge — Users Lose Connectivity for 30 Minutes

> [!challenge] Scenario
> A user's phone loses connectivity for **30 minutes** (subway, airplane, dead zone). When they reconnect, they expect every message sent during that window to appear, in order, with no loss and no duplicates. Design the **offline handling, queue, sync, and push** that makes this work.

## Requirements
- No message sent during the offline window is lost.
- Messages appear in the correct order on reconnect.
- The user is notified (push) when new messages arrive, even while offline.
- The client and server must agree on what has been delivered.

## Constraints
- The connection is gone for 30 minutes — you cannot rely on the live socket.
- The client may be killed by the OS; state must survive on disk.
- You must handle the case where the user sends messages *while* offline too.
- No duplicates on reconnect.

## Hints
- The server must **persist** undelivered messages, not just hold them in memory.
- Use a **sync cursor / watermark** so the client asks for "everything after X" on reconnect.
- The client needs an **outbox** for messages composed while offline, with idempotency keys.
- **Push** (APNs/FCM) is the wake-up signal; the actual sync happens over the socket.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — how long is "offline"? 30 minutes is long enough that in-memory buffers are unsafe; you need durable storage.
2. **Estimate** — how many messages could arrive in 30 min for a busy user; how big is the sync payload.
3. **Identify the bottleneck** — the *delivery guarantee*: the server must know what the client has, and the client must know what the server has.
4. **Design around it** — a durable per-user **inbox** with a monotonic sequence; a **sync cursor** for incremental pull; a client **outbox** with idempotency keys; **push** to wake the client.
5. **Evaluate tradeoffs** — pull-based sync (simple, cursor) vs. push-based (low latency, complex); storing per-user inboxes amplifies writes.
6. **Discuss failure** — client killed mid-sync, cursor drift, duplicate push; make sync idempotent and resumable.

## Evaluation Criteria
A good answer:
- [ ] Names assumptions explicitly (offline duration, message volume)
- [ ] Distinguishes server-side persistence from in-memory buffering
- [ ] Uses a sync cursor / watermark for incremental pull
- [ ] Handles the client outbox (offline sends) with idempotency
- [ ] Explains the role of push vs. the actual sync
- [ ] Discusses failure (killed client, cursor drift, duplicates)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The core idea: the server persists everything, and the client pulls by a cursor — so the 30-minute gap is just a large incremental sync.
>
> **Server side:**
> - Every message gets a **monotonic sequence number** per user (or per room). The server stores messages durably (PostgreSQL) and keeps a per-user **inbox** of undelivered messages.
> - The client tracks a **sync cursor** — "I have everything up to seq N." On reconnect it asks for "everything after N."
>
> **Client side:**
> - An **outbox** (SQLite) holds messages composed while offline, each with an **idempotency key**. On reconnect, the client sends them; the server dedupes by key so a retry doesn't duplicate.
> - The client applies the sync cursor to its local store, so history is consistent.
>
> **Push:** APNs/FCM wakes the app when new messages arrive, but the *actual* delivery happens over the socket on reconnect. Push is the signal, not the transport.
>
> **Ordering:** the sequence number is the ordering authority; the client appends in seq order, so nothing is out of order.
>
> **Failure modes:** if the client is killed mid-sync, it resumes from its last persisted cursor (idempotent, resumable). If a push is lost, the client still syncs on next open. Cursor drift is prevented by making the cursor the single source of truth.
>
> **Tradeoffs:** per-user inboxes amplify writes (every message is written once per recipient), but make reads trivial and sync simple. Pull-based sync is simpler and more robust than trying to push every message live.
>
> See [[Offline Messaging]] and [[Reconnection]] for the full treatment.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Offline Messaging]] · [[Reconnection]] · [[Message Delivery]]
