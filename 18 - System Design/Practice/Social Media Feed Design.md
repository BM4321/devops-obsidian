---
title: "Social Media Feed Design"
type: practice
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Caching]]"
related:
  - "[[System Design Practice Index]]"
  - "[[Caching]]"
  - "[[Pub-Sub]]"
  - "[[Consistency Models]]"
  - "[[When Complexity Is Justified]]"
tags:
  - practice
  - system-design
  - feed
---

# Social Media Feed Design — Exercise

> [!exercise] Exercise
> Design a **social media feed**: each user sees the latest posts from people/accounts they follow, newest-first. A celebrity (5M followers) posts and **millions of followers must see it**. Target **100M MAU, 20M DAU**. The two candidate strategies are **fan-out on write** (push each post to every follower's inbox) vs. **fan-out on read** (fetch on demand when a user opens the app).

## Scenario

The quintessential read-heavy, high-fan-out system. The design hinges on **where you do the fan-out** — at write time (precompute every follower's feed) or read time (compute the feed on demand). Most production systems use a **hybrid**.

## Requirements (confirm)

- **Functional:** ingest a post, distribute it to followers' feeds, return a user's timeline newest-first, handle unfollow/follow/block.
- **Scale:** 20M DAU, 30M posts/day, reads (feed loads) several per DAU, some accounts with >10M followers.
- **NFRs:** feed load latency low (user-facing); a celebrity's post should reach followers quickly; consistency: should a follower see a post *immediately*? (usually: best-effort, near-instant).

> [!hint] Hint
> Pure fan-out-on-write is *impossible* for a celebrity with 10M followers — writing 10M rows for one post is too expensive and slow. Pure fan-out-on-read is slow for a heavy user following 10k accounts (you'd fetch 10k timelines and merge). The answer is a **hybrid**: fan-out-on-write for most, fan-out-on-read (or "pull" for high-follower celebrities). Name the exact threshold and the cache that makes the hybrid fast.

## Expected reasoning

You should: estimate read (feed loads) vs write (posts) rates; identify **fan-out amplification** as the bottleneck; design a **hybrid**: a user's feed is an **inbox** (a list of post ids in Redis/cache) populated on write for normal users, but high-follower accounts push a *signal* that followers **pull** on read (or a delayed merge); serve the timeline from a **cache** keyed by user id; keep **bounded feed** (top N=500) and page by cursor. Handle follow/unfollow and blocks in both the write and read paths.

## Evaluation criteria

- [ ] Named fan-out as the core problem.
- [ ] Explained why *neither* pure strategy scales, with numbers.
- [ ] Designed a hybrid with the celebrity threshold.
- [ ] Used a cache/inbox model and estimated its size.
- [ ] Handled consistency (when does a follower see a post) explicitly.
- [ ] Covered a failure (cache miss) and the timing semantics.

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** read (load feed) dominates; fan-out is the real bottleneck; "immediate" for celebrity posts is best-effort, not hard real-time.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Feed loads/day | 20M × ~10 ≈ 200M/day → ~2.3k rps avg, ~20k peak |
> | Posts/day | 150M |
> | Follows per average user | ~300 |
> | Celebrity | 10M followers |

**Write fan-out cost:** a celebrity's post = 10M feed writes → seconds of work, too slow. **Read fan-out cost:** a user following 10k accounts would fetch+merge 10k on every load → too slow. Neither pure strategy works.
>
> **Hybrid design:**
> - **Fan-out on write** for *most* followers: when a user posts, prepend the post id to each follower's **inbox** (cache). This is bounded: cap the inbox at ~500–1000 ids, keep the tail via paging/DB.
> - **Celebrity threshold**: accounts above a follower count (e.g., >10M) are **not** written to every inbox. Instead, on feed load, the client *pulls* those accounts' recent posts and merges. This bounds the per-post write to a manageable ceiling.
> - **Inbox = cache** (Redis) keyed by user id; post *content* in a separate content store/DB; feed load reads the id list from cache and content on miss.
> - **Follow/unfollow/block** update the write-fanout membership and the pull list.
>
> **Push vs. pull when:** celebrity posts arrive with slight delay (pull-on-read) — acceptable. Normal posts appear immediately (push on write).
>
> **Failure:** cache cold → rebuild inbox from a follower-graph fanout replay or DB; feed degrades to a slower merge but stays correct.

```mermaid
flowchart TB
    U[User posts] --> API
    API -->|normal| WB[Write fan-out → followers' inboxes]
    API -->|celebrity| PULL[Publish signal; followers pull on read]
    WB --> INBOX[(Feed cache per user)]
    READ[Feed load] --> INBOX
    READ --> PULL
    READ --> CONTENT[(Post content cache/DB)]
```

<details>
<summary>Why hybrid (one-liner)</summary>
Write-fanout is fast to read but impossible for 10M-follower accounts; read-fanout is scalable for anyone but slow for heavy followers. The hybrid uses write-fanout for the 99% and read-pull for celebrities, so each path is bounded and fast.
</details>

## Quiz

<details>
<summary>1. Why can't you fan out on write to a 10M-follower celebrity, and why can't you fan out on read for a user following 10k accounts?</summary>
Fan-out-on-write for a celebrity = **10M inbox writes per post** — slow and storage-explosive; the write itself becomes the bottleneck. Fan-out-on-read for a heavy follower = **fetch + merge 10k accounts on every load** — the merge is O(follows) and too slow for a user-facing read. Each strategy is great at one thing and collapses at the opposite scale, hence the hybrid.
</details>

<details>
<summary>2. Why is the inbox cache sized to ~500 rather than unlimited?</summary>
Users only ever scroll a finite window — keeping the *entire* history in a hot cache is wasteful. A bounded inbox (~500 ids) captures the visible timeline; anything older pages from the DB. This bounds cache size to ~500 × (number of users) and keeps the hot path small and fast, matching the actual read pattern.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A user who followed a toxic account and *blocked* it, then a shared feed, and a "suggested reorder" (algorithmic ranking) is now requested, plus a "mute for 24h". The naive hybrid makes *ranking* and *blocking* hard because the inbox is a flat id list. Redesign so that (1) blocking is enforced across all fanout, (2) ranking can reorder a feed without re-fan-out, and (3) temporary mute is reversible without a full rebuild. What data model do you switch to, and what's the new price you pay?

<details>
<summary>Reference reasoning</summary>
The flat id list can't express ranking or exclusions cheaply. Move to a model where the inbox stores **feed-events/timestamps** and the *reader* applies **filters (block, mute) and ranking** at read time over the candidate set. Blocks/mutes become a **membership/permission lookup** (blocklist, mutelist) applied when materializing the feed — reversible instantly (no re-fanout). Ranking becomes a **score (recency + affinity)** computed at read over the candidate ids, so changing the algorithm doesn't re-write inboxes. Price you pay: **read cost rises** (you now merge, filter, and score rather than serve a static list) — offset by caching the *ranked* result per user and invalidating on new content. The judge: you moved from "storage as the source of truth for feed order" to "event-log + read-time rank/filter," which is far more flexible but shifts work to the read path and needs a per-user cache to keep reads fast.
</details>

## Further Reading
[[Caching]] · [[Pub-Sub]] · [[Consistency Models]] · [[When Complexity Is Justified]] · [[Capacity Estimation]]

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
