---
title: "Matrix Client-Server API"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Matrix Architecture]]"
  - "[[HTTP]]"
  - "[[Matrix Sync]]"
related:
  - "[[Matrix Sync]]"
  - "[[Matrix Identities and Devices]]"
  - "[[Matrix SDKs]]"
  - "[[Matrix]]"
  - "[[HTTP]]"
tags:
  - concept
  - matrix
  - api
  - client-server
  - http
---

# Matrix Client-Server API

> [!abstract] One-line summary
> The **Client-Server (CS) API** is the HTTP interface between a Matrix client and its homeserver: it authenticates the user, and — most importantly — exposes the **`/sync`** endpoint, a long-polling, incremental, token-based mechanism that lets a client stay in sync with its rooms by receiving only the **deltas** since the last sync.

## Definition
The Client-Server API is the set of HTTP endpoints a client uses to talk to its homeserver. It covers authentication (login, access tokens), account and profile management, room management (create, join, leave), sending events, and — the heart of the model — **`/sync`**, which returns the incremental changes to a client's rooms since a given point. The CS API is deliberately **stateless from the client's perspective**: the client holds an access token and a sync token, and the server does the rest.

## Why It Exists
A client needs a way to:
- **Authenticate** to its homeserver.
- **Send** events (messages, membership changes).
- **Receive** events in near-real-time.
- **Catch up** after being offline or switching devices.

The design challenge is the receive path. A naive approach (poll the whole room every second) is wasteful. A persistent WebSocket is possible but adds complexity (reconnection, ordering, proxies). Matrix chose **long-polling `/sync` with a `since` token**: the client asks "what changed since token X?", the server holds the request open until there's something to return (or a timeout), and returns only the **deltas** plus a new token. This is efficient, resumable, and naturally **offline-first** — a client can reconnect from any point in history.

## Mental Model
**The CS API is like a newspaper subscription with a "what's new since last issue" index.** You don't re-read the whole paper every day; you tell the publisher "I've read up to issue #42" and they hand you only issues #43 onward. The `/sync` endpoint is that: you send your `since` token, the server waits until there's news, then returns the new events and a new token (`next_batch`). If you're offline for a week, you just send your old token and get everything you missed.

## How It Works

### Authentication
The client logs in (password, or SSO) and receives an **access token**. It sends this token in the `Authorization: Bearer` header on every request. The token identifies the user *and* the device (see [[Matrix Identities and Devices]]).

### Sending events
To send a message, the client `PUT`s an event to `/rooms/{roomId}/send/{eventType}/{txnId}`. The `txnId` (transaction ID) makes the request **idempotent** — retrying the same `txnId` doesn't duplicate the event (see [[Idempotency]]).

### The /sync model
The core of the CS API is `/sync`:

```
GET /sync?since=<token>&timeout=30000
```

- `since` — the token from the last sync (omitted on first sync → full initial sync).
- `timeout` — how long the server should hold the request open (long-poll).
- Response: `next_batch` (the new token) and `rooms` (the deltas: joined, invited, left rooms, each with new timeline events, state changes, and ephemeral events like typing/receipts).

The client then immediately issues another `/sync` with `since=next_batch`. This creates a **continuous long-poll loop** that delivers near-real-time updates with a single, simple HTTP mechanism.

### Timeline and state in the response
The `/sync` response's `rooms.joined` section contains, per room:
- `timeline` — new message events.
- `state` — new state events (membership, power levels).
- `ephemeral` — typing indicators, read receipts.
- `account_data` — per-user data (e.g., tags, read markers).

The client merges these into its local model of each room.

```mermaid
sequenceDiagram
    participant C as Client
    participant HS as Homeserver
    C->>HS: GET /sync?since=TOKEN1&timeout=30000
    HS-->>C: (long-poll, holds open)
    HS-->>C: next_batch=TOKEN2, rooms{...deltas}
    C->>HS: GET /sync?since=TOKEN2&timeout=30000
    HS-->>C: next_batch=TOKEN3, rooms{...deltas}
    C->>HS: GET /sync?since=TOKEN3&timeout=30000
```

## Example
Alice's client logs in and gets an access token. On first launch, it calls `/sync` with no `since` — the server returns a **full initial sync**: all her rooms, their state, and recent timeline. The client stores `next_batch`. From then on, every `/sync` uses `since=next_batch` and returns only new events. When Bob sends a message, Alice's next `/sync` returns it in `rooms.joined.<room>.timeline`. Alice's client renders it and immediately issues the next `/sync`.

## Code Example
Using `matrix-js-sdk`, the entire sync loop is handled for you:

