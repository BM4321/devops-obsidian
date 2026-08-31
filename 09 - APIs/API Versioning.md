---
title: "API Versioning"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[REST]]"
related:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[Contract Testing]]"
tags:
  - concept
  - api
---

# API Versioning

> [!abstract] One-line summary
> API versioning is the strategy for changing a contract over time without breaking the consumers who depend on it — choosing *when* a change is safe (additive) versus *when* it demands a new version, and *how* consumers select that version.

## Definition

Versioning is the mechanism by which a producer **publishes incompatible changes** (and distinguishes them from compatible ones) so that consumers keep working. It answers two questions: (1) **Is this change safe without a new version?** (additive vs breaking), and (2) **How does a consumer request a particular version?** (URI, header, content negotiation). Versioning is about **preserving the contract**, not just about numbering.

## Why It Exists

Consumers depend on your contract — a mobile app that's months old, a partner integration you don't control, a third-party tool. If you change a response shape, remove a field, or alter semantics, you **break them**, often silently and far away. The pain versioning solves: enabling evolution without coordinated, instant updates of every consumer. Unversioned APIs breed fear of change and "just add a new field and hope nobody notices" — which is how contracts rot.

## Mental Model

Think of a **formatted file format**. Reading a document with format v1 shouldn't break because someone wrote a v2. The reader says "I speak v1, v2, v3" and the document says "I'm v2." Versioning is the **negotiated compatibility** between what the producer can emit and what the consumer can parse.

For a chat API specifically: your mobile app ships once every few weeks; some users never update. If you change the message representation, old apps must still work. So you keep serving what they asked for.

## How It Works

### Additive vs breaking (the real decision)

```mermaid
flowchart TD
    C[Change requested] --> A{Is it additive?}
    A -->|Yes: add field, add endpoint, add enum value| OK[No new version needed]
    A -->|No: remove/rename field, change type, change semantics, break idempotency| BR[Breaking]
    BR --> NV[New version required]
    OK --> Publish[Publish; additive change is backward compatible]
    NV --> Build[Build v2; keep v1 alive for a deprecation window]
```

- **Additive** — adding an optional field, a new endpoint, a new enum value, a new pagination param. Safe: old clients ignore what they don't know.
- **Breaking** — removing/renaming a field, changing a type or enum meaning, changing default behavior, changing status codes clients branch on, removing an endpoint, making previously-idempotent op non-idempotent.

Rule of thumb: **additive changes are cheap and don't need a version; breaking changes need a version.** A naive team versions on *any* change; a senior team versions only on breaking changes, keeping the surface stable.

### Strategies (how a consumer selects a version)

| Strategy | How | Pros | Cons |
|----------|-----|------|------|
| **URI path** | `/api/v1/conversations`, `/api/v2/...` | Explicit, cache-friendly, obvious, tools work | Versions leak into URLs; can't serve two shapes of the same resource easily |
| **Header** | `Accept-Version: v2` (custom header) | URL stays clean | Not cacheable by default; easy to forget; tooling must send header |
| **Content negotiation** | `Accept: application/vnd.chat.v2+json` | Restful, per-representation | Verbose; only works when differences are representational (media-type) |

**Recommendation:** use the **URI path** for coarse, breaking evolution (most common), and keep per-field growth *additive* within a version so you rarely need a new one.

## Example

Chat app, message representation:

```
v1: GET /api/v1/messages/{id}
   { "id": 1, "text": "hi", "ts": 1620000000 }

Change: you want to rename `text` → `body` and add `edited_at`.
```

- `edited_at` is **additive** → add it in v1. No version bump.
- renaming `text` → `body` is **breaking** → must be `v2`.

```
v2: GET /api/v2/messages/{id}
   { "id": 1, "body": "hi", "ts": 1620000000, "edited_at": null }
```

The URI strategy makes it explicit which shape the caller gets.

## Code Example

FastAPI — versioning via separate routers:

```python
from fastapi import FastAPI, APIRouter

app = FastAPI()
v1 = APIRouter(prefix="/v1/messages")
v2 = APIRouter(prefix="/v2/messages")

messages = {1: {"text": "hi"}}

@v1.get("/{mid}")
def get_v1(mid: int):
    m = messages[mid]
    return {"id": mid, "text": m["text"], "ts": 1620000000}

@v2.get("/{mid}")
def get_v2(mid: int):
    m = messages[mid]
    return {"id": mid, "body": m["text"], "edited_at": None}

app.include_router(v1)
app.include_router(v2)
```

