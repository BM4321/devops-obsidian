---
title: "Chat System Design"
type: practice
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Real-Time Systems]]"
  - "[[WebSocket Connections]]"
related:
  - "[[Capstone Project]]"
  - "[[Real-Time Systems]]"
  - "[[Scaling WebSocket Servers]]"
  - "[[Message Delivery]]"
  - "[[Message Queues]]"
  - "[[System Design Practice Index]]"
tags:
  - practice
  - system-design
  - realtime
  - chat
---

# Chat System Design — Exercise

> [!exercise] Exercise
> Design a **real-time chat application** — the curriculum's through-line system (see [[Capstone Project]]). Users in rooms exchange messages, see **presence** (who's online), **typing indicators**, and **read receipts**, and can scroll **message history**. Target **10M MAU, 1M concurrent**, with some rooms having thousands of members.

> [!important] Cross-references
> This is the **[[Capstone Project]]** system and the heart of the **[[Real-Time Systems]]** stage. Every decision here echoes notes you've already studied: connection management ([[WebSocket Connections]]), presence ([[Presence]]), delivery/ack ([[Message Delivery]]), read receipts ([[Read Receipts]]), and scaling sockets ([[Scaling WebSocket Servers]]). Use them.

## Scenario

The hardest real-world distributed chat problem: **millions of concurrent persistent connections** plus a **write-heavy message path** plus **ordered delivery** to many recipients at once (a room with 1k members needs every member to get every message, in order, quickly). The dual bottleneck is *connections* and *fan-out*, and they pull the design in different directions.

## Requirements (confirm)

- **Functional:** send/receive messages, room membership, presence, typing, read receipts, history.
- **Scale:** 10M MAU, 1M concurrently connected; 1,000 messages/s avg, 100k/s burst in viral rooms; some rooms >1k members.
- **NFRs:** low latency (message→visible in <100ms-ish), **ordering** per room, at-least-once delivery, presence best-effort, history durable.

> [!hint] Hint
> Distinguish **connection state** (who's online, which socket) from **message state** (the durable history). Connections are *ephemeral* and *shard by the socket server holding them*; messages are *durable* and *ordered*. The classic failure is trying to store messages in the same store as connection state, or trying to do ordered delivery *across* many independent socket servers without a coordinating layer. Re-read [[Scaling WebSocket Servers]] and [[Message Delivery]].

## Expected reasoning

You should: separate the **realtime control plane** (WebSocket connections, presence, typing) from the **durable message plane** (Postgres/DB history) — each scaled independently. Design **message ordering** so that a room's messages are ordered even when delivered via many socket servers (a single writer/orderer per room, or a room-ordered log). Use the DB as durable store; use Redis for presence and for **pub/sub fan-out** so a message from one room reaches all of that room's connected sockets regardless of which server they're on. Handle offline users (they'll read history later via DB). Handle large rooms. Detail the failure of a socket server (users reconnect, presence recomputed).

## Evaluation criteria

