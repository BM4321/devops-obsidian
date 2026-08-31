---
title: "Testing Strategy"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Software Architecture Roadmap]]"
  - "[[API Design]]"
related:
  - "[[Test Pyramid]]"
  - "[[Unit Testing]]"
  - "[[Integration Testing]]"
  - "[[Contract Testing]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - strategy
  - quality
---

# Testing Strategy

> [!abstract] One-line summary
> A testing strategy is a **risk-and-cost allocation** of verification: you decide what deserves tests, how much confidence each layer must buy, and where the testing budget runs out — so tests catch real regressions instead of churning green CI noise.

## Definition

A **testing strategy** is the deliberate answer to four questions: **what** to test, **how much** to test it, **at what layer** (see [[Test Pyramid]]), and **when testing stops being worth it**. It is the *policy* that turns individual test files into a coherent safety net. A good strategy is not "test everything" — that's as wasteful as "test nothing" — but a **risk-weighted allocation** of effort: expensive, fragile, or critical code gets more coverage; boring glue, stable libraries, and throwaway logic get less.

It connects to the pipeline: strategy defines which suites run on every commit, which run on PRs, which run nightly, and which run manually before release. It is the difference between a *test suite* (a pile of tests) and a *test portfolio* (tests with a purpose and a budget).

## Why It Exists

Without a strategy, teams fall into one of two failure modes:

- **Untested software** ships bugs to users, makes refactoring terrifying, and turns every release into a gamble.
- **Over-tested software** spends the whole sprint maintaining brittle tests, has a 20-minute commit-time suite that nobody runs, and still misses real bugs because coverage is uniform instead of risk-weighted.

The uncomfortable truth: **tests are not free**. They cost time to write, time to run (CI minutes), and — most expensively — time to maintain when the code changes (every changed test is a changed line of the codebase). A strategy exists because the marginal value of a test *decreases* as you add more of the wrong kind, and the maintenance cost *increases*. The goal is to spend the budget where a regression would hurt most.

## Mental Model

Think of tests as **insurance, not armor**. Insurance is a portfolio decision: you pay premiums (test effort) to cover the risks you can't afford (a broken payment flow, a data-corrupting migration). You do not insure everything — you insure what would *hurt*. The strategy is your risk manager: it looks at each component, asks "how bad is the blast radius if this breaks, and how likely is it to break?", and buys coverage proportional to **blast radius × change frequency**.

The **test pyramid** is the shape of that portfolio: many cheap, fast, isolated unit tests at the bottom; fewer slow, expensive integration and E2E tests at the top. Shape comes from cost and feedback time — not from dogma.

## How It Works

### 1. Decide the budget
Pick a target for **what a change costs in CI time** (e.g., "every merge must run the whole fast suite in < 5 min; the slow suite nightly / on release"). This *forces* the allocation: if everything is a slow E2E test, you can't meet the budget — so you move most verification down the pyramid where it's cheap.

### 2. Map risk to layers
Assign code paths to the layer that catches their failure cheapest:

| Failure mode | Where to catch it | Example |
|---|---|---|
| Logic bug in a pure function | Unit | message sorting, price calc, validation |
| Component mishandles its dependency | Unit (mock the dep) | retry logic, rate limiter |
| Two components disagree on shapes | Integration | DB row → entity mapping, cache vs DB |
| DB schema/constraints wrong | Integration | ordering, uniqueness, foreign keys |
| HTTP contract broken for clients | API / Contract | status codes, response schema, auth |
| Whole user journey broken | E2E | login → send message → see it |
| System dies under load | Load / Performance | capacity, latency, bottlenecks |
| Known vulnerabilities | Security (in CI) | outdated dependency, bad secret handling |

### 3. Define the pyramid target proportions
A widely-used rough budget (see [[Test Pyramid]]): ~70% unit, ~20% integration, ~10% E2E. It's a **starting heuristic**, not a law — a chat app with heavy real-time and persistence logic will skew toward integration; a library with pure functions toward unit.

