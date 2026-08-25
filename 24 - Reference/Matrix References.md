---
title: "Matrix References"
type: reference
related:
  - "[[Matrix]]"
  - "[[Matrix Client-Server API]]"
  - "[[Matrix Server-Server API]]"
  - "[[Matrix E2EE]]"
tags:
  - reference
  - matrix
---

# Matrix References

> [!abstract] What this covers
> The authoritative sources for the Matrix protocol — the open standard for decentralized, real-time communication that this vault's chat case study is built on. Consult these when implementing a client, a server, or reasoning about federation and end-to-end encryption.

## Core References

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| Matrix Specification | https://spec.matrix.org/ | The single source of truth for the entire Matrix protocol. Covers the client-server API, server-server (federation) API, and the event model. Consult it before implementing any Matrix feature. |
| Matrix Client-Server API | https://spec.matrix.org/latest/client-server-api/ | The API a client uses to talk to a homeserver: rooms, events, sync, and media. Essential for the Matrix client work in the final stage. |
| Matrix Server-Server API | https://spec.matrix.org/latest/server-server-api/ | The federation protocol between homeservers. Consult when reasoning about how rooms are shared across servers and how events propagate. |
| Matrix Security Guide | https://matrix.org/docs/guides/ | Official guidance on Matrix security, including end-to-end encryption and the Olm/Megolm protocol. Consult when implementing or auditing E2EE. |

## Supplementary

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| Matrix.org | https://matrix.org/ | The project home: news, ecosystem, and links to the spec and SDKs. Good for orientation and community context. |
| Matrix SDKs | https://matrix.org/docs/projects/try/ | Official and community SDKs for building clients. Useful when choosing how to implement the client rather than hand-rolling the protocol. |

## When to Consult

- **Implementing a client:** Client-Server API for sync, rooms, and events.
- **Reasoning about federation:** Server-Server API.
- **Implementing or auditing encryption:** the Matrix security guide and E2EE docs.
- **Understanding the whole protocol:** the full spec.

## Related

- [[Matrix]] · [[Matrix Client-Server API]] · [[Matrix Server-Server API]] · [[Matrix E2EE]] · [[Matrix Federation]]
