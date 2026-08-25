---
title: "Architecture Fundamentals"
type: concept
stage: "Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Software Development Lifecycle]]"
  - "[[Functional vs Non-Functional Requirements]]"
related:
  - "[[Architecture Principles]]"
  - "[[System Design Approach]]"
tags:
  - concept
---

# Architecture Fundamentals

## Definition
The set of high-level structural decisions about a system's components, their relationships, and the principles governing their design and evolution — made to satisfy functional and non-functional requirements under constraints.

## Why It Exists
Architecture is the skeleton. It determines how well the system meets its NFRs (performance, scalability, reliability, security, cost) and how cheaply it can evolve. Bad architecture is a tax you pay every day forever; good architecture is invisible.

## Mental Model
Architecture is choosing **where the seams go** and **which way the arrows point**. Seams separate what changes fast from what changes slow; arrows decide what depends on what. Everything else (frameworks, libraries) hangs on that skeleton.

## How It Works
The architectural process:
1. Gather functional + non-functional requirements.
2. Identify constraints and risks.
3. Model the domain (the problem space).
4. Choose structural patterns (monolith vs services; layers; event-driven).
5. Choose technology with explicit tradeoffs.
6. Record decisions in ADRs.
7. Validate against requirements, iterate.

Key dimensions an architect reasons about:
- **Modularity** — how to split into components.
- **Connections** — how components communicate (sync/async, direct/broker).
- **Data** — where state lives, consistency model.
- **Failure** — what happens when each part dies.
- **Evolution** — how to change without breaking.

## Example
The chat app's architecture questions, *before* any code:
- Monolith vs microservices? → Start monolith, modular seams. See [[Modular Monolith]].
- Sync vs async messaging? → Real-time needs both (WebSocket + queue).
- Where does message history live? → PostgreSQL; Redis for hot presence.
- What if Redis dies? → degrade presence, keep messaging via DB.

## Common Mistakes
- Choosing components to look "modern" rather than to meet a stated requirement.
- Ignoring NFRs until it's too late.
- Letting framework conventions dictate the architecture.
- Optimizing for scale you don't have (premature distributed systems).

## When To Use
Every project. The effort scales with risk and longevity.

## Related Concepts
[[Architecture Principles]] · [[Architecture Decision Records]] · [[System Design Approach]] · [[Software Architecture Roadmap]]

## Quiz
<details>
<summary>Why do NFRs matter more than features in choosing architecture?</summary>
Features can be added in code, but architecture fixes quality attributes (scale, latency, security). NFRs set the constraints that the architecture must satisfy; the same feature is architected entirely differently under different NFRs.
</details>

## Senior Engineer Challenge
> [!challenge] Challenge
> A product manager hands you a list of features for a chat app and says "just pick a stack, keep it simple." Without knowing the NFRs — target users, latency, offline requirements, scale — you cannot choose meaningfully. List the 5 NFR questions you must answer before any architecture decision, and explain how each would change the design.

## Further Reading
- **Software Architecture in Practice** (Bass, Clements, Kazman) — why: the standard treatment of architecture as a set of quality attributes and tactics.
- **Fowler's bliki on "Who Needs an Architect?"** — why: clarifies the role's responsibilities beyond drawing boxes.
