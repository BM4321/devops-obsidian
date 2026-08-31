---
title: "Integration Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Unit Testing]]"
  - "[[Test Pyramid]]"
  - "[[Databases]]"
related:
  - "[[Unit Testing]]"
  - "[[API Testing]]"
  - "[[Test Pyramid]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - integration-test
  - testcontainers
  - database
---

# Integration Testing

> [!abstract] One-line summary
> An integration test exercises **units together with a real dependency** (usually a database, or an API+DB) to verify the *seams* — schema, constraints, ordering, mapping, transactions — that isolated unit tests can't see, using real infra via **Testcontainers** with fixtures and **transactional rollback** for speed and isolation.

## Definition

An **integration test** verifies that multiple units work **correctly together**, with at least one **real external dependency** — typically a real database, but also real API servers, message queues, caches, or the filesystem. It lives in the middle of the [[Test Pyramid]]. Where a unit test replaces the DB with a mock, an integration test *uses the real DB* precisely because the thing under test is the **contract between the code and that dependency**: schema, constraints, ordering, uniqueness, foreign keys, and the code↔row mapping.

The classic setup is **app + real Postgres**: the app's `MessageStore` talks to a genuine database with the real schema, migrations applied, so you learn whether the SQL actually works.

## Why It Exists

Unit tests prove each unit works **in isolation** but deliberately *fake* the boundaries. That means they can't catch the failures that live at the boundary:

- The SQL doesn't match the schema (column renamed in a migration but not in the query).
- Ordering by `created_at` doesn't match the `ORDER BY` because of timezone or index choice.
- A `UNIQUE` constraint you assume exists doesn't.
- Foreign keys aren't enforced or cascade the wrong way.
- The ORM entity mapping doesn't line up with the actual columns.

These are **real, common, production-critical** bugs — and the only way to catch them is to run the code against a real dependency. Integration tests are the pyramid's "check the seams" layer: cheap enough to run often, real enough to catch the things mocking hides.

## Mental Model

Think of unit tests as "this bolt is strong" and integration tests as "**this bolt actually fits this hole and holds these two plates together**." A unit test with a mock DB is like tightening a bolt into *air* — it proves the wrench works, not the joint. An integration test threads it into the real thread, with the real torque spec (schema), and confirms the joint holds under the real constraint.

The mental model for the *speed trick*: don't rebuild the world for each test. Start a real dependency once (containerized), apply a real schema, run tests, and **roll back** changes so tests are isolated but cheap.

## How It Works

### 1. Real dependency via Testcontainers
**Testcontainers** starts a real Docker container (Postgres, MySQL, etc.) for your tests, provisioned with the *real* schema. The test connects the app under test to it via a connection string that changes per test run, then destroys the container after.

```python
@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:16").with_env("POSTGRES_PASSWORD", "x") as pg:
        # run migrations / schema
        yield pg.get_connection_url()
```

### 2. Fixtures and transactional rollback
To keep tests isolated and fast:
- **Fixtures** seed just the data a test needs (a user row, two messages).
- **Transactional rollback**: wrap each test in a DB transaction, run the test, then **rollback** at the end. The DB state "un-happens," so tests don't pollute each other and can share one container/connection — no teardown, no slow re-seeding.

### 3. Test the seam, assert real behavior
Assert on **real DB behavior**: returned ordering, raised constraint violations, mapping round-trips — not mocks.

## Example

**Store under test:** `MessageStore.list(channel_id)` must return messages **ordered by `created_at` ascending**, and `insert` must **reject duplicate** `(channel_id, client_message_id)`.

```
given: two messages inserted out of order, real Postgres
act:   rows = store.list("general")
assert: rows are in ascending created_at order
```

## Code Example

```python
import pytest
from testcontainers.postgres import PostgresContainer
from myapp.store import MessageStore

@pytest.fixture(scope="module")
def store(postgres):
    return MessageStore(postgres_url)   # real schema already migrated

def test_list_orders_by_created_at_ascending(store):
    store.insert(Message(id=1, created_at=ts(3)))   # insert out of order
    store.insert(Message(id=2, created_at=ts(1)))
    store.insert(Message(id=3, created_at=ts(2)))
    rows = store.list("general")
    assert [m.id for m in rows] == [2, 3, 1]         # real DB ordering

def test_insert_rejects_duplicate_client_id(store):
    store.insert(Message(id=1, client_message_id="m1", channel_id="general"))
    with pytest.raises(IntegrityError):
        store.insert(Message(id=2, client_message_id="m1", channel_id="general"))
```

**Transactional rollback pattern:**

```python
@pytest.fixture
def tx_conn(postgres):
    conn = postgres.connect()
    conn.execute("BEGIN")
    yield conn
    conn.execute("ROLLBACK")   # undo the test — no cleanup, fast & isolated
```

