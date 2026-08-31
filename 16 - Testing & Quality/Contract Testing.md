---
title: "Contract Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: advanced
status: learning
prerequisites:
  - "[[API Testing]]"
  - "[[API Design]]"
related:
  - "[[API Testing]]"
  - "[[Testing Strategy]]"
  - "[[Testing & Quality]]"
  - "[[Microservices]]"
tags:
  - concept
  - testing
  - contract-test
  - pact
  - microservices
---

# Contract Testing

> [!abstract] One-line summary
> Contract testing — typically **consumer-driven** via **Pact** — records exactly what each consumer *expects* from a provider and runs those expectations against the real provider, so providers evolve independently without silently breaking clients, and consumers catch a contract break the moment it ships.

## Definition

**Contract testing** verifies that a **consumer** (a client: web app, mobile app, another service) and a **provider** (an API/service) agree on the **shape of their interaction** — the request the consumer sends and the response it expects — without running them together. In **consumer-driven contract testing (CDCT)** with **Pact**:

1. The **consumer** declares, for each interaction it relies on: *the request it will make* and *the exact response it expects* (status, headers, body shape, fields).
2. These expectations are published as a **contract (a Pact file)**.
3. The **provider** runs the contract against itself ("can I satisfy this consumer's expectation?") as a test.

If a provider changes and breaks a consumer's expectation, the **provider's contract test fails** — even though the provider never ran the consumer — so the break is caught *before* deploy, not by the consumer in production. This is the layer that lets providers and consumers **evolve independently**.

## Why It Exists

In a system with many clients, the classic failure: the provider team ships a "safe" change (a field renamed, a response shape changed, an endpoint removed), but some consumer was built against the old shape. With **[[API Testing]]** on the provider only, the provider tests its *own* assumptions — which usually still pass because the provider knows its own API. The breakage only surfaces when the consumer is *actually used* in production. That's a **contract break**, and it's invisible to provider-side-only testing.

Contract testing exists to **make the consumer's expectation an explicit, tested artifact**: the provider can no longer silently violate it. It's the mechanism behind "you can change your service freely *as long as you don't break the contract*" — which is the entire promise of independent service evolution in [[Microservices]].

It sits in the middle tier of the [[Test Pyramid]], complementing [[API Testing]]: API tests verify the provider behaves well *for itself*; contract tests verify it behaves well *for each specific consumer*.

## Mental Model

Think of a contract as a **marriage of expectations**, or better, a **signed agreement**: "For request X, the provider promises exactly response Y." The consumer writes the agreement (what it needs); the provider must honor it. The **Pact broker** is the filing cabinet — where agreements are published and where the provider proves compliance.

Another good model: **the API as a plug and the consumer as a socket.** The consumer specifies the exact socket shape it needs; the provider must manufacture the plug to fit *that* socket — even if the provider thinks it improved the plug. The contract test is the "does the plug fit the socket?" gauge.

## How It Works

### Consumer side (pact)
The consumer writes "I expect `POST /messages` → `201` with body `{id, channel_id, sender, text}`."

```python
# consumer test using pact-python
@pytest.fixture
def pact(consumer="chat-web", provider="chat-api"):
    return Pact(consumer="chat-web", provider="chat-api")

def test_post_message(pact):
    expected = {"id": 1, "channel_id": "general", "sender": "alice", "text": "hi"}
    (pact
     .given("user alice is in general")            # state
     .upon_receiving("a message from alice")
     .with_request("POST", "/messages",
                   headers={"Authorization": "Bearer ..."},
                   body={"channel_id": "general", "text": "hi"})
     .will_respond_with(200, body=expected))
    with pact:
        res = chat_web_client.post_message("general", "hi")  # consumer's REAL call
    assert res == expected
```

The `with pact:` block runs the consumer's *real* HTTP client against the Pact mock; Pact verifies the consumer sends what it *said* it would. On success Pact writes `pacts/chat-web-chat-api.json`.

### Provider side (pact verify)
The provider verifies it honors each published contract, using the contract's **provider states** to set up data:

```python
# provider verification with pact-verifier
@pytest.fixture
def provider(api): return pact_verifier()

def test_provider_honors_consumer_contract(p):
    p.honor_provider_state("POST alice", lambda: seed_channel("general", alice))
    p.verify("pacts/chat-web-chat-api.json", "http://localhost:8000")
```

Provider tests fetch every consumer's pact and check the API actually returns the documented response for the documented request. A shape change that breaks `chat-web` shows up **here**, not in prod.

### Publishing & the broker
A **Pact Broker** stores pacts + results, so consumers publish and providers verify against the *latest* contract. CI gates on the result.

## Example

**Interaction:** `GET /messages?channel=general` returns a `200` array of `{id, text, sender, created_at}`.

- **Consumer** (web/mobile) declares it needs exactly those fields.
- **Provider** (API) is verified against that declaration.
- When the provider renames `sender` → `author`, the **provider's contract verify FAILS**, and the break is caught pre-release.

## Code Example

