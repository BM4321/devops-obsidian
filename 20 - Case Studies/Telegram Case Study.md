---
title: "Case Study — Telegram"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[Encryption]]"
  - "[[Multi-Device Synchronization]]"
  - "[[Real-Time Systems]]"
  - "[[Consistency Models]]"
  - "[[Message Queues]]"
tags:
  - case-study
  - messaging
  - realtime
  - encryption
---

# Case Study — Telegram

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Telegram's internals.

**Primary pattern it teaches:** **cloud-synchronized multi-device messaging with server-side trust.** Telegram is the best contrast case for end-to-end encryption: it deliberately favors convenience and multi-device sync by trusting its servers with messages, while offering an optional E2EE "Secret Chat" mode. That single product decision teaches the whole E2EE-vs-convenience tradeoff.

## Known Facts
- **Cloud chats** are stored on Telegram's servers and synchronized across all devices; only **Secret Chats** use E2EE (Signal Protocol–inspired) and are limited to the two participating devices.
- Built with a **custom protocol (MTProto)**, designed in-house — publicly documented.
- Servers are **custom, lightweight** (reported in interviews) designed to handle high connection counts; Telegram cites relatively small server footprints vs. user count.
- Supports huge **broadcast channels** and large groups (hundreds of thousands of members) — a documented product feature.
- Runs **client-side encryption for secret chats** and server-side storage for cloud chats.

## Inferred Architecture
> [!note] Inference
> Reasonable reconstruction from public docs, interviews, and observable behavior.

- A **cloud-first message store**: cloud chats live in a durable server-side store and are replayed on any device that signs in, which implies a **server-side authoritative log per chat** that devices sync against (like an append-only sequence).
- **Multi-device sync** via each device pulling from that authoritative log with a cursor/watermark — see [[Multi-Device Synchronization]].
- Secret chats bypass the log: key material and plaintext live only on the two devices, and the server relays ciphertext without the durable plaintext.
- Message ordering is enforced server-side per chat; the client reorders and dedups.

## Educational Simplification
> [!note] Simplification
> Model Telegram as: **every cloud chat is an append-only, server-authoritative log. All your devices sync against that log using a per-device cursor. Secret chats are a separate, device-only E2EE channel that never enters the durable log.** The real system has far more nuance (sync gaps, media storage, proxy layers), but the cloud-log model captures the transferable idea.

## Problem
Build a messaging product that:
- gives you the **same conversation on every device at once**, instantly and consistently;
- supports **very large groups and broadcast channels** at scale;
- offers **E2EE** as an option for users who want it — without breaking the cloud-sync model.

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Scale** | Large groups/channels; multi-device per user |
| **Consistency** | Per-chat ordering across all devices |
| **Sync** | Every device converges to the same history |
| **Latency** | Near-realtime delivery |
| **Security** | Optional E2EE; otherwise server-trusted |
| **Availability** | Cloud history must be durable |

## Architecture
```mermaid
flowchart LR
    A[Device A] -->|long-lived socket| G[Gateway]
    B[Device B] -->|long-lived socket| G
    C[Device C] -->|long-lived socket| G
    G --> L[Authoritative Chat Log Store]
    A -->|pull cursor| L
    B -->|pull cursor| L
    C -->|pull cursor| L
    G --> P[Presence]
    S[Secret Chat Device A] <-->|E2EE relay| G
    S2[Secret Chat Device B] <-->|E2EE relay| G
```
*Simplified.* Cloud chats live in a server-authoritative append-only log that all devices sync against; secret chats are a separate device-only E2EE plane.

## Data
- **Cloud chats:** an **append-only log** (event/sequence of messages) per conversation; each device tracks its read position with a cursor. This is a natural fit for [[Event-Driven Architecture]] and event-sourcing thinking.
- **Media** is stored/referenced separately with content addressing.
- **Secret chats:** key material and plaintext exist only on devices; server holds only ciphertext and does not durably log it.
- **Ordering** comes from the server-assigned sequence, not client timestamps — avoids clock skew.

## Communication
- **Sync model:** each device connects and pulls the deltas it hasn't seen since its last cursor — a **pull-based reconciliation** on top of a push notification for instant delivery.
- **Realtime:** a long-lived connection delivers new messages immediately; when offline, the OS push wakes the device.
- **Reconnect:** on reconnect the client re-syncs from its cursor — see [[Reconnection]] and [[Message Delivery]].

## Scaling
- **Log is append-heavy, read-rarely-full:** each device usually needs only the tail since its cursor, so the store can be tuned for append + range reads (see [[Sharding]] by chat/room).
- **Large groups multiply delivery:** fan-out is the bottleneck, solved with [[Message Queues]]/[[Pub-Sub]] workers pushing to subscribers.
- **Stateless gateways + cursor-based sync** make it easy to add servers; devices can reconnect to any gateway because history is server-side.

## Reliability
- **Durable authoritative log** means history survives device loss — reinstall and resync.
- **Cursor/watermark sync** gives "exactly once-ish" resumption; retries need [[Idempotency]] on message IDs to avoid duplicates.
- **Per-device cursors** isolate failure: one device behind doesn't block others.
- **Push fallback** for offline wake-up.

## Security
- **Cloud chats are server-trusted:** the server (and anyone who compromises it) can read content. This is the deliberate tradeoff for sync.
- **Secret chats provide real E2EE** and forward secrecy (ratcheting) — see [[Encryption]]. But they lose multi-device sync.
- **Metadata exposure is high** in cloud chats: who, when, how often, plus content.
- **Lesson:** security is a product decision, not a feature you bolt on — Telegram made an explicit, documented choice.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Multi-device sync | Excellent | server-side log |
| Privacy (cloud) | Low | server-trusted |
| Privacy (secret) | High | E2EE, but no sync |
| History durability | High | server stores it |
| Simplicity | Good | one model: append-only log |
| Server responsibility | High | holds all cloud content |

## Lessons
- **An append-only server-authoritative log is the cleanest mental model for multi-device sync** — every device converges by replaying from a cursor (event-sourcing mindset).
- **E2EE and server-side sync are in tension:** you cannot have a server replay your history *and* keep it server-unreadable. Pick one; Telegram offers both as separate modes.
- **Sync by cursor, not by "last message":** cursors let you resume cleanly and handle reordering and duplicates.
- **Separate content from transport:** the authoritative log holds ordering; media is referenced, not embedded.
- **Contrast is the teacher:** compare with [[Signal Case Study]] (minimal metadata, no server history) and [[WhatsApp Case Study]] (E2EE default) to see the full tradeoff spectrum.

---
> [!info] Related
> [[Case Studies Index]] · [[Signal Case Study]] · [[WhatsApp Case Study]] · [[Matrix Case Study]]