TypeScript — the client pins the version in the base URL:

```ts
const api = (version: 1 | 2) => ({
  getMessage: async (id: number) =>
    (await fetch(`/api/v${version}/messages/${id}`)).json(),
});
```

## Architecture Example

Versioning lives at the **entry boundary** and must be preserved behind proxies/caches. The routing of `/v1/*` and `/v2/*` can even be done at the gateway:

```mermaid
flowchart LR
    OldClient[Old mobile app] -->|/api/v1/*| GW[Gateway / LB]
    NewClient[New mobile app] -->|/api/v2/*| GW
    GW --> V1[API service v1]
    GW --> V2[API service v2]
    V1 --> DB[(DB)]
    V2 --> DB
```

Because both versions hit the same data, the backend can serve both while consumers migrate.

## Tradeoffs

- **Many versions vs few:** every extra version costs maintenance (two code paths, two tests, two docs, double bug surface). Prefer **fewer, additive-first** versions.
- **Path vs header vs media type:** path is explicit and debuggable but pollutes URLs; header keeps URLs clean but is less visible/cacheable; media-type is standards-pure but most complex.
- **Deprecation window:** how long do you keep vN alive? Shorter = less cost, but more migration risk; longer = safer, costlier.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Every live version is ongoing maintenance |
| Complexity | Medium | Routing + tests + docs per version |
| Performance | Neutral | Usually negligible |
| Scalability | Neutral | Independent of versioning |
| Reliability | High | The whole point — don't break consumers |
| Security | Medium | Old versions may carry old vulns; deprecate them |
| Operational burden | Medium-High | Run+test multiple versions |
| Dev experience | Medium | Clarity vs complexity balance |

## Common Mistakes

- **Versioning on every small change** — version churn, more code paths than necessary.
- **Silent breaking changes** *without* a version — renames, type changes slipped in.
- **Never deprecating old versions** — indefinite upkeep, attack surface.
- **Versioning the *representation* in the URL but not the semantics** — you bump the number and still change it anyway.
- **Confusing version with date/commit/build** — semver-ish `v1`, `v2` for the contract, not `v2024.11.03.2`.
- **Breaking semantics but keeping the shape** — new meaning of an existing field (the sneakiest break).
- **No deprecation headers** — consumers have no warning to migrate.

## When To Use

- Any API that has external consumers you don't control.
- Any API you expect to evolve while consumers lag behind.
- A public/partner-facing API — non-negotiable.

## When NOT To Use

- Strictly **internal, same-deploy** services you fully control and ship together (additive within the branch is fine; versioning adds ceremony).
- Rapid throwaway prototypes you're not committing to — premature versioning is waste.
- Where the real need is just **contract testing** rather than long-lived version buckets.

## Related Concepts
[[API Design]] · [[REST]] · [[Contract Testing]] · [[API Security]] · [[Backend Architecture]]

## Case Study

The chat app learned this the hard way. V1 message format used `{text, ts}`. A feature needed renaming `text` → `body`. The team wanted to just rename it (one `grep` seemed safe) — but a partner integration and 3-month-old app versions broke, silently showing `undefined`. Fix: new `v2` endpoint with `body` and `edited_at`, `v1` frozen, `Deprecation` header added with a 6-month migration window, and contract tests locking both. Now the rule is: **renames, removals, type changes → new version; additions → same version.**

## Explain It Yourself
> Without looking at the note, explain: "What counts as a breaking change vs an additive change, and why does that distinction drive versioning?" Then explain the tradeoff between URL versioning and header versioning.

## Common Wrong Mental Models
- **Wrong:** "Any change to the API needs a new version."
  **Correct:** **Additive** changes (new optional param, new field, new endpoint) fit within the current version. Only **breaking** changes (renames, removals, type changes, changed semantics) need a new version.
- **Wrong:** "Renaming a field is a safe, small change."
  **Correct:** It's **breaking** — old clients reading `text` get `undefined`. Renames/removals/type changes require a new version and a migration window.
- **Wrong:** "Versioning is just about the URL."
  **Correct:** Versioning is a *contract* decision. URL (`/v2/`) is common and explicit; header/negotiation versioning is another approach. The key is a clear, communicated contract.
- **Wrong:** "You can drop old versions immediately."
  **Correct:** Consumers need a **migration window** (deprecation header, timeline). Freeze old versions, don't delete them abruptly.

## Scenarios

