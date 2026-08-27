---
title: "Client Synchronization"
type: concept
stage: "7 - Frontend Architecture"
difficulty: advanced
status: learning
prerequisites:
  - "[[Offline-First Applications]]"
  - "[[Networking]]"
related:
  - "[[Offline-First Applications]]"
  - "[[Conflict Resolution]]"
  - "[[Offline Messaging]]"
  - "[[Networking]]"
tags:
  - concept
  - frontend
  - sync
  - distributed
---

# Client Synchronization

## Definition
**Client synchronization** is the process of reconciling the client's local store with the server's store so both converge to the same state. It has two directions: **pulling** new data from the server (down) and **pushing** the client's queued local mutations (up). Done right, it is incremental, ordered, deduplicated, and conflict-aware.

## Why It Exists
An offline-first app (see [[Offline-First Applications]]) keeps a local store as its source of truth. But the server is the *shared* truth for all users and all of a user's devices. Those two views must converge. Without synchronization, a user's edits on device A never appear on device B, and their optimistic messages never reach other users. Sync exists to converge these replicas — safely, incrementally, and without losing or duplicating data.

## Mental Model
Think of **two coworkers keeping copies of the same spreadsheet**, one on a laptop and one on a desktop, and a shared file server:

- **Pulling** is checking the server for rows you haven't seen yet — "what did my teammate add since my last update?" (a cursor).
- **Pushing** is sending your local changes up — the rows you typed offline.
- **Dedupe** is recognizing "I already sent this row" so you don't paste it twice.
- **Ordering** is making sure a row's edit is uploaded before the send it depends on.
- **Conflicts** happen when you both edited the same cell while disconnected — someone must decide (see [[Conflict Resolution]]).

The shared server is the converged truth; sync is the merge. Without a cursor, you'd re-download everything each time.

## How It Works

### 1. The two sync directions
```mermaid
flowchart LR
    subgraph Push[Push local mutations]
        O[Outbox] -->|upload in order| S[Server]
    end
    subgraph Pull[Pull new data]
        S -->|rows after cursor| P[Sync engine]
        P -->|apply + advance cursor| L[(Local store)]
    end
```

### 2. Pulling with a sync cursor/token
The client records a **cursor** (a monotonic sequence number or opaque token) representing "everything up to this point I've already seen." On sync, it asks the server for changes *after* the cursor:
```dart
Future<void> pullNewData() async {
  final cursor = await _prefs.getInt('sync_cursor');
  final resp = await _api.fetchChanges(cursor, limit: 200);
  for (final change in resp.changes) {
    await _local.apply(change);   // insert/update/delete locally
  }
  await _prefs.setInt('sync_cursor', resp.newCursor); // advance
  if (resp.hasMore) return pullNewData();             // paginate
}
```
The cursor makes sync **incremental** — you never re-download the whole history, and you resume exactly where you stopped (even after a crash, because the cursor is persisted).

### 3. Pushing the outbox, in order
The client drains its [[Offline-First Applications|outbox]] FIFO. Each upload carries its **idempotency key** so a retry (after a timeout where the server already applied it) is deduplicated rather than duplicated:
```dart
Future<void> pushOutbox() async {
  for (final e in await _outbox.pendingInOrder()) {
    final result = await _api.send(e);        // server dedupes by idempotency key
    if (result.isSuccess) await _outbox.markSynced(e.id);
    else if (result.isPermanent) await _outbox.markFailed(e.id);
    else break;   // transient → stop, keep queued, retry later
  }
}
```

### 4. Deduplication
Two sources of duplicates: (a) **client retries** of the same mutation — solved by idempotency keys; (b) **delivery** of the same event twice from the server — solved by the cursor (each change applied once) and by upserting on a stable primary key (`id`).

### 5. Ordering
Pushes respect FIFO so dependencies hold (an edit uploads after its send). Pulls apply changes in cursor order so the local store reflects server causality. Cross-device causal order is handled by conflict resolution.

### 6. Conflict resolution strategies
- **Last-writer-wins (LWW):** compare a timestamp/version; the newest edit wins. Simple, can lose the older user's edit.
- **CRDTs (conflict-free replicated data types):** merges are commutative — both edits survive and converge without a server deciding. Great for counters, sets, and rich-text. See [[Conflict Resolution]].
- **Operational/application-specific:** ask the user, or merge per-field (e.g. "edited title, other edited body — keep both").

```mermaid
flowchart TD
    C{Conflict on same item?}
    C -- no --> A[Apply normally]
    C -- yes --> S{Strategy}
    S -- LWW --> W[Higher timestamp wins]
    S -- CRDT --> M[Merge — both edits converge]
    S -- Manual --> U[Ask user / merge fields]
```

