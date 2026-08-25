---
title: "Case Study — Slack"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[WebSocket Connections]]"
  - "[[Presence]]"
  - "[[Event-Driven Architecture]]"
  - "[[Ordering]]"
  - "[[Real-Time Systems]]"
tags:
  - case-study
  - messaging
  - realtime
  - collaboration
---

# Case Study — Slack

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Slack's internals.

**Primary pattern it teaches:** **a typed, event-driven realtime gateway over a document/workspace model.** Slack is the best case for "how do you stream thousands of distinct event types to many clients, keep per-channel ordering, and layer presence and threads on top without the event stream collapsing?"

## Known Facts
- Exposes a documented **WebSocket Real Time Messaging (RTM) / newer Socket Mode** API for clients and bots — the client receives **typed events** (message, channel_created, user_presence_change, etc.) — documented in the Slack developer docs.
- Slack is famously a **single large Rails monolith** at its core (documented in engineering posts/talks), scaled by caching and sharding rather than microservices.
- Message ordering and channel-based threading are core product behaviors.
- Uses a mix of MySQL/Postgres, Cassandra/Scylla-like stores, and Redis for caching (from engineering talks and posts).

## Inferred Architecture
> [!note] Inference
> Reconstruction from public engineering talks (e.g., "Scaling Slack's backend"), blog posts, and observable API behavior.

- A **gateway layer** maintains long-lived WebSocket connections, subscribing each client to the set of channels/workspaces it cares about, and **streaming typed events** down the socket.
- A **presence service** aggregates online/away status per user and broadcasts changes — high-churn, heavily rate-limited and batched.
- An **event distribution** tier (pub/sub) fans typed events out to all subscribed connections, with **per-channel ordering** preserved by routing a channel's events to a single worker/partition.
- Threads and replies are modeled as **child events** of a parent message.

## Educational Simplification
> [!note] Simplification
> Model Slack as: **clients hold a WebSocket and subscribe to a set of channels; the server fans typed events to all subscribers via a partitioned pub/sub so each channel's events stay ordered; presence is a separate batched/rate-limited stream; the monolith holds state with heavy caching.** The real system is more distributed, but the typed-event-stream + per-channel ordering model is the transferable idea.

## Problem
Build a team-collaboration tool that:
- **streams many event types** (messages, reactions, presence, typing, thread replies) to every connected client in near-realtime;
- preserves **per-channel ordering** and threading;
- keeps presence **fresh but cheap**;
- stays reliable across thousands of concurrent clients per workspace.

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Event fan-out** | Many event types → many subscribers |
| **Ordering** | Per-channel, not globally total |
| **Latency** | Near-realtime, sub-second |
| **Presence** | Fresh but must be rate-limited |
| **Scale** | Huge concurrent workspaces + clients |
| **Security** | Per-workspace access control |

## Architecture
```mermaid
flowchart LR
    C1[Client] -->|WS subscribe| G[Gateway]
    C2[Client] -->|WS subscribe| G
    C3[Client] -->|WS subscribe| G
    G --> R[Pub/Sub - partitioned by channel]
    R -->|event| G
    R --> W[Event Workers]
    W --> M[(Message/Channel Store)]
    W --> P[Presence Service]
    G --> P
    G --> Mon[Core Monolith + Caches]
    R --> Mon
```
*Simplified.* The gateway streams typed events to subscribers; a partitioned pub/sub keeps per-channel ordering; presence and the core monolith (heavy caching) sit behind.

## Data
- **Workspaces/channels** are the containers; **messages** belong to a channel with a sequence position → per-channel ordering.
- **Threads** are events nested under a parent message.
- **Presence** is ephemeral, high-churn state in fast stores with TTLs, not durable SQL.
- **Access control** (workspace/channel membership) is cached aggressively since it gates every event.

## Communication
- **Typed event stream:** clients receive structured events (`message`, `user_presence_change`, `reaction_added`) over the socket — an [[Event-Driven Architecture]] in the client-server direction.
- **Per-channel ordering via partitioning:** route a channel's events through a single partition/worker so they're delivered in order (see [[Ordering]] and [[Message Queues]]).
- **Presence** broadcast separately and batched to reduce load (see [[Presence]]).
- **Heartbeats + reconnection** to detect dead sockets (see [[Reconnection]]).

## Scaling
- **Horizontal gateways:** scale by adding stateless gateway servers; each holds many sockets.
- **Partitioned pub/sub by channel:** keeps ordering while allowing parallel workers across channels (see [[Sharding]]).
- **Monolith + cache-first:** Slack's documented lesson is that a big monolith scaled with [[Caching]] (write-behind, read-heavy) works — a counterpoint to "microservices by default."
- **Presence batching:** coalesce presence changes into batched updates to avoid storms.

## Reliability
- **Ordered event delivery** via partitioning; acknowledgements + resume tokens prevent loss on reconnect.
- **Durable message store** before ack — messages survive gateway restarts.
- **Retries with [[Idempotency]]** on message IDs to avoid duplicates.
- **Presence tolerated staleness:** presence is eventually-consistent by design; a slightly stale status is acceptable, which is why it can be cheap.

## Security
- **Per-workspace access control** gating which events you can subscribe to.
- **TLS** on the socket; authentication at gateway entry.
- **Rate limiting + abuse prevention** to stop bot spam (see [[Abuse Prevention]]).

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Realtime delivery | Excellent | typed event stream |
| Ordering | Per-channel | partitioned, not global |
| Presence freshness | Good | batched, stale-ok |
| Simplicity | High | monolith + cache-first |
| Flexibility | High | many event types |
| Fan-out cost | Medium | needs pub/sub |

## Lessons
- **Model realtime as a typed event stream**, not ad-hoc messages — it makes client-server contracts explicit and testable.
- **Per-channel ordering via partitioning** gives you most of the ordering you need without global coordination (see [[Ordering]]).
- **Presence is eventually-consistent and cheap** because staleness is acceptable — always ask what level of staleness is tolerable before engineering for more.
- **A monolith + caching can beat microservices at chat scale** — Slack's documented counterexample to default microservices (see [[When Complexity Is Justified]]).
- **Threads are events nested under a parent** — a clean model for "conversations about a conversation."

---
> [!info] Related
> [[Case Studies Index]] · [[Discord Case Study]] · [[WhatsApp Case Study]] · [[GitHub Case Study]]