- [ ] Separated connection plane (ephemeral, sharded) from message plane (durable, ordered).
- [ ] Explained how a message is **durably stored once and fanned out in order** to many socket servers.
- [ ] Addressed large rooms (how one room's fanout works).
- [ ] Handled presence as best-effort and failure of a socket server gracefully.
- [ ] Estimated QPS, storage, and connection count.
- [ ] Cross-referenced the Capstone and Real-Time notes where relevant.

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** real-time latency + ordering + durability are the hard requirements; presence is best-effort. Large rooms stress fanout.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Concurrent connections | 1M |
> | Socket servers | ~1M / (10–50k sockets each) ≈ 20–100 nodes |
> | Messages/day | 100M (10M users × ~10) |
> | Burst | 100k msg/s in big rooms |
> | History storage | 100M × ~500B/day → grows TBs; durable DB |
>
> **Bottleneck:** the **real-time fan-out** — getting one message to every member's socket, in order, across many servers.
>
> **Two planes:**
> - **Message plane (durable):** a room's messages stored in PostgreSQL, **ordered by a room-sequential id**. The DB is the *source of truth* for history. Retry/durability lives here.
> - **Connection plane (ephemeral):** WebSocket connections sharded across many servers. Redis tracks presence (`present:{room}:{user}`) and holds the mapping of which server holds a user.
> - **Ordered fan-out:** a room can have a single **orderer/sequencer** (e.g., the room's write shard assigns an incrementing sequence). When a message is stored, a **Redis pub/sub** or a room-ordered stream publishes it; **each socket server subscribes** and pushes to the sockets it holds for that room. Ordering is preserved by the room sequence (and by delivery guaranteeing in-order within a room).
>
> **History:** any client can load past messages from DB; **not** all need real-time delivery if offline.
>
> **Failure:** a socket server dies → clients reconnect (see [[Reconnection]]), presence in Redis is updated, in-flight messages are re-sent from the room's durable store by **id** so nothing is lost; ordering is preserved by the id. presence is best-effort (may briefly show offline).
>
> ```mermaid
> flowchart TB
>     A[Client] --> S1[Socket server A]
>     B[Client] --> S2[Socket server B]
>     S1 & S2 --> REDIS[(Redis: presence + pub/sub fanout)]
>     S1 & S2 --> MSG[Room orderer]
>     MSG --> PG[(PostgreSQL history)]
>     MSG -. fan-out event .-> REDIS
>     REDIS --> S1
>     REDIS --> S2
>     S1 & S2 -->|deliver in order| A & B
> ```

<details>
<summary>Why separate the two planes (one-liner)</summary>
Connections are ephemeral, per-socket, and must be **sharded** to hold 1M sockets — that's a state you don't want in a durable DB. Messages must be durable, ordered, and replayable — that's a database. Mixing them couples the hardest parts (million-socket state and ordered durability) into one painful system.
</details>

## Quiz

<details>
<summary>1. Why does fan-out via Redis pub/sub not break ordering across many socket servers?</summary>
Ordering is established by a **single per-room sequence** (the room's orderer assigns an id), and delivery guarantees each message is sent in that id order. Redis pub/sub delivers the *message* to all the room's socket servers, but the *order* isn't Redis's job — it's the room orderer's job. As long as each socket server forwards in sequence-id order (and buffers reconnects/re-sends by id), the client sees order. The sequence id also makes retries idempotent (re-send by id).
</details>

<details>
<summary>2. When a socket server dies, how is a message "lost" then recovered, and why does presence degrade instead of block?</summary>
A message is **never lost** if it was written durably to PostgreSQL (with a room sequence id) before fan-out. When the socket server dies, the client reconnects and the room **re-sends messages by id** from the durable store — so recovery is by id, not by re-running the fanout. Presence is *ephemeral* (Redis) and not tied to durable messages, so a presence glitch (briefly showing offline) is acceptable best-effort; **it does not need to block message delivery.** This is the graceful-degradation design that [[Capstone Project]] requires.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A room has 100,000 members (a live event). Every message must reach all 100k sockets, in order, and a "reading of the room" (who's online) is updated constantly. The naive pub/sub makes **one server** responsible for 100k connections, and ordering within the room is your responsibility. Design the large-room path: how you shard the sockets but keep **one room-ordered sequence**, how you bound fan-out (do all 100k need every message? what if only some are "active"), and what you *degrade* (what gets dropped first under load) while keeping the message durable.

<details>
<summary>Reference reasoning</summary>
Keep a **single room-orderer** that assigns sequence — order is non-negotiable, so it stays in one place (that's the hard part and the thing you *don't* parallelize per room). Fan-out: sockets for the room are spread across servers, and Redis pub/sub to *those servers*; each server pushes to its subset. To bound the fan-out, separate **active listeners** (delivered) from the others — deliver only to actively-connected sockets and **not necessarily to every membership**, so a room of 100k memberships with 5k active doesn't cost 100k pushes per message. Optional: **presence-filtered** delivery. **Degradation ladder**: first drop realtime events (typing, presence) before the message itself; keep the durable message and history; if a server is overwhelmed, it acknowledges and buffers/replays rather than dropping the durable write. The judge: you keep order centralized, shard only the *socket fan-out*, bound work to *active* subscribers, and define a degradation order that preserves the durable message while dropping the most disposable real-time signals.
</details>

## Further Reading
[[Real-Time Systems]] · [[Scaling WebSocket Servers]] · [[Message Delivery]] · [[Message Queues]] · [[Capstone Project]] · [[Presence]]

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
