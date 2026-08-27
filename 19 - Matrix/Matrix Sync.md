---
title: "Matrix Sync"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Matrix Client-Server API]]"
  - "[[Client Synchronization]]"
  - "[[Matrix Architecture]]"
related:
  - "[[Matrix Client-Server API]]"
  - "[[Matrix Identities and Devices]]"
  - "[[Matrix SDKs]]"
  - "[[Client Synchronization]]"
  - "[[Offline-First Applications]]"
tags:
  - concept
  - matrix
  - sync
  - offline-first
  - client
---

# Matrix Sync

> [!abstract] One-line summary
> **Matrix sync** is the incremental, token-based mechanism by which a client stays up to date with its rooms: it repeatedly calls **`/sync`** with a **`since` token**, receives only the **deltas** since that token plus a new **`next_batch`** token, and merges them into its local model — a design that is naturally **offline-first** and resumable from any point in history.

## Definition
Matrix sync is the process by which a client learns about changes to its rooms. It is built on the **`/sync`** endpoint of the Client-Server API. The client sends a **`since` token** (the point it has synced up to); the server long-polls until there's new data (or a timeout), then returns:
- **`next_batch`** — the new token to use next time.
- **`rooms`** — the deltas: new timeline events, state changes, ephemeral events (typing, receipts), and account data.

The client merges these deltas into its local model and immediately issues the next `/sync` with `since=next_batch`. This creates a continuous loop that delivers near-real-time updates.

## Why It Exists
A client needs to know what changed in its rooms, but re-downloading everything is wasteful and doesn't survive disconnects. The requirements:

- **Efficiency:** only send what changed, not the whole room.
- **Resumability:** a client that was offline must catch up from where it left off.
- **Offline-first:** the client should work with a local cache and reconcile with the server.
- **Multi-device:** each device syncs independently.

The `since`/`next_batch` token model satisfies all of these. It's the same idea as **incremental replication** and **client synchronization** (see [[Client Synchronization]]): the server is the source of truth, the client keeps a local copy, and the token tracks how far the local copy has caught up.

## Mental Model
**Sync is like a bookmark in a book that's being written in real time.** Your bookmark (`since` token) marks how far you've read. Every so often you ask the author "what's new after my bookmark?" and they hand you only the new pages plus a new bookmark (`next_batch`). If you put the book down for a week, your bookmark still works — you just get a bigger stack of new pages. The bookmark is the key: it makes catching up from any point trivial.

## How It Works

### The /sync loop
```
GET /sync?since=TOKEN1&timeout=30000
→ { next_batch: TOKEN2, rooms: { joined: { ...deltas } } }
GET /sync?since=TOKEN2&timeout=30000
→ { next_batch: TOKEN3, rooms: { ... } }
...
```

The client loops forever, always using the previous `next_batch` as the new `since`.

### Initial sync
The first `/sync` (no `since`) returns a **full initial sync**: all the client's rooms, their state, and recent timeline. This is large, so clients often do a "lazy" initial sync (only room summaries) and load details on demand.

### Deltas
Subsequent `/sync` responses contain only **deltas**:
- `rooms.joined.<room>.timeline` — new message events.
- `rooms.joined.<room>.state` — new state events.
- `rooms.joined.<room>.ephemeral` — typing, receipts.
- `rooms.joined.<room>.account_data` — per-user data.

The client merges these into its local model.

### Offline-first
Because the client keeps a local cache and a `since` token, it can:
- Work offline (render cached rooms).
- Reconnect and send `since=<stored token>` to catch up.
- Reconcile local changes with server state.

This maps directly to the offline-first pattern (see [[Offline-First Applications]] and [[Client Synchronization]]).

```mermaid
sequenceDiagram
    participant C as Client
    participant HS as Homeserver
    C->>HS: GET /sync (no since) — initial sync
    HS-->>C: next_batch=T1, all rooms + state
    C->>C: store T1, render rooms
    C->>HS: GET /sync?since=T1&timeout=30000
    HS-->>C: next_batch=T2, deltas (new messages)
    C->>C: merge deltas, store T2
    C->>HS: GET /sync?since=T2&timeout=30000
    HS-->>C: next_batch=T3, deltas
```

## Example
Alice's client syncs and stores `next_batch=T5`. She goes offline for an hour. During that hour, Bob sends three messages. When Alice reconnects, her client calls `/sync?since=T5`. The server returns the three new messages as deltas and a new token `T6`. Alice's client merges them and continues syncing from `T6`. She never re-downloaded the whole room — just the three messages she missed.

