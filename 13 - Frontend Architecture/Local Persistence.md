---
title: "Local Persistence"
type: concept
stage: "7 - Frontend Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Flutter Architecture]]"
  - "[[SQL]]"
related:
  - "[[Offline-First Applications]]"
  - "[[Local Persistence]]"
  - "[[State Management]]"
tags:
  - concept
  - frontend
  - persistence
  - sqlite
  - flutter
---

# Local Persistence

## Definition
**Local persistence** is storing data on the device itself — in a relational database (SQLite), lightweight key-value preferences, or files — so the app works without the network and preserves user data across restarts. It is the client's analog of the backend's database, and the foundation of offline-first.

## Why It Exists
The network is not always there. If the app only ever read from the server, every screen would need a spinner and the app would be useless on a plane, in a tunnel, or during an outage. Persisting data locally gives the client its own copy: instant reads, offline availability, and the durable record that makes write-locally-then-sync possible (see [[Offline-First Applications]]). It also stores the state that the *backend doesn't need* — the user's outbox, draft, cache, and auth token.

## Mental Model
Think of local storage as the **app's own notebook and desk drawer**:

- The **desk drawer** is SQLite — organized, queryable, where the structured data lives (conversations, messages).
- The **sticky notes** are `SharedPreferences` — tiny, fast key-value bits (user id, theme, last sync time).
- The **file cabinet** is the filesystem — big blobs (images, video, large attachments).
- The notebook is **versioned**: when you change how you organize it, you migrate the old pages instead of throwing them away — because the user's data is precious.

## How It Works

### 1. Where things live
```mermaid
flowchart TB
    L[Local data] --> DB[(SQLite<br/>structured / relational)]
    L --> KP[(SharedPreferences<br/>small key-value)]
    L --> F[(Files<br/>large blobs: images, video)]
```

- **SQLite** (via `sqflite` or `drift`): the main store — queryable, relational, transactional. For chat: `conversations`, `messages`, `outbox`.
- **SharedPreferences**: tiny settings and tokens. Fast, whole-file loaded into memory.
- **Files**: large attachments, cached images, logs.

### 2. Why local persistence enables offline
The client treats the local store as a **source of truth while offline** (see [[Offline-First Applications]]). Reads hit SQLite instantly; writes go into the local `outbox` table; a sync engine later reconciles with the server. Persistence is what makes that possible — without it, an app restart would lose the optimistic messages and queued sends.

### 3. Data versioning & migrations
As the app evolves, the schema changes. SQLite stores a **schema version**; on startup the app compares versions and runs migration steps:
```dart
await db.execute('''
  CREATE TABLE messages(
    id TEXT PRIMARY KEY,
    conversation_id TEXT,
    text TEXT,
    status TEXT,
    sent_at INTEGER
  )
''');
// v2: add a column for edited messages
await db.execute('ALTER TABLE messages ADD COLUMN edited_at INTEGER');
```
A version table (`PRAGMA user_version`) records which migrations ran, so upgrades are deterministic and a downgrade is handled or rejected. Never drop the user's data to "fix" a schema.

## Example
In the chat app, every message is written to the local `messages` table *before* any network call. The UI renders from SQLite immediately (no spinner), the message's `status` column tracks `pending → syncing → sent`, and on restart the `outbox` table holds anything not yet confirmed by the server.

## Code Example
A minimal SQLite store for the chat outbox:
```dart
class OutboxStore {
  Future<void> insertPending(Message m) async {
    await db.insert('outbox', {
      'id': m.id,
      'conversation_id': m.conversationId,
      'text': m.text,
      'status': 'pending',
      'idempotency_key': m.idempotencyKey,
    });
  }

  Future<List<Message>> pending() async {
    final rows = await db.query('outbox',
        where: 'status = ?', whereArgs: ['pending'],
        orderBy: 'sent_at ASC');
    return rows.map(Message.fromRow).toList();
  }

  Future<void> markSent(String id) async {
    await db.update('outbox', {'status': 'sent'},
        where: 'id = ?', whereArgs: [id]);
  }
}
```

