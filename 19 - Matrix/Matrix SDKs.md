---
title: "Matrix SDKs"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Matrix Client-Server API]]"
  - "[[Matrix Sync]]"
  - "[[Matrix E2EE]]"
related:
  - "[[Matrix Client-Server API]]"
  - "[[Matrix Sync]]"
  - "[[Matrix E2EE]]"
  - "[[Matrix]]"
  - "[[Project 9 — Matrix-Based Chat Client]]"
tags:
  - concept
  - matrix
  - sdk
  - client
---

# Matrix SDKs

> [!abstract] One-line summary
> **Matrix SDKs** (e.g., `matrix-js-sdk`, `matrix-dart-sdk`) abstract the hard parts of building a Matrix client — the **`/sync` loop**, **E2EE (Olm/Megolm)**, and **federation** — so you write against a high-level room/event model instead of raw HTTP and cryptography.

## Definition
Matrix SDKs are client libraries that implement the Client-Server API and E2EE for you. They provide a high-level object model (rooms, events, state) and handle the low-level mechanics:
- The **`/sync` long-poll loop** and token management.
- **E2EE** (Olm/Megolm key exchange, encryption, decryption).
- **Room/event/state** modeling.
- **Sending** events with idempotency.

Common SDKs: `matrix-js-sdk` (JavaScript/TypeScript), `matrix-dart-sdk` (Dart/Flutter), `matrix-ios-sdk`, `matrix-android-sdk`.

## Why It Exists
Building a Matrix client from scratch is hard. You'd have to:
- Implement the **`/sync` loop** with token management and resumability (see [[Matrix Sync]]).
- Implement **E2EE** — Olm/Megolm, key distribution, device verification (see [[Matrix E2EE]]).
- Model **rooms, events, and state** correctly.
- Handle **idempotency**, retries, and offline-first caching.

SDKs exist so you don't reimplement the protocol. They abstract the complexity behind a clean API, letting you focus on the UI. This is why SDKs exist: **the protocol is complex, and a good SDK hides that complexity.**

## Mental Model
**An SDK is like a car's dashboard.** You don't need to know how the engine (sync loop), transmission (E2EE), or fuel system (federation) work — you just steer (build the UI) and the dashboard (SDK) handles the mechanics. The SDK gives you a "room" object and events, and you react to them, without touching HTTP or cryptography.

## How It Works
An SDK typically:
1. **Authenticates** (login → access token).
2. **Starts the sync loop** — repeatedly calls `/sync`, stores `next_batch`, and emits events.
3. **Builds a room model** — maintains each room's timeline and state from the sync deltas.
4. **Handles E2EE** — manages device keys, Olm/Megolm sessions, encrypts outgoing, decrypts incoming.
5. **Provides send methods** — `sendTextMessage`, `sendEvent`, etc., with idempotency.

```mermaid
flowchart LR
    APP[Your app] -->|high-level API| SDK[Matrix SDK]
    SDK -->|/sync loop| CS[Client-Server API]
    SDK -->|Olm/Megolm| E2EE[E2EE]
    SDK -->|room/event model| MODEL[Room model]
    CS --> HS[Homeserver]
```

## Example
You build a chat app with `matrix-js-sdk`. You create a client, call `startClient()`, and listen for `Room.timeline` events. The SDK handles the `/sync` loop, decrypts E2EE messages, and gives you a `room` object with its timeline and state. You just render messages and provide an input box.

## Code Example
`matrix-js-sdk`:

```typescript
import { createClient } from "matrix-js-sdk";

const client = createClient({
  baseUrl: "https://example.org",
  userId: "@alice:example.org",
  accessToken: "syt_...",
});

client.on("Room.timeline", (event, room) => {
  if (event.getType() === "m.room.message") {
    console.log(`${event.getSender()}: ${event.getContent().body}`);
  }
});

await client.startClient();
await client.sendTextMessage(roomId, "hello");
```

`matrix-dart-sdk` (Flutter):