### Scenario 1: "I want to rename a field"
**Situation:** Rename `text` → `body` in the message format.

**Reasoning:** This is **breaking** — old clients break silently.

**What you'd do:** Add a `v2` endpoint with `body`; freeze `v1`; add a `Deprecation` header with a migration window; lock both with contract tests. See the Case Study above.

### Scenario 2: "I want to add an optional field"
**Situation:** Add `?include=members` or a new optional field.

**Reasoning:** This is **additive** — old clients don't send it and get the old default.

**What you'd do:** Add it within the current version. No new version needed.

### Scenario 3: "Old app versions break after a change"
**Situation:** A 3-month-old app version shows `undefined`.

**Reasoning:** A breaking change was made without versioning/migration.

**What you'd do:** Restore the old contract (or add a versioned endpoint), and adopt the rule: renames/removals/type changes → new version; additions → same version.

## Progressive Exercises
1. **Beginner:** Classify a list of API changes as breaking or additive.
2. **Intermediate:** Add a versioned endpoint (`/v2/`) for a breaking change and freeze `v1`.
3. **Advanced:** Design a deprecation/migration policy (headers, timeline) and contract tests for both versions.
4. **Engineering:** Design the versioning strategy for a public API with external consumers, balancing evolution and stability.

## Reasoning Quiz
<details>
<summary>1. Is adding an optional query param a breaking change?</summary>
No — it's additive. Old clients don't send it and get the old default; new clients opt in. Additive changes fit within the current version.
</details>

<details>
<summary>2. Why is renaming a field breaking, and what must you do?</summary>
Old clients reading the old name get undefined — it breaks silently. Renames/removals/type changes need a new version, a frozen old version, and a migration window.
</details>

<details>
<summary>3. Why can't you drop an old version immediately?</summary>
Consumers need time to migrate. Freeze old versions, add a Deprecation header, and give a migration window before removal.
</details>

<details>
<summary>4. What's the tradeoff between URL versioning and header versioning?</summary>
URL (/v2/) is explicit, cacheable, and easy to debug, but clutters URLs and can proliferate. Header/negotiation versioning keeps URLs clean but is less visible and harder to cache/diagnose. Choose based on your consumers and tooling.
</details>

## Quiz

<details>
<summary>1. Is adding an optional query param `?include=members` a breaking change needing a version?</summary>
No. It's **additive** — old clients don't send it and get the old default; new clients opt in. Additive changes fit within the current version.

</details>

<details>
<summary>2. Renaming a JSON field from `text` to `body` — breaking or additive? What must you do?</summary>
**Breaking** — any old client parsing `.text` breaks. You must introduce a new version (`v2`) that serves the new shape and keep `v1` alive during a deprecation window.

</details>

<details>
<summary>3. Compare URI-path, header, and content-negotiation versioning — one strength and one weakness each.</summary>
Path: explicit and debuggable, but pollutes URLs. Header (`Accept-Version`): clean URLs, but not cacheable by default and easy to miss. Content-negotiation (`Accept: application/vnd.chat.v1+json`): standard and clean, but most complex and only suited to representation-shape changes.

</details>

<details>
<summary>4. What's the danger of keeping old versions alive indefinitely?</summary>
Each live version is extra maintenance (double code paths, tests, docs) **and** attack surface — old code tends to lag on security patches and rate-limit/config. Old versions should be deprecated on a scheduled window.

</details>

<details>
<summary>5. Why does breaking a field's *semantics* (same name, different meaning) count as breaking even though no field was removed?</summary>
Because compatibility is about **semantics, not syntax**. If a client read `status` as a user-friendly string and you make it an error code, old clients interpret it wrong — a silent break worse than a rename, because there's no compilation/runtime error, just bad data.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat API is at `v1` with 50,000 active monthly consumers including partners you don't control. The business now needs **end-to-end encryption (E2EE)** which fundamentally changes the message shape (`content` becomes an encrypted blob, `type` values change, a `device` field appears) — a textbook breaking change across nearly every endpoint.
> Design the versioning rollout: how many versions live? What's the deprecation schedule for v1? How do you handle the fact that E2EE can't be "fallback" to plaintext for old clients that share a conversation with new ones? Is this really a `v2`, or does it need a **separate API** (since the security model is different)? Consider: header negotiation vs path, dual-write of both formats, migration of in-flight data, and how you test that both versions remain correct. Write your reasoning as an ADR.

---
> [!info] Next
> [[Pagination]] · Back to [[Software Architecture Roadmap]]
