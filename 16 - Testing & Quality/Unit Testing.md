---
title: "Unit Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Testing Strategy]]"
  - "[[Test Pyramid]]"
related:
  - "[[Integration Testing]]"
  - "[[Test Pyramid]]"
  - "[[Testing Strategy]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - unit-test
  - mocking
  - pytest
---

# Unit Testing

> [!abstract] One-line summary
> A unit test verifies **one unit** (function/class) in isolation by calling it with controlled inputs and asserting on its behavior, **mocking** its dependencies so the test is deterministic, fast, and failure-localizing — and it fails, when it fails, in a way that names the unit and the input.

## Definition

A **unit test** exercises a single unit of code — typically one function or one class method — in **isolation**. It calls the unit with specific inputs, runs it, and asserts that the observable behavior (return value, raised exception, or side effects on a mocked dependency) matches expectations. Isolation means **no real I/O**: no real database, network, filesystem, clock, or other process. Any dependency the unit touches is **replaced by a fake (mock/stub/fake/spy)**, so the test controls everything and the unit's behavior is the only thing under test.

A good unit test has three properties: **fast** (milliseconds, no setup), **deterministic** (same inputs → same result, always), and **localizing** (a failure points at *this* unit and *this* input, not at a stack of ten services). It's the base of the [[Test Pyramid]] and the workhorse of a [[Testing Strategy]].

## Why It Exists

Integration and E2E tests (see [[Test Pyramid]]) are expensive and slow, and when they fail you often don't know *which* component is wrong. Unit tests exist to:

1. **Catch logic bugs cheaply and instantly** — the sort, the math, the validation, the edge case — before they ever reach a database or a browser.
2. **Pinpoint failures** — a unit test that fails names the exact function and input; the fix is minutes.
3. **Enable safe refactoring** — a regression-locking test means you can change internals knowing behavior holds.
4. **Be run continuously** — thousands run in seconds, so they gate every commit and give instant feedback.

They are the **largest and cheapest tier** of the pyramid; most regression protection per dollar lives here.

## Mental Model

Think of a unit as a **pure-ish function in a box**: you poke controlled inputs in one hole, read the output from the other, and you don't care (or you fake) whatever's on the other side of the box's wall. The unit is a **contract** between "what I give it" and "what it promises." The mock is the *wall* — it replaces the messy real world (DB, network) with a scripted stand-in so the only thing you're reasoning about is the box itself.

A good test reads like a **specification in prose**: `test_reject_message_when_over_2000_chars` tells you what the unit promises for that input — so the suite is also living documentation of behavior.

## How It Works

### 1. Arrange – Act – Assert (AAA)
- **Arrange**: set up the inputs and the mocked dependencies (given).
- **Act**: call the unit once (when).
- **Assert**: check the result / side effect (then).

### 2. Isolate with fakes, chosen by degree of fake
- **Stub** — a fake that returns canned data; the test ignores how it's called.
- **Mock** — a fake that *records* how it was called and asserts on that (e.g., "the message was passed to the store once").
- **Spy** — a real object that records calls.
- **Fake (test double)** — a working in-memory implementation (e.g., an in-memory message store) for heavier logic.

Choose the *least fake that still isolates*: prefer asserting **outcomes** over asserting **interactions** (see Common Mistakes) — a mock that asserts call shapes breaks every refactor.

### 3. Write it fast, deterministic, and truthful
- No network/DB/timer — inject them.
- Inject the clock / time source.
- Keep each test to one behavior (one assertive thing).

## Example

**Unit under test:** the pagination cursor for `GET /messages?cursor=...`.

```
given: a sorted list of messages and a limit
act:   page, next_cursor = paginate(messages, limit=10, cursor="...")
assert: page has ≤10 items, next_cursor points at the next boundary
```

It's pure — no I/O — so the test is instant and deterministic.

## Code Example

```python
# pytest
def test_paginate_returns_remaining_and_null_cursor_when_done():
    msgs = [Message(id=i, created_at=i) for i in range(5)]   # arrange
    page, cursor = paginate(msgs, limit=3, cursor=None)       # act
    assert [m.id for m in page] == [0, 1, 2]                  # assert
    assert cursor is not None

def test_paginate_starts_from_given_cursor():
    msgs = [Message(id=i, created_at=i) for i in range(5)]
    page, cursor = paginate(msgs, limit=2, cursor=2)          # start after id 2
    assert [m.id for m in page] == [3, 4]
    assert cursor is None                                     # end of data
```

**Mocking a dependency (assert an outcome, not a call shape):**

```python
from unittest.mock import MagicMock

class Notifier:
    def notify_on_message(self, user_id, message): ...
    def should_notify(self, user, msg): ...   # unit under test

def test_should_notify_when_user_in_channel_and_unread():
    store = MagicMock()                 # mock the dependency
    store.unread_count.return_value = 5
    notifier = Notifier(store)
    assert notifier.should_notify(user, msg) is True   # assert outcome
```

