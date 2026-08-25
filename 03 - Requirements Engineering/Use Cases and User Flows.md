---
title: "Use Cases and User Flows"
type: concept
stage: "Requirements Engineering"
difficulty: beginner
status: learning
prerequisites:
  - "[[Functional vs Non-Functional Requirements]]"
related:
  - "[[Domain Model]]"
tags:
  - concept
---

# Use Cases and User Flows

## Definition
A **use case** describes an interaction between an actor (a user/system) and the system to achieve a goal, including the main success path and alternate/error paths. A **user flow** is the step-by-step journey through the interface/API to complete that goal.

## Why It Exists
Requirements in prose are ambiguous. Use cases make behavior concrete — the exact steps, the alternatives, the failure branches — which both drives design and gives testers a specification to verify against.

## Mental Model
A use case is a screenplay: actor, goal, scene-by-scene actions, and what happens when the plot deviates. User flows are the storyboards; use cases are the scripts with alternate endings.

## How It Works
Use-case structure:
1. **Actor:** who initiates.
2. **Precondition:** state before.
3. **Trigger:** what starts it.
4. **Main flow:** numbered steps to success.
5. **Alternate/exception flows:** deviations (auth fails, connection drops, validation fails).
6. **Postcondition:** state after.

## Example (chat app — "Send a message")
- **Actor:** Authenticated user.
- **Precondition:** User in a conversation, client online.
- **Trigger:** User taps Send.
- **Main flow:**
  1. Client validates + encrypts the message.
  2. Client sends over WebSocket.
  3. Server persists message, updates read/typing state.
  4. Server pushes to all participants.
  5. Client renders the sent message.
- **Exception flow (offline):** connection lost → queue locally → retry on reconnect → dedupe.
- **Postcondition:** Message stored and visible to participants.

```mermaid
flowchart TD
    A[User taps Send] --> B{Online?}
    B -- Yes --> C[Send over WebSocket]
    B -- No --> D[Queue locally]
    C --> E[Server persists]
    E --> F[Push to participants]
    D --> G[Retry on reconnect]
    G --> E
```

## Common Mistakes
- Describing only the happy path; missing error flows that dictate real architecture.
- Describing UI/tech ("open a WebSocket") instead of user goals.
- So many use cases they become unmaintainable — keep the important ones.

## When To Use
High-value use cases (the core features) deserve full flows; minor ones just need a description.

## Related Concepts
[[Domain Model]] · [[Functional vs Non-Functional Requirements]]

## Quiz
<details>
<summary>Why must the exception flow ("user is offline") be specified during requirements, not discovered during coding?</summary>
Because it fundamentally changes the architecture (queues, retries, dedupe, sync) — discovering it late means reworking the design and data model.
</details>

## Senior Engineer Challenge
> [!challenge] Challenge
> Write the full use case for "synchronize messages across two devices on the same account," including the conflict case where both devices edit/delete concurrently. Which parts of this flow are requirements and which are design?