```python
# Consumer (web app) declares its expectation with Pact
def test_get_messages(pact):
    expected = [{"id": 1, "sender": "alice", "text": "hi", "created_at": "2026-01-01T00:00:00Z"}]
    pact.upon_receiving("messages for general") \
        .with_request("GET", "/messages", query="channel=general") \
        .will_respond_with(200, body=expected)
    with pact:
        got = web.get_messages("general")
    assert got == expected          # consumer's contract, asserted
```

```typescript
// Provider verification (Jest / pact-js)
provider.verify()
  .withState("channel general has messages", () => seed())
  .withContract("pacts/chat-web-chat-api.json")
  .then(() => console.log("contract honored"));
```

```bash
# Pact Broker CLI — publish & verify
pact-broker publish pacts/ --consumer-app-version 1.2.0
pact-broker can-i-deploy --pacticipant chat-api --to 1.2.0   # gate: all consumers ok?
```

## Architecture Example

```mermaid
flowchart LR
    C[Consumer<br/>web / mobile] -->|writes expectation| PACT[Pact contract]
    P --> BROKER[(Pact Broker)]
    BROKER -->|provider verifies| PROV[Provider API]
    PROV -->|honors?| BROKER
    BROKER -->|can-i-deploy gate| CD[Deploy provider]
```

Consumer publishes; provider proves it satisfies every consumer; the broker gates deploys.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium–High | Pact setup, consumer + provider tests, broker. |
| Feedback | Good | Provider catches breaks at verify, not prod. |
| Reliability | High | Deterministic (no real cross-network runtime). |
| Coverage | The consumer contract | Not full behavior — that's API/E2E. |
| Complexity | High | Two suites + broker + versioning discipline. |
| Independence | High (the point) | Teams evolve independently. |

**Advantages:** the only test that stops a provider change from breaking a consumer *before* prod; lets services deploy independently; catches shape/field/status drift explicitly. **Disadvantages:** only covers the interactions consumers *thought* to write (you must keep contracts up to date); setup + broker overhead; doesn't replace E2E for full journeys.

## Common Mistakes

- **Assuming API tests on the provider are enough** — they test the provider's own happy path, not each consumer's expectation; the break is invisible until the consumer actually runs.
- **Consumers writing contracts too "loosely"** — e.g., not asserting fields they actually parse, so a rename sneaks through.
- **Forgetting provider states** — contract data isn't there, so verify is flaky or meaningless.
- **No Pact broker / versioning** — contracts pile up, deploys gate on stale ones.
- **Contract tests as a substitute for API tests** — contract tests don't cover auth/validation/perf the API layer should.
- **Consumers never publishing updated contracts** — the contract drifts from the real consumer.

## When To Use

- **Microservices / many consumers** where providers and consumers evolve independently and must not break each other.
- When a **client is external or out-of-your-team** (mobile apps, partner integrations) — you can't just fix the consumer.
- When your deploy velocity is limited by "will this break the other service?"

## When NOT To Use

- **Monolith** with a single client — API/E2E tests already cover it; Pact adds overhead.
- When there's **no consumer you must protect** (an internal API with one trusted caller you control).
- As a **full-journey test** — it only covers declared interactions; use [[End-to-End Testing]] too.

## Related Concepts

- [[API Testing]]
- [[Testing Strategy]]
- [[Microservices]]
- [[API Design]]

## Case Study

**The field rename that didn't break CI.** A chat-app API team renamed `sender` → `author` on the message response in a "no breaking change" sprint — their API tests passed, since they'd renamed the expectation too. In production, the mobile app, which parsed `sender`, silently dropped the sender name. The fix wasn't a rollback — it was *introducing consumer-driven contracts*: the mobile team published a Pact expecting `sender`; the API team's contract-verify test **immediately failed** on the rename, because the provider was now tested against the consumer's real expectation, not its own. From then on, a provider change that breaks any consumer is caught in CI before release, and both teams gained the freedom to change anything *except* the pinned contract. Lesson: contract testing is what makes **independent evolution safe** — it converts "we broke a client" from a production incident into a CI failure.

## Explain It Yourself
> Without looking at the note, explain: "What is consumer-driven contract testing, and who writes the contract?" Then explain how a provider breaking a contract is caught before production.

## Common Wrong Mental Models
- **Wrong:** "Contract testing is the same as integration testing."
  **Correct:** Contract testing verifies the *API contract* between consumer and provider without running the consumer — the consumer declares its expectation (Pact), and the provider is tested against it. It's not a full integration test.
- **Wrong:** "The provider defines the contract."
  **Correct:** In consumer-driven contracts, the **consumer** declares the exact request/response it expects; the provider is tested against that declaration. The consumer's expectation is the source of truth.
- **Wrong:** "If my API tests pass, I haven't broken a client."
  **Correct:** Your API tests use your own expectations. A consumer may depend on a field you renamed. Contract testing catches that by testing the provider against the consumer's real expectation.
- **Wrong:** "Contract testing is only for external APIs."
  **Correct:** It's valuable for any service-to-service boundary where independent evolution matters — internal microservices too.