```typescript
// vitest / jest
it("paginate returns one page from cursor", () => {
  const msgs = Array.from({ length: 5 }, (_, id) => ({ id, created_at: id }));
  const { page, cursor } = paginate(msgs, 3, undefined);
  expect(page.map(m => m.id)).toEqual([0, 1, 2]);
  expect(cursor).not.toBeNull();
});

it("rejects messages over 2000 chars", () => {
  expect(() => validate({ body: "a".repeat(2001) })).toThrow();
});
```

## Architecture Example

```mermaid
flowchart LR
    UNIT[Unit under test<br/>e.g. paginate()]
    IN[controlled inputs] --> UNIT
    UNIT --> OUT[return value / exception]
    UNIT --> DEP[Depends on store/clock/network]
    DEP -.mocked.-> FAKE[Mock: scripted, deterministic]
    UNIT --> TEST[assert on result]
```

The unit's dependencies are **injected** (constructor args / params) so tests can substitute fakes; this is why *dependency injection* and unit testing are friends.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Very low | Milliseconds to run, trivial to write. |
| Feedback speed | Highest | Gate every commit; instant signal. |
| Reliability | Very high | No flaky external I/O. |
| Diagnosis | Best | Names unit + input on failure. |
| Coverage breadth | Narrow | Proves logic, not seams/integration. |
| Maintenance | Low if behavior-tested | High if mock-call-shape-tested. |

**Advantages:** cheapest confidence, fastest signal, pinpoints failures, enables refactor. **Disadvantages:** proves only the unit — the DB constraint, the API contract, the wiring between units are invisible here; you *must* cover those at integration/API/E2E layers or you have false confidence.

## Common Mistakes

- **Testing implementation, not behavior** — asserting `mock.send.assert_called_with(...)` (a call shape) instead of the outcome; every refactor breaks it. Prefer asserting results, use interaction mocks only when the outcome *is* the call.
- **Mocking too much** — mocking the unit's *own* collaborators it's trivial to exercise; if you mock everything, you're re-testing the mocks.
- **Not isolating** — a "unit" test that hits the real DB/network is actually an integration test, and flaky.
- **Bad test names** — `test_func1`, `test_a`; the name is the documentation. Use `test_behavior_when_input_condition`.
- **Multiple assertions about unrelated things** — one test, one idea.
- **Testing the framework** — asserting that `sort()` sorts; that's the runtime's job.
- **Chaotic AAA** — assertions buried mid-act, so the failing step is unclear.
- **Coincidental correctness / tautologies** — re-implementing the function inside the test so it can't fail.

## When To Use

- For any **pure function** (sorting, validation, math, state transitions, cursor/pagination, parsers).
- For any **logic that needs mocking** of a boundary (retry, rate-limit, auth predicate, command that writes via an injected store).
- As the **base of the pyramid** for any service with real logic.

## When NOT To Use

- To verify **real interactions** (DB schema, ordering against a real DB, API contract) — that's [[Integration Testing]]/[[API Testing]].
- To replace genuine integration coverage — a unit suite that never talks to a real DB misses every schema/constraint bug.
- For throwaway scripts.

## Related Concepts

- [[Test Pyramid]]
- [[Integration Testing]]
- [[Testing Strategy]]

## Case Study

**A chat app's cursor bug.** A team shipped `GET /messages` pagination that, for the *last* page, returned an empty cursor that made the client loop forever asking for more. No E2E or integration caught it because those tests only hit the happy first page. The fix and the protection were both unit-level: a test `test_paginate_returns_none_cursor_when_no_more_pages` pinned the contract that the *terminal* page yields `cursor is None` (sentinel), and a companion `test_client_stops_when_cursor_none` guarded the client loop. Both are pure, instant, deterministic unit tests — and they'd have caught the exact prod bug in a millisecond on CI. That's the payoff of naming behavior and testing the edge case *at the unit level*, where it's cheap to be thorough.

## Explain It Yourself
> Without looking at the note, explain: "What makes a test a unit test, and what are the three parts of AAA?" Then explain why testing the edge case at the unit level is cheap and effective.

## Common Wrong Mental Models
- **Wrong:** "A unit test can use a real database."
  **Correct:** A unit test verifies one unit in isolation with no real I/O — dependencies are mocked/stubbed — so it's fast, deterministic, and localizing. Any real-DB/network test is integration.
- **Wrong:** "Unit tests are less valuable than E2E."
  **Correct:** Unit tests are cheap to be thorough on — they catch edge cases (like a terminal cursor) that E2E/integration often miss because those only hit the happy path.
- **Wrong:** "Coverage is the goal of unit tests."
  **Correct:** The goal is verifying *behavior*, especially edge cases, deterministically and fast. Coverage is a byproduct, not the point.
- **Wrong:** "Unit tests are just for the happy path."
  **Correct:** Their value is testing edge cases and failure modes cheaply — the exact places bugs live.

## Scenarios

### Scenario 1: "A pagination bug ships that no test caught"
**Situation:** The last page returns an empty cursor, making the client loop forever.

