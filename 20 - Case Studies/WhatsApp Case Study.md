---
title: "Case Study — WhatsApp"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[Encryption]]"
  - "[[Presence]]"
  - "[[WebSocket Connections]]"
  - "[[Message Queues]]"
  - "[[Idempotency]]"
tags:
  - case-study
  - messaging
  - realtime
  - encryption
---

# Case Study — WhatsApp

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Meta's internals.

**Primary pattern it teaches:** end-to-end encryption **plus** presence **plus** global message fan-out. WhatsApp is the archetype for "how does a chat app reliably deliver billions of messages a day to phones that are offline half the time, without anyone in between being able to read them?"

## Known Facts
- Uses the **Signal Protocol** for end-to-end encryption (per-message keys, double ratchet) — publicly documented and adopted from the Signal project.
- Message delivery is **push-based**: WhatsApp can't open a connection to a phone, so it uses OS-level **push notifications** (APNs/FCM) to wake the phone, then a secure channel is established.
- Runs on a **custom Erlang-based server** (inherited from Jan Koum's early days; documented in talks/interviews) that handles very high connection counts per server.
- Reports **billions of users** and huge message volumes; uses an in-house custom protocol, not standard XMPP.
- **Web/Desktop** clients work by pairing to the phone, not as independent accounts.

## Inferred Architecture
> [!note] Inference
> The following is a *reasonable* reconstruction from public talks, papers, and observable behavior — not official documentation.

- A **fan-out / store-and-forward** model: when you send a message, the server relays it to each recipient's registered endpoint rather than each recipient polling.
- Servers keep **long-lived connections** per device and do most delivery over the connection, falling back to **push notifications** when the phone is offline/battery-optimized.
- **Presence** (last seen / online) is tracked per user and broadcast to contacts with some granularity/rate-limiting (documented behavior: presence is delayed/throttled for privacy).
- Multi-device requires an E2EE **session per device**, which is why the phone remains the master.

## Educational Simplification
> [!note] Simplification
> For teaching, model WhatsApp as: **clients connect to a server cluster over a long-lived TLS socket; the server fans each message out to the recipients' connections; when a recipient is offline the server stores it and pushes a wake-up notification; all payloads are end-to-end encrypted so the server only sees ciphertext + routing metadata.**

The real system is far more complex (multi-region sharding, offline queues, delivery receipts, media upload, multi-device sessions) — but the core loop above is the transferable shape.

## Problem
Build a global chat product that:
- delivers messages **within a second** to a phone that may be asleep, offline, or on a poor connection;
- keeps **millions of concurrent users** connected per region;
- keeps **conversation content private** from the operator and any intermediary.

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Scale** | Billions of users; huge peak concurrency (New Year's Eve spikes) |
| **Latency** | Sub-second perceived delivery; chatty presence updates |
| **Consistency** | Strong per-conversation ordering; no lost messages |
| **Security** | E2EE — server cannot read content |
| **Availability** | Must work despite phones offline/poor networks |
| **Cost** | Connection/bandwidth heavy; needs per-user economics |

## Architecture
```mermaid
flowchart LR
    A[Device A] -->|TLS long-lived socket| G[Gateway Server]
    B[Device B] -->|TLS long-lived socket| G
    G --> P[Presence Service]
    G --> M[Message Router / Fan-out]
    M --> Q[(Offline Message Queue)]
    M --> N[Push Notifier]
    N -->|APNs/FCM wake-up| B
    Q --> B
    G --> E[E2EE Key Store]
    A -->|ciphertext only| G
```
*Simplified.* Clients hold long-lived sockets; the server fans out ciphertext to recipients; offline messages queue then deliver on reconnect or via push wake-up. The server stores only encrypted blobs.

## Data
- **Messages** are encrypted blobs with routing metadata (sender, recipients, conversation id, timestamp, per-device encrypted keys).
- **Conversations/threads** need stable ordering — modeled as an ordered sequence per thread.
- **Presence** is high-churn, low-durability: "online/offline/last-seen" state that can live in memory/[[Redis]]-like stores with TTLs, not a durable relational schema.
- **Media** (photos/video) is often a content-addressed reference + encrypted blob, separate from the chat flow.

## Communication
- **Client ↔ Server:** a persistent, long-lived TLS connection (custom protocol, WebSocket-like in concept) — see [[WebSocket Connections]].
- **Server ↔ Client when offline:** push notifications wake the device; the app reconnects and pulls pending messages.
- **Server ↔ Server:** fan-out through a message router; delivery receipts flow back. Retries rely on **idempotent** message IDs — see [[Idempotency]].

## Scaling
- **Stateless gateways + sticky connections:** a fleet of gateway servers holds connections; you scale by adding gateway servers and sharding connections across them.
- **Fan-out is the cost:** one message to a large group multiplies into many deliveries — offload via [[Message Queues]]/[[Pub-Sub]] and delivery workers.
- **Geographic sharding:** users served by their nearest region; [[Sharding]] by user/region.
- **Presence rate-limiting:** cap presence broadcasts to avoid O(contacts) storms.

## Reliability
- **Store-and-forward:** if a recipient is offline, the message is queued, not dropped — guarantees no loss at the cost of delivery latency.
- **Reconnect with resume:** devices resume delivery where they left off using sequence/watermark (see [[Reconnection]] and [[Message Delivery]]).
- **Delivery receipts:** ack flows ensure messages aren't silently lost; retries need [[Idempotency]] to avoid duplicates.
- **Redundant push:** if the socket is dead, push is the fallback delivery path.

## Security
- **E2EE at the core:** server only sees ciphertext + metadata — see [[Encryption]]. Even if the server is compromised, content stays secret.
- **Key exchange** per device/pair; forward secrecy via ratcheting (Signal Protocol).
- **Metadata remains exposed:** who talks to whom, when, how often — a real privacy limitation worth teaching (contrast [[Signal Case Study]] which minimizes it further).
- **Push infrastructure is a trust boundary:** OS push vendors are technically able to see notification metadata.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Privacy | High | E2EE, but metadata leaks |
| Latency | Good | push + socket |
| Reliability | Good | store-and-forward |
| Multi-device | Complex | E2EE per-device sessions |
| Server trust | Minimal | server can't read content |
| Group scale | Costly | fan-out multiplies |

## Lessons
- **Design delivery for "mostly offline" devices:** assume the client can't be polled — push + store-and-forward is the pattern, not synchronous request/response.
- **Encryption changes the server's role:** once payloads are E2EE, the server becomes a ciphertext router; you must still reason hard about **metadata**.
- **Presence is a scaling trap:** high-churn status needs rate-limiting and cheap stores, not a relational DB per update.
- **Retries without [[Idempotency]] duplicate money/messages:** give every message a stable ID and make delivery idempotent.
- **Separate the chat plane from the media plane:** media is stored/referenced separately to keep the message flow light.

---
> [!info] Related
> [[Case Studies Index]] · [[Signal Case Study]] · [[Telegram Case Study]] · [[Discord Case Study]]