```typescript
// node + Testcontainers
import { PostgreSqlContainer } from "@testcontainers/postgresql";
const pg = await new PostgreSqlContainer("postgres:16").start();
const store = new MessageStore(pg.getConnectionUri());   // real DB
```

## Architecture Example

```mermaid
flowchart LR
    subgraph test[Test process]
        STORE[MessageStore / App code]
    end
    subgraph tc[Testcontainers]
        DB[(Postgres 16<br/>real schema + migrations)]
    end
    STORE -->|real connection, real SQL| DB
    DB -->|constraint/ordering errors| STORE
    STORE --> ASSERT[assert real DB behavior]
```

Only the *boundary* (DB) is real; the test process itself is local, so it's fast enough to run on every PR.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Real containers, schema, fixtures; slower than unit. |
| Feedback speed | Medium | Seconds per test; fast suite still feasible. |
| Reliability | High | Real behavior; only flaky if env/container infra is flaky. |
| Diagnosis | Good | Names the seam (e.g., SQL mismatch) precisely. |
| Coverage | Seams + constraints | The thing unit tests can't reach. |
| Complexity | Medium | Needs Docker, migration wiring, rollback discipline. |

**Advantages:** catches real schema/constraint/ordering/mapping bugs that mocks guarantee you'll miss; the "seams" layer of the pyramid; real confidence in persistence. **Disadvantages:** needs Docker in CI; slower than unit; if you skip migrations or run without rollback, tests become slow/leaky/flaky; doesn't prove the *whole journey* (that's E2E).

## Common Mistakes

- **Mocking the DB in a test named "integration"** — that's a unit test with extra steps; you lose the whole point.
- **No real schema / migrations** — if tests create an ad-hoc schema that diverges from prod, they catch nothing real.
- **Shared mutable state without rollback** — tests pollute each other, order-dependent failures, "works in isolation, fails in suite".
- **No ordering assertions** — the classic bug; you insert three rows but never assert the order.
- **Not testing constraints** — you never prove `UNIQUE`/FK actually enforced by the real DB.
- **One giant test** — a whole journey in one integration test, so a failure doesn't pinpoint the seam.
- **Hardcoding a local Postgres** — environment-dependent (dev machine only); use Testcontainers so CI == local.
- **Slow fixtures** — building a fresh container per test instead of a shared one + rollback.

## When To Use

- **Any persistence layer** — the moment code talks to a DB, integration tests are where schema, constraints, and ordering get proven.
- **Any API+DB round trip** that must be verified against the real thing.
- When a seam is **cheap to make real** (a single DB) and **expensive to get wrong** (constraints, ordering).

## When NOT To Use

- For pure logic (see [[Unit Testing]]) — no DB, no seam.
- When the "integration" is just two in-memory objects — a unit test covers that.
- As a *substitute* for the journey (that's [[End-to-End Testing]]).

## Related Concepts

- [[Unit Testing]]
- [[Test Pyramid]]
- [[API Testing]]
- [[Testing Strategy]]

## Case Study

**The ordering bug that mocks couldn't catch.** A chat app's `GET /messages` returned messages in *roughly* the right order for months — until a user with a large backlog saw messages appear out of chronological order. The unit tests mocked the store as a Python list that happened to be pre-sorted, so ordering "passed." The real bug: the SQL `ORDER BY created_at` was fine, but `created_at` was a string column and the migration added *row without a populated timestamp*, so ordering wasn't applied. A single integration test — `test_list_orders_by_created_at_ascending` against real Postgres — caught it the moment it ran. Lesson: **unit tests on mocks can't validate the DB's ordering guarantee; only a real DB integration test can.** Once the store's ordering contract was asserted at the integration layer, the regression became impossible to ship silently.

## Explain It Yourself
> Without looking at the note, explain: "What makes a test an integration test, and why can't unit tests on mocks validate a DB's ordering guarantee?" Then explain what Testcontainers is and why it's useful.

## Common Wrong Mental Models
- **Wrong:** "Unit tests with mocks are enough."
  **Correct:** Unit tests mock the seam, so they can't validate real integration (e.g., a DB's ordering guarantee). Only a real-DB integration test can.
- **Wrong:** "An integration test is just a bigger unit test."
  **Correct:** It exercises units together against at least one real external dependency (real DB, real API, real queue) — verifying the seams, not mocking them.
- **Wrong:** "Integration tests are optional if unit coverage is high."
  **Correct:** Unit tests can't catch seam/ordering/DB bugs. Integration tests are where those regressions are caught.
- **Wrong:** "Integration tests are too slow to run in CI."
  **Correct:** With Testcontainers (real disposable containers) they run locally and in CI, catching env-specific bugs that mocks miss.

## Scenarios

### Scenario 1: "Messages appear out of order in production"
**Situation:** A DB ordering bug that mocks couldn't catch.

**Reasoning:** Unit tests mocked the store as a pre-sorted list; the real bug was in the DB (string column, missing timestamp).

**What you'd do:** Add an integration test against real Postgres asserting the ordering contract. See the Case Study above.

### Scenario 2: "The app works locally but fails in CI"
**Situation:** Env-specific behavior.

**Reasoning:** Tests used a fake/mock that differs from the real dependency.

**What you'd do:** Use Testcontainers to run a real dependency everywhere (locally and CI).

### Scenario 3: "A seam bug ships"
**Situation:** A service boundary bug.

**Reasoning:** No integration test at the seam.

**What you'd do:** Add integration tests for the seams (DB, API, queue).

## Progressive Exercises
1. **Beginner:** Explain what makes a test an integration test.
2. **Intermediate:** Write an integration test against real Postgres asserting an ordering contract.
3. **Advanced:** Set up Testcontainers so integration tests run in CI.
4. **Engineering:** Design the integration test suite for a chat app's seams (DB ordering, API, queue).

## Reasoning Quiz
<details>
<summary>1. What makes a test an integration test?</summary>
It exercises units together against at least one real external dependency (a real database, real API, real queue) — verifying the seams — rather than mocking them.
</details>

<details>
<summary>2. What is Testcontainers and why use it?</summary>
A library that starts a real, disposable Docker container (e.g., Postgres) for tests, wired to the app's real migrations. It makes integration tests use a real dependency everywhere, locally and in CI, so env-specifics don't break it.
</details>

<details>
<summary>3. Why can't unit tests on mocks validate a DB's ordering guarantee?</summary>
Mocks are pre-sorted fakes; they don't exercise the real DB's ordering behavior. Only a real-DB integration test can validate the actual ordering contract.
</details>

<details>
<summary>4. Why are integration tests where seam/DB regressions are caught?</summary>
Unit tests mock the seam, so they can't see real integration behavior. Integration tests exercise the real dependency and catch ordering, schema, and boundary bugs.
</details>

## Quiz

<details>
<summary>1. What makes a test an integration test?</summary>
It exercises units together against at least one real external dependency (a real database, real API, real queue) — verifying the seams — rather than mocking them.
</details>

<details>
<summary>2. What is Testcontainers and why use it?</summary>
A library that starts a real, disposable Docker container (e.g., Postgres) for tests, wired to the app's real migrations. It makes integration tests use a real dependency everywhere, locally and in CI, so env-specifics don't break it.
</details>

<details>
<summary>3. How does transactional rollback make integration tests fast and isolated?</summary>
Wrap each test in a transaction, run the test, then ROLLBACK. DB writes are undone, so tests don't pollute each other or need per-test cleanup — one schema/container can serve the whole suite quickly.
</details>

<details>
<summary>4. Give two bugs that only a real-DB integration test can catch.</summary>
(1) Ordering: the `ORDER BY` doesn't match the intended chronological order (or a missing index/timestamp). (2) Constraints: a `UNIQUE`/FK constraint isn't actually enforced, or a mapping/column mismatch between the entity and the schema.
</details>

<details>
<summary>5. When is an integration test better than a unit test?</summary>
When the risk is at the seam — real schema, constraints, ordering, mapping, round-trips. A unit test mocks the DB, so it can't see schema/ordering/constraint bugs; integration uses the real thing.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app's `MessageStore` is covered only by unit tests with mocked DBs. A recent migration added a `UNIQUE(channel_id, client_message_id)` constraint and a partial index on `(channel_id, created_at DESC)`. The unit tests pass, but in prod duplicate messages and out-of-order history started appearing.
> - Write real **integration tests** with Testcontainers that assert: (1) the unique constraint actually blocks a duplicate `client_message_id`, and (2) `list()` returns strictly ascending `created_at` order against the real index.
> - Use **transactional rollback** so all the tests share one schema cleanly, and show the fixture.
> - Explain what the migration must do (index + constraint) so the integration test is *meaningful*, and what a mocked test would have missed.
>
> <details><summary>Reference approach</summary>
> Add a `@pytest.fixture(scope="module")` that starts a Postgres container, runs migrations, and yields the store. Use a `tx` fixture per test: BEGIN, run, ROLLBACK so no cleanup. Integration test #1: `store.insert(msg)` twice with the same `(channel_id, client_message_id)` and `pytest.raises(IntegrityError)` on the second — proving the unique constraint is real. Integration test #2: insert 3 messages with out-of-order timestamps, call `store.list(channel)`, assert ascending order, and confirm the partial index makes that O(log n), not O(n scan). The mocked test missed both: it never runs real DDL (constraint) and returns a pre-sorted in-memory list (ordering). The migration fix: apply the `UNIQUE` constraint and the partial index in the same migration and let the app retry on `IntegrityError`; integration tests then guard the migration forever.
</details>

---
> [!info] Next
> [[API Testing]] · Back to [[Software Architecture Roadmap]]
