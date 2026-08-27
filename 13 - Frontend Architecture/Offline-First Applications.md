---
title: "Offline-First Applications"
type: concept
stage: "7 - Frontend Architecture"
difficulty: advanced
status: learning
prerequisites:
  - "[[Local Persistence]]"
  - "[[State Management]]"
  - "[[Networking]]"
related:
  - "[[Offline Messaging]]"
  - "[[Conflict Resolution]]"
  - "[[Client Synchronization]]"
  - "[[Local Persistence]]"
  - "[[State Management]]"
tags:
  - concept
  - frontend
  - offline
  - sync
---

# Offline-First Applications

## Definition
**Offline-first** is a design philosophy where the app treats the **local device store as the primary source of truth**, not a cache. The app must work fully — render, read, and write — with **no network at all**. Writes are recorded locally first, then **synchronized** with the server when connectivity returns. The network becomes an *enhancement* (for sync, push, and other users), never a prerequisite for using the app.

## Why It Exists
Users live in a world of flaky, slow, expensive, and intermittent connectivity — subways, tunnels, planes, elevators, rural areas, and metered data. An app that depends on the network is broken a large fraction of the time and wastes seconds of spinner on every screen. Worse, a user who types a long message and hits send *needs* that message to survive a dropped connection. Offline-first exists to make the app **available and instant** regardless of network, and to never lose user input.

## Mental Model
Think of a **field notebook used by a journalist in the mountains**:

- The journalist writes every observation **in the notebook first** (local store) — it never gets lost, and she can work with zero connection.
- When she descends to the village, she **copies the notebook into the town's records** (sync with the server).
- She marks each entry as *copied* so she knows what still needs syncing (the outbox).
- If two people edited the same fact, the town records must **reconcile** the versions (conflict resolution).

The notebook (local) is the source of truth while working; the town records (server) become the shared truth after sync. The journalist never blocks writing on the availability of the town.

## How It Works

### 1. Write-locally-then-sync
The core pattern. Every write goes to the local store **first** and immediately:
```mermaid
flowchart LR
    U[User sends message] --> W[Write to local outbox<br/>status: pending]
    W --> R[Render optimistically<br/>no spinner]
    R --> C{Online?}
    C -- yes --> SYNC[Sync now]
    C -- no --> Q[Stay in outbox<br/>sync when back]
    SYNC --> S[Server confirms<br/>status: sent]
    Q --> S
```

### 2. The outbox — a queue of mutations
A durable `outbox` table holds every mutation not yet confirmed by the server. Each entry carries an idempotency key and a sequence, so it can be replayed safely and in order:
```dart
class OutboxEntry {
  final String id;
  final String type;          // "send_message" | "edit_message" | "read"
  final String conversationId;
  final Map<String, dynamic> payload;
  final String idempotencyKey;
  final int createdAtMs;
}
```

### 3. Local cache as source of truth
Reads hit the local store first — the UI is always instant and reflects what the user has done, even if not yet synced. The server copy is reconciled *by* sync, not *fetched for* the UI. This flips the classic network-first model: instead of "spinner → fetch → render," it's "render local → sync in background."

### 4. Queueing of mutations
Mutations are **queued in order** and drained in that order. Order matters because later mutations often depend on earlier ones (e.g. an edit depends on the send). The sync engine processes the outbox FIFO, tracking the last successfully synced sequence.

### 5. Background sync
When connectivity returns (or is detected), the engine drains the outbox and pulls new data — see [[Client Synchronization]]. This can run on a connectivity-change listener, a timer, or an OS-triggered background task.

## Example
In the chat app: the user is on a plane, composes a message, and taps send. The message is written to the local `messages` table with status `pending` and to the `outbox`. It appears immediately in the thread with a "sent" or "queued" indicator. When the plane lands and Wi-Fi returns, the sync engine drains the outbox — the message hits the server, the status flips to `sent`, and incoming replies are pulled. The user never saw a spinner and never lost the message.

## Code Example
A minimal offline-first repository:
```dart
class MessageRepository {
  final OutboxStore _outbox;   // sqlite
  final MessageApi _api;
  final Connectivity _connectivity;

  Future<void> send(Message m) async {
    // 1. write locally FIRST — durable and instant
    await _outbox.insertPending(m);

    // 2. if online, try to sync now; if not, it stays queued
    if (await _connectivity.checkNow()) {
      await syncNow();
    }
    // else: a connectivity listener will call syncNow() later
  }

  Future<void> syncNow() async {
    for (final entry in await _outbox.pendingInOrder()) {
      final ok = await _api.send(entry);        // idempotent
      if (ok) await _outbox.markSynced(entry.id);
      else if (isPermanentError) await _outbox.markFailed(entry.id);
      else break;                               // network error → stop, retry later
    }
    await pullNewData();                        // see Client Synchronization
  }
}
```

