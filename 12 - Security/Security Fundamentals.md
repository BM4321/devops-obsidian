---
title: "Security Fundamentals"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[TLS]]"
  - "[[Backend Architecture]]"
related:
  - "[[Threat Modeling]]"
  - "[[Encryption]]"
  - "[[Secrets Management]]"
  - "[[OWASP Top Ten]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - mindset
---

# Security Fundamentals

> [!abstract] One-line summary
> Security is a property of the whole system — enforced by a mindset (threat modeling, least privilege, defense in depth) and measured against the CIA triad (confidentiality, integrity, availability).

## Definition

Security is the practice of making a system behave correctly even when **attacked** — by adversaries who control some of its inputs, some of its environment, or some of its users. It is not a feature or a tool; it is a property that must be designed in and continuously re-verified. The core properties are expressed by the **CIA triad**:

- **Confidentiality** — data is readable only by those authorized.
- **Integrity** — data is not altered in transit or at rest without detection.
- **Availability** — the system serves legitimate users when they need it.

## Why It Exists

Software is exposed to adversaries by default: anything that accepts input is an attack surface. Before security as a discipline, "we trusted the user" was the norm — and every such system got broken: SQL injection leaked millions of records, unhashed password databases were dumped and reused everywhere, unauthenticated admin endpoints shipped. The pain before security fundamentals: **a single mistake anywhere could compromise everything**, and fixing it after the fact was impossible because the data was already gone.

Security fundamentals exist to make defense *systematic* rather than reactive: you decide in advance where the value is, who might attack it, and what you will do about each layer — before an attacker finds it for you.

## Mental Model

