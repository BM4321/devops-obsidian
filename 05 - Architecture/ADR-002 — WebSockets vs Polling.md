---
title: "ADR-002 — WebSockets vs Polling"
type: architecture-decision-record
status: accepted
date: 2026-01-01
related:
  - "[[ADR Index]]"
tags:
  - adr
---

# ADR-002 — WebSockets vs HTTP Polling for Real-Time Delivery

## Context
The chat app must deliver messages to connected clients with low latency. Options: HTTP long-polling, HTTP Server-Sent Events (SSE), or WebSockets. Requirement: bidirectional, low-latency, near-real-time messaging with presence and typing indicators. Stack: Python/FastAPI backend, Flutter client. Expected to support thousands of concurrent connections.

## Decision
Use **WebSockets** for real-time, bidirectional, low-latency messaging (delivery, presence, typing). Keep REST for the request/response surface (history, auth, profile).

## Alternatives Considered
- **Long-polling:** the client holds an HTTP request until data arrives. Simpler, works everywhere, but high overhead, half-duplex, connection churn, and poor for high-frequency updates.
- **SSE:** server→client only (unidirectional), no client→server push, so it can't carry typing/send over the same channel without pairing with REST.

## Reasoning
- WebSockets give true bidirectional, low-latency, full-duplex communication on one connection — matches chat's needs (see [[Real-Time Systems]]).
- FastAPI + Flutter both have solid WebSocket support; the curriculum already teaches [[WebSockets]].
- Cost to operate at this scale is acceptable and well-understood (see [[Scaling WebSocket Servers]]).

## Tradeoffs
- **Gained:** low latency, bidirectional push, single persistent connection.
- **Given up:** simplicity of plain HTTP; stateful connections complicate scaling (needs sticky routes / a pub/sub broker).
- **Accepted:** connection lifecycle complexity (reconnects, heartbeats, presence) — mitigated in [[Reconnection]] and [[Presence]].

## Consequences
- Need a connection registry and Redis Pub/Sub to fan out across servers ([[Scaling WebSocket Servers]]).
- Clients need reconnect + resync logic ([[Reconnection]], [[Offline Messaging]]).
- REST remains for non-realtime operations.

## Status
**Accepted** — 2026-01-01.

---
> [!info] Related
> [[WebSockets]] · [[Real-Time Systems]] · [[Scaling WebSocket Servers]] · [[ADR Index]]
