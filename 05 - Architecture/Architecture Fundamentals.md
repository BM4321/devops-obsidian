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

## Explain It Yourself
> Without looking at the note, explain: "What is architecture, and why do NFRs matter more than features in choosing it?" Then explain the mental model of 'where the seams go and which way the arrows point'.

## Common Wrong Mental Models
- **Wrong:** "Architecture is about picking a stack/framework."
  **Correct:** Architecture is the high-level structural decisions (components, relationships, principles) that satisfy NFRs. Frameworks hang on that skeleton; they don't define it.
- **Wrong:** "Features drive architecture."
  **Correct:** Features can be added in code, but architecture fixes quality attributes (scale, latency, security). NFRs set the constraints the architecture must satisfy — the same feature is architected differently under different NFRs.
- **Wrong:** "Architecture is a one-time upfront diagram."
  **Correct:** It's an ongoing set of decisions, recorded in ADRs, validated against requirements, and evolved as the system grows.
- **Wrong:** "More complexity = more 'architected'."
  **Correct:** Good architecture is the *minimum* structure that meets the NFRs. Premature distributed systems (optimizing for scale you don't have) is a common mistake.

## Scenarios

### Scenario 1: "A PM says 'just pick a stack, keep it simple'"
**Situation:** You're asked to choose architecture without NFRs.

**Reasoning:** Without knowing target users, latency, offline needs, and scale, you can't choose meaningfully.

**What you'd do:** Ask the 5 NFR questions (users, latency, offline, scale, security) before any decision. See the Senior Challenge above.

### Scenario 2: "The team chose microservices to look modern"
**Situation:** Components chosen for fashion, not requirements.

**Reasoning:** This is premature distributed systems — complexity without a stated need.

**What you'd do:** Start with a modular monolith; split into services only when a real requirement (independent scaling, team ownership) demands it. See [[Modular Monolith]].

### Scenario 3: "The framework dictates the architecture"
**Situation:** Framework conventions drive the design.

**Reasoning:** The framework should serve the architecture, not define it.

**What you'd do:** Decide the seams and dependency direction first; choose a framework that fits, not one that dictates.

## Progressive Exercises
1. **Beginner:** Identify the NFRs that would change a chat app's architecture.
2. **Intermediate:** For a given feature set, list the 5 NFR questions and how each changes the design.
3. **Advanced:** Take a 'modern-looking' architecture and justify whether the complexity is warranted.
4. **Engineering:** Produce the architecture fundamentals for a chat app: seams, dependency direction, data, failure, and evolution.

## Reasoning Quiz
<details>
<summary>1. Why do NFRs matter more than features in choosing architecture?</summary>
Features can be added in code, but architecture fixes quality attributes (scale, latency, security). NFRs set the constraints the architecture must satisfy; the same feature is architected entirely differently under different NFRs.
</details>

<details>
<summary>2. What does 'where the seams go and which way the arrows point' mean?</summary>
Seams separate what changes fast from what changes slow; arrows decide what depends on what. This skeleton determines how cheaply the system can evolve and how well it meets NFRs.
</details>

<details>
<summary>3. Why is 'more complexity = more architected' wrong?</summary>
Good architecture is the minimum structure that meets the NFRs. Premature distributed systems (optimizing for scale you don't have) add cost and complexity without a stated need.
</details>

<details>
<summary>4. Why is architecture an ongoing process, not a one-time diagram?</summary>
It's a set of decisions recorded in ADRs, validated against requirements, and evolved as the system grows. It's not a static upfront artifact.
</details>

## Explain It Yourself
> Without looking at the note, explain: "What is architecture, and why do NFRs matter more than features in choosing it?" Then explain the mental model of 'where the seams go and which way the arrows point'.

## Common Wrong Mental Models
- **Wrong:** "Architecture is about picking a stack/framework."
  **Correct:** Architecture is the high-level structural decisions (components, relationships, principles) that satisfy NFRs under constraints. Frameworks hang on that skeleton; they don't define it.
- **Wrong:** "Features drive architecture."
  **Correct:** Features can be added in code, but architecture fixes quality attributes (scale, latency, security). The same feature is architected entirely differently under different NFRs.
- **Wrong:** "Architecture is a one-time upfront diagram."
  **Correct:** It's a set of decisions that evolve. You record them in ADRs and revisit as requirements and constraints change.
- **Wrong:** "More architecture is always better."
  **Correct:** Architecture effort should scale with risk and longevity. Over-architecting (premature distributed systems) is a common failure.

## Scenarios

### Scenario 1: "A PM says 'just pick a stack, keep it simple'"
**Situation:** You're asked to choose a stack without knowing the NFRs.

**Reasoning:** Without NFRs (users, latency, offline, scale), you can't choose meaningfully.

**What you'd do:** Ask the 5 NFR questions first (target users, latency, offline requirements, scale, reliability) — each changes the design. See the Senior Challenge above.

### Scenario 2: "The system can't scale after launch"
**Situation:** A feature works but the architecture can't meet scale.

**Reasoning:** NFRs were ignored until too late.

**What you'd do:** Identify NFRs up front; choose architecture to satisfy them. Retrofitting scale is expensive.

### Scenario 3: "The framework dictates the architecture"
**Situation:** The codebase is shaped by framework conventions, not requirements.

**Reasoning:** Framework conventions drove the design.

**What you'd do:** Choose the framework to serve the architecture, not the reverse.

## Progressive Exercises
1. **Beginner:** List the 5 NFR questions you'd ask before any architecture decision.
2. **Intermediate:** For a chat app, identify the NFRs and how each would change the design.
3. **Advanced:** Take a feature list and produce the architecture questions (monolith vs services, sync vs async, data, failure, evolution).
4. **Engineering:** Produce the architecture for a chat app from NFRs, recording decisions in ADRs.

## Reasoning Quiz
<details>
<summary>1. Why do NFRs matter more than features in choosing architecture?</summary>
Features can be added in code, but architecture fixes quality attributes (scale, latency, security). NFRs set the constraints the architecture must satisfy; the same feature is architected entirely differently under different NFRs.
</details>

<details>
<summary>2. What does 'where the seams go and which way the arrows point' mean?</summary>
Seams separate what changes fast from what changes slow; arrows decide what depends on what. Architecture is choosing these boundaries and dependencies — everything else hangs on that skeleton.
</details>

<details>
<summary>3. Why is architecture a set of evolving decisions, not a one-time diagram?</summary>
Requirements and constraints change. You record decisions in ADRs and revisit them as the system evolves, rather than treating the initial diagram as fixed.
</details>

<details>
<summary>4. When is over-architecting a failure?</summary>
When you optimize for scale you don't have (premature distributed systems) or add structure that doesn't meet a stated requirement. Architecture effort should scale with risk and longevity.
</details>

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
