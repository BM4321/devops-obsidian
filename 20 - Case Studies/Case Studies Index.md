---
title: "Case Studies Index"
type: case-study
status: learning
related:
  - "[[WhatsApp Case Study]]"
  - "[[Telegram Case Study]]"
  - "[[Discord Case Study]]"
  - "[[Slack Case Study]]"
  - "[[Signal Case Study]]"
  - "[[Matrix Case Study]]"
  - "[[GitHub Case Study]]"
  - "[[Netflix Case Study]]"
  - "[[Uber Case Study]]"
  - "[[YouTube Case Study]]"
  - "[[Cloudflare Case Study]]"
  - "[[Stripe Case Study]]"
tags:
  - case-study
  - index
  - architecture
---

# Case Studies Index

This is the hub for the Case Studies section. Each study takes a well-known system and uses it as a lens to teach **general, transferable architecture principles** — not to reverse-engineer secret internals.

> [!warning] The Method (Known / Inferred / Simplified)
> No external case study can truthfully describe a company's private internals. Instead, every study below is split into three honest layers, and every claim is labeled:
>
> - **Known Facts** — publicly documented and verifiable (official engineering blogs, papers, talks, docs, press).
> - **Inferred Architecture** — *reasonable* inferences from public evidence (job postings, leaked/documented behavior, observable scale), clearly marked as inference, not fact.
> - **Educational Simplification** — a cleaned-up, teachable model that trades fidelity for clarity, explicitly labeled so you never confuse it with the real thing.
>
> The analysis sections (`Problem`, `Requirements`, `Architecture`, `Data`, `Communication`, `Scaling`, `Reliability`, `Security`, `Tradeoffs`, `Lessons`) analyze the **educational model**, then the `Lessons` section extracts the reusable principles.

## The Case Studies

| Study | Primary pattern it teaches | Best for learning |
|-------|----------------------------|-------------------|
| [[WhatsApp Case Study]] | E2EE + presence + global message fan-out | Realtime messaging at planetary scale; end-to-end encryption's cost |
| [[Telegram Case Study]] | Cloud-synced multi-device messaging, server trust | Consistency vs. security tradeoff; multi-device sync |
| [[Discord Case Study]] | Sharded gateway + voice routing | WebSocket sharding; latency-sensitive realtime |
| [[Slack Case Study]] | Websocket gateway + channel/thread event model | Message ordering; presence; typed event streams |
| [[Signal Case Study]] | Minimal-metadata E2EE, forward secrecy | Threat modeling; what metadata reveals |
| [[Matrix Case Study]] | Decentralized federation + event sourcing | Federation; event-store as source of truth; rooms |
| [[GitHub Case Study]] | Monolith + heavy caching + events | When a monolith is right; write-behind caching; event webhooks |
| [[Netflix Case Study]] | CDN + media pipeline + cloud resilience | Streaming pipelines; chaotic engineering |
| [[Uber Case Study]] | Geo-hashing + event-driven matching | Geospatial sharding; dispatch/matching at scale |
| [[YouTube Case Study]] | CDN + transcoding pipeline | Video pipelines; adaptive bitrate; storage tiers |
| [[Cloudflare Case Study]] | Edge network + DDoS + anycast | Edge compute; DDoS; BGP/anycast |
| [[Stripe Case Study]] | Idempotency + financial consistency | Financial correctness; [[Idempotency]]; payments |

## Suggested Reading Path

1. Start with **two contrasting messaging systems**: [[Signal Case Study]] (minimal-metadata, pure E2EE) vs. [[Telegram Case Study]] (cloud-sync, server-trusted). These make the E2EE-vs-convenience tradeoff concrete.
2. Then **realtime infrastructure**: [[Discord Case Study]] (sharded gateway) and [[Slack Case Study]] (event model).
3. Then **global serving**: [[Netflix Case Study]] and [[YouTube Case Study]] (CDN + pipeline), then [[Cloudflare Case Study]] (the edge itself).
4. Then **stateful scale + consistency**: [[Uber Case Study]] (geo + events), [[Stripe Case Study]] (idempotency + money).
5. Then **federation & monoliths**: [[Matrix Case Study]] and [[GitHub Case Study]].

## Cross-Cutting Concept Map

The same concepts recur throughout. Link each to its concept note as you go:

- [[Idempotency]] — Stripe, Uber, WhatsApp (retries).
- [[CDN]] — Netflix, YouTube, Cloudflare, Slack (assets).
- [[Event-Driven Architecture]] — Uber, GitHub, Slack (webhooks), Discord (events).
- [[Sharding]] — Discord (gateway), Uber (geo), Matrix (rooms).
- [[Real-Time Systems]] — WhatsApp, Telegram, Discord, Slack, Signal, Matrix.
- [[WebSocket Connections]] — the realtime messaging family.
- [[Presence]] — WhatsApp, Slack, Discord.
- [[Encryption]] — WhatsApp, Signal, Telegram (secret chats), Matrix (E2EE).
- [[Message Queues]] / [[Pub-Sub]] — Uber, GitHub, WhatsApp (fan-out), Discord.
- [[CAP Theorem]] / [[Consistency Models]] — Telegram, Matrix, Stripe.
- [[Replication]] — almost everything, for availability.
- [[Backpressure]] — YouTube/Netflix transcoding, realtime message flows.
- [[Consensus]] — Matrix federation, replicated event ordering.

## How To Use This Section

- Each study's `Educational Simplification` is the model you should be able to **draw and explain from memory**.
- Each `Lessons` section lists rules you can **apply to your own designs** — treat these as the "take-home".
- The Mermaid diagrams are **teachable models**, not blueprints of the real system.

---
> [!info] Templates
> Studies follow the [[Case Study Template]]. See [[System Design Approach]] to combine them with the design process.
