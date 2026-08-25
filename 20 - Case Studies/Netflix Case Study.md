---
title: "Case Study — Netflix"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[CDN]]"
  - "[[Object Storage]]"
  - "[[Cloud Fundamentals]]"
  - "[[Backpressure]]"
  - "[[Replication]]"
tags:
  - case-study
  - streaming
  - cloud
  - cdn
  - media
---

# Case Study — Netflix

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Netflix's internals.

**Primary pattern it teaches:** **a media pipeline that turns a source video into a globally served, CDN-delivered adaptive stream.** Netflix is the classic case for "how does one video become thousands of versions cached at the edge near every user, delivered over unreliable networks?" It also famously teaches **cloud resilience and chaotic engineering**.

## Known Facts
- Runs on **AWS** and is famous for **chaos engineering** (Chaos Monkey) — documented publicly and widely.
- Uses a **CDN (Open Connect)** with appliances placed close to ISPs to serve the bulk of video — documented. The origin handles only cache misses.
- Uses **adaptive bitrate (ABR)** streaming: the client selects among multiple quality **encodings (ladder)** based on network conditions — the standard DASH/HLS-style model, documented.
- Video is delivered via **HTTP over a CDN**, not a proprietary transport — documented.
- **Transcoding** (encoding source into multiple resolutions/bitrates) is a core, documented pipeline step.

## Inferred Architecture
> [!note] Inference
> Reconstruction from public engineering talks and observable behavior.

- A **source → transcode → package → CDN** pipeline: master files are encoded into a ladder, segmented into chunks, then pushed to CDN nodes.
- **Object storage** for master/source files; the CDN cache holds the hot segmented chunks near users (see [[Object Storage]]).
- A **control plane** (API/streaming session) tells the client which chunks to fetch; media is a separate data plane served from the CDN.
- **Reactive/backpressure-aware services** on the request path, given Netflix's documented reactive systems work.

## Educational Simplification
> [!note] Simplification
> Model Netflix as: **a transcoding pipeline converts a master video into a ladder of resolutions, segments it into short chunks, pushes the chunks into a CDN at the edge, and the client fetches chunks over HTTP, switching resolutions based on measured bandwidth.** Origin + AWS do the compute and storage; the CDN does the heavy serving. The real system is far more complex, but pipeline + CDN + ABR is the transferable shape.

## Problem
Build a streaming service that:
- lets **millions of users** watch video simultaneously, globally;
- plays smoothly over **variable, lossy internet connections**;
- doesn't cost a fortune in bandwidth to deliver;
- survives **cloud and datacenter failures** gracefully.

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Bandwidth** | Enormous; must use CDN to offload origin |
| **Playback quality** | Adapt to network; no buffering |
| **Scale** | Global, millions concurrent |
| **Availability** | Survive partial failure (chaos) |
| **Cost** | CDN + storage economics matter |
| **Latency** | Low start-up time (first frame fast) |

## Architecture
```mermaid
flowchart LR
    Master[(Master Video - Object Storage)]
    Master --> T[Transcoding Pipeline]
    T --> L1[Ladder - 4K]
    T --> L2[Ladder - 1080p]
    T --> L3[Ladder - 720p]
    T --> L4[Ladder - SD]
    L1 --> S[Segmenter]
    L2 --> S
    L3 --> S
    L4 --> S
    S -->|push chunks| CDN[CDN Edge Nodes]
    CDN -->|HTTP adaptive chunks| C[Client]
    C -->|selects next chunk by bandwidth| CDN
    API[Streaming Control Plane] --> C
    C -->|metrics| API
```
*Simplified.* One master becomes a resolution ladder, segmented into chunks, pushed to CDN edges; the client pulls chunks over HTTP and switches resolution as bandwidth changes.

## Data
- **Master files** (big, rarely read) live in **object storage** — cheap, immutable (see [[Object Storage]]).
- **Transcoded ladders** are stored/segmented and served from the **CDN cache** at the edge.
- **Chunk addressability:** each chunk is a fetchable URL; adaptive bitrate picks the right chunk per quality — this is [[CDN]]-friendly because chunks are cacheable, content-addressed, immutable.
- **Streaming metadata** (catalog, profiles) is relational/API data, separate from media.

## Communication
- **Control vs. data plane:** the API tells the client what to watch and how (manifest); the media flows separately from the CDN. Decoupling these is the key.
- **HTTP-based** media fetch makes it cacheable and CDN-compatible (no custom protocol).
- **Adaptive bitrate (ABR) is a feedback loop:** client measures bandwidth, picks the highest sustainable quality, and switches — the client is part of the control loop.

## Scaling
- **The CDN is the scaling lever:** pushing content to the edge means the origin/AWS never sees most traffic — you scale by adding CDN capacity, not servers (see [[CDN]]).
- **Transcoding is bursty CPU/GPU work** → a **pipeline with queues** and [[Backpressure]] (ingest → encode → package) so spikes don't overwhelm.
- **Segmentation decouples:** transcoding ahead of demand (precompute) vs. just-in-time, balancing storage cost vs. latency.
- **Read-heavy immutable chunks** are trivial to cache and replicate.

## Reliability
- **Chaos engineering** (Chaos Monkey): Netflix deliberately kills instances/regions to prove services survive — teaches that you must **engineer for failure, not just test it**.
- **Stateless services + replicated state:** request-path services are stateless; state lives in replicated stores.
- **CDN redundancy:** multiple edges/regions; a lost edge redirects to another.
- **Graceful degradation:** if one quality is unavailable, ABR falls back — the client adapts rather than failing.

## Security
- **DRM** on video content to prevent piracy (a streaming-specific concern).
- **AuthN/Z** on the control plane (whose account can stream what).
- **CDN/tokenized URLs** to limit hotlinking and theft.
- **Edge WAF/DDoS** protection on the API.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Bandwidth cost | Low | CDN offloads origin |
| Quality adaptation | Excellent | ABR ladder |
| Start-up latency | Good | low-res chunks first |
| Storage cost | High | many ladders/segments |
| Pipeline complexity | High | transcode/packaging |
| Failure tolerance | Excellent | chaos engineering |

## Lessons
- **Separate control plane from data plane:** the API coordinates; the CDN serves. This decouples scaling and is widely applicable.
- **The CDN + content-addressing pattern turns hot content into cacheable static objects** — the highest-leverage scaling move for read-heavy media (see [[CDN]]).
- **Precompute what you can; queue the rest:** batch/pipeline heavy compute (transcoding) with [[Backpressure]], don't do it synchronously per request.
- **Client-side adaptation beats perfect server prediction:** ABR lets the client pick quality — a robust design principle for variable networks.
- **Chaos engineering is how you earn reliability:** deliberately break things to prove your system survives.

---
> [!info] Related
> [[Case Studies Index]] · [[YouTube Case Study]] · [[Cloudflare Case Study]] · [[GitHub Case Study]]