```typescript
import { createClient } from "matrix-js-sdk";

const client = createClient({
  baseUrl: "https://example.org",
  userId: "@alice:example.org",
  accessToken: "syt_...",
});

// The SDK runs the /sync long-poll loop internally.
client.on("sync", (state) => {
  console.log("Sync state:", state); // PREPARED, SYNCING, ERROR
});

client.on("Room.timeline", (event, room) => {
  if (event.getType() === "m.room.message") {
    console.log(`${event.getSender()}: ${event.getContent().body}`);
  }
});

await client.startClient(); // begins the /sync loop
```

Under the hood, `startClient()` issues `/sync?since=...` repeatedly, exactly as described above.

## Architecture Example
The CS API is the clean boundary between the client and the distributed system. The client never sees federation; it only talks to its own homeserver.

```mermaid
flowchart LR
    C[Client] -->|login + access token| HS[Homeserver]
    C -->|PUT /send (idempotent txnId)| HS
    C -->|GET /sync?since=TOKEN| HS
    HS -->|federation| OTHER[Other homeservers]
    HS -->|next_batch + deltas| C
```

## Tradeoffs
- **Advantage:** Simple, stateless, HTTP-based; resumable and offline-first; efficient (deltas only); works through proxies/load balancers; idempotent sends.
- **Disadvantage:** Long-polling has some latency vs a persistent socket; initial sync can be large; the server must hold connections open (connection management).

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Plain HTTP |
| Complexity | Low-Medium | Simple for clients; server holds connections |
| Performance | Medium | Long-poll latency; efficient deltas |
| Scalability | High | Stateless; horizontal |
| Reliability | High | Resumable sync |
| Security | High | Bearer tokens + E2EE |
| Operational burden | Low | Standard HTTP serving |
| Dev experience | High | Rich SDKs |

## Common Mistakes
- **Polling the whole room instead of using `/sync`.** `/sync` gives deltas; that's the point.
- **Forgetting the `since` token.** Without it you get a full initial sync every time.
- **Not handling the initial sync.** The first `/sync` (no `since`) is large; clients must handle it.
- **Ignoring idempotency.** Reusing a `txnId` prevents duplicate sends on retry.
- **Assuming a persistent connection.** `/sync` is long-polling; each request is independent.

## When To Use
- You're building a **Matrix client** — the CS API is the only interface you need.
- You need **offline-first, resumable** sync.
- You want a **simple, HTTP-based** real-time mechanism.

## When NOT To Use
- You need **sub-millisecond** latency — long-polling has inherent latency.
- You're building a **server** — that's the Server-Server API, not the CS API.

## Related Concepts
- [[Matrix Sync]]
- [[Matrix Identities and Devices]]
- [[Matrix SDKs]]
- [[Matrix]]
- [[HTTP]]
- [[Idempotency]]

## Case Study
**Element** (the flagship Matrix client) uses the CS API's `/sync` loop for all its real-time updates. It maintains a local cache of the sync state so that on relaunch it can resume from a stored `since` token rather than re-downloading everything — a direct demonstration of the offline-first, resumable design. The same `/sync` mechanism powers web, desktop, and mobile clients uniformly.

## Quiz
<details>
<summary>1. What is the purpose of the `since` token in `/sync`?</summary>

The `since` token tells the server "what changed since this point." The server returns only the **deltas** since that token, plus a new `next_batch` token. This makes sync **incremental and resumable** — a client can catch up from any point in history.
</details>

<details>
<summary>2. Why does Matrix use long-polling `/sync` instead of a persistent WebSocket?</summary>

Long-polling `/sync` is **incremental, resumable, and offline-first**: a client sends a `since` token and gets only deltas. It's simpler, stateless, works through proxies/load balancers, and a client can reconnect from any point. It trades a little latency for robustness and simplicity.
</details>

<details>
<summary>3. How does the CS API make sending idempotent?</summary>

The client includes a **`txnId`** (transaction ID) when sending an event. If the request is retried with the same `txnId`, the server deduplicates it, so a network retry doesn't create a duplicate message.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A client has been offline for 3 days and has 500 rooms, some with thousands of missed events. On reconnect, a naive `/sync` with the old `since` token would return a huge response. Design the client's catch-up strategy: how do you prioritize which rooms to sync first, how do you avoid blocking the UI, how do you handle the large initial response, and how do you reconcile the local cache with the server's state? Consider memory, bandwidth, and user experience. Think before reading further.

---
> [!info] Next
> [[Matrix Server-Server API]] · Back to [[Software Architecture Roadmap]]