### 4. Choose tooling and hooks
- **Pytest** for Python unit/integration/API.
- **Testcontainers** for real-DB integration.
- **Playwright/Cypress** for E2E.
- **Pact** for contract.
- **k6/locust** for load.
- **Semgrep / Snyk / OWASP ZAP** for security.
Wire the suites into CI with clear gates: fast suite blocks merges; slow suite gates releases.

### 5. Prune
Periodically delete tests that never fail, are flaky, or that only re-implement the code they test (see [[#Common Mistakes]]).

## Example

A chat app team sets a strategy:
- **Budget:** every PR must run < 200 unit + integration tests in < 4 minutes on CI; the full E2E + load suite runs on a merge to `main` and before release.
- **Unit:** message validation, the pagination cursor logic, the JWT auth handler, the retry/backoff on WebSocket reconnect. Fast, mocked DB.
- **Integration:** the message store against real Postgres — ordering, uniqueness, the `messages` ↔ `users` FK.
- **API:** `POST /messages` (201, 401 without JWT, 400 on bad body, 409 on idempotent replay), `GET /messages` pagination.
- **E2E:** "User A logs in, joins a channel, sends a message, User B receives it over WebSocket and sees it in history."
- **Load:** find max sustainable message throughput before p99 latency blows out.
- **Security:** SAST + `pip-audit`/`npm audit` on every PR; OWASP ZAP weekly.

## Code Example

A strategy expressed as a pytest `pytest.ini`/`pyproject` **marker split** that enforces the budget:

```bash
# pyproject.toml — tag suites so CI can run them separately
[tool.pytest.ini_options]
markers = [
    "unit: fast, isolated, no I/O",
    "integration: real DB via testcontainers",
    "api: httpx against running app",
    "e2e: full user journey",
]
```

```bash
# .github/workflows/test.yml — budget enforcement
unit_and_integration:      # every PR, must be < 4 min
  run: pytest -m "unit or integration" --maxfail=1 --timeout=10
  timeout: 5 minutes

slow_suite:                # only on merge to main / pre-release
  run: pytest -m "api or e2e" --maxfail=1
  timeout: 30 minutes

release_gate:
  run: pytest -m "e2e" && k6 run load.js && semgrep .
  timeout: 60 minutes
```

## Architecture Example

```mermaid
flowchart TD
    PR[Pull Request] --> FAST[Fast suite: unit + integration<br/>< 4 min gate]
    FAST -->|fail| BLOCK[Block merge]
    FAST -->|pass| MERGE[merge to main]
    MERGE --> SLOW[Slow suite: API + E2E]
    SLOW --> RELEASE[Release gate: E2E + load + security scans]
```

The strategy makes **feedback time** the scheduling mechanism: what catches bugs *cheaply* runs everywhere, on every commit; what is expensive runs only at higher-value gates.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Tests cost to write AND maintain; budget it. |
| Complexity | Medium | Hard part is allocation, not writing tests. |
| Feedback speed | High | Fast suite gates merges → quick signal. |
| Reliability | Medium | Only as good as the strategy's risk map. |
| Confidence | High | When budgeted, tests buy real confidence. |
| Operational burden | Medium | CI time, flakiness, maintenance debt. |
| Dev experience | High | Fast feedback, clear ownership. |

**Advantages:** verifiable claims, safe refactors, CI-time bug catching, release gates, a shared vocabulary (unit vs integration vs e2e).
**Disadvantages:** can rot into "testing theater"; needs discipline to keep the budget honest; the *right* allocation requires understanding your failure modes first.

## Common Mistakes

- **Testing everything "100% coverage"** — the coverage number is a vanity metric; it measures lines executed, not behavior verified, and it buries CI in unmaintainable tests.
- **Relying on E2E for everything** — slow, flaky, expensive; push logic down the pyramid.
- **No budget / unbounded CI time** — suite grows until it's too slow to run, then nobody runs it.
- **Coverage on glue and config, gaps on the risky logic** — the classic inverted prioritization.
- **Testing the implementation instead of behavior** — assert on *how* code does it (mocked internals) rather than *what* it must guarantee, so every refactor breaks the test.
- **No ownership** — nobody owns the portfolio, so the strategy decays silently.
- **Confusing "it passes" with "it's safe"** — green tests are evidence of the cases you thought of; the risky cases you didn't think to test are exactly where bugs live.

## When To Use

- **At the start of any system with nontrivial logic, persistence, or a network boundary** — even a script benefits from a smoke test.
- **Whenever refactoring is expected** — tests are the refactor safety net.
- **In regulated or high-blast-radius domains** (payments, health, infra) — where a bug is expensive, the risk weighting justifies more coverage.

## When NOT To Use

- **Prototypes and throwaway spikes** — writing a full pyramid on a spike is wasted money; a smoke test suffices.
- **One-off scripts / glue code** with no future lifecycle — the maintenance cost outweighs the insurance.
- **When the test suite is already the blocker** — if tests only churn without catching bugs, a refactor of the strategy, not more tests, is the fix.

## Related Concepts

- [[Test Pyramid]]
- [[Unit Testing]]
- [[Integration Testing]]
- [[End-to-End Testing]]
- [[Contract Testing]]
- [[CI-CD]]

## Case Study

**Amazon's "1-click" and the cost of a missing test.** The famous Amazon experiment found that a 100 ms of latency cost 1% of sales — a *performance* test that only runs on an empty DB and a happy path would miss it. The lesson is strategic: tests must run under *representative* conditions (real DB, real data volume), because the failure that hurts is the one your strategy didn't think to measure.

For a testing-strategy cautionary tale: **a fintech payment core** whose team prided itself on "99% coverage" yet kept breaking. The coverage was all unit tests re-asserting what mocks returned (implementation tests); the *actual* payment state machine and the DB integration — the risky parts — had no meaningful tests. Adding a proper risk-weighted allocation (real integration tests for the state machine, contract tests for the payment API) cut regressions drastically *while reducing* total suite time, because the churny fake-unit tests were deleted. That's the entire payoff of a strategy: **same or less effort, targeted at risk**.

## Explain It Yourself
> Without looking at the note, explain: "What is the core job of a testing strategy, and why are tests not free?" Then explain why '99% coverage' can still leave the risky parts untested.

## Common Wrong Mental Models
- **Wrong:** "More tests / higher coverage is always better."
  **Correct:** Tests are not free — writing, CI time, and especially **maintenance** cost. A strategy allocates a finite budget proportional to risk × change likelihood, not uniformly.
- **Wrong:** "Coverage measures test quality."
  **Correct:** Coverage measures *what code ran*, not *what was verified*. Tests that re-assert what mocks return (implementation tests) inflate coverage without catching real bugs.
- **Wrong:** "All tests belong at one layer."
  **Correct:** Choose the right layer for each failure mode — unit for logic, integration for seams, contract for API compatibility, E2E for critical flows. Uniform testing wastes effort.
- **Wrong:** "A testing strategy is just 'write tests'."
  **Correct:** It's allocating effort to the riskiest, most-likely-to-change parts — same or less effort, targeted at risk.

## Scenarios

### Scenario 1: "99% coverage but the app keeps breaking"
**Situation:** A payment core with high coverage still has regressions.

**Reasoning:** The coverage is implementation tests re-asserting mocks; the risky parts (state machine, DB integration) are untested.

**What you'd do:** Re-allocate to risk: real integration tests for the state machine, contract tests for the API. See the Case Study above.

### Scenario 2: "A refactor breaks hundreds of tests"
**Situation:** Every change breaks many tests.

**Reasoning:** Tests are coupled to implementation (mocks, internals), not behavior.

**What you'd do:** Test behavior, not implementation; reduce brittle tests. See [[Unit Testing]].

### Scenario 3: "The suite is too slow to run in CI"
**Situation:** CI takes too long.

**Reasoning:** Too many slow E2E tests, or tests at the wrong layer.

**What you'd do:** Move most coverage to fast unit/integration tests; keep a few E2E for critical flows. See [[Test Pyramid]].

## Progressive Exercises
1. **Beginner:** Explain the core job of a testing strategy.
2. **Intermediate:** For a chat app, allocate tests to layers by risk (message send, auth, presence).
3. **Advanced:** Identify implementation tests that inflate coverage and replace them with behavior tests.
4. **Engineering:** Design the testing strategy for a chat app: risk-weighted allocation, right layer per failure mode, and CI integration.

## Reasoning Quiz
<details>
<summary>1. What is the core job of a testing strategy?</summary>
To allocate a finite testing budget proportional to risk × change likelihood, choosing the right layer for each failure mode, instead of testing everything uniformly.
</details>

<details>
<summary>2. Why are tests not free, and which cost is often the largest?</summary>
Writing, CI time, and — most expensively — maintenance when code changes. Every refactor that breaks tests is maintenance cost.
</details>

<details>
<summary>3. Why can '99% coverage' still leave risky parts untested?</summary>
Coverage measures what code ran, not what was verified. Implementation tests that re-assert mocks inflate coverage without catching real bugs in the risky parts (state machines, DB integration).
</details>

<details>
<summary>4. What's the payoff of a good testing strategy?</summary>
Same or less effort, targeted at risk — you delete churny low-value tests and add real tests where regressions actually live.
</details>

## Quiz

<details>
<summary>1. What is the core job of a testing strategy?</summary>
To allocate a finite testing budget proportional to risk × change likelihood, choosing the right layer for each failure mode, instead of testing everything uniformly.
</details>

<details>
<summary>2. Why are tests not free, and which cost is often the largest?</summary>
Writing, CI time, and — most expensively — maintenance when code changes. Every refactor that breaks tests is maintenance cost.
</details>

<details>
<summary>3. Give a realistic budget split across the pyramid and a rule to enforce it.</summary>
Roughly 70% unit / 20% integration / 10% E2E. Enforce with a time budget: fast suite (unit+integration) < 4 min gated on every PR, slow E2E/load/security gated on release.
</details>

<details>
<summary>4. Why is "100% coverage" a weak goal?</summary>
Coverage counts lines executed, not behavior verified. It ignores risk — you can get 100% coverage testing the trivial glue and miss the risky state machine — and it buries you in unmaintainable tests.
</details>

<details>
<summary>5. Give an example of testing your implementation instead of behavior.</summary>
Asserting that the code *called* a mocked dependency in a specific way (mock internals) instead of asserting the *outcome* (e.g., the saved message, the returned status code). Refactors then break tests needlessly.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app has a growing, flaky test suite: 4000 tests, ~40% are mocked-behavior tests that break on every refactor, CI is up to 25 minutes, and yet two recent production outages (a DB ordering regression and a broken WebSocket handshake) slipped through. You've been told to "improve coverage."
> - Defend a **strategy** that would have caught those two outages, at the right layer.
> - Propose the exact **budget**: which 4000 tests to keep, which to delete, which to move up/down the pyramid, and what new tests to add — with a concrete CI time gate.
> - Explain how you'd **measure** (not guess) that the strategy is working (e.g., defect-per-change rates, time-to-green, tests-run-vs-bugs-found).
>
> <details><summary>Reference approach</summary>
> Frame it as a risk/cost reallocation, not more tests. Outage #1 (ordering) is a real-DB integration test with Testcontainers + a unique/ordered index — move it from a mocked unit test. Outage #2 (WS handshake) is an API/E2E test doing an actual WebSocket connect + send + receive, not a mocked socket. Delete mocked-implementation tests (the ~40% that assert call shapes); their value is negative. Keep the pure-logic unit tests. Budget: fast suite (unit + integration) < 5 min gates PRs; slow suite (e2e + load + security) gates releases. Measure success by: defects caught per layer per week (tracked), CI green-run time, flake rate, and crucially time-to-detection of a real regression — the strategy is working when the suite *finds* the next bug before users do. Propose an incident-review loop feeding new risk into the budget.
</details>

---
> [!info] Next
> [[Test Pyramid]] · Back to [[Software Architecture Roadmap]]