## Architecture Example
```mermaid
flowchart TB
    UI[UI] --> R[Repository<br/>local-first]
    R --> OS[Outbox store<br/>sqlite]
    R --> CS[Conversation store<br/>sqlite]
    R --> P[Prefs: token / cursor<br/>shared_preferences]
    R --> F[Attachments<br/>files]
    OS --> SYNC[Sync engine<br/>see Client Synchronization]
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Availability | High | app works offline, instant reads |
| Complexity | Higher | schema, migrations, sync reconciliation |
| Storage | Finite | device quota; must prune/cache-limit |
| Consistency risk | Higher | local vs. server can drift → conflicts |
| Security | Needs care | tokens stored locally must be protected |

## Common Mistakes
- **Storing everything in SharedPreferences** — it's not a database; no queries, reloads whole file.
- **No schema versioning** — an app upgrade crashes on an old database.
- **Dropping tables to "migrate"** — destroys user data.
- **Blocking the UI with synchronous file/db I/O** — use async APIs.
- **Caching unbounded** — disk fills up; prune old conversations/attachments.
- **Storing auth tokens in plaintext** — use secure storage (`flutter_secure_storage` / Keychain).
- **Writing to the network before the local store** — a crash loses the user's input.

## When To Use
- Any app that needs to work offline, render instantly, or remember state across restarts — essentially all real apps.

## When NOT To Use
- Purely ephemeral data that's fine to lose (transient in-memory UI state).
- Sensitive tokens beyond a key-value secure store where you need a full DB.

## Related Concepts
- [[Offline-First Applications]] — local store as the offline source of truth.
- [[Client Synchronization]] — syncing the local store with the server.
- [[SQL]] — the query language powering the SQLite store.
- [[State Management]] — the store feeds controllers; controllers don't hit SQLite directly.

## Case Study
The **offline-first chat client** keeps its entire conversation history in SQLite. When the user opens the app, the repository reads instantly from SQLite — the UI paints immediately with cached messages. New messages are written to SQLite *first* with status `pending`, then handed to the sync engine. The auth token and the last **sync cursor** live in secure storage/SharedPreferences so a restart resumes sync exactly where it left off (see [[Client Synchronization]]). A `PRAGMA user_version`-based migration adds features (message editing, read receipts) without losing history. Because the store is the local source of truth, the app survives restarts, network drops, and offline use without ever showing a spinner or losing the user's input.

## Quiz
<details>
<summary>1. Why does local persistence enable offline-first, and what specifically must survive an app restart?</summary>
It gives the client a durable local copy — instant reads and offline availability. Specifically, the optimistic/pending messages in the `outbox`, the last sync cursor, and the auth token must survive a restart, so queued sends resume and sync resumes where it left off.
</details>

<details>
<summary>2. What is a schema migration, and why is a version table essential?</summary>
As the app changes, the database schema must change too. A migration is a deterministic step that evolves an old schema to a new one without destroying data. A version record (e.g. `PRAGMA user_version`) tracks which migrations already ran so each upgrade applies exactly the needed steps and never re-runs or skips one.
</details>

<details>
<summary>3. Why write to the local store before the network?</summary>
If the network write happens first and the app crashes or loses connection, the user's input is lost. Writing locally first makes the write durable immediately, lets the UI render optimistically with no spinner, and hands the durable record to the sync engine — so nothing is lost even if the device restarts.
</details>

> [!challenge] Senior Engineer Challenge
> The chat client's local store grows unboundedly: 2 years of history, media files, and a sync outbox, on a 32 GB device. Design the local persistence so the app stays fast and doesn't fill the disk. Consider: (a) how SQLite query performance degrades with table size and what you do (indexes, partitioning), (b) a pruning policy for messages and attachments that preserves what the user needs without deleting history the server still has, (c) how the sync cursor and outbox survive a schema migration, and (d) how you keep the outbox and main store consistent in a crash (transactions). Where must you choose between keeping data vs. freeing space, and who decides?

---
> [!info] Next
> [[Offline-First Applications]] · Back to [[Software Architecture Roadmap]]
