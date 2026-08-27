---
title: "Collaborative Document Editor Design"
type: practice
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Consistency Models]]"
  - "[[Ordering]]"
related:
  - "[[System Design Practice Index]]"
  - "[[Consistency Models]]"
  - "[[Ordering]]"
  - "[[Real-Time Systems]]"
  - "[[Multi-Device Synchronization]]"
tags:
  - practice
  - system-design
  - collaborative-editing
---

# Collaborative Document Editor Design — Exercise

> [!exercise] Exercise
> Design a **collaborative document editor** (like Google Docs): many users edit the same document **simultaneously**, each cursor and keystroke should sync to everyone else **in ~tens of ms**, and the document must converge to a consistent, correct state. Support **offline editing** that syncs later. Target **1M concurrent editors**, some documents edited by **100+ people at once**.

## Scenario

The distributed-systems meat: this is the deepest of the ten. The fundamental question is **how concurrent edits to the same shared state converge**, which forces a choice between **Operational Transformation (OT)** and **CRDT** approaches, plus real-time sync, presence, cursors, and durable save. Latency is user-facing and strict; correctness (convergence, no lost edits, no corruption) is absolute.

## Requirements (confirm)

- **Functional:** concurrent multi-user editing, cursor/presence, offline editing + sync, save/version history, share/access control.
- **Scale:** 100k concurrent editors; some docs with 100+ simultaneous users; edits per doc could be 10s/s on a hot doc.
- **NFRs:** latency (tens of ms to see others' edits); **convergence** (all clients end up with the same document state); **no lost/duplicated edits**; offline merge without corrupting.

> [!hint] Hint
> The hard problem is **not** the transport (WebSocket) — it's **reconciliation**: when two people insert text at the same position, in a different order, you must converge to the *same* final document, deterministically, without dropping either edit. That's what **OT** and **CRDTs** exist for. Think about: (1) who does the merge (client or server), (2) how ordering is decided, (3) what happens offline, and (4) how a huge hot doc stays fast. Re-read [[Ordering]] and [[Consistency Models]] before starting.

## Expected reasoning

You should: choose a **convergence strategy** (CRDT vs. OT) and justify it for *this* product (offline-first favors CRDT; the math and ops differ); decide where the canonical state lives (server authoritative) vs. what's sync-only (cursors/presence need not be durable); design the **edit propagation** (per-doc update, op log, durable save throttled, not every keystroke written to disk); handle **100+ users on one doc** (the op fan-out is per-doc, bounded by members, not global); handle **offline** (local CRDT/OT merge on reconnect); scale **many documents** by sharding per document/workspace (each doc is independent — a natural shard key). Estimate ops/sec and storage.

## Evaluation criteria

- [ ] Chose OT vs. CRDT with a *reasoned* justification for offline-first + latency.
- [ ] Explained how concurrent edits **converge** without loss or duplication.
- [ ] Decided server authority vs. ephemeral presence; kept presence out of the durable path.
- [ ] Handled offline sync correctly (no lost edits, no divergence that can't be merged).
- [ ] Estimated ops/sec, storage, and the shard key (per-doc).
- [ ] Covered a failure (server/WS drop mid-edit, offline conflict).

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** latency + convergence are hard; offline is required; presence/cursors are ephemeral; the document is the durable artifact.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Concurrent editors | 100k across ~all docs |
> | Ops/sec (global) | 100k editors × ~0.5 ops/s ≈ 50k/s |
> | Hot doc | 100 users × 10 ops/s = 1k ops/s on one doc |
> | Storage | op-log grows; snapshot + deltas |
>
> **Bottleneck:** **convergence/ordering of concurrent edits** — every user's edit must merge with everyone else's, deterministically.
>
> **Design — CRDT for offline-first:**
> - Use a **CRDT** (or OT, see below) so edits from any client converge without a central server deciding order for every keystroke. For **offline-first** where clients edit without the server, CRDTs converge **without** needing a server to sequence — this is why CRDT wins here.
> - **CRDT data model:** each character/an edit carries a unique **id (e.g., (site_id, lamport-clock/seq))**; **Lamport clocks + the id ordering** give a deterministic total order so every replica resolves concurrent edits to the same state. Insertions at the same position get different ids → both are kept, ordered deterministically.
> - **Server role:** authoritative **save** (snapshot + op-log) + durable; but **per-keystroke merge can happen at the client** (latency!). The server stores the op-log so replays and reconnects converge, and periodically **compacts** to a snapshot to bound replay cost.
> - **Presence/cursors:** ephemeral, real-time only, *not* persisted — send over WebSocket with the op stream but never to the DB.
> - **Offline:** client applies local ops to a **local log**; on reconnect, pushes ops and pulls the server op-log, merges deterministically (CRDT) → no lost edits, converge.
> - **Shard key: per-document** — each doc is independent, so each doc's op-log lives on one node; a hot 100-user doc stays on one node (bounded by members, not global). This is a natural, clean shard.

```mermaid
flowchart TB
    A[Client A] -->|ops with Lamport ids| WS[Realtime gateway]
    B[Client B] --> WS
    WS --> DOC[(Doc store: op-log + snapshots)]
    DOC --> A
    DOC --> B
    A <-. presence/cursors .-> WS
    WS -->|ephemeral| PRES[(presence — not durable)]
```

<details>
<summary>Why CRDT for offline-first (one-liner)</summary>
A CRDT lets replicas converge **without a central server round-trip** — two clients editing offline each build their own state, and because every op carries a (site, seq) id with Lamport ordering, merging is deterministic and idempotent. That's exactly what offline editing needs; a server-authoritative OT round-trip can't merge two offline edits without going through the server.
</details>

## Quiz

<details>
<summary>1. What is the fundamental difference between OT and CRDT for convergence, and why does offline favor CRDT?</summary>
OT transforms operations on a **shared, server-authoritative document** so concurrent ops apply in a consistent order — but it generally assumes clients stay in sync with the server (online). A **CRDT** gives each replica a data structure where **any merge of ops is deterministic and idempotent** without a server — two fully offline clients can each edit and then reconcile to the same state. Offline-first editing needs convergence without the server in the loop, which is CRDT's native strength.
</details>

<details>
<summary>2. Why is presence kept out of the durable/save path?</summary>
Cursors and "who's viewing" are **ephemeral and disposable** — if you lose a cursor position, nothing breaks. Storing them durably would write a DB record per keystroke, at 100k editors, for data that's throwaway. So they ride the ephemeral WebSocket stream only, while the *document* (the valuable state) goes to the durable op-log/snapshot. This keeps the durable path small and fast, exactly the separation that makes hot docs affordable.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A 200-user live document where a user pastes a 1MB block of text in the middle while others are typing. (1) Why does a naive per-keystroke CRDT bloat memory/bandwidth here, and how do you **collapse** a bulk insert into one op? (2) You must **recover** a doc after a server crash mid-save without losing a committed edit — with an **op-log + periodic snapshot**, what exactly must be replayed and in what order, and what's the durability/ordering tradeoff of snapshotting too often vs. too rarely?

<details>
<summary>Reference reasoning</summary>
(1) A 1MB paste as individual char-ops is 1M ops — huge. You **collapse** a contiguous insertion into a **single op** with the insert offset; CRDTs support non-atomic bulk operations by treating the block as one structural op (a single id range), not per-character ops. This cuts op count by orders of magnitude. (2) For recovery you replay the **op-log from the last snapshot** in **Lamport order**, applying each op idempotently to rebuild the document. The snapshot is the *starting point*; the ops after it are the *delta* to replay. Snapshotting **too rarely** → long replay on recovery (slow recovery, more risk), **too often** → expensive to write snapshots continuously. Tradeoff: recovery-time (and snapshot durability) vs. snapshot-write cost. For durability you also fsync/durably append the op-log before *ack* to the client, so a crash never loses an op already acknowledged — the ordering: durable-log the op, then compact periodically to snapshots; recovery = replay ops newer than the last snapshot in id order.
</details>

## Further Reading
[[Consistency Models]] · [[Ordering]] · [[Real-Time Systems]] · [[Multi-Device Synchronization]] · [[Capstone Project]]

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
