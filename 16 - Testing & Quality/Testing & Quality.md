---
title: "Testing & Quality — Stage Index"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Software Architecture Roadmap]]"
  - "[[API Design]]"
  - "[[Backend Architecture]]"
  - "[[Databases]]"
related:
  - "[[Software Architecture Roadmap]]"
  - "[[Testing Strategy]]"
  - "[[Test Pyramid]]"
  - "[[Observability]]"
  - "[[CI-CD]]"
tags:
  - index
  - stage
  - testing
  - quality
---

# Testing & Quality — Stage 13

> [!abstract] Stage Goal
> Earn confidence through verification, not vibes. By the end you can design a full test strategy, distribute tests across the pyramid, mock and test units in isolation, exercise the DB and API together, run full user journeys, protect clients with contracts, prove systems under load, and keep an eye on performance and security — all on a chat app and real tooling.

Part of [[Software Architecture Roadmap]] · **Prerequisite: STAGE 6 (Backend) + 7 (Databases) + 9 (APIs).**

---

## Goal

Testing is how you make "it works" a **claim you can verify** rather than a hope. The right tests do two jobs: they catch regressions before users do, and they let you refactor and ship with confidence. This stage turns ad-hoc "it runs on my machine" into a **strategic, budgeted** effort: you decide *what* to test, *how much* is worth it, and *when* a test is wasted money. You learn the whole ladder — unit, integration, API, E2E, contract, load, performance, security — and when each layer pays for itself.

## Learning Objectives

By the end of this stage you can:

1. Design a **testing strategy** that maps tests to risk and to a budget instead of testing everything uniformly.
2. Explain and apply the **test pyramid**: why unit tests are many and cheap, E2E few and expensive, and what each layer catches.
3. Write **unit tests** that isolate a single unit, mock its dependencies correctly, and are named and structured for humans.
4. Write **integration tests** that exercise units together with a real database (Testcontainers, fixtures, transactional rollback).
5. Test **HTTP APIs**: request/response, status codes, auth, idempotency, and the contract with the client.
6. Write **end-to-end tests** for full user journeys, and know when the cost/slowness is worth it — including real-time flows.
7. Use **contract testing** (consumer-driven, Pact) to keep providers and consumers evolving independently without breakage.
8. **Load test** with k6/locust: ramp, identify bottlenecks, interpret results, and do it in prod cautiously.
9. Distinguish **performance testing** (latency, throughput, p95/p99, profiling) from load testing, and benchmark meaningfully.
10. Add **security testing** to CI — SAST/DAST, dependency scans, secrets — and scope penetration testing properly.

## Notes Index

| # | Note | Core question it answers |
|---|------|--------------------------|
| 1 | [[Testing Strategy]] | What should I test, how much, and when is it worth the money? |
| 2 | [[Test Pyramid]] | How should my tests be distributed across layers, and why that shape? |
| 3 | [[Unit Testing]] | How do I verify one unit in isolation with mocks, cleanly? |
| 4 | [[Integration Testing]] | How do I test units working together with a real database? |
| 5 | [[API Testing]] | How do I test an HTTP API's contract, auth, and status codes? |
| 6 | [[End-to-End Testing]] | How do I run full user journeys through the real system? |
| 7 | [[Contract Testing]] | How do I keep providers and consumers evolving without breakage? |
| 8 | [[Load Testing]] | Does it hold up under expected and max load, and where's the bottleneck? |
| 9 | [[Performance Testing]] | How fast is it, really — latency, throughput, p99, profiling? |
| 10 | [[Security Testing]] | How do I automate scanning for known bugs, and scope pentests? |

## Stage Project

> [!example] Stage Project: Chat App — test the whole thing
> Take your chat app from the previous stages and make testing a first-class artifact:
> 1. **Unit tests** for the message domain (message ordering, validation, pagination cursor) with mocks.
> 2. **Integration tests** for the message store against a real Postgres in Testcontainers; assert ordering and unique constraints with transactional rollback.
> 3. **API tests** for `POST /messages`, `GET /messages` — status codes, auth (JWT), validation, and **idempotency** of retries.
> 4. **E2E** for the journey "user sends a message and sees it in the channel history" through the real server + WS.
> 5. **Contract tests** (Pact) proving the API provider satisfies the messages contract the client depends on.
> 6. A **load test** (k6/locust) finding the max sustainable message throughput before latency blows out.
> 7. A **performance** baseline and a **SAST** + dependency scan in CI.
> Deliver: a test suite in CI, a report of what each layer caught, and the max throughput number with a p99 latency.

## Final Assessment

> [!assessment] Final Assessment
> You are handed a chat app with **zero automated tests** and told to make it safely shippable. Defend and implement a complete testing strategy:
> - Justify your **budget**: what gets unit vs integration vs E2E tests and why.
> - Show a **unit** test isolating a tricky pure function and mocking a dependency.
> - Show an **integration** test proving message ordering and uniqueness against a real DB.
> - Show an **API** test verifying auth + status codes + idempotency.
> - Show a **Pact contract** and explain what it prevents.
> - Run a **load test**, report the bottleneck, and the p95/p99 latencies.
> - Show your **security** scanning in CI and a SAST finding you fixed.
> - Present a one-slide answer to "is testing here worth the money, and where's the ROI?"

Part of [[Software Architecture Roadmap]].
