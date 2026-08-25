---
title: "Project 1 — Simple CRUD Application"
type: project
stage: "1 - Engineering Foundations"
status: not-started
prerequisites:
  - "[[Foundations]]"
  - "[[LAB — Set Up the Toolchain]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 1 — Simple CRUD Application

> [!abstract] Outcome
> Prove you can write, structure, and test a program that creates, reads, updates, and deletes data. This is the foundation for everything that follows.

## Requirements
Build a command-line (or minimal web) **task manager** that supports creating tasks, listing them, updating their status, and deleting them. Store data in a simple file (JSON) — no database yet.

## Feature List
- [ ] Create a task (title, description, status)
- [ ] List tasks (all, or by status)
- [ ] Update a task's status/title
- [ ] Delete a task
- [ ] Persist tasks to a file so they survive restarts
- [ ] Validate input (reject empty titles, bad statuses)
- [ ] Unit tests for the core logic

## Architecture
Keep it simple: **data layer** (file persistence) + **service layer** (business logic) + **interface** (CLI). See [[Separation of Concerns]].

```mermaid
flowchart LR
    CLI[CLI] --> Service[TaskService]
    Service --> Store[FileStore]
```

## Database Design
None yet (in-memory + file). This project exists to teach code structure, not storage.

## API Specification
N/A — CLI interface. Define functions:
`create_task`, `list_tasks`, `update_task`, `delete_task`, `find_task`.

## Milestones
- [ ] M1: Data model + CRUD functions, fully tested
- [ ] M2: CLI interface wired to the logic
- [ ] M3: File persistence + error handling

## Implementation Tasks
- [ ] Model a `Task` (dataclass)
- [ ] Implement a `TaskService` with pure functions
- [ ] Add file storage (JSON)
- [ ] Add a CLI menu

## Testing Requirements
- [ ] Unit test each CRUD operation and edge cases (empty list, delete missing)

## Deployment
None — runs locally.

## Failure Scenarios
- [ ] File corrupted/missing → app should not crash

## Security Requirements
- [ ] No secrets; basic input validation

## Final Assessment
You've mastered Foundations if you can explain your architecture, why you separated logic from I/O, and what each function does — without the file in front of you.

---
> [!info] Next
> [[Project 2 — Authenticated Application]]
