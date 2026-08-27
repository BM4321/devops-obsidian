---
title: "API Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[Unit Testing]]"
  - "[[Integration Testing]]"
related:
  - "[[Contract Testing]]"
  - "[[Integration Testing]]"
  - "[[Testing Strategy]]"
  - "[[Security]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - api-test
  - http
  - rest
---

# API Testing

> [!abstract] One-line summary
> API testing drives a real HTTP endpoint over the wire — request/response, status codes, headers, JSON shape, **auth**, validation, and **idempotency** — to verify the contract the client relies on, catching the gaps between the handler logic and the actual HTTP boundary.

## Definition

**API testing** exercises an HTTP API **as a client would**: it sends real HTTP requests (`GET`, `POST`, ...) to an endpoint and asserts on the **response** — status code, headers, content-type, and the JSON body shape and values. It verifies the **contract** between the API and its callers: that `POST /messages` returns `201` + a created message, that an unauthenticated request gets `401`, that a malformed body gets `400`, and that a repeated retry is **idempotent** (returns the same result, not a duplicate).

It sits between [[Integration Testing]] (DB seams) and [[End-to-End Testing]] (full UI journey): it tests the *API boundary itself*, through the real HTTP stack, but not the browser/UI. It's where the app's HTTP layer, routing, middleware (auth, rate-limit), validation, and serialization all get verified together.

## Why It Exists

Unit and integration tests verify *handlers and stores*, but the **HTTP contract** — the thing clients actually depend on — is a different surface with its own failure modes that lower layers miss:

- **Wrong status code**: returns `200` where clients expect `201`; or `500` instead of `400` for bad input.
- **Broken auth/authorization**: the `401` for no/invalid JWT, the `403` for forbidden.
- **Schema drift**: the JSON field name/shape the client parses differs from what's returned.
- **Serialization bugs**: a `datetime` that serializes differently than clients expect; `null` vs missing field.
- **Idempotency bugs**: a retried POST creates duplicate rows.

Clients (web, mobile, other services) depend on this contract more than on the code. API tests are the **cheapest layer that exercises the real HTTP contract**, so they're a core part of a [[Testing Strategy]].

## Mental Model

Think of the API as a **vending machine at the boundary**: you push a button (request) and it dispenses a result (response). API testing stands at the machine and tries every button with every condition: correct coin (valid JWT), wrong coin (no/expired token), bent coin (malformed JSON), and pressing the same button twice (idempotency). Each attempt asserts the machine's *public promise* — the status code, the receipt (body), the shape of the product.

The **contract is the spec**: each test is a "the API promises X for input Y" claim, and the test suite is the *executable contract* the client can trust.

## How It Works

### 1. Drive the real HTTP stack
Make real requests (with an HTTP client like `httpx`, `requests`, or `supertest`) against the running app — real routing, middleware, auth, serialization.

### 2. Arrange a state, act with a request, assert the full response
- **Arrange**: a known DB state (a user, a channel, a JWT).
- **Act**: `POST /messages { ... }` with headers.
- **Assert**: **status code**, **headers** (`Content-Type`, `Location`), **body shape & values**.

### 3. Cover the dimensions clients depend on
- **Happy path**: `201` + the created resource.
- **Auth**: `401` without token, `403` for a user lacking permission.
- **Validation**: `400`/`422` on malformed/missing fields, with a useful error.
- **Idempotency**: retry a POST with the same idempotency key → same result, one row.

## Example

**Endpoints under test:** `POST /messages` (create) and `GET /messages?channel=general`.

```
given: a valid JWT for user A and an idempotency key "K"
act:   POST /messages {channel:"general", text:"hi", idempotency_key:"K"}
assert: status 201, body.sender == A, idempotency stored

given: the same request retried with key "K"
act:   POST /messages {… same key …}
assert: status 200/201, body.id == first result.id (same message, not duplicated)
```

## Code Example

