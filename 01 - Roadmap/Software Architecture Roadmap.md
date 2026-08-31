---
title: "Software Architecture Roadmap"
type: index
stage: "all"
tags:
  - index
  - roadmap
---

# Software Architecture Roadmap

> [!abstract] Purpose
> A progressive, prerequisite-ordered path from beginner to senior software architect. Complete each stage in order. Every stage ends with a lab and a project that proves mastery. The recurring **chat application** is the through-line case study used to teach general distributed-systems and architecture skills — not a chat-only curriculum.

**Primary stack:** Flutter/Dart · Python/FastAPI · PostgreSQL · Redis · Linux/Docker/Nginx · Git/GitHub · GitHub Actions · VPS→cloud.

---

## How to use this roadmap
1. Complete stages in order. **Never skip prerequisites.**
2. Each stage has: learning objectives → notes → quiz → lab → project → final assessment.
3. Move on only when the **final assessment** passes.
4. Track everything in [[Review System]] and update [[Home]].

---

## STAGE 1 — Engineering Foundations
*Prerequisite: none*

**Concepts:** programming fundamentals · data structures · algorithms · Git · Linux · command line · debugging · software development lifecycle · IDE/editor · testing basics.

**Objectives:** write and run programs, version-control your work, navigate Linux, debug systematically.

- Notes: [[Programming Fundamentals]] · [[Data Structures]] · [[Algorithms]] · [[Git]] · [[Linux]] · [[Command Line]] · [[Debugging]] · [[Software Development Lifecycle]]
  - **Git is a full section** — [[Git]] (hub) → [[Git/Fundamentals/What is Version Control]] → [[Git/Fundamentals/Git Mental Model]] → [[Git/History/Git Objects]] → [[Git/History/DAG and History]] → [[Git/Branching/Branches]] → [[Git/Branching/Merge]] → [[Git/Branching/Rebase]] → [[Git/Recovery/Reset, Restore, Revert]] → [[Git/Collaboration/Remote Repositories]] → [[Git/Advanced/Git in CI-CD]] → practice in [[Git/Scenarios and Exercises]] + [[Git/Reasoning Quizzes]].
  - **Linux is a full section** — [[Linux]] (hub) → [[Linux/Fundamentals/What is Linux]] → [[Linux/Processes/Processes and Scheduling]] → [[Linux/Filesystem/Filesystem Hierarchy]] → [[Linux/Users and Permissions/Permissions]] → [[Linux/Services/Systemd]] → [[Linux/Networking/Networking Basics]].
- **Lab:** [[LAB — Set Up the Toolchain]]
- **Project:** [[Project 1 — Simple CRUD Application]]
- **Assessment:** [[Foundations]] → final check

## STAGE 2 — Web & Network Fundamentals
- **Prerequisite:** STAGE 1
- **Concepts:** Internet architecture · DNS · IP · TCP · UDP · TLS · HTTP · HTTPS · WebSockets · reverse proxies · load balancers · CDN · NAT · firewalls.
- **Objectives:** explain what happens when you load a web page, end to end.
- **Notes:** [[Internet Architecture]] · [[DNS]] · [[IP Addresses]] · [[TCP]] · [[UDP]] · [[TLS]] · [[HTTP]] · [[HTTPS]] · [[WebSockets]] · [[Reverse Proxy]] · [[Load Balancer]] · [[CDN]] · [[NAT]] · [[Firewalls]]
- **Lab:** [[LAB — Trace a Request End to End]]
- **Project:** (covered by Project 2)

## STAGE 3 — Backend Engineering
- **Prerequisite:** STAGE 2
- **Concepts:** backend architecture · request lifecycle · routing · middleware · validation · business logic · authN/authZ · error handling · logging · configuration · dependency injection · background jobs.
- **Objectives:** build and structure a maintainable backend.
- **Notes:** [[Backend Architecture]] · [[Request Lifecycle]] · [[Routing and Middleware]] · [[Validation]] · [[Authentication]] · [[Authorization]] · [[Error Handling]] · [[Logging]] · [[Configuration Management]] · [[Dependency Injection]] · [[Background Jobs]]
- **Lab:** [[LAB — Implement Authentication]]
- **Project:** [[Project 2 — Authenticated Application]] · [[Project 3 — Production-Style Backend API]]