## Example
In the chat app: device A sends a message offline (in the outbox). Device B, meanwhile, gets a reply. When A reconnects, sync *pushes* the queued message (idempotency key → server dedupes) and *pulls* the reply (server returns all changes after A's cursor). Both devices and the server converge to the same thread, in order, with no duplicates.

## Code Example
A combined sync routine:
```dart
Future<void> syncAll() async {
  await pushOutbox();    // 1. send queued local mutations
  await pullNewData();   // 2. fetch server changes after cursor
  await _outbox.pruneSynced(); // 3. tidy up
}

// server returns incremental changes + new cursor
Future<void> pullNewData() async {
  final cursor = await _prefs.getInt('sync_cursor') ?? 0;
  var c = cursor;
  while (true) {
    final page = await _api.fetchChanges(c, limit: 200);
    for (final ch in page.changes) {
      await _local.upsert(ch);        // idempotent apply
    }
    if (page.changes.isNotEmpty) c = page.newCursor;
    if (!page.hasMore) break;
  }
  await _prefs.setInt('sync_cursor', c);  // persist to survive crash
}
```

## Architecture Example
```mermaid
flowchart TB
    O[Outbox<br/>queued mutations] -->|push FIFO| SY[Sync engine]
    SY -->|idempotent upload| API[API]
    API -->|incremental changes| SY
    SY -->|apply + upsert| L[(Local store)]
    SY -->|advance| CUR[(Sync cursor<br/>persisted)]
    TR[Connectivity / timer / push] -->|trigger| SY
```
The sync engine orchestrates push and pull; the cursor and outbox are durable so sync is resumable.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Freshness | Depends on trigger | push/wake makes it near real-time |
| Data safety | High | incremental, resumable, deduped |
| Complexity | High | cursor, outbox, ordering, conflicts |
| Storage | Grows | local replica of server data |
| Conflict cost | Higher | LWW loses edits; CRDTs complex |

**Cursor vs. full-fetch:** a cursor keeps sync cheap and resumable but requires server support and careful monotonic sequencing. Full-fetch is simpler but wasteful and fragile.

## Common Mistakes
- **No cursor / resync everything each time** — expensive and fragile.
- **Cursoring by wall-clock timestamp** — clocks skew and drift; use a monotonic sequence.
- **Pushing out of order** — an edit before its send breaks the server.
- **Not deduping retries** — no idempotency key → duplicate messages.
- **Applying a pull update by replacing, not merging** — overwrites local optimistic edits.
- **Losing the cursor or outbox on crash** — sync restarts incorrectly.
- **Ignoring conflicts** — LWW or manual choice must be explicit, not accidental.

## When To Use
- Any offline-first app, multi-device app, or app that needs incremental server→client data (chat, notes, docs, todo, email).

## When NOT To Use
- Apps with no local store and no offline need (thin clients that fetch on demand).
- When the server is the only truth and clients never diverge.

## Related Concepts
- [[Offline-First Applications]] — sync is the bridge that makes offline-first converge.
- [[Conflict Resolution]] — what happens when divergent edits meet.
- [[Offline Messaging]] — server-side counterpart; sync pulls what offline messaging stored.
- [[Networking]] — the transport sync rides on.
- [[Local Persistence]] — the store sync reconciles.

## Case Study
The **offline-first chat client** syncs in both directions. On reconnect, the sync engine first drains the outbox FIFO — each send carries an idempotency key so a timed-out retry doesn't duplicate a message the server already applied. Then it pulls incremental changes: it sends its persisted cursor, the server returns only messages after it (paginated, e.g. 200 at a time), the client upserts them into SQLite by primary key, and advances the cursor — persisted so a crash mid-pull resumes, not restarts. If two devices edited the same message offline, the conflict strategy applies (LWW by server timestamp, or a CRDT merge for collaborative edits per [[Conflict Resolution]]). Push notifications ([[Push Notifications]]) trigger a background pull so the app stays fresh. The result mirrors server-side [[Offline Messaging]]: nothing lost, nothing duplicated, everything ordered, all converging to one shared thread.

## Quiz
<details>
<summary>1. What is a sync cursor, and why does it need to be monotonic and persisted?</summary>
A cursor records the furthest point of the data the client has already seen, so a pull only fetches changes after it. It must be monotonic (a sequence number, not a wall clock) to avoid clock skew, and persisted so a crash mid-sync resumes from the right point instead of restarting or re-downloading.
</details>

<details>
<summary>2. How does an idempotency key prevent duplicate messages during sync?</summary>
When a push times out but the server actually applied it, the retry would otherwise create a duplicate. An idempotency key lets the server recognize the retry as the same logical mutation and return the original result instead of applying it twice.
</details>

<details>
<summary>3. Why must pulls apply changes by upsert (merge), not full replace?</summary>
A full replace could overwrite local optimistic edits that haven't synced yet. Upserting on a stable primary key merges server changes with local state, preserving local un-synced work and reconciling rather than clobbering.
</details>

> [!challenge] Senior Engineer Challenge
> Two devices edit the same message offline in opposite directions: device A rewords the text, device B adds an attachment. On reconnect, both push and both pull collide. Design the reconciliation. Consider: (a) how you detect the conflict (version vectors vs. cursor + row hash), (b) which strategy — LWW, per-field merge, or CRDT — preserves the most user intent and why, (c) how the optimistic UI on each device transitions to the reconciled server truth without showing a wrong state, and (d) how you make the pull side idempotent so a replayed page of changes never corrupts the store. When must you escalate to asking the user, and how do you keep that from blocking the whole conversation?

---
> [!info] Next
> [[Push Notifications]] · Back to [[Software Architecture Roadmap]]