```python
import httpx

BASE = "http://localhost:8000"

def test_post_message_returns_201_and_echoes(auth_headers):
    r = httpx.post(f"{BASE}/messages",
                   json={"channel_id": "general", "text": "hi bob", "idempotency_key": "K1"},
                   headers=auth_headers)
    assert r.status_code == 201
    body = r.json()
    assert body["channel_id"] == "general"
    assert body["sender"] == "alice"

def test_post_message_requires_auth():
    r = httpx.post(f"{BASE}/messages", json={...})   # no token
    assert r.status_code == 401

def test_post_message_validates_body():
    r = httpx.post(f"{BASE}/messages", json={"channel_id": "general", "text": "a"*2001},
                   headers=auth_headers)
    assert r.status_code == 400                       # over length limit

def test_post_message_is_idempotent(auth_headers):
    body = {"channel_id": "general", "text": "hi", "idempotency_key": "K2"}
    r1 = httpx.post(f"{BASE}/messages", json=body, headers=auth_headers)
    r2 = httpx.post(f"{BASE}/messages", json=body, headers=auth_headers)  # retry
    assert r1.json()["id"] == r2.json()["id"]         # same message, no duplicate
```

```typescript
// supertest against an express/fastify app
it("returns 201 and echoes the message", async () => {
  const res = await request(app)
    .post("/messages")
    .set("Authorization", `Bearer ${token}`)
    .send({ channel_id: "general", text: "hi", idempotency_key: "K1" });
  expect(res.status).toBe(201);
  expect(res.body.sender).toBe("alice");
});

it("rejects a retry as idempotent (no duplicate)", async () => {
  const body = { channel_id: "general", text: "hi", idempotency_key: "K2" };
  const first = await request(app).post("/messages").set(auth).send(body);
  const second = await request(app).post("/messages").set(auth).send(body);
  expect(first.body.id).toBe(second.body.id);
});
```

## Architecture Example

```mermaid
sequenceDiagram
    participant Test
    participant API
    participant DB
    Test->>API: POST /messages (JWT + body + idempotency_key)
    API->>API: validate body, verify JWT
    API->>DB: insert if key unseen, else return stored
    API-->>Test: 201 created {id,...} | 200 replay
    Test->>Test: assert status, shape, no-duplicate
```

The idempotency path is the crux: **one logical message, many physical requests**.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Real HTTP + running app; slower than unit. |
| Feedback speed | Medium | Seconds; fast suite can include these. |
| Reliability | Medium–High | Needs the app running; stable if DB is real. |
| Diagnosis | Good | Failure names the endpoint + expected vs actual. |
| Coverage | The HTTP contract | Auth, status codes, validation, idempotency, shape. |
| Complexity | Medium | App startup, fixtures, auth plumbing. |

**Advantages:** tests the *real* contract clients depend on (status codes, auth, idempotency, shape); cheap enough to run on every PR; the "contract" layer that unit/integration can't give. **Disadvantages:** needs the whole app to start; slower than unit; if you assert against a fake DB you lose the DB layer; doesn't verify the browser journey (E2E).

## Common Mistakes

- **Asserting only the happy path** — every prod API failure I've seen is the auth/validation/idempotency edge, not the happy route.
- **Not testing status codes** — asserting only `response.ok` (200) hides `201` vs `200` contract drift.
- **Not testing auth & authorization separately** — `401` (unauthenticated) vs `403` (unauthorized) are different contracts; mix them and clients break.
- **Testing against a mocked HTTP layer** — that tests the framework, not your API; use a real running app.
- **Ignoring the error shape** — clients parse error bodies; assert on the error contract too.
- **No idempotency test** — the retry path is where duplicates and double-charges happen.
- **Case/harassment of a flaky DB in the fixture** — then the API test fails for reasons unrelated to the contract.

## When To Use

- For **any HTTP API** with clients that depend on status codes, shape, auth, or idempotency — essentially every service.
- To verify **auth/authorization boundaries**, **validation**, **serialization**, and **idempotency** at the real HTTP layer.