## Code Example
The SDK handles the loop, but you can see the token model in the sync events:

```typescript
import { createClient } from "matrix-js-sdk";

const client = createClient({ baseUrl, userId, accessToken });

client.on("sync", (state, prevState, data) => {
  if (state === "PREPARED") {
    // Initial sync done; data.nextBatch is the token.
    console.log("Initial sync complete, next_batch:", data.nextBatch);
  }
});

client.on("Room.timeline", (event, room) => {
  if (event.getType() === "m.room.message") {
    console.log(`${event.getSender()}: ${event.getContent().body}`);
  }
});

await client.startClient();
```

The SDK stores the `next_batch` token internally and uses it for every subsequent `/sync`, so you never manage tokens by hand.

## Architecture Example
Sync is the client-side half of the replication story. The server holds the authoritative room DAG; the client holds a local projection; the token tracks how far the projection has caught up.

```mermaid
flowchart LR
    HS[Homeserver: room DAG] -->|/sync deltas + next_batch| C[Client]
    C -->|since token| HS
    C -->|local cache + token| CACHE[(Local room model)]
    CACHE -->|merge deltas| C
```

## Tradeoffs
- **Advantage:** Efficient (deltas only); resumable from any point; offline-first; simple HTTP; multi-device friendly.
- **Disadvantage:** Long-poll latency; initial sync can be large; server must hold connections; client must manage a local cache.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Plain HTTP |
| Complexity | Low-Medium | Token management + local cache |
| Performance | Medium | Long-poll latency; efficient deltas |
| Scalability | High | Stateless; horizontal |
| Reliability | High | Resumable |
| Security | High | Bearer tokens + E2EE |
| Operational burden | Low | Standard HTTP |
| Dev experience | High | SDKs handle the loop |

## Common Mistakes
- **Re-downloading everything instead of using the token.** The token is the whole point.
- **Losing the token on restart.** Store `next_batch` locally to resume without a full initial sync.
- **Not handling the large initial sync.** First sync is big; use lazy loading.
- **Ignoring the local cache.** Offline-first requires persisting rooms and the token.
- **Blocking the UI on sync.** Sync should be async and incremental.

## When To Use
- You're building a **Matrix client** — sync is the core mechanism.
- You need **offline-first, resumable** real-time updates.
- You need **multi-device** consistency.

## When NOT To Use
- You need **sub-millisecond** latency — long-polling has inherent latency.
- You're building a **server** — that's federation, not client sync.

## Related Concepts
- [[Matrix Client-Server API]]
- [[Matrix Identities and Devices]]
- [[Matrix SDKs]]
- [[Client Synchronization]]
- [[Offline-First Applications]]

## Case Study
**Element** persists the `next_batch` token and a local cache of rooms. On relaunch, it resumes from the stored token instead of re-downloading everything, and it renders cached rooms instantly while syncing in the background. This is a textbook offline-first client: the token makes catch-up trivial, and the local cache makes the app usable without a network.

## Quiz
<details>
<summary>1. What is the role of the `since` / `next_batch` token?</summary>

The `since` token tells the server "what changed after this point." The server returns only the **deltas** since then plus a new `next_batch` token. The client uses `next_batch` as the next `since`, making sync **incremental and resumable** from any point in history.
</details>

<details>
<summary>2. Why is Matrix sync naturally offline-first?</summary>

Because the client keeps a **local cache** and a **`since` token**. It can render cached rooms offline, and on reconnect it sends the stored token to receive only the missed deltas. This is the same incremental-replication pattern as [[Client Synchronization]].
</details>

<details>
<summary>3. What is the difference between the initial sync and subsequent syncs?</summary>

The **initial sync** (no `since`) returns the full state of all the client's rooms — it's large. **Subsequent syncs** return only **deltas** since the last token — small and incremental.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A client has 500 rooms and was offline for 3 days. On reconnect, a single `/sync` with the old token returns a massive response that could freeze the UI and exhaust memory. Design the catch-up strategy: how do you prioritize rooms, how do you avoid blocking the UI, how do you handle the large response (streaming? lazy loading?), and how do you reconcile the local cache with server state? Consider memory, bandwidth, and user experience. Think before reading further.

---
> [!info] Next
> [[Matrix Identities and Devices]] · Back to [[Software Architecture Roadmap]]
