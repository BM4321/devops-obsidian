---
title: "End-to-End Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Testing]]"
  - "[[Test Pyramid]]"
  - "[[Real-Time Systems]]"
related:
  - "[[Test Pyramid]]"
  - "[[API Testing]]"
  - "[[Integration Testing]]"
  - "[[Testing Strategy]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - e2e
  - realtime
---

# End-to-End Testing

> [!abstract] One-line summary
> End-to-end (E2E) testing runs a **full user journey through the entire real system** — UI, backend, database, real-time WebSocket, third-party services — to prove the whole thing works together, at the price of being slow, brittle, and expensive; so it's used sparingly at the top of the [[Test Pyramid]] and for the few journeys that uniquely span every layer.

## Definition

**End-to-end (E2E) testing** exercises a **complete user journey through the real, running system** — a real browser (or real client) against the real UI, the real backend, the real database, real WebSocket/realtime service, and real integrations. Unlike unit ([[Unit Testing]]), integration ([[Integration Testing]]), or API ([[API Testing]]) tests, E2E verifies **the whole as a whole**: that a login screen → API call → DB write → WebSocket delivery → history reload all cooperate. It's the top, thinnest tier of the [[Test Pyramid]]: the fewest tests, because each is slow, expensive, and brittle.

## Why It Exists

Lower layers prove components and seams *individually*, but they cannot prove the **orchestration** — the moments when many parts must cooperate to deliver what the user actually experiences. A unit test proves the store sorts; an integration test proves the DB constraints; an API test proves `POST /messages` returns `201` — but none proves "**Alice logs in, joins a channel, sends a message, and Bob's browser shows it appear live.**" That whole journey can break even when every component is individually correct (wrong wiring, missing config, a client that parses a field the server renamed, a WebSocket that never connects).

E2E is the **"did we actually build a working product?"** check. It earns its cost by catching integration-of-integrations bugs — the wiring, config, and cross-service mistakes that unit/integration/API layers structurally cannot see.

## Mental Model

E2E is the **integration test of the whole system**. If unit is "tighten the bolt," integration is "the joint holds," then E2E is "**the car actually drives down the road.**" You can verify every part on a test bench and still have a car that won't start because the wiring harness was wrong. E2E is the *test drive* — expensive, a few of them, but it's the only way to know the whole machine works.

The cost metaphor: E2E is your **most expensive test**. Like the pyramid's top layer, you buy *few* of them because each is 10–100× slower than a unit test and brings more brittleness. You spend the E2E budget on the journeys that *uniquely span the whole stack* and can't be proven below.

## How It Works

### 1. Start the full system
Launch the real frontend, backend, DB, and realtime/WS services — ideally a true clone of production. **Testcontainers**/compose a staging-like environment.

### 2. Drive a real client
Drive the actual client through the journey. For a browser: **Playwright** or **Cypress** (automate clicks, typing, waits). For a mobile/real-time flow, drive the actual WS client.

### 3. Walk one complete journey end-to-end
The classic chat journey:
```
Alice logs in → joins "general" → sends "hi bob"
→ Bob (second session) receives it live over WebSocket
→ message appears in the channel history after reload
```

### 4. Assert at the user-visible level
Assert on what the *user* sees/experiences, not internal state — the message appears in Bob's UI, live.

### 5. Keep it small and stable
- Pick a few critical journeys; assert visible behavior.
- Use stable selectors (`data-testid`), not fragile UI text/CSS.
- Clean DB state between runs; retry only transient network asserts.

## Example

**Journey:** send → realtime receive → history.

```
given: Alice and Bob are logged in, both joined "general"
act:   Alice sends "hi bob" in the browser
assert: Bob's browser (real WebSocket) shows "hi bob" without reloading
assert: after refresh, "hi bob" is in the history
```

## Code Example

```python
# Playwright
from playwright.sync_api import sync_playwright

def test_send_and_receive_real_time():
    with sync_playwright() as p:
        alice = p.chromium.launch().new_page()
        bob   = p.chromium.launch().new_page()
        alice.goto(BASE_URL); bob.goto(BASE_URL)
        login(alice, "alice"); login(bob, "bob")
        alice.join_channel("general"); bob.join_channel("general")

        alice.fill('[data-testid="msg-input"]', "hi bob")
        alice.click('[data-testid="send-btn"]')

        # Bob receives over real WebSocket — no reload
        bob.wait_for_selector('text=hi bob', timeout=5000)
        # and history still shows it after reload
        bob.reload()
        bob.wait_for_selector('text=hi bob')
```

```typescript
// Playwright (TS)
test("Alice sends, Bob receives over WebSocket", async ({ browser }) => {
  const alice = await browser.newPage();
  const bob = await browser.newPage();
  await login(alice, "alice"); await login(bob, "bob");
  await joinChannel(alice, "general"); await joinChannel(bob, "general");
  await alice.fill('[data-testid="msg-input"]', "hi bob");
  await alice.click('[data-testid="send-btn"]');
  await expect(bob.locator("text=hi bob")).toBeVisible({ timeout: 5000 }); // real WS
});
```

