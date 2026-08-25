---
title: "Challenge — 10,000 Concurrent WebSocket Connections"
type: challenge
stage: "23 - Interview & Architecture Questions"
status: pending
related:
  - "[[Architecture Challenges Index]]"
  - "[[Scaling WebSocket Servers]]"
  - "[[Presence]]"
  - "[[Message Delivery]]"
tags:
  - challenge
  - real-time
  - websocket
  - scaling
---

# Challenge — 10,000 Concurrent WebSocket Connections

> [!challenge] Scenario
> You are asked to design the real-time layer of a chat application that must support **10,000 concurrent WebSocket connections** on a single logical system. Messages must reach recipients with **sub-second latency**, presence must be accurate, and a message sent to a room must **fan out** to every member. The system will eventually run on **multiple servers**. Design it.

## Requirements
- Hold 10,000 concurrent connections with sub-second message delivery.
- Accurate **presence** (online/offline/away) per user.
- **Fan-out**: one message to a room reaches all members.
- Must scale from one server to **multiple servers** without redesign.
- Handle reconnects and dropped connections gracefully.

## Constraints
- You cannot assume a single process holds all connections forever.
- Presence must be shared across servers, not just local to one.
- Fan-out must not require the sender to know every recipient's server.
- Budget and ops simplicity matter — justify every component.

## Hints
- A single server can hold ~10k connections, but the *state* (who is connected, where) must be shared.
- Think about a **connection registry** that maps user → server, and a **pub/sub** layer for fan-out.
- Redis is the natural fit for both — but what happens if it's the single point of failure?
- Load balancing WebSockets is not like HTTP: a connection is sticky to one server.

## Expected Reasoning
The chain of thought a senior engineer walks through:
1. **Clarify** — "10k concurrent" is the peak; ask about message rate, room sizes, and latency budget. Sub-second is the hard requirement; presence accuracy is a soft one.
2. **Estimate** — 10k connections ≈ 10k open sockets. Each idle socket is cheap (a few KB), but each active message fan-out is the real cost. A room of 100 members = 100 deliveries per message.
3. **Identify the bottleneck** — the *connection state* and *fan-out routing*. A single server can hold the sockets, but it cannot know where every recipient lives once you have multiple servers.
4. **Design around it** — a **connection registry** (user → server) in Redis for presence and routing; a **pub/sub** channel per room so any server can publish and all servers holding members receive it. Load balancer uses **sticky sessions** so a connection stays on one server.
5. **Evaluate tradeoffs** — Redis pub/sub is fast but not durable (messages lost if a subscriber is down); presence is eventually consistent; sticky sessions reduce rebalancing but can skew load.
6. **Discuss failure** — if Redis dies, presence and cross-server fan-out break; degrade to single-server delivery and reconnect clients. If a server dies, its connections drop and must re-register.

## Evaluation Criteria
A good answer:
- [ ] Names assumptions explicitly (message rate, room size, latency budget)
- [ ] Estimates before designing (connections vs. fan-out cost)
- [ ] Identifies the single bottleneck (shared connection state / routing)
- [ ] Justifies each component (registry, pub/sub, sticky LB)
- [ ] Discusses failure + graceful degradation (Redis down, server down)
- [ ] Quantifies tradeoffs (durability vs. latency, sticky vs. balanced)

> [!note] Reference Solution
> <details><summary>Reference solution (attempt first)</summary>
>
> **One valid answer among many.** The core insight: sockets are cheap, *routing state* is the hard part.
>
> **Components:**
> - **WebSocket servers** (a pool behind a load balancer). Each holds its connections in memory. The load balancer uses **sticky sessions** (by user ID) so a user's connection stays on one server.
> - **Connection registry** in Redis: `user → server` (and `server → users`). Written on connect, removed on disconnect. This is the source of truth for presence and routing.
> - **Pub/sub** in Redis: one channel per room. When a server receives a message for a room, it publishes to the room channel. Every server subscribed to that channel receives it and delivers to the members it holds locally.
> - **Presence** derived from the registry: a user is "online" if their ID is in the registry.
>
> **Flow:** Alice sends a message → her server publishes to `room:123` → all servers subscribed to `room:123` get it → each delivers to the members it holds. No server needs to know every recipient's location; the pub/sub layer handles routing.
>
> **Scaling:** add more WebSocket servers behind the LB; they subscribe to the same Redis channels. The registry and pub/sub are the shared state that makes multi-server work.
>
> **Failure modes:** if Redis dies, cross-server fan-out and presence break. Degrade to single-server delivery (only members on the same server get the message) and mark presence unknown; clients reconnect and re-register when Redis returns. If a server dies, its connections drop; clients reconnect through the LB and re-register.
>
> **Tradeoffs:** Redis pub/sub is fast but not durable — a server that is briefly down misses messages (see [[Message Delivery]] for the durable path). Presence is eventually consistent. Sticky sessions reduce rebalancing but can skew load; a consistent-hash LB mitigates this.
>
> See [[Scaling WebSocket Servers]] for the full treatment.
> </details>

---
> [!info] Related
> [[Architecture Challenges Index]] · [[Scaling WebSocket Servers]] · [[Presence]] · [[Message Delivery]]
