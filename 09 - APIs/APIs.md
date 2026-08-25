---
title: "APIs — Stage Index"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[Backend Architecture]]"
  - "[[SQL]]"
  - "[[Redis]]"
related:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[API Versioning]]"
  - "[[WebSockets API]]"
  - "[[Software Architecture Roadmap]]"
tags:
  - index
  - stage
  - api
---

# APIs — Stage 5

> [!abstract] Stage Goal
> Design APIs other engineers and systems can consume reliably, securely, and at scale. By the end you can turn a product need into a contract that is clear, versioned, paginated, idempotent, rate-limited, and secure — for both request/response (REST/gRPC) and event-driven (WebSockets/webhooks) styles.

Part of [[Software Architecture Roadmap]] · **Prerequisite: STAGE 3 (Backend) + 4 (Databases).**

---

## Goal

An API is the boundary of your system. Everything the roadmap builds — chat app, clients, integrations — crosses this boundary. This stage makes that boundary a *designed contract* rather than an accident: predictable under load, safe to retry, impossible to misuse, and able to evolve without breaking consumers.

## Learning Objectives

By the end of this stage you can:

1. Explain why an API is a **contract** and what obligations it puts on the producer.
2. Model **resources vs actions** and choose the right HTTP verb, status code, and representation.
3. Design **idempotent** operations so retries are safe.
4. Choose a **versioning** strategy and know the breaking vs additive line.
5. Design **pagination** that is correct, stable, and fast at depth.
6. Explain **rate limiting** algorithms and design for distributed enforcement with Redis.
7. Secure an API: authentication, TLS, validation, secrets, least privilege, abuse.
8. Know when the request/response model is wrong and when to use **WebSockets**, **event-driven APIs/webhooks**, or **gRPC**.

## Notes Index

| # | Note | Core question it answers |
|---|------|--------------------------|
| 1 | [[API Design]] | What makes a contract good, and how do I design for consumers? |
| 2 | [[REST]] | How do resources, verbs, and representations map onto HTTP? |
| 3 | [[API Versioning]] | How do I change a contract without breaking anyone? |
| 4 | [[Pagination]] | How do I return huge collections correctly and quickly? |
| 5 | [[Idempotency]] | How do I make retries safe? |
| 6 | [[Rate Limiting]] | How do I protect the system from abuse and cost blowout? |
| 7 | [[API Security]] | How do I authenticate, authorize, validate, and defend the boundary? |
| 8 | [[WebSockets API]] | When the contract is a *live connection*, not a request/response. |
| 9 | [[Event-Driven APIs]] | Webhooks and event streams — push instead of pull. |
| 10 | [[gRPC Concepts]] | Strongly typed, streaming RPC over HTTP/2 — when it beats REST. |

```mermaid
flowchart LR
    subgraph Contract Design
        API[API Design]
        REST[REST]
    end
    subgraph Contract Hardening
        V[API Versioning]
        P[Pagination]
        I[Idempotency]
        R[Rate Limiting]
        S[API Security]
    end
    subgraph Other Styles
        WS[WebSockets API]
        ED[Event-Driven APIs]
        G[gRPC Concepts]
    end
    API --> REST
    REST --> V --> P --> I
    P --> R --> S
    REST -. when blocking :-> WS
    REST -. when push :-> ED
    REST -. when int-to-int perf :-> G
    API --> V
```

## Lab

- **[[LAB — Build a REST API]]** — a CRUD+resource API for the chat app (channels, messages, members) with:
  - clean route design and status codes
  - cursor pagination on messages
  - an idempotent message-send endpoint
  - rate limiting
  - basic auth + validation
  - contract tests.

## Project

- **[[Project 3 — Production-Style Backend API]]** — productionize the above: versioning, OpenAPI docs, rate limits, error envelope, security hardening, and the start of a client SDK.

## Assessment

Final assessment requires you to **write an API design doc + implement it** such that a peer could integrate a mobile client against your contract with zero questions. Grading axes: contract clarity, correctness of status codes, safe retries, pagination correctness, rate-limit behavior, versioning story, and security posture.

Pass checklist:

- [ ] API designed as a contract with consumers first.
- [ ] Every endpoint has correct verbs, status codes, and a stable resource URL.
- [ ] Mutations are idempotent (or documented as not).
- [ ] Pagination is cursor-based and stable under concurrent writes.
- [ ] Versioning strategy is explicit and additive-by-default.
- [ ] Rate limiting works and returns `Retry-After`.
- [ ] AuthN/AuthZ with least privilege; secrets never in code.
- [ ] OpenAPI spec is the source of truth.

---

> [!info] Continue
> Next stage: [[Software Design]] (STAGE 6). Related real-time depth: [[Real-Time Systems]] (STAGE 9).

## Related Concepts
[[Software Architecture Roadmap]] · [[HTTP]] · [[Backend Architecture]] · [[Error Handling]] · [[Caching]] · [[Message Queues]]
