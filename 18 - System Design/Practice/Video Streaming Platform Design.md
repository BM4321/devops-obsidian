---
title: "Video Streaming Platform Design"
type: practice
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[CDN]]"
related:
  - "[[System Design Practice Index]]"
  - "[[CDN]]"
  - "[[Object Storage]]"
  - "[[When Complexity Is Justified]]"
  - "[[Capacity Estimation]]"
tags:
  - practice
  - system-design
  - video
  - streaming
---

# Video Streaming Platform Design — Exercise

> [!exercise] Exercise
> Design a **video streaming platform** (like YouTube/Netflix-lite): users upload videos and stream them. Target **10M DAU**, **200M views/day**, average video **5 minutes** at **720p (~1.5–4 Mbps)**. The moment you estimate *bandwidth*, the architecture is forced: this is the system where the **bandwidth/CDN** complexity is *genuinely* justified (contrast with [[URL Shortener Design]], where it isn't).

## Scenario

The bandwidth-dominant design. Almost everything follows from one number: **concurrent streaming × per-stream bitrate**. At 1M concurrent 720p streams you're at ~4 Gbps+ of edge egress *per region* — that's why streaming needs a **CDN** and an **encoding ladder** and **adaptive bitrate (ABR)**, none of which the URL-shortener needed. The metadata/catalog plane is a separate, simpler problem.

## Requirements (confirm)

- **Functional:** upload → encode → publish; browse/catalog; stream a video with adaptive quality; seek/resume.
- **Scale:** 10M DAU, 200M views/day, ~50k uploads/day; peak concurrent streams ~**1M**; avg bitrate 2 Mbps → peak egress **~2 Tbps**.
- **NFRs:** stream start fast (small first buffer), adapt quality to the viewer's bandwidth, durable uploads, cost-aware (egress is the expensive thing).

> [!hint] Hint
> Do the **bandwidth estimate FIRST** and let it drive everything. 1M concurrent × 5 Mbps ≈ **5 Tbps** — that number is the whole point. You literally cannot serve that from your origin servers; it *forces* a CDN, adaptive bitrate (don't send 4K to a phone), and an encoding ladder. The metadata plane (videos, users, comments) is a separate, ordinary web scale problem. Separate the two cleanly.

## Expected reasoning

You should: estimate the egress (concurrent × bitrate) and *see* that CDN + ABR + encoding are mandatory; design the **upload** (async, chunked, to object storage) and an **encoder/transcoder** (produce multiple renditions 240p→4K; this is CPU/GPU heavy and async); design the **catalog/metadata** (a web-scale app: API + cache + DB); design the **streaming path** (CDN at the edge serving HLS/DASH segments from object storage, with an **ABR manifest** the client picks quality from); handle **seek/partial** (byte-range or segment-based). Estimate upload and egress. Justify CDN with the number, not habit.

## Evaluation criteria

- [ ] Estimated egress bandwidth and let it *force* the CDN/ABR/encode decisions.
- [ ] Separated the metadata plane from the media/egress plane.
- [ ] Designed the encode/transcode pipeline (background, from object storage).
- [ ] Used ABR + segmented streaming (HLS/DASH) with a CDN.
- [ ] Handled seek, thumbnails/preview, and a failure (CDN node dies, upload interrupted).
- [ ] Contrasted why CDN is justified *here* but not in the URL shortener.

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** egress is the dominant cost and the architectural driver; uploads are background-heavy; catalog is ordinary web scale.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Peak concurrent streams | ~100M |
> | Avg bitrate (ABR mix) | ~3–5 Mbps |
> | **Peak egress** | **100M × 5 Mbps ≈ 500 Tbps → needs a massive CDN** |
> | Uploads/day | 50k × 100 MB avg ≈ 5 TB/day to object storage |
> | Storage (3yr) | ~5 TB/day × 1095 ≈ ~5.5 PB (object storage) |
>
> **Bottleneck:** **egress bandwidth** — this single number forces CDN + ABR + encoding.
>
> **Design:**
> - **Upload:** chunked/resumable into **object storage**; a **transcode pipeline** (background workers, GPU) reads the source, produces multiple **renditions** (360p→4K) and **segments** (HLS/DASH), writes results to object storage, and updates metadata.
> - **Catalog/metadata plane:** a normal web-scale app — **API + cache** for `GET /videos`, search, comments; this is ordinary DB+cache, *not* the hard part.
> - **Streaming/egress plane:** clients fetch an **ABR manifest** (HLS/DASH) that lists renditions + segments; segments are served from the **CDN** cached from object storage. The CDN absorbs the ~5 Tbps by putting popular bytes at the edge; origin only ever serves cache misses. **Adaptive bitrate** lets the client pick 360p→4K to match its connection — dramatically lowering *your* egress and the user's buffering.
> - **Seek/resume:** segment-based (HLS/DASH segments are independently fetchable) → seeking requests just the target segment, not the whole file.
>
> ```mermaid
> flowchart TB
>     UPLOAD[Upload] --> OS[(Object storage)]
>     OS --> ENC[Encode / transcode workers]
>     ENC --> OS
>     CAT[Catalog API + DB] --> PLAYER[Client / player]
>     Player -- ABR manifest --> MAN[(Manifest / CDN)]
>     MAN --> SEG[(Video segments via CDN)]
>     SEG -. miss .-> OS
> ```
>
> <details>
> <summary>Why CDN is *justified* here but not for the URL shortener (the point of this exercise)</summary>
> The URL shortener's numbers (10k rps, 1 GB working set) didn't cross the bandwidth/geo threshold, so its CDN was unjustified. Here the estimate is **~5 Tbps of egress** — a single origin cannot serve that, so the CDN **is** the bottleneck-relief mechanism the numbers demand. Same decision rule, opposite answer. That's [[When Complexity Is Justified]] in action.
> </details>

## Quiz

<details>
<summary>1. Why is adaptive bitrate (ABR) essential, not just nice-to-have, for egress?</summary>
Sending 4K to a viewer on a slow connection **wastes egress** (the expensive resource) and buffers badly. ABR's manifest lets the client **pick the smallest rendition that fits its bandwidth**, so the *viewer* receives a lower-bitrate rendition → **you send fewer bytes** (lower egress cost) and they buffer less. It's a bandwidth-optimization and UX mechanism at once, and with ~5 Tbps peak, egress is the thing you're trying to spend wisely.
</details>

<details>
<summary>2. Why is the transcode step done in the background / asynchronously, and why are renditions pre-computed rather than encoded on-demand?</summary>
Transcoding is **CPU/GPU-heavy and slow** — doing it synchronously in the upload request would hang the API. It runs as a **background worker** off object storage. And renditions are **pre-computed for all qualities**, because a viewer shouldn't wait for encoding when they hit play; on-demand transcoding would add seconds of latency on the critical streaming path. Pre-computing trades storage + encoding cost for fast, always-ready streaming — the standard trade.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A *live* event streams to **5M concurrent viewers** (not pre-recorded, so no pre-computed renditions). Live has **no seek-back within the live buffer and no re-encode-all option**. (1) How does live differ from VOD in your encoding/ABR pipeline? (2) The CDN must deliver to 5M without a stampede when segments refresh each second — describe the caching of a *live* segment and how you prevent **thundering-herd / stampede** on the origin when a hot segment is republished. (3) You must support **low-latency** (seconds, not tens of seconds) — what protocol/feature handles that and what does it cost?

<details>
<summary>Reference reasoning</summary>
(1) Live can't precompute — you **encode each rendition in real time** from the ingest feed (low-latency protocol like LL-HLS/WebRTC) and publish segments as they're produced; the ABR ladder is generated on the fly per rendition, not upfront. (2) Segment stampede: at live events all viewers hit the **same new segment** at once; you avoid hammering the origin by (a) making the CDN **cache the segment with a short TTL and `stale-if-error`**, (b) **request coalescing / single-flight** at the origin (one upstream fetch fans out to many CDN nodes), and (c) serving a **default/placeholder** segment during the brief gap so a not-yet-available segment doesn't cascade retries. The CDN + single-flight + placeholder prevents the stampede. (3) Low latency: **chunked/LL-HLS** (or WebRTC) breaks segments into smaller chunks published sooner, so the client starts playback with a **few hundred ms–2s** of buffer instead of a 6–10s full segment. The cost: **more origin hits, more complexity, tighter CDN config**, and smaller TTFB buffers that make clients more sensitive to any delay — that's the trade of latency vs. bandwidth/concurrency ease.
</details>

## Further Reading
[[CDN]] · [[Object Storage]] · [[When Complexity Is Justified]] · [[Capacity Estimation]] · [[System Design Approach]]

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