**Reasoning:** E2E/integration only hit the happy first page.

**What you'd do:** Add unit tests pinning the terminal-page contract (`cursor is None`) and the client stop condition. See the Case Study above.

### Scenario 2: "A refactor breaks many tests"
**Situation:** Tests coupled to implementation.

**Reasoning:** Tests assert internals/mocks, not behavior.

**What you'd do:** Test behavior, not implementation; keep tests fast and deterministic.

### Scenario 3: "Unit tests pass but the app is broken"
**Situation:** A seam/DB bug slips through.

**Reasoning:** Unit tests mock the seam; they can't validate real integration.

**What you'd do:** Add integration tests for the seams. See [[Integration Testing]].

## Progressive Exercises
1. **Beginner:** Write a unit test with AAA for a pure function.
2. **Intermediate:** Test an edge case (terminal cursor) at the unit level.
3. **Advanced:** Refactor an implementation-coupled test to a behavior test.
4. **Engineering:** Design the unit test suite for a chat app's message logic, covering edge cases cheaply.

## Reasoning Quiz
<details>
<summary>1. What makes a unit test a 'unit' test (vs integration)?</summary>
It verifies one unit (function/class) in isolation with no real I/O — dependencies are mocked/stubbed — so it's fast, deterministic, and localizing. Any real-DB/network test is integration.
</details>

<details>
<summary>2. What are the three parts of AAA, and give a concrete example?</summary>
Arrange (set up inputs + mocks), Act (call the unit once), Assert (verify outcome). E.g., arrange a 5-message list, act `paginate(list, 3, None)`, assert the page is the first 3 and a cursor exists.
</details>

<details>
<summary>3. Why is testing edge cases at the unit level effective?</summary>
It's cheap to be thorough at the unit level — fast, deterministic, and localizing. Edge cases (like a terminal cursor) are where bugs live, and E2E/integration often miss them by only hitting the happy path.
</details>

<details>
<summary>4. Why is coverage not the goal of unit tests?</summary>
The goal is verifying behavior, especially edge cases, deterministically and fast. Coverage measures what code ran, not what was verified.
</details>

## Quiz

<details>
<summary>1. What makes a unit test a "unit" test (vs integration)?</summary>
It verifies one unit (function/class) in isolation with no real I/O — dependencies are mocked/stubbed — so it's fast, deterministic, and localizing. Any real-DB/network test is integration.
</details>

<details>
<summary>2. What are the three parts of AAA, and give a concrete example?</summary>
Arrange (set up inputs + mocks), Act (call the unit once), Assert (verify outcome). E.g., arrange a 5-message list, act `paginate(list, 3, None)`, assert the page is the first 3 and a cursor exists.
</details>

<details>
<summary>3. When is it better to assert an outcome than a mock call shape?</summary>
Always prefer outcome assertions — they encode real behavior and survive refactors. Interaction mocks (asserting `send` was called with X) only pay off when the *call itself* is the observable outcome, and they break on every internal change.
</details>

<details>
<summary>4. What is a stub vs a mock vs a fake?</summary>
Stub: canned response, call ignored. Mock: records and asserts call behavior. Fake (test double): a working in-memory implementation used as a stand-in for a real service.
</details>

<details>
<summary>5. Give two classic "testing the implementation" anti-patterns.</summary>
(1) Asserting a mocked dependency was called with an internal shape rather than asserting the returned behavior. (2) Re-implementing the function's logic inside the test so it can't disagree with the code.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app's message-handling pipeline has hard-to-test control flow: it reads a DB row, checks rate-limit, calls a crypto signer, writes the row, and publishes a WS event — in one `send_message(user_id, channel_id, text)` function that opens a real DB connection. You're told to "add unit tests for it," but as written it's untestable (no injection, real I/O everywhere).
> - Redesign the function (dependency injection, seam for clock/DB/signer/publisher) so it's genuinely unit-testable in isolation.
> - Write unit tests that assert **outcomes** (e.g., "rejects over-2000-char text before calling the publisher", "publishes exactly one event on success") using fakes/stubs — not fragile call-shape mocks.
> - Explain which behaviors can't be safely unit-tested and must move to integration.
>
> <details><summary>Reference approach</summary>
> Refactor to inject every boundary: `pipeline.send(user_id, msg, deps={db, limiter, signer, publisher, clock, max_len})`. All deps become constructor/param-injected interfaces. Then unit-test outcomes: assert that an over-length message raises *and* that `publisher` was never invoked (outcome of ordering); assert success path calls publisher exactly once *and* stores the row (assert on the fake's record, an outcome of the dependency's state, not an internal call shape); assert the signer is given exactly the bytes persisted. Behaviors that can't be unit-tested: real DB ordering/constraints (needs integration), real signing format (needs the signer's own contract test), real WS delivery (E2E). Keep the mock surface tiny; assert the *final states* of fakes, not internal argument shapes, so refactors don't churn tests.
</details>

---
> [!info] Next
> [[Integration Testing]] · Back to [[Software Architecture Roadmap]]
