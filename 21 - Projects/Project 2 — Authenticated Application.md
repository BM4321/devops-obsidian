---
title: "Project 2 — Authenticated Application"
type: project
stage: "3 - Backend Engineering"
status: not-started
prerequisites:
  - "[[Backend Engineering]]"
  - "[[Authentication]]"
  - "[[HTTP]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 2 — Authenticated Application

> [!abstract] Outcome
> Build a backend API where users can register, log in, and access protected resources. Proves you understand backend request handling and authentication.

## Requirements
Build a **FastAPI** service (from [[Project 1 — Simple CRUD Application]] logic) with user accounts. Only authenticated users can access protected endpoints.

## Feature List
- [ ] `POST /auth/register` — create a user (hash the password)
- [ ] `POST /auth/login` — verify credentials, issue a token
- [ ] `GET /me` — return the current user (requires auth)
- [ ] `POST /tasks` / `GET /tasks` — tasks scoped to the logged-in user
- [ ] Validate all inputs
- [ ] Password hashing (bcrypt/argon2) — see [[Password Hashing]]
- [ ] Proper HTTP status codes and error bodies

## Architecture
Layered: route → service → repository. See [[Backend Architecture]] and [[Layered Architecture]].

```mermaid
flowchart TD
    R[Routes] --> S[Service]
    S --> AUTH[Auth Service]
    S --> Repo[Repository]
    Repo --> DB[(SQLite/Postgres)]
```

## Database Design
- `users(id, username, password_hash, created_at)`
- `tasks(id, user_id FK, title, status, created_at)`
- Normalize; see [[Schema Design]].

## API Specification
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| POST | /auth/register | No | Create account |
| POST | /auth/login | No | Get token |
| GET | /me | Yes | Current user |
| POST | /tasks/ | Yes | Create task |
| GET | /tasks/ | Yes | List my tasks |

## Milestones
- [ ] M1: Users table + register/login with hashed passwords
- [ ] M2: Token issuance and auth dependency
- [ ] M3: Scoped task endpoints

## Implementation Tasks
- [ ] Set up FastAPI project structure
- [ ] Implement password hashing
- [ ] Implement JWT/session auth (see [[JWT]], [[Sessions]])
- [ ] Protect `GET /me` and task routes

## Testing Requirements
- [ ] Unit tests for auth service
- [ ] Integration test register → login → me
- [ ] Test wrong password, invalid token

## Deployment
- [ ] Runs locally; Dockerize in a later project

## Failure Scenarios
- [ ] Invalid/expired token → 401
- [ ] Duplicate username → 409

## Security Requirements
- [ ] Hashed passwords (never plaintext)
- [ ] No secrets in code (see [[Configuration Management]])
- [ ] Input validation on all endpoints

## Final Assessment
Explain how a request becomes authenticated: what the token contains, how the server verifies it, and why passwords are never stored in plaintext.

---
> [!info] Next
> [[Project 3 — Production-Style Backend API]]
