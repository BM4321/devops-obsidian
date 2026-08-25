---
title: "Domain Model"
type: concept
stage: "Requirements Engineering"
difficulty: beginner
status: learning
prerequisites:
  - "[[Use Cases and User Flows]]"
related:
  - "[[Schema Design]]"
  - "[[Domain-Driven Design]]"
tags:
  - concept
---

# Domain Model

## Definition
A representation of the problem space's key entities (nouns), their relationships, and the rules governing them — independent of any technology or database. It's the shared vocabulary between engineers and the product.

## Why It Exists
Before you choose PostgreSQL or Redis or REST, you need to agree on *what things exist* and *how they relate*. The domain model is the contract that survives technology changes and prevents "user vs account vs profile" confusion.

## Mental Model
The domain model is a map of the territory. It's not the database (the storage), and it's not the API (the roads). It's the underlying geography: entities are the cities, relationships are the roads, rules are the speed limits and borders.

## How It Works
Build it by finding the **nouns** (entities) and **verbs** (rules/behaviors) from the requirements and use cases.
- **Entities:** User, Conversation, Message, Device, Attachment, Notification.
- **Relationships:** User belongs to many Conversations; Message belongs to a Conversation and a sender; a Conversation is 1:1 or group.
- **Rules:** "Only members can send in a group." "A message has one sender."
- **Bounded contexts** emerge later (messaging vs auth vs notifications) — see [[Domain-Driven Design]].

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : joins
    CONVERSATION ||--o{ MEMBERSHIP : has
    USER ||--o{ MESSAGE : sends
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ DEVICE : uses
    MESSAGE ||--o| ATTACHMENT : has
```

## Common Mistakes
- Letting the database schema dictate the domain model (they can diverge).
- Missing relationships that later turn into bugs (e.g., "is a message part of one or many conversations?").
- Modeling screens/widgets instead of the underlying domain.
- Mixing entities with mere UI state.

## When To Use
Early, before schema design. It feeds [[Schema Design]] and [[Domain-Driven Design]].

## Related Concepts
[[Schema Design]] · [[Domain-Driven Design]] · [[Use Cases and User Flows]]

## Quiz
<details>
<summary>Why should the domain model avoid mentioning "PostgreSQL table" or "JSON"?</summary>
Because it must describe the problem domain, not the implementation. Tying the model to tech makes it brittle and fails to be a durable contract across reimplementations.
</details>

## Senior Engineer Challenge
> [!challenge] Challenge
> For "multi-device sync + offline-first," does a Message belong to one Conversation or could it? Define the domain rules for: retries (is a redelivered message a new entity?), read receipts (a property of message, of a per-user record?), and soft delete (what happens to others' copies?).