## When NOT To Use

- For pure logic ([[Unit Testing]]).
- When the API is throwaway or the contract is trivially covered by a schema — but even then, auth/status deserve an API test.
- As a full-journey substitute ([[End-to-End Testing]]).

## Related Concepts

- [[Contract Testing]]
- [[Integration Testing]]
- [[End-to-End Testing]]
- [[API Design]]

## Case Study

**The double-send bug.** A chat app's mobile client retried `POST /messages` on a slow network, and every retry created a **duplicate** message — users saw their message twice. Unit tests passed (handler + mocked store), integration tests passed (store), and the happy-path API test passed. What was missing was the **idempotency API test**: no test asserted that replaying a POST with the same `idempotency_key` returns the *same* message instead of creating another. Adding `test_post_message_is_idempotent` (two identical POSTs, assert same `id`) caught it instantly and locked it. The fix — store a map of `idempotency_key -> message_id`, return the stored result on replay — became a permanent API-contract guarantee. Lesson: the **retry/idempotency path is a first-class contract**, and only a real-HTTP API test exercises it.

## Quiz

<details>
<summary>1. What surface do API tests verify that unit/integration tests miss?</summary>
The real HTTP contract: status codes, headers, JSON shape, auth/authorization, validation, and idempotency — as a client experiences them over the wire.
</details>

<details>
<summary>2. Why test auth as `401` vs `403` separately?</summary>
`401` means "unauthenticated" (no/invalid token) and `403` means "authenticated but not allowed." They are different contract outcomes clients handle differently; asserting only "some error" hides that.
</details>

<details>
<summary>3. What is idempotency testing and why does it matter?</summary>
It verifies that retrying the same request (same idempotency key) returns the same result without creating a duplicate — the exact contract that prevents double-charges and duplicate messages on network retries.
</details>

<details>
<summary>4. Why should an API test hit a real running app instead of a mocked HTTP layer?</summary>
A mocked HTTP layer tests the test framework, not your routing, middleware, auth, and serialization. Real requests exercise the actual contract.
</details>

<details>
<summary>5. Give a test for a malformed body and what status it should assert.</summary>
`POST /messages` with an over-length text or missing channel_id should return `400`/`422` (client error), not `500` — asserting the precise 4xx catches the "server shouldn't 500 on bad input" contract.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A chat app's client retries `POST /messages` aggressively; the team is seeing occasional duplicate messages and, in staging, a case where a retry with the same `idempotency_key` returned a *different* message. Meanwhile a public `/search` endpoint returns `500` (instead of `400`) on malformed `sort_by`, and an anonymous user can read a private channel's messages.
> - Write **API tests** that pin: (1) idempotent POST returns the same message ID and the DB has one row; (2) `400` (not `500`) on bad `sort_by`; (3) `401`/`403` on the private-channel read.
> - Design the **idempotency mechanism** that makes retries safe (key → stored result) and explain where it must be enforced so concurrent duplicates can't race through.
> - Explain how these API tests differ from what integration/unit tests already cover.
>
> <details><summary>Reference approach</summary>
> Write `test_post_idempotent_returns_same_id`: two POSTs, same key, assert identical `.id`; add a DB assertion that only one row exists. `test_bad_sort_by_returns_400`: assert 400 (not 500). `test_anon_cannot_read_private`: 401/403. Idempotency mechanism: store a map `idempotency_key -> message_id` (unique key in DB) and, on conflict, **return the stored result rather than create**; guard against concurrent duplicate requests with a unique constraint on `idempotency_key` and a transaction (or insert-on-conflict), so two racing POSTs can't both create. These are contract-level guarantees: unit tests mock the store (can't see the HTTP auth/status/400), integration tests prove the DB unique constraint exists, but only the API test proves the *client-visible* 201/200-replay + 400 + 401 contract over the wire.
</details>

---
> [!info] Next
> [[End-to-End Testing]] · Back to [[Software Architecture Roadmap]]