## STAGE 4 — Databases
- **Prerequisite:** STAGE 3
- **Concepts:** relational · SQL · PostgreSQL · schema design · normalization · indexes · transactions · ACID · isolation · locking · concurrency · query optimization · migrations · NoSQL concepts · Redis · caching.
- **Objectives:** design and query a correct, performant schema.
- **Notes:** [[Database Fundamentals]] · [[Relational Databases]] · [[SQL]] · [[PostgreSQL]] · [[Schema Design]] · [[Normalization]] · [[Indexes]] · [[Transactions]] · [[ACID]] · [[Isolation Levels]] · [[Concurrency Control]] · [[Query Optimization]] · [[Migrations]] · [[NoSQL]] · [[Redis]] · [[Caching]]
- **Lab:** [[LAB — Design a PostgreSQL Schema]]
- **Project:** (extends Project 3)

## STAGE 5 — API Design
- **Prerequisite:** STAGE 3 + 4
- **Concepts:** REST · versioning · pagination · filtering · validation · idempotency · rate limiting · API security · WebSockets · event-driven APIs · gRPC.
- **Objectives:** Design APIs others can use reliably.
- **Notes:** [[REST]] · [[API Versioning]] · [[Pagination]] · [[Idempotency]] · [[Rate Limiting]] · [[API Security]] · [[Event-Driven APIs]] · [[gRPC Concepts]]
- **Lab:** [[LAB — Build a REST API]]
- **Project:** [[Project 3 — Production-Style Backend API]]

## STAGE 6 — Software Architecture
- **Prerequisite:** STAGE 3–5
- **Concepts:** modular monolith · layered · clean · hexagonal · DDD · dependency inversion · SOLID · coupling · cohesion · ADRs · diagrams.
- **Objectives:** Structure a codebase so it survives growth.
- **Notes:** [[Software Design]] · [[Layered Architecture]] · [[Clean Architecture]] · [[Hexagonal Architecture]] · [[Domain-Driven Design]] · [[SOLID Principles]] · [[Architecture Decision Records]] · [[Architecture Diagrams]]
- **Deliverable:** [[ADR Index]] · [[Architecture Principles]]

## STAGE 7 — Frontend Architecture
- **Prerequisite:** STAGE 3 (can be parallel)
- **Concepts:** client architecture · state management · networking · local persistence · caching · offline-first · synchronization · error handling · auth flows · mobile architecture (Flutter).
- **Objectives:** Build a resilient client.
- **Notes:** [[Frontend Architecture]] · [[State Management]] · [[Networking]] · [[Local Persistence]] · [[Offline-First Applications]] · [[Client Synchronization]] · [[Flutter Architecture]]
- **Project:** [[Project 4 — Real-Time Application]]

## STAGE 8 — Distributed Systems
- **Prerequisite:** STAGE 4 + 6
- **Concepts:** CAP · consistency · availability · partitioning · replication · sharding · leader election · consensus · distributed locks · queues · pub/sub · event-driven · eventual consistency · idempotency · retries · timeouts · backpressure · ordering · duplicates.
- **Objectives:** Reason about multi-node systems.
- **Notes:** [[Distributed Systems Fundamentals]] · [[CAP Theorem]] · [[Consistency Models]] · [[Replication]] · [[Sharding]] · [[Leader Election]] · [[Consensus]] · [[Distributed Locks]] · [[Message Queues]] · [[Pub-Sub]] · [[Event-Driven Architecture]] · [[Idempotency]]
- **Lab:** [[LAB — Add Redis]] · [[LAB — Add Background Jobs]]

## STAGE 9 — Real-Time Systems
- **Prerequisite:** STAGE 2 + 8
- **Concepts:** WebSockets · connection mgmt · presence · typing · delivery · ack · read receipts · reconnect · offline · sync · multi-device · scaling WebSocket.
- **Objectives:** **The chat case study lives here.**
- **Notes:** [[Real-Time Systems]] · [[WebSocket Connections]] · [[Presence]] · [[Message Delivery]] · [[Read Receipts]] · [[Reconnection]] · [[Offline Messaging]] · [[Multi-Device Synchronization]] · [[Scaling WebSocket Servers]]
- **Lab:** [[LAB — Build a WebSocket Server]] · [[LAB — Build a Real-Time Chat]] · [[LAB — Scale a WebSocket Server]]
- **Project:** [[Project 4 — Real-Time Application]] · [[Project 5 — Chat Application]]

