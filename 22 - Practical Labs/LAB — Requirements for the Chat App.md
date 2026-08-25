---
title: "LAB — Requirements for the Chat App"
type: lab
stage: "0 - Requirements"
difficulty: easy
status: pending
prerequisites:
  - "[[Requirements Engineering]]"
  - "[[Functional vs Non-Functional Requirements]]"
  - "[[Backend Engineering]]"
related:
  - "[[Requirements Engineering]]"
  - "[[Functional vs Non-Functional Requirements]]"
  - "[[Project Index]]"
tags:
  - lab
  - requirements
  - chat
  - planning
---

# LAB — Requirements for the Chat App

> [!abstract] Objective
> Write a proper requirements document for the chat app before writing any code. You'll separate functional from non-functional requirements, define acceptance criteria, and make the requirements testable — so every later lab has a clear target to build against.

## Prerequisites
- [[Requirements Engineering]] — how to gather and write requirements.
- [[Functional vs Non-Functional Requirements]] — the two categories.
- [[Backend Engineering]] — the domain you're specifying.

## Goal
Build: a requirements document for a chat app with clear functional and non-functional requirements, each with testable acceptance criteria.

## Requirements
- [ ] A clear product scope and user stories.
- [ ] Functional requirements (what the app does).
- [ ] Non-functional requirements (how it behaves: performance, reliability, security).
- [ ] Each requirement has a testable acceptance criterion.
- [ ] Requirements are prioritized (must/should/could).
- [ ] The document maps to the labs that will implement it.

## Step-by-Step

### Step 1: Define the scope
Write a one-paragraph product description: who uses it, what it does, and what's out of scope.

### Step 2: Write user stories
```markdown
As a user, I can send a message to a conversation so that other members see it.
As a user, I can see when my message has been read so that I know it was seen.
As a user, I can reconnect after a network drop and catch up on missed messages.
```

### Step 3: Write functional requirements
```markdown
FR-1  The app SHALL allow a user to create an account and log in.
FR-2  The app SHALL support direct and group conversations.
FR-3  The app SHALL deliver a message to all online members of a conversation in real time.
FR-4  The app SHALL persist messages so offline members can retrieve them on reconnect.
FR-5  The app SHALL track a per-user read watermark per conversation.
FR-6  The app SHALL show online/offline presence for members.
```

### Step 4: Write non-functional requirements
```markdown
NFR-1 Performance: message delivery SHALL be < 200ms p95 under normal load.
NFR-2 Reliability: the app SHALL degrade gracefully if Redis or the database is down.
NFR-3 Security: passwords SHALL be hashed; transport SHALL be HTTPS.
NFR-4 Scalability: the app SHALL support horizontal scaling of WebSocket servers.
NFR-5 Availability: the app SHALL recover from a server failure without data loss.
```

### Step 5: Add acceptance criteria
Make each requirement testable:
```markdown
FR-3 (acceptance): Two clients in the same conversation both receive a sent message within 200ms; a client in a different conversation does not.
NFR-1 (acceptance): Under a load test of 100 concurrent users, p95 delivery latency is under 200ms.
```

### Step 6: Prioritize
Tag each requirement must/should/could. Mark the must-haves for the MVP.

### Step 7: Map to labs
Link each requirement to the lab that implements it:
```markdown
FR-1  -> [[LAB — Implement Authentication]]
FR-3  -> [[LAB — Build a Real-Time Chat]]
NFR-2 -> [[LAB — Simulate Database Failure]], [[LAB — Simulate Redis Failure]]
NFR-1 -> [[LAB — Load Test an API]]
```

## Deliverables
- A requirements document with scope, user stories, FRs, NFRs, acceptance criteria, and priorities.
- A mapping from requirements to labs.

## Verification
- [ ] Every requirement has a testable acceptance criterion.
- [ ] Functional and non-functional requirements are clearly separated.
- [ ] Each requirement is tagged must/should/could.
- [ ] Every requirement maps to at least one lab.
- [ ] A reviewer can tell what "done" means for each requirement.

## Stretch Goals
- Add a data model sketch derived from the requirements.
- Add edge cases (empty messages, very long messages, many members).
- Add a definition of done for the whole project.

## Common Pitfalls
- Writing requirements that aren't testable ("fast", "nice").
- Mixing functional and non-functional requirements.
- No acceptance criteria — you can't tell when it's done.
- Gold-plating — every requirement is a "must".
- Writing requirements that contradict each other.

## Reflection Questions
- Why must acceptance criteria be testable?
- How do non-functional requirements constrain the architecture?
- Which requirement is hardest to satisfy, and why?

---
> [!info] Related
> [[LAB — Build a Real-Time Chat]] · [[Project Index]] · [[Requirements Engineering]]