Imagine a **medieval castle**: the king (your data/asset), a series of concentric walls (defense in depth), guarded gates at each layer (each layer's controls), guards who only let people in who *need* to be there (least privilege), and a map the defender draws in advance of where the walls are thin and who might besiege them (threat modeling). No single wall is perfect — so you never rely on only one. And you assume that if an outer wall falls, the inner ones still protect the crown jewels.

The CIA triad is the "what you are protecting." Defense in depth is "how." Least privilege is "the rule." Threat modeling is "the planning."

## How It Works

The security mindset is a set of recurring questions applied at every layer:

1. **Know your assets and value.** What data, keys, money, or reputation is at stake? An attacker's target = your most valuable, least defended asset.
2. **Identify the attack surface.** Everything that takes untrusted input: web endpoints, APIs, file uploads, SSRF-able outbound requests, dependencies, the network, the build pipeline.
3. **Model the threat.** Who are the adversaries (script kiddie, insider, nation-state, automated bot), what do they want, and what can they reach? See [[Threat Modeling]].
4. **Apply least privilege.** Every actor, process, service, and token gets the *minimum* permission needed, for the minimum time. No service account that can drop the whole database.
5. **Defend in depth.** Multiple independent controls per risk, so one failure does not equal compromise: validation *and* parameterized SQL *and* least-privilege DB user *and* network isolation.
6. **Assume breach and plan for it.** Log, detect, limit blast radius, rotate, and be able to answer "what do we do when the outer wall falls?"

## Example

A chat app stores user DMs. Confidentiality: only sender+recipient can read (ideally via [[Encryption]]/E2EE — see [[Matrix E2EE]]). Integrity: messages can't be tampered with in flight (TLS, signatures). Availability: the API stays up under a bot flood ([[Abuse Prevention]]). Each maps to concrete controls, and a single design decision (e.g., "server can read DM plaintext") can violate confidentiality even if everything else is perfect.

## Code Example

Least privilege on a database connection — a service that only reads messages should not connect as an admin:

```python
# db.py — least privilege: read-only role for the message-reader service
import os
import psycopg2

DATABASE_URL = os.environ["MESSAGE_READER_DB_URL"]  # not in code/repo

# The URL points to a role with SELECT-only grants, not the app superuser.
conn = psycopg2.connect(DATABASE_URL)
```

And validating untrusted input before use — never trusting that "the client is honest":

```typescript
// A web server must not trust the client to tell it the truth.
// The authorization decision comes from the session/token, not the body.
function authorizeChannel(userId: string, channelId: string): boolean {
  // membership checked server-side; client-supplied role is ignored
  return membershipStore.isMember(userId, channelId);
}
```

## Architecture Example

```mermaid
flowchart TD
    subgraph Edge
        LB[Load Balancer / WAF]
        RL[Rate Limiting]
    end
    subgraph App[Application Layer]
        AUTH[AuthN/AuthZ]
        VALIDATE[Input Validation]
        SQL[Parameterized Queries]
    end
    subgraph Data[Data Layer]
        DB[(DB read-only role)]
        KMS[Key/Secret Manager]
    end
    User -->|HTTPS/TLS| LB
    LB --> RL --> AUTH
    AUTH --> VALIDATE --> SQL
    SQL --> DB
    VALIDATE --> KMS
```

Each arrow is a layer; no single layer is trusted to be the whole defense. An attacker must defeat the WAF, the rate limiter, authN/Z, validation, and the least-privilege DB role to reach the crown jewels.

## Tradeoffs

- **Advantage:** systematic, repeatable, layered defense; a mistake in one layer rarely equals total compromise.
- **Disadvantage:** complexity, latency (encryption, validation, checks), operational burden, and developer friction — "secure" is usually slower and more annoying.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Layers cost money and time; cheapest to design in early. |
| Complexity | Medium-High | Many controls interacting; harder to reason about. |
| Performance | Medium | TLS, hashing, validation add latency. |
| Scalability | Medium | More layers = more moving parts, but stateless auth scales fine. |
| Reliability | Medium | Overly aggressive controls can cause false blocks/outages. |
| Security | High | The point of the discipline. |
| Operational burden | Medium | Key rotation, monitoring, patching. |
| Dev experience | Low-Medium | Friction: MFA, least privilege, review. |

## Common Mistakes

- Treating security as a checklist at the end instead of a mindset from the start.
- **Relying on a single control** (e.g., only input validation) with no defense in depth.
- Granting **global admin** because "it's easier" — violating least privilege.
- Ignoring the **supply chain** (dependencies, build pipeline) as part of the attack surface.
- Thinking security is only "the backend's job" — the client, config, and keys are surface too.
- Confusing **security through obscurity** ("nobody will find this") with security.

## When To Use

- For any system that accepts untrusted input, stores data, or runs a network service — i.e., essentially everything.
- During **architecture and design** (cheapest time), and continuously via threat modeling and reviews.
- Whenever you add authN/Z, secrets, encryption, or an internet-facing endpoint.

## When NOT To Use

- For a throwaway local prototype with zero real data and zero exposure — though good habits still apply. But even then, **never** commit real secrets or hash passwords with a fast hash.
- There is no real case to skip defense-in-depth for production; only the *depth* varies with the value at risk.

## Related Concepts

- [[Threat Modeling]]
- [[OWASP Top Ten]]
- [[Encryption]]
- [[Secrets Management]]
- [[Abuse Prevention]]
- [[Security]]

## Case Study

**2013 Adobe breach**: an attacker accessed a database of ~38 million passwords that were *encrypted* with 3DES (reversible) rather than hashed with a slow KDF. The encryption keys were weak, many passwords were identical (no per-user salt), and a fast GPU could crack them at scale. The lesson: **at-rest protection must make plaintext retrieval computationally prohibitive** — that is what [[Password Hashing]] with per-user salt and a slow KDF achieves. Adobe also failed at least-privilege and network segmentation: the data was reachable with too little friction. Every layer of the castle — confidentiality (encryption not hashing), least privilege, and segmentation — had failed together.

## Explain It Yourself
> Without looking at the note, explain: "What are the CIA triad and defense in depth, and why is a single security control insufficient?" Then explain why at-rest password protection must make plaintext retrieval computationally prohibitive.

## Common Wrong Mental Models
- **Wrong:** "One strong control is enough."
  **Correct:** Any control can be bypassed, misconfigured, or defeated. **Defense in depth** layers independent controls so the failure of one doesn't compromise the system.
- **Wrong:** "Encryption and hashing are interchangeable for passwords."
  **Correct:** Encryption is reversible (with a key); hashing is one-way. For passwords you want a **slow, salted hash** (KDF), not encryption — encryption keys can be stolen and reversed.
- **Wrong:** "Security is a feature you add at the end."
  **Correct:** It's a cross-cutting concern that must be designed in (threat modeling, least privilege, segmentation) — retrofitting is expensive and leaky.
- **Wrong:** "Confidentiality is the only thing that matters."
  **Correct:** The CIA triad is confidentiality, integrity, and availability. A system that's secure but unavailable (or silently corrupted) is still failing.

## Scenarios

### Scenario 1: "A database of passwords was cracked"
**Situation:** The Adobe breach — passwords were *encrypted* (reversible) with weak keys, no per-user salt.

**Reasoning:** At-rest protection must make plaintext retrieval computationally prohibitive. Encryption with weak keys and no salt fails this.

**What you'd do:** Use a slow, salted KDF (bcrypt/argon2) for passwords. See the Case Study above and [[Password Hashing]].

### Scenario 2: "One control failed and the whole system was compromised"
**Situation:** A single misconfigured control led to full compromise.

**Reasoning:** No defense in depth — one gate, no concentric walls.

**What you'd do:** Layer controls: least privilege, network segmentation, encryption, monitoring. The failure of one shouldn't expose everything.

### Scenario 3: "The system is secure but unavailable"
**Situation:** A DDoS takes the service down.

**Reasoning:** Availability is part of the CIA triad — a secure-but-down system is still failing.

**What you'd do:** Design for availability (redundancy, rate limiting, graceful degradation) alongside confidentiality and integrity.

## Progressive Exercises
1. **Beginner:** Classify a set of controls by which CIA property they protect.
2. **Intermediate:** Apply defense in depth to a simple app (auth + input validation + least privilege + logging).
3. **Advanced:** Analyze a real breach (e.g., Adobe) and identify which layers failed.
4. **Engineering:** Design the security posture for a chat app across the CIA triad, with defense in depth at each layer.

## Reasoning Quiz
<details>
<summary>1. What does defense in depth mean, and why is a single control insufficient?</summary>
Layering multiple independent controls so the failure of any one doesn't compromise the system. A single control is insufficient because any control can be bypassed, misconfigured, or defeated.
</details>

<details>
<summary>2. Why is encryption wrong for passwords but right for data at rest?</summary>
Encryption is reversible (with a key) — if the key is stolen, plaintext is recovered. Passwords need a one-way, slow, salted hash (KDF) so plaintext retrieval is computationally prohibitive. Encryption is for data you need to decrypt; hashing is for verification.
</details>

<details>
<summary>3. Why is availability part of security?</summary>
The CIA triad is confidentiality, integrity, and availability. A system that's secure but unavailable (DDoS, outage) is still failing its purpose.
</details>

<details>
<summary>4. Why is security a design concern, not an add-on?</summary>
Retrofitting security is expensive and leaky. Threat modeling, least privilege, and segmentation must be designed in from the start to be effective.
</details>

## Quiz

<details>
<summary>1. What does "defense in depth" mean, and why is a single control insufficient?</summary>

It means layering multiple independent controls so that the failure of any one does not compromise the system. A single control is insufficient because any control can be bypassed, misconfigured, or defeated; the castle relies on concentric walls, not one gate.
</details>

<details>
<summary>2. Which CIA property is violated when a message is silently altered during transmission, and what control protects it?</summary>

Integrity. Protected by TLS (message authentication) and/or digital signatures — tampering is detectable.
</details>

<details>
<summary>3. Give a concrete example of least privilege in a chat app's database layer.</summary>

The message-reading service connects as a role with SELECT-only grants on the messages table and no ability to drop the database or write other tables; a compromised service cannot destroy data it had no right to touch.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You inherit a chat app with a single "admin" database role used by every service, a shared JWT secret committed to the repo, no logging of admin actions, and TLS that was never enabled on internal services. Prioritize the fixes. Which is the *first* you would do tonight, and which would you defer — and what is your reasoning (blast radius vs effort vs irreversibility)? Write the plan as a sequence of 5 steps with a risk rating before each.
>
> <details><summary>Reference approach</summary>
> (1) **Rotate the leaked JWT secret immediately** — an exposed signing key lets anyone forge tokens *tonight*; this is the highest, most irreversible risk. (2) **Stop committing secrets; move to a secret manager** with a scripted rotation — prevents recurrence. (3) **Split DB roles per service with least privilege** — reduces blast radius of any single compromise. (4) **Enable TLS on internal services + mTLS where practical** — stops credential sniffing on the wire. (5) **Add audit logging for admin actions** — you cannot respond to incidents you cannot see. Defer: deep refactors (e.g., full service mesh) until the immediate exposure is closed. Always fix the credential leak before beautifying the rest.
> </details>

---
> [!info] Next
> [[Threat Modeling]] · Back to [[Software Architecture Roadmap]]