## Scenarios

### Scenario 1: "A field rename broke the mobile app in production"
**Situation:** The API renamed `sender` → `author`; API tests passed but the mobile app broke.

**Reasoning:** The API tested against its own expectations, not the consumer's.

**What you'd do:** Introduce consumer-driven contracts — the mobile team publishes a Pact expecting `sender`; the provider's contract-verify test fails on the rename. See the Case Study above.

### Scenario 2: "Two teams want to evolve independently"
**Situation:** Provider and consumer change at different paces.

**Reasoning:** Contract testing makes independent evolution safe.

**What you'd do:** Publish consumer contracts; the provider is tested against them, so it can change anything except the pinned contract.

### Scenario 3: "A breaking change is caught in CI, not production"
**Situation:** A provider change breaks a consumer.

**Reasoning:** Contract-verify tests run every published consumer pact against the provider.

**What you'd do:** Ensure the provider's CI runs contract-verify against all consumer pacts, so a break is a CI failure, not an incident.

## Progressive Exercises
1. **Beginner:** Explain who writes the contract in consumer-driven testing.
2. **Intermediate:** Write a Pact contract for a chat API endpoint.
3. **Advanced:** Set up provider contract-verify in CI so a consumer break fails the build.
4. **Engineering:** Design the contract testing strategy for a chat app's service boundaries.

## Reasoning Quiz
<details>
<summary>1. What is consumer-driven contract testing and who writes the contract?</summary>
The consumer declares the exact request/response it expects; the provider is tested against that declaration. The consumer's expectation is the source of truth, published as a Pact contract.
</details>

<details>
<summary>2. How does a provider breaking a contract get caught before production?</summary>
The provider's contract-verify test runs every published consumer pact against the provider; if a provider change violates any consumer's expectation, that provider test fails — even though the provider never runs the consumer.
</details>

<details>
<summary>3. Why isn't 'my API tests pass' enough to know I didn't break a client?</summary>
Your API tests use your own expectations. A consumer may depend on a field you renamed. Contract testing tests the provider against the consumer's real expectation.
</details>

<details>
<summary>4. What does contract testing make safe?</summary>
Independent evolution — a provider can change anything except the pinned contract, and a consumer break is caught in CI, not production.
</details>

## Quiz

<details>
<summary>1. What is consumer-driven contract testing and who writes the contract?</summary>
The **consumer** declares the exact request/response it expects; the **provider** is tested against that declaration. The consumer's expectation is the source of truth, published as a Pact contract.
</details>

<details>
<summary>2. How does a provider break a contract get caught before production?</summary>
The provider's contract-verify test runs every published consumer pact against the provider; if a provider change violates any consumer's expectation, that provider test fails — even though the provider never runs the consumer.
</details>

<details>
<summary>3. Why is provider-only API testing not enough?</summary>
API tests verify the provider against *its own* expectations (which match the code it wrote). They can't see that a *consumer* depends on a field/status the provider just changed. Contract tests capture the consumer's view.
</details>

<details>
<summary>4. What is the Pact Broker and what does it enable?</summary>
A store for published contracts and verification results. It lets consumers publish, providers verify against, and deploy gates (`can-i-deploy`) confirm all consumers still agree — the machinery of independent evolution.
</details>

<details>
<summary>5. What does contract testing NOT cover?</summary>
Full user journeys (that's E2E), security/authz details, performance, or interactions a consumer never wrote down — it only pins the declared interactions.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat API serves three consumers: a web app, an iOS app, and a third-party partner integration. The API team wants to rename `created_at` → `timestamp` and add a new `reaction_count` field to `GET /messages`. Your current suite is provider-side API tests that all pass, and there are no consumer dependencies to help you.
> - Design a **consumer-driven contract** setup (Pact) with the web, iOS, and partner as consumers that would tell you, per consumer, whether the rename or the new field breaks them.
> - Show the Pact provider-state and consumer tests for the exact interaction, and the broker `can-i-deploy` gate.
> - Explain what happens to the rename per consumer (breaking vs non-breaking) and how contract testing makes the decision safe.
>
> <details><summary>Reference approach</summary>
> Create consumer contracts: web expects `{id, sender, text, created_at}`; iOS expects `{id, sender, text, created_at}` and parses it; partner expects `{id, text}` only. Publish all to the broker. Provider runs Pact-verify: the rename `created_at`→`timestamp` breaks web & iOS (they assert `created_at`) but not partner. So the rename is **breaking** for 2/3 consumers — you must either add the rename back / add `created_at` back / coordinate, or ship it behind a version. Adding `replies` is **non-breaking** (Pact ignores extra fields unless consumer asserts absence), so it's safe. `can-i-deploy chat-api --latest` checks all consumers' verify results before the API can ship — turning a would-be cross-team breakage into a CI gate you resolve deliberately, per consumer.
</details>

---
> [!info] Next
> [[Load Testing]] · Back to [[Software Architecture Roadmap]]