## Architecture Example

```mermaid
flowchart LR
    subgraph Browser
        UI[Real UI / browser]
    end
    subgraph System[Full running system]
        API[API]
        DB[(DB)]
        WS[WebSocket / realtime]
    end
    UI -->|HTTP + WS realtime| API
    UI --> WS
    API --> DB
    API --> WS
    UI --> ASSERT[assert user-visible outcome]
```

E2E crosses every layer — the *only* test that does.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Highest | Minutes per journey, real infra, cleanup. |
| Feedback speed | Slowest | Minutes; can't gate every commit. |
| Reliability | Lowest | Most brittle/flaky (env, timing, network). |
| Diagnosis | Poor | "Journey failed" — doesn't say which component. |
| Coverage | The whole | Only layer proving full orchestration. |
| Complexity | High | Full system + real client + stable selectors. |

**Advantages:** proves the whole product works — the only test that catches cross-service wiring/config/real-time bugs; gives human confidence. **Disadvantages:** slow, brittle, expensive to maintain, hard to diagnose; a small, flaky E2E suite can burn more team time than it saves. Hence: **few, decisive journeys at the pyramid's tip**, not a coverage proxy.

## Common Mistakes

- **E2E for everything** — the inverted pyramid; slow, flaky, undiagnosable, and it hides logic bugs unit tests would pinpoint.
- **Testing logic through the UI** — asserting a sort or math in a browser journey that a unit test should cover.
- **Fragile selectors** — `text=...`, CSS classes, XPaths that break on any UI tweak; use `data-testid`.
- **Timing/flakiness** — no waiting for WS delivery, expecting instant state; retry/`expect` polling only the truly transient.
- **Leaky state** — tests that leave DB rows, so the next run fails; clean up or use transaction rollback / reset.
- **Real services not faked or not real** — E2E against mocked everything isn't E2E.
- **No retries for genuine transient** vs masking real flake — don't swallow real failures.

## When To Use

- **The few journeys that span the whole stack** and can't be proven below — e.g., "login → send → live-receive → history" on a chat app.
- **Release gates**, not per-commit gates: run E2E on merge to `main` and before releases.
- When you need to prove **real-time flows** (WebSocket) that no lower layer exercises end to end.

## When NOT To Use

- As the primary test layer for anything logic-heavy — use [[Unit Testing]]/[[Integration Testing]]/[[API Testing]].
- For cheap-to-test behavior (validation, status codes, schema) — API tests already cover it.
- For every variation of a journey — keep E2E **few**; vary inputs in API/unit tests.

## Related Concepts

- [[Test Pyramid]]
- [[API Testing]]
- [[Integration Testing]]
- [[Testing Strategy]]
- [[Real-Time Systems]]

## Case Study

**The WebSocket handshake bug.** A chat app worked perfectly in local unit/integration/API tests — every component was green. In production, users saw messages arrive in history but **never appear live**, and a second message sent from the same tab overwrote the first. Root cause: the browser client never completed the real WebSocket handshake (a CORS header / subprotocol mismatch), so it only ever *polled* the REST API — and the poll raced with an in-memory cache. None of the lower layers caught it: they tested REST, not the realtime handshake. One E2E test — "Alice sends, Bob's *browser* shows it live over WebSocket, no reload" — was the only test that would have caught it, because it's the only test that uses a real WS client. Lesson: **for real-time systems, the E2E journey that spans the WS handshake is indispensable** — it's the exact failure mode below the layers' reach.

## Explain It Yourself
> Without looking at the note, explain: "What makes a test E2E, and why is it the most expensive test?" Then explain why a real-time system needs an E2E journey that spans the WebSocket handshake.

## Common Wrong Mental Models
- **Wrong:** "E2E is just a bigger integration test."
  **Correct:** E2E runs a full user journey through the entire real running system (UI, backend, DB, realtime), asserting what the user experiences — not individual components or seams.
- **Wrong:** "If unit/integration/API tests pass, the app works."
  **Correct:** They test components and seams, not the full journey. A real-time handshake bug (CORS/subprotocol) can pass all lower layers and only fail E2E.
- **Wrong:** "E2E should cover everything."
  **Correct:** E2E is 10–100× slower and flakier. It belongs at the top, thinnest tier: few decisive journeys, run on release, not every commit.
- **Wrong:** "E2E is optional if lower layers are green."
  **Correct:** For real-time systems, the E2E journey spanning the WS handshake is indispensable — it's the exact failure mode below the layers' reach.

## Scenarios

### Scenario 1: "Messages never appear live in production"
**Situation:** All lower-layer tests pass, but users don't see messages live.

