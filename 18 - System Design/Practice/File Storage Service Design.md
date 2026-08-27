---
title: "File Storage Service Design"
type: practice
stage: "15 - System Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Object Storage]]"
related:
  - "[[System Design Practice Index]]"
  - "[[Object Storage]]"
  - "[[Capacity Estimation]]"
  - "[[When Complexity Is Justified]]"
tags:
  - practice
  - system-design
  - storage
---

# File Storage Service Design — Exercise

> [!exercise] Exercise
> Design a cloud file-storage service (think: "Google Drive" or "S3-lite"). Users upload and download files, organize them in folders, and can share them. Uploads can be **up to 2 GB**; you expect **1M DAU**, each uploading ~3 files/day and downloading more than they upload.

## Scenario

A general-purpose object store with a human-facing UI and an API. The hard problems are *not* storing bytes (that's an object store's job) but: metadata consistency, handling very large uploads reliably, and the bandwidth math that makes naive designs collapse.

## Requirements (confirm)

- **Functional:** upload, download, list/rename/move/delete, folders, sharing, thumbnails/preview for images.
- **Scale:** 1M DAU × 3 uploads/day ≈ 3M uploads/day; reads (downloads/previews) higher, say 10–20M/day; average file size ~2 MB, max 2 GB.
- **NFRs:** durable (files must never be lost), uploads resumable (networks drop), downloads fast, thumbnails generated for images.

> [!hint] Hint
> Separate the two data planes clearly: **bytes** (blobs — store in object storage) vs. **metadata** (filenames, folders, permissions — store in a relational DB). The byte plane is nearly trivial once you use an object store; the real design pressure is the metadata schema, the upload protocol, and the bytes-per-day bandwidth math. Don't store file bytes in your own DB.

## Expected reasoning

You should: separate bytes from metadata; route the *bytes* through object storage (S3/CEPH/minio) with a **presigned-URL** handoff so your API never carries the bytes; estimate the *massive* bandwidth (3M files × 100 MB avg is not the same as 3M × 100 KB) and design upload for **resumability** and multipart; put metadata (file_id, owner, parent, size, checksum, content-type) in PostgreSQL; add a thumbnail/preview async worker; handle large files (2 GB) specially (multipart, resumable, not buffered in memory).

## Evaluation criteria

- [ ] Clearly separated **bytes** from **metadata** in the architecture.
- [ ] Used presigned/object-storage handoff so the API doesn't proxy the bytes.
- [ ] Estimated bandwidth and storage (bytes/day) explicitly.
- [ ] Designed for resumable, large uploads (not "read the whole thing into RAM").
- [ ] Justified the DB choice for metadata and the worker for previews.
- [ ] Covered a failure mode (object store partial write, upload interrupted).

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** uploads dominate writes; downloads dominate reads; files mostly small but a few very large; durability is critical (files must not be lost); metadata operations are frequent and interactive.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Uploads/day | 1M × 3 ≈ 3M |
> | Downloads/day | ~15M |
> | Bytes/day (uploads) | 3M × 100 MB (avg) ≈ **300 TB/day** |
> | Bytes/day (downloads) | ~15M × 100 MB ≈ **1.5 PB/day** |
> | Metadata rows | 3M files/day + folder tree |
> | Metadata DB | Postgres: fine (millions of rows/day, few million rows) |