## Architecture Example
```mermaid
flowchart TB
    UI[UI] -->|render from| L[(Local store<br/>source of truth)]
    UI -->|write| O[Outbox<br/>queued mutations]
    O -->|drain| SY[Sync engine<br/>reconcile]
    SY -->|push| API[Remote API]
    SY -->|pull| API
    API -->|new data| L
    C[Connectivity listener] -->|trigger| SY
    P[Push notification] -->|wake + pull| SY
```
The local store is the center; the sync engine is the bridge; the server is a peer, not a master.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Availability | Very high | app works fully offline |
| Latency | Very low | instant reads/writes, no spinner |
| Data safety | High | user input never lost |
| Complexity | High | outbox, sync, reconciliation, conflicts |
| Consistency | Eventual | local and server can temporarily diverge |
| Server conflict cost | Higher | must handle conflicts (see [[Conflict Resolution]]) |
| Storage | Grows | local copy of data |

**When the network is fine, offline-first adds overhead** — the outbox, sync engine, and conflict handling are machinery you pay for even when online. That's the accepted cost for universal availability.

## Common Mistakes
- **Treating local storage as a cache, not a source of truth** — reads still block on the network.
- **Losing the outbox on restart** — queued writes must be durable.
- **Not making writes idempotent** — replaying the outbox duplicates messages (see [[Idempotency]]).
- **Syncing out of order** — an edit synced before its send breaks the server state.
- **Showing "sent" before it's really confirmed** — confuse optimistic vs. confirmed status.
- **No conflict handling** — two devices editing the same thing silently corrupt state.
- **Blocking writes when offline** — offline-first must still accept writes locally.
- **Assuming connectivity is binary** — network can be slow or throttled, not just up/down.

## When To Use
- Apps where connectivity is unreliable or users work intermittently: chat, notes, docs, collaboration, forms, field/survey apps, email.
- Any app where losing user input is unacceptable.

## When NOT To Use
- Purely ephemeral/online apps that make no sense offline (a live scoreboard, a search-over-live-data dashboard) and tolerate unavailability.
- When the added complexity of sync and conflict handling outweighs the availability benefit.

## Related Concepts
- [[Offline Messaging]] — the server side of storing and delivering messages for offline users.
- [[Conflict Resolution]] — how divergent edits are reconciled during sync.
- [[Client Synchronization]] — the engine that pushes the outbox and pulls server data.
- [[Local Persistence]] — the durable local store that makes offline-first possible.
- [[State Management]] — the controllers that expose local-truth state to the UI.

## Case Study
The **offline-first chat client** embodies every piece. All conversation history and the outbox live in SQLite. The user composes, edits, sends, and reads entirely offline — the UI renders from the local store and shows optimistic state. Every mutation is written to the outbox with an idempotency key and sequence. A connectivity listener triggers the sync engine: it drains the outbox FIFO (sends are confirmed before their edits), pulls new messages via a sync cursor, and updates the local store. When the user has two devices, edits can conflict — resolved by the strategy in [[Conflict Resolution]] (e.g. LWW). Push notifications ([[Push Notifications]]) wake the app to pull, even in the background. The result: the chat app is *always usable*, never shows a loading spinner for core flows, and never loses a message — the exact behavior users expect from [[Offline Messaging]] on the server side.

## Quiz
<details>
<summary>1. What does "local store is the source of truth" mean, and how is it different from caching?</summary>
It means the app reads and writes its own local store first and treats it as authoritative while the user works — the server is a peer that gets reconciled by sync, not a master the UI fetches from. A cache is disposable and the UI still depends on the network; a source-of-truth store makes the app fully functional offline.
</details>

<details>
<summary>2. Why must the outbox be durable and writes idempotent?</summary>
The outbox must survive an app restart so queued writes are never lost. Writes must be idempotent (carry an idempotency key) so replaying the outbox during sync — including retries — can't create duplicate messages on the server.
</details>

<details>
<summary>3. Why must the outbox be drained in order?</summary>
Later mutations often depend on earlier ones (an edit assumes its message was sent). Draining FIFO preserves the causal order, so the server applies edits to the right messages instead of rejecting or corrupting them.
</details>

> [!challenge] Senior Engineer Challenge
> The offline-first chat client must survive a 3-day disconnection across two devices editing the same conversation, plus an app crash mid-sync. Design the full offline pipeline. Consider: (a) the outbox schema — fields for ordering, idempotency, status, and how a crash mid-sync is recovered on restart, (b) how the sync engine knows when it's safe to stop draining (partial failures, retryable vs. permanent), (c) how optimistic UI state maps to confirmed state without flicker or double-render, and (d) how edits from two devices on the same message are reconciled per [[Conflict Resolution]] without losing either user's intent. What specifically guarantees that a replayed outbox entry cannot create a duplicate, even if the server acknowledged a request the app never received the response to?

---
> [!info] Next
> [[Client Synchronization]] · Back to [[Software Architecture Roadmap]]
