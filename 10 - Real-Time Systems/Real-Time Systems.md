---
title: "Real-Time Systems"
type: concept
stage: "9 - Real-Time Systems"
difficulty: advanced
status: learning
prerequisites:
  - "[[WebSockets]]"
  - "[[HTTP]]"
  - "[[TCP]]"
  - "[[Redis]]"
  - "[[Distributed Systems Fundamentals]]"
related:
  - "[[WebSocket Connections]]"
  - "[[Presence]]"
  - "[[Message Delivery]]"
  - "[[Read Receipts]]"
  - "[[Reconnection]]"
  - "[[Offline Messaging]]"
  - "[[Multi-Device Synchronization]]"
  - "[[Scaling WebSocket Servers]]"
  - "[[Typing Indicators]]"
tags:
  - index
  - stage
  - real-time
---

# Real-Time Systems

> [!abstract] Goal
> Design and build systems where the server pushes state to clients the moment it changes — with correct delivery, presence, reconnection, offline handling, and multi-device sync — and scale the WebSocket layer from one server to many.

**Prerequisite:** [[WebSockets]] (STAGE 2) + [[Distributed Systems Fundamentals]] (STAGE 8). You must already understand the WebSocket handshake, HTTP/TCP, Redis, and distributed-systems basics (consistency, idempotency, pub/sub) before starting this stage.

> [!note] The case study
> The recurring **chat application** is the through-line used to teach *general* real-time and distributed-systems architecture. Every concept here (delivery guarantees, presence, reconnection, offline sync, multi-device consistency, horizontal scaling) applies to live dashboards, collaborative editing, multiplayer games, IoT telemetry, and notification systems — not just chat. Learn the mechanism, not the chat.

## Learning Objectives
- Explain the full WebSocket connection lifecycle and manage it server-side.
- Model presence (online/offline) with heartbeats and TTLs, and keep it consistent.
- Reason about delivery guarantees (at-most / at-least / exactly-once) and implement acks, ordering, and dedupe.
- Model read receipts and their scale implications.
- Design reconnection with exponential backoff + jitter and idempotent resync.
- Store and deliver messages to offline users, including push-notification fallback.
- Synchronize state across many devices with consistent read state and per-device delivery.
- Scale WebSocket servers horizontally with a central broker (Redis pub/sub) and connection state.

## Notes
- [[WebSocket Connections]]
- [[Presence]]
- [[Message Delivery]]
- [[Read Receipts]]
- [[Reconnection]]
- [[Offline Messaging]]
- [[Multi-Device Synchronization]]
- [[Scaling WebSocket Servers]]
- [[Typing Indicators]]

## Labs
- [[LAB — Build a WebSocket Server]] — handshake, framing, heartbeats, connection management.
- [[LAB — Build a Real-Time Chat]] — presence, delivery, acks, read receipts, reconnect, offline.
- [[LAB — Scale a WebSocket Server]] — multiple servers, Redis pub/sub fan-out, sticky sessions.

## Project
- [[Project 4 — Real-Time Application]] — a live dashboard or collaborative surface using these patterns.
- [[Project 5 — Chat Application]] — the full chat case study: presence, delivery, receipts, reconnect, offline, multi-device, scaled.

## Final Assessment
- Given a room with 10k concurrent users across 5 servers, diagram the path of a single message from sender to all recipients, including the broker fan-out and per-device delivery.
- Explain the difference between at-least-once and exactly-once delivery, and how you would implement dedupe for a chat message.
- Design reconnection: what state must be resynced, how you avoid duplicate messages, and how backoff + jitter behave under a mass disconnect.
- Justify your presence design: where state lives, how TTLs work, and how you avoid stale "online" indicators.
- Scale a single WebSocket server to many: what moves to the broker, what stays per-node, and what breaks if you get it wrong.

---
> [!info] Next
> [[Security Fundamentals]] · Back to [[Software Architecture Roadmap]]