The bandwidth number is the *real* bottleneck — **your API must not proxy these bytes.** Bytes are huge and unbounded; metadata is small. This is the crux.
>
> **Design around the byte bottleneck:**
> - **Bytes → object storage** (S3/CEPH). The API never receives the file bytes.
> - **Presigned URL handoff**: client `POST /upload` → API returns a short-lived **presigned URL** for object storage → client uploads **directly to object storage** → client `POST /complete` with metadata → API records it and kicks a preview worker. The API handles only small control messages.
> - **Multipart + resumable uploads** for the 2 GB files: break into parts, upload parts in parallel, tolerate retry, resume from the last part — never buffer the whole file in one server's RAM.
> - **Metadata → PostgreSQL**: `files(id, owner_id, parent_folder_id, name, size, content_type, checksum, object_key, created_at)`. Folder tree via `parent_id`. One normal relational DB suffices at this row volume; do **not** shard it.
> - **Checksums** (MD5/SHA) per part and whole file → detect corrupt/partial transfers on complete.
> - **Preview worker:** a queue + worker generates thumbnails/OCR/preview for images, storing results in object storage and metadata link.
>
> **Failure modes:**
> - Object store *partial* write → checksum mismatch detected on complete → re-upload that part.
> - Upload interrupted → resumable: client retries from the last acknowledged part.
> - API dies mid-metadata-write → idempotent `complete` key so retry doesn't duplicate.

```mermaid
flowchart TB
    C[Client] -->|presigned URL| OS[(Object store)]
    C -->|metadata only| API[API]
    API --> PG[(PostgreSQL metadata)]
    API -. enqueue .-> Q[Queue]
    Q --> W[Preview worker]
    W --> OS
    W --> API
```

<details>
<summary>Why the API must never proxy bytes (one-liner to memorize)</summary>
Bandwidth is the bottleneck (300 TB/day up, 1.5 PB/day down); proxying bytes through your stateless API would saturate its network before doing anything useful. Presigned URLs hand the byte-transfer to object storage so your API only touches small metadata.
</details>

## Quiz

<details>
<summary>1. Why store bytes in object storage and only metadata in a DB, rather than both in the DB?</summary>
The byte volume is unbounded and huge (300 TB/day up, 1.5 PB/day down) — a DB can't hold or serve that, and you'd pay its per-query cost for bytes. Object storage is built for exactly this: immutable objects, cheap massive storage, resumable/multipart, durable. The DB holds the *small, hot, relational* metadata (owner, folder, permissions, checksum) that needs queries/joins. Each store is used for what it's good at.
</details>

<details>
<summary>2. Why resumable multipart upload for the 2GB max file, not a single PUT?</summary>
A single PUT requires the whole object to succeed atomically — one dropped packet means restarting 2 GB and, if buffered in server RAM, it doesn't fit. Multipart splits into chunks (e.g., 8MB) uploaded in parallel, retried independently, and only the failing parts restart. This makes uploads robust to unreliable networks and allows true streaming/throughput, and avoids buffering the whole file server-side.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A user deletes a shared file that others have permissions on, and a "trash" feature must let the owner recover it for 30 days. Meanwhile a storage-accounting report says "total used bytes per user" should be cheap. Design the *metadata* model for: (1) the parent/children tree with soft-delete + trash, (2) shared permissions on folders that cascade, and (3) per-user quota (used bytes) that stays accurate when files are deleted or shared. Identify the two queries that will get slow at scale and how you'd index them.

<details>
<summary>Reference reasoning</summary>
(1) **Soft delete** with a `deleted_at` column (and a trash retention cutover) — delete is an UPDATE that sets `deleted_at`, not a hard row delete, so it's recoverable for 30 days. A scheduled job hard-deletes expired rows. (2) Permissions: a `permissions(file_id, user_id, level)` join-table plus folder inheritance via `parent_id`; enforce **effective permission** at access time by walking/checking ancestors (or materialize/denormalize an ACL for performance). (3) Per-user quota: **pre-aggregate** a `user_storage(user_id, bytes)` that is incremented/decremented on upload/delete (and on version change) — a "materialized counter," updated transactionally with the file row so it stays consistent, rather than summing files on every request. The two hard queries: "list files in folder" (needs index on `(parent_id)` plus `deleted_at IS NULL`) and "sum bytes per user" (needs the pre-aggregated counter because summing millions of file rows per request is too slow). The judge: you model soft-delete, cascade permissions via the tree, and a quota as a maintained counter, and you index the two hot reads.
</details>

## Further Reading

- Object storage concepts in [[Object Storage]].
- Resumable/multipart transfers and checksum integrity are standard S3 semantics.

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
