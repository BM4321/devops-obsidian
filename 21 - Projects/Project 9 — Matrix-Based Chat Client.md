---
title: "Project 9 — Matrix-Based Chat Client"
type: project
stage: "16 - Matrix"
status: not-started
prerequisites:
  - "[[Matrix]]"
  - "[[Project 5 — Chat Application]]"
  - "[[Matrix SDKs]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 9 — Matrix-Based Chat Client

> [!abstract] Outcome
> Build a chat client on top of the Matrix protocol instead of a custom backend. Proves you understand a real federated, event-sourced messaging system and the difference between building vs. integrating.

## Requirements
Build a **Flutter** client that connects to a Matrix homeserver (e.g., Synapse or matrix.org), authenticates, lists rooms, and sends/receives messages — optionally with end-to-end encryption.

## Feature List
- [ ] Login to a homeserver (Matrix user/password)
- [ ] List joined rooms
- [ ] Send and receive messages in a room
- [ ] Create a room / join a room
- [ ] View message history via sync
- [ ] (Advanced) E2EE using the SDK's crypto layer

## Architecture
You're now a *client* on top of an existing, federated system. You don't build the backend — you integrate with the Matrix protocol (see [[Matrix Client-Server API]]).

```mermaid
flowchart LR
    Flutter[Flutter Client] --> SDK[matrix-dart-sdk]
    SDK --> HS1[Homeserver (synapse)]
    HS1 <--> HS2[Other Homeservers (federation)]
```

## API Specification
You use the [[Matrix Client-Server API]] `/sync` endpoint (long-poll, incremental) rather than designing your own.

## Milestones
- [ ] M1: Login + list rooms via SDK
- [ ] M2: Send/receive messages + live sync
- [ ] M3: E2EE rooms (advanced)

## Implementation Tasks
- [ ] Set up Flutter + matrix-dart-sdk
- [ ] Handle the sync loop (see [[Matrix Sync]])
- [ ] Render room timeline
- [ ] (Advanced) enable encryption

## Testing Requirements
- [ ] Two clients on the same room exchange messages
- [ ] Offline → reconnect → catch up via sync token

## Deployment
- [ ] Client runs on mobile/desktop; connects to a homeserver you run (Synapse) or public

## Failure Scenarios
- [ ] Homeserver unreachable → client retries sync
- [ ] Sync token lost → resync from known point

## Security Requirements
- [ ] (Advanced) E2EE so the server can't read messages

## Final Assessment
Contrast building your own backend (Projects 3–7) vs. building on Matrix: what did Matrix handle for you (federation, sync, E2EE, multi-device)? What did you give up (control, simplicity)?

---
> [!info] Next
> [[Capstone Project]]