```dart
import 'package:matrix/matrix.dart';

final client = Client('https://example.org');
await client.login(
  LoginType.mLoginPassword,
  identifier: AuthenticationUserIdentifier(user: 'alice'),
  password: 'secret',
);
await client.init(); // starts sync

client.onSync.stream.listen((update) {
  // react to sync updates
});

await client.sendTextMessage(roomId, 'hello');
```

Both SDKs abstract the same protocol: sync, E2EE, and room modeling.

## Architecture Example
The SDK sits between your app and the homeserver, hiding the protocol and crypto.

```mermaid
flowchart TB
    subgraph App[Your application]
        UI[UI]
        LOGIC[Business logic]
    end
    subgraph SDK[Matrix SDK]
        SYNC[/sync loop]
        E2EE[Olm/Megolm]
        MODEL[Room/event model]
    end
    UI --> LOGIC --> SDK
    SDK -->|CS API| HS[Homeserver]
    SDK -->|federation handled server-side| FED[Other homeservers]
```

## Tradeoffs
- **Advantage:** Hides complex protocol; E2EE handled; cross-platform; active ecosystem; faster development.
- **Disadvantage:** Abstraction can hide details; SDK versioning/spec drift; you're tied to the SDK's model; E2EE bugs are hard to debug.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Free, open-source |
| Complexity | Low-Medium | High-level API |
| Performance | Medium | Depends on SDK |
| Scalability | High | Client-side |
| Reliability | Medium | Depends on SDK maturity |
| Security | High | E2EE built in |
| Operational burden | Low | Just a dependency |
| Dev experience | High | Clean API |

## Common Mistakes
- **Reimplementing the sync loop.** The SDK does it; don't fight it.
- **Ignoring E2EE setup.** E2EE needs device/key management; the SDK helps but you must enable it.
- **Not handling the initial sync.** First sync is large; handle it gracefully.
- **Assuming SDKs are identical.** Each SDK has its own API and quirks.
- **Forgetting offline-first.** Persist the SDK's store to resume sync.

## When To Use
- You're building a **Matrix client** — always use an SDK.
- You want **E2EE and sync** handled for you.
- You're building on **Flutter/Dart or JS/TS** (the primary stack).

## When NOT To Use
- You're building a **homeserver** — that's server-side, not a client SDK.
- You need **full control** over the protocol — you'd implement the CS API directly.

## Related Concepts
- [[Matrix Client-Server API]]
- [[Matrix Sync]]
- [[Matrix E2EE]]
- [[Matrix]]
- [[Project 9 — Matrix-Based Chat Client]]

## Case Study
**Element** is built on `matrix-js-sdk` (web) and `matrix-ios-sdk`/`matrix-android-sdk` (mobile). The SDKs handle the `/sync` loop, E2EE, and room modeling, letting Element focus on UX. This is the strongest proof that SDKs are production-grade: the flagship Matrix client is built on them.

## Quiz
<details>
<summary>1. What does a Matrix SDK abstract for you?</summary>

The **`/sync` loop** (token management, resumability), **E2EE** (Olm/Megolm key exchange, encryption, decryption), and **room/event/state modeling** — so you write against a high-level API instead of raw HTTP and cryptography.
</details>

<details>
<summary>2. Why do SDKs exist rather than building a client from scratch?</summary>

Because the Matrix protocol is **complex** — sync, E2EE, and room modeling are hard to implement correctly. SDKs hide that complexity behind a clean API, letting you focus on the UI.
</details>

<details>
<summary>3. What is the difference between a client SDK and a homeserver?</summary>

A **client SDK** runs in your app and talks to a homeserver over the **Client-Server API**. A **homeserver** (like Synapse) is the server that stores rooms, serves the CS API, and federates over the **Server-Server API**.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You're building a Matrix chat client in Flutter using `matrix-dart-sdk`. Design the app architecture: how do you structure the state management around the SDK's sync stream, how do you handle offline-first (persisting the SDK store), how do you present E2EE verification to users, and how do you handle a large initial sync without blocking the UI? Consider the tradeoff between using the SDK's built-in store vs your own. Think before reading further.

---
> [!info] Next
> [[Capstone Project]] · Back to [[Software Architecture Roadmap]]
