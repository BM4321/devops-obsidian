---
title: "Project 3 — Production-Style Backend API"
type: project
stage: "5 - API Design"
status: not-started
prerequisites:
  - "[[Project 2 — Authenticated Application]]"
  - "[[Databases]]"
  - "[[API Design]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 3 — Production-Style Backend API

> [!abstract] Outcome
> Elevate the Project 2 API to a production-quality service: real database (PostgreSQL), migrations, proper error handling, structured logging, configuration, background jobs, and tests. Proves you understand the backend engineering and database stages.

## Requirements
Rebuild the task API as a maintainable, production-style service. It must be structured to grow and be testable.

## Feature List
- [ ] PostgreSQL persistence (with migrations) instead of SQLite
- [ ] Full CRUD with validation
- [ ] Pagination on list endpoints
- [ ] Structured logging + correlation IDs
- [ ] Centralized error handling with consistent error JSON
- [ ] Configuration via environment variables
- [ ] A background job (e.g., email a daily summary) via a task queue
- [ ] Dependency injection for testability

## Architecture
Clean/layered architecture. See [[Clean Architecture]], [[Hexagonal Architecture]], [[Dependency Injection]].

```mermaid
flowchart LR
    API[FastAPI Routes] --> Svc[Services]
    Svc --> Repo[Repository]
    Repo --> PG[(PostgreSQL)]
    Svc -. enqueue .-> Q[(Redis Queue)]
    Q --> Worker[Worker]
```

## Database Design
Normalized schema in PostgreSQL with indexes and foreign keys. See [[Schema Design]], [[Indexes]], [[Migrations]].

## API Specification
Versioned REST endpoints with consistent error format, pagination, and idempotency keys on state-changing operations.

## Milestones
- [ ] M1: PostgreSQL schema + migrations
- [ ] M2: Repository layer + services with clean boundaries
- [ ] M3: Error handling, logging, config
- [ ] M4: Background job + tests

## Implementation Tasks
- [ ] Set up PostgreSQL and run migrations
- [ ] Implement repository pattern
- [ ] Add structured logging middleware
- [ ] Add validation models
- [ ] Implement pagination + idempotency
- [ ] Add a task queue and worker

## Testing Requirements
- [ ] Unit tests for services
- [ ] Integration tests against PostgreSQL (testcontainers)
- [ ] API tests for status codes and error bodies
- [ ] Test idempotency (replay a request)

## Deployment
- [ ] Docker-compose for app + postgres + redis (see [[Docker Compose]])

## Failure Scenarios
- [ ] Database connection fails → 503, logged
- [ ] Background job fails → retry with backoff

## Security Requirements
- [ ] All state changes require auth
- [ ] No secrets in code
- [ ] Input validation at the boundary

## Final Assessment
Defend your schema, explain your repository/service split, describe how a failed DB write is handled, and prove idempotent retries work.

---
> [!info] Next
> [[Project 4 — Real-Time Application]]