## STAGE 10 — Security
- **Prerequisite:** STAGE 2 + 3
- **Concepts:** threat modeling · authN/Z · OAuth2 · OIDC · sessions · JWT · password hashing · secrets · TLS · encryption · key mgmt · XSS · CSRF · SQLi · SSRF · rate limiting · abuse · secure architecture.
- **Objectives:** make systems attackers hate.
- **Notes:** [[Security Fundamentals]] · [[Threat Modeling]] · [[OAuth 2.0]] · [[OpenID Connect]] · [[Sessions]] · [[JWT]] · [[Password Hashing]] · [[Secrets Management]] · [[Encryption]] · [[OWASP Top Ten]]
- **Lab:** [[LAB — Implement Authentication]] (deep-dive) · security hardening in Project 6

## STAGE 11 — DevOps
- **Prerequisite:** STAGE 3
- **Concepts:** Linux servers · Docker · Compose · Nginx · DNS · HTTPS · env config · secrets · CI/CD · GitHub Actions · deployment strategies · rollback · backups · DR.
- **Objectives:** ship and recover software.
- **Notes:** [[Docker]] · [[Docker Compose]] · [[Nginx]] · [[CI-CD]] · [[GitHub Actions]] · [[Deployment Strategies]] · [[Backups]] · [[Disaster Recovery]]
- **Lab:** [[LAB — Dockerize an Application]] · [[LAB — Deploy to a VPS]] · [[LAB — Add HTTPS]]

## STAGE 12 — Cloud & Infrastructure
- **Prerequisite:** STAGE 11
- **Concepts:** VPS → cloud · compute · storage · networking · managed DBs · object storage · CDN · LB · autoscaling · IaC · Terraform. **Kubernetes = advanced, later, optional.**
- **Notes:** [[Cloud Fundamentals]] · [[Object Storage]] · [[Autoscaling]] · [[Infrastructure as Code]] · [[Terraform Concepts]]
- **Lab:** [[LAB — Deploy to a VPS]] (advanced)

## STAGE 13 — Testing & Quality
- **Prerequisite:** STAGE 3+
- **Concepts:** unit · integration · API · E2E · contract · load · perf · security · strategy.
- **Notes:** [[Testing Strategy]] · [[Unit Testing]] · [[Integration Testing]] · [[Contract Testing]] · [[Load Testing]] · [[Test Pyramid]]
- **Lab:** ## Test the chat server

## STAGE 14 — Observability & Reliability
- **Prerequisite:** STAGE 11+
- **Concepts:** logs · metrics · traces · health · alerts · SLO/SLA/SLI · incident mgmt · failure modes · graceful degradation · circuit breakers · DR.
- **Notes:** [[Observability]] · [[Metrics]] · [[Distributed Tracing]] · [[SLO SLA SLI]] · [[Incident Management]] · [[Circuit Breaker]] · [[Graceful Degradation]]
- **Lab:** [[LAB — Add Monitoring]] · [[LAB — Simulate Database Failure]] · [[LAB — Simulate Redis Failure]]

## STAGE 15 — System Design
- **Prerequisite:** all foundational stages
- **Concepts:** the method, capacity, traffic, storage, bottleneck, design, scaling, tradeoffs, failure, cost.
- **Notes:** [[System Design Approach]] · [[Capacity Estimation]]
- **Practice:** [[System Design Practice Index]]

## STAGE 16 — Matrix
- **Prerequisite:** STAGE 8 + 9 + 10
- **Concepts:** architecture · homeservers · rooms · events · state · federation · CS API · SS API · sync · identities · devices · E2EE · cryptography · Synapse · SDKs.
- **Notes:** [[Matrix]] · [[Matrix Architecture]] · [[Matrix Federation]] · [[Matrix E2EE]] · [[Synapse]] · [[Matrix SDKs]]
- **Project:** [[Project 9 — Matrix-Based Chat Client]]

## Capstone
- **Deliverable:** [[Capstone Project]] — production-grade chat platform, Option A (build yourself) vs Option B (Matrix).

---

## Prerequisite rule (hard)
Advanced notes link to prerequisites. Never open an advanced note cold. If a note shows concepts you haven't seen, go learn its prerequisites first.

## See also
[[Home]] · [[Concepts Index]] · [[System Design Approach]]
