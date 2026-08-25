---
title: "Case Study — Discord"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[WebSocket Connections]]"
  - "[[Sharding]]"
  - "[[Presence]]"
  - "[[Real-Time Systems]]"
  - "[[Event-Driven Architecture]]"
tags:
  - case-study
  - messaging
  - realtime
  - gaming
---

# Case Study — Discord

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Discord's internals.

**Primary pattern it teaches:** **sharded WebSocket gateways + low-latency voice routing.** Discord is the best real-world case for "how do you keep tens of millions of always-on connections alive, route voice with imperceptible latency, and shard the gateway without breaking per-user state?"

## Known Facts
- Uses a **WebSocket-based Gateway** for the client-server control channel — documented publicly (Discord developer docs describe Gateway, heartbeats, and events).
- **Voice** uses the **Opus codec** and low-latency **UDP** transport (RTP) rather than WebSocket — documented in Discord's dev docs.
- **Sharding of the gateway** is documented: Discord requires large bots to connect to multiple gateway shards, with each shard serving a subset of servers/guilds.
- Runs a huge global fleet; famously scales to peak gaming events.
- Uses a mix of Cassandra/Scylla-like and Redis-like stores (from engineering talks), Go/Elixir/Rust for services.

## Inferred Architecture
> [!note] Inference
> Reconstruction from public docs, engineering talks (FOSDEM, Discord blog), and observable behavior.

- A **gateway cluster** holds long-lived WebSocket connections, sharded by guild/server so that all members of a guild connect to the same shard — enabling in-shard fan-out.
- **Voice regions** run separate low-latency voice servers; clients are routed to the nearest region for minimum RTT.
- Presence/status events are **fanned out within a guild**, making guild locality the key shard key.
- The control plane (WebSocket) and media plane (UDP voice) are **separate transports** with different guarantees.

## Educational Simplification
> [!note] Simplification
> Model Discord as: **a WebSocket gateway sharded by server/guild so members of a guild share a shard (local fan-out); a separate UDP voice plane routed to the nearest region; and a stateless event relay in between.** The real system has far more microservices, but gateway-sharding + split control/media plane is the transferable shape.

## Problem
Build a realtime communication platform (text + voice) that:
- keeps **millions of long-lived connections** open simultaneously;
- delivers messages to a **server's members** within milliseconds;
- carries **real-time voice** with perceptually zero latency and high quality;
- scales on **predictable spikes** (a game launch, a live event).

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Concurrency** | Millions of persistent sockets |
| **Latency** | Voice < ~100ms end-to-end |
| **Fan-out locality** | Events mostly scoped to a guild |
| **Availability** | 99.9%+; game-time spikes |
| **Ordering** | Per-guild channel ordering |
| **Security** | TLS for control; perms per server |

## Architecture
```mermaid
flowchart LR
    U1[User] -->|WS Gateway| S1[Gateway Shard A]
    U2[User] -->|WS Gateway| S2[Gateway Shard B]
    S1 --> E[Event Relay / Fan-out]
    S2 --> E
    E --> R[Presence & Member State]
    E --> M[Message Store]
    V1[User Voice] -->|UDP/RTP Opus| VR[Voice Server - Region]
    V2[User Voice] -->|UDP/RTP Opus| VR
    S1 --> VR
```
*Simplified.* Guilds map to gateway shards so fan-out stays local; voice rides a separate low-latency UDP plane routed by region.

## Data
- **Guild/server membership** is the core shard key — all of a guild's state and fan-out stay together (see [[Sharding]]).
- **Messages** need per-channel ordering; stored in horizontally sharded stores (Cassandra/Scylla-class) with a sequence key.
- **Presence** (online/status/activity) is high-churn, low-durability state, kept in fast in-memory/[[Redis]]-like stores with TTLs — see [[Presence]].
- **Membership + permissions** are cached heavily because they gate every action.

## Communication
- **Control plane:** persistent WebSocket with **heartbeats** to detect dead connections (see [[WebSocket Connections]] and [[Reconnection]]); the server pushes events (message, presence, typing).
- **Media plane:** separate UDP/RTP voice using Opus, routed to the nearest voice region to minimize RTT — decoupled from the WebSocket so a slow text channel never degrades voice.
- **Fan-out is guild-local:** events are published to everyone subscribed to that guild, so a [[Pub-Sub]] per guild works well.

## Scaling
- **Shard the gateway by guild:** members of one guild land on the same shard → fan-out is local and cheap; add shards to add capacity.
- **Stateless event relay:** after the shard, relays are stateless and horizontally scalable.
- **Regional voice:** independent voice clusters per region; clients pinned to the best region.
- **Presence throttling:** rate-limit presence updates so they don't become O(members²) storms.

## Reliability
- **Heartbeat + reconnection** detect and recover dead sockets; clients resubscribe with resume tokens (see [[Reconnection]]).
- **Message durability:** messages persisted before ack; per-channel ordering preserved via sequence numbers.
- **Redundant voice:** voice packets are loss-tolerant (Opus handles jitter/packet loss) rather than retried — a deliberate reliability choice for realtime media.

## Security
- **TLS** on the control plane; per-guild **permissions** gate actions.
- **Voice** is encrypted; media and control are separate trust domains.
- **Rate limiting and abuse prevention** to stop spam/bots (see [[Abuse Prevention]]).
- **Bot/scaling attacks:** because bots keep sockets open, gateway sharding also isolates blast radius of a single bot.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Realtime latency | Excellent | WS + regional UDP voice |
| Scalability | Excellent | sharded gateway + stateless relay |
| Voice quality | Excellent | dedicated UDP plane |
| Control complexity | High | two planes, many services |
| Ordering scope | Per-channel | not globally total |
| Presence cost | High | needs throttling |

## Lessons
- **Separate the control plane from the media plane:** text/events over a reliable WebSocket, voice over a loss-tolerant low-latency UDP channel — different transports for different guarantees.
- **Choose a shard key that matches fan-out:** Discord shards by guild so most events stay within one node; pick the key that makes your hot path local (see [[Sharding]]).
- **Presence is a scaling trap** that must be throttled — it's O(n²) if unchecked.
- **Heartbeats and resume tokens** are the backbone of reliable long-lived connections.
- **Design for spiky, bursty load** (game launches): shard horizontally, keep relays stateless.

---
> [!info] Related
> [[Case Studies Index]] · [[Slack Case Study]] · [[WhatsApp Case Study]] · [[Cloudflare Case Study]]