**Reasoning:** The browser never completed the real WebSocket handshake (CORS/subprotocol mismatch); it only polled REST.

**What you'd do:** Add an E2E test — "Alice sends, Bob's browser shows it live over WebSocket, no reload." See the Case Study above.

### Scenario 2: "The E2E suite is too slow for every commit"
**Situation:** E2E takes too long.

**Reasoning:** Too many E2E tests, or run too often.

**What you'd do:** Keep a few decisive journeys, run on release (or nightly), not every commit. See the Quiz above.

### Scenario 3: "An E2E failure doesn't say which component broke"
**Situation:** A full-journey test fails with no clue.

**Reasoning:** E2E spans the whole stack.

**What you'd do:** Use E2E for the journey; use unit/integration tests to localize failures at the seams.

## Progressive Exercises
1. **Beginner:** Explain what makes a test E2E.
2. **Intermediate:** Write an E2E journey for a chat app (send → receive live).
3. **Advanced:** Reproduce the WS-handshake bug and show why only E2E catches it.
4. **Engineering:** Design the E2E strategy for a chat app: few decisive journeys, run on release.

## Reasoning Quiz
<details>
<summary>1. What makes a test E2E (vs API/integration)?</summary>
It runs a full user journey through the entire real running system — UI, backend, DB, realtime — asserting what the user experiences, not individual components.
</details>

<details>
<summary>2. Why is E2E the most expensive test, and where does it belong in the pyramid?</summary>
Real full system, real client, cleanup, brittleness — it's 10–100× slower than unit tests and flakier. It belongs at the top, thinnest tier: few decisive journeys, run on release, not every commit.
</details>

<details>
<summary>3. Why can a real-time system pass all lower-layer tests and still be broken?</summary>
Lower layers test REST and components, not the real WebSocket handshake. A CORS/subprotocol mismatch can pass them and only fail an E2E journey that uses a real WS client.
</details>

<details>
<summary>4. Why is E2E indispensable for real-time systems?</summary>
The E2E journey spanning the WS handshake is the only test that uses a real WS client — it catches the exact failure mode below the layers' reach.
</details>

## Quiz

<details>
<summary>1. What makes a test E2E (vs API/integration)?</summary>
It runs a full user journey through the entire real running system — UI, backend, DB, realtime — asserting what the user experiences, not individual components.
</details>

<details>
<summary>2. Why is E2E the most expensive test, and where does it belong in the pyramid?</summary>
Real full system, real client, cleanup, brittleness — it's 10–100× slower than unit tests and flakier. It belongs at the top, thinnest tier: few decisive journeys, run on release, not every commit.
</details>

<details>
<summary>3. What bugs only E2E catches?</summary>
Cross-service wiring/config and real orchestration — e.g., a WebSocket handshake that never completes, a renamed field only the browser parses, an auth session that works per-API but not across the full login→use journey.
</details>

<details>
<summary>4. Why are stable selectors like `data-testid` important in E2E?</summary>
CSS classes and visible text change with any UI refactor or localization, breaking the E2E test. `data-testid` is a dedicated, stable hook for testing that survives cosmetic changes.
</details>

<details>
<summary>5. When should you NOT add an E2E test?</summary>
When the behavior is logic (sort, math, validation), status/shape (unit/API tests cover it), or a variation of an already-covered journey. Keep E2E to the few whole-system journeys that uniquely span the stack.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app has been shipping green for months — unit, integration, and API suites all pass — yet users report that messages sent from the *second* browser tab arrive out of order, and on slow networks messages sometimes duplicate. Your E2E suite has exactly one journey and it passes.
> - Design the E2E test(s) that would catch these **real-time, multi-client** failures, and explain why unit/API/integration structurally cannot.
> - Make the E2E suite **stable** (selectors, waiting, cleanup, retry policy) so it can gate releases without flaking.
> - Describe how you'd make a failing E2E *pinpoint* the component (e.g., OpenTelemetry trace export) rather than "journey failed".
>
> <details><summary>Reference approach</summary>
> Add E2E journeys: (1) "two tabs, out-of-order delivery" — open Alice in two tabs, send from both, assert final history is chronologically ordered (the real-time merge ordering bug); (2) "slow-network retry" — throttle the WS, send, assert exactly one message and a stable order. These are real-time orchestration failures only a real browser + WS can expose — unit/API don't run two concurrent real WS clients. Stability: `data-testid` selectors, DB reset + transaction-clean between journeys, `page.waitForFunction` on real WS delivery with a generous but bounded timeout, retry only transient socket asserts (never swallow the ordering assert). Diagnosis: emit OpenTelemetry spans (trace ID logged by the E2E harness) from the send → WS publish → client render path; on failure, export the trace so you can see whether it died in the API, the WS broker, or the client render — turning "journey failed" into a component-level trace.
</details>

---
> [!info] Next
> [[Contract Testing]] · Back to [[Software Architecture Roadmap]]
