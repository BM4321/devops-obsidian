---
title: "API Design Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# API Design Checklist

> [!tip] When to use
> Before implementing API endpoints. See [[API Design]] and [[REST]].

## Contract
- [ ] Resources and actions named consistently
- [ ] Versioning strategy decided — see [[API Versioning]]
- [ ] Consistent error format and status codes

## Semantics
- [ ] List endpoints paginate — see [[Pagination]]
- [ ] State-changing operations are idempotent (with keys) — see [[Idempotency]]
- [ ] Filtering/search defined

## Validation & Security
- [ ] Input validated at the boundary — see [[Validation]]
- [ ] AuthN/AuthZ enforced — see [[Authentication]], [[Authorization]]
- [ ] Rate limiting applied — see [[Rate Limiting]]
- [ ] No secrets leaked in responses

## Real-time (if applicable)
- [ ] WebSocket vs REST chosen deliberately — see [[ADR-002 — WebSockets vs Polling|ADR-002]]
- [ ] Reconnection + resync handled — see [[Reconnection]]

## Testing
- [ ] Contract tests exist — see [[Contract Testing]]
- [ ] API tests cover happy + error paths — see [[API Testing]]

---
> [!info] Related
> [[API Design]] · [[REST]] · [[Checklists Index]]
