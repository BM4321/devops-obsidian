---
title: "JWT"
type: concept
stage: "10 - Security"
difficulty: advanced
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[Sessions]]"
  - "[[Encryption]]"
related:
  - "[[Sessions]]"
  - "[[OpenID Connect]]"
  - "[[OAuth 2.0]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - auth
  - jwt
---

# JWT

> [!abstract] One-line summary
> A JSON Web Token (JWT) is a **signed, stateless, self-contained credential** — a header, payload, and signature — that lets a server verify a claim (e.g., "user 42 is authenticated") without storing server-side session state.

## Definition

A **JWT** is a compact, URL-safe string encoding three base64url parts separated by dots:

```
header.payload.signature
```

- **Header** — metadata: the signing algorithm (`alg`) and the key ID (`kid`).
- **Payload** — the **claims**: statements about the subject and token (e.g., `sub` subject, `iss` issuer, `aud` audience, `exp` expiry, `iat` issued-at, `scope`).
- **Signature** — a cryptographic signature (or MAC) over `header.payload` using a secret (HMAC) or private key (RSA/ECDSA).

Because the token is **signed**, a server can verify it was issued by a trusted party and not tampered with. Because it is **self-contained**, the server needs **no stored state** — it just verifies the signature and reads the claims. This "statelessness" is the key difference from server-side [[Sessions]].

## Why It Exists

[[Sessions]] require server-side storage: every request hits the session store, you need shared state across instances, and mobile/cross-origin clients handle cookies poorly. The pain before JWTs: **scaling authentication across many servers and clients** required a shared session DB (a scaling bottleneck and a dependency).

JWT solves this by moving the "state" **into the token itself**: any server that knows the signing key can validate the token without a database lookup. This makes auth **stateless** at the server, trivially scalable horizontally, and easy for mobile/SPA/API clients to carry in an `Authorization` header.

But the tradeoff is significant: **a JWT cannot be revoked server-side** — once issued and valid until `exp`, it works even if you ban the user, because the server has no record to check. This is why the "JWT vs session" decision is really "statelessness vs revocability."

## Mental Model

A JWT is a **cancelled-check style voucher** — actually, better: a **stamped, tamper-evident ticket**. It's a piece of paper (the token) that says "admit user 42 until 3 PM" (claims) and is stamped with an unbreakable wax seal (signature). Any door (server) that knows the seal can instantly verify the ticket is genuine and read the time limit — no central registry needed. But: because the ticket *is* the authority, you **cannot** take it back once handed out; it stays valid until the printed expiry. To revoke early, every door would have to check a blacklist — which defeats the statelessness.

## How It Works

```mermaid
flowchart LR
    subgraph Header
        H[alg: HS256<br/>typ: JWT]
    end
    subgraph Payload
        P[sub: 42<br/>exp: 1700000000<br/>scope: read write]
    end
    subgraph Signature
        S[sign(header.payload)]
    end
    H --> B64[base64url]
    P --> B64
    S --> B64
    B64 --> TOKEN["eyJhbGci... .eyJzdWI... .9hYjE2..."]
```

### Signing (HMAC) vs Encryption

- **Signing (most common)** — proves the token wasn't tampered with and who issued it. **It does NOT hide the contents** — anyone can base64-decode the header and payload! Never put secrets in the payload.
- **Encryption (JWE)** — also hides the payload from everyone but the intended recipient. Rarely needed for access tokens; usually you sign and rely on TLS.

### Verification flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant AS[Authorization Server]
    Client->>AS: authenticate
    AS-->>Client: access_token (JWT)
    Client->>API: GET /resource with Bearer token
    API->>API: verify signature with shared key / public key
    API->>API: check exp, iss, aud, scope
    API-->>Client: resource
```

### The weaknesses

1. **Can't revoke** — no server state to delete; must wait for `exp` or maintain a blacklist (losing statelessness).
2. **`alg` confusion** — a classic attack: if the server accepts `alg: none`, an attacker forges a token with no signature. Or `alg: HS256` when the server expected RSA: attacker uses the *public* RSA key as an HMAC secret to forge a valid-looking signature. Mitigation: **pin allowed algorithms** and never accept `none`.
3. **Token theft** — a stolen JWT is a usable bearer credential until expiry; no revocation. Use short expiry + refresh tokens.
4. **Oversized/informative payload** — leaks data (payload is plaintext) and bloats requests.
5. **Clock skew** — `exp`/`nbf` checks need tolerance.

## Code Example

Issuing and validating a JWT (Python, `PyJWT`):

```python
import jwt

SECRET = "the_signing_secret_from_secrets_manager"  # never in code/repo

# Issue: signed with HMAC-SHA256, short expiry
token = jwt.encode(
    {
        "sub": "42",
        "scope": "read write",
        "exp": now + 900,   # 15 minutes
        "iss": "chat-api",
        "aud": "chat-clients",
    },
    SECRET,
    algorithm="HS256",
)

# Validate: MUST pin the algorithm to prevent alg-confusion
try:
    claims = jwt.decode(
        token,
        SECRET,
        algorithms=["HS256"],   # never ["none"], never accept attacker-chosen alg
        issuer="chat-api",
        audience="chat-clients",
    )
    user_id = claims["sub"]
except jwt.InvalidTokenError:
    # reject: bad signature, expired, wrong iss/aud, or alg confusion
    raise
```

## Architecture Example

```mermaid
flowchart LR
    GW[API Gateway]
    SVC[Microservice]
    SVC2[Microservice]
    Keys[(Shared public keys / JWKS)]
    Client -->|Bearer JWT| GW
    GW -->|verify signature| Keys
    GW --> SVC
    GW --> SVC2
```

A stateless gateway validates the JWT signature once (against shared keys) and forwards the verified claims to downstream services — no session store, no per-request DB lookup, easy to scale any number of stateless instances.

## Tradeoffs

- **Advantage:** stateless, horizontally scalable, works great for mobile/SPA/API and microservices, carries scope/claims, no server-side storage per request.
- **Disadvantage:** **cannot be revoked** (stolen token valid until expiry), payload is readable (no secrets in it), `alg` confusion risk if implemented sloppily, larger than an opaque session ID.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | No session store needed. |
| Complexity | Medium | Key management, refresh tokens, alg pinning. |
| Performance | High | No DB lookup; verify signature locally. |
| Scalability | High | Stateless — trivially horizontal. |
| Reliability | Medium-High | No store dependency; but revocation needs a blacklist. |
| Security | Medium | Strong if alg pinned + short expiry; weak on revocation. |
| Operational burden | Medium | Key rotation across all validating services. |
| Dev experience | Medium | Simple to use, but revocation surprises. |

## Common Mistakes

- Storing **secrets or the password hash in the JWT payload** — it's base64, anyone reads it.
- Accepting **`alg: none`** or trusting the `alg` header without pinning → forgery.
- Using a **long expiry with no refresh/revocation path** → stolen tokens live too long.
- Storing JWTs in **localStorage** (readable by XSS) — prefer secure storage / memory ([[XSS]]).
- Not validating **`iss`, `aud`, `exp`** → accepting tokens for the wrong issuer/audience or expired tokens.
- Using JWTs where **server-side revocation is mandatory** (bans, logout) — sessions are better.
- Using an **HMAC secret shared across services** when asymmetric RSA/ECDSA with public-key verification is more appropriate across trust boundaries.

## When To Use

- **Stateless APIs / microservices** where avoiding a session store matters and you can accept revocation delay.
- **Mobile and SPA clients** that carry tokens in an `Authorization` header (vs cookie sessions).
- **Cross-origin / third-party integration** and as the carrier for [[OAuth 2.0]] access tokens / [[OpenID Connect]] ID tokens.
- When you need to embed **scope/permission claims** validated at the edge.

## When NOT To Use

- When **immediate revocation** matters (logout, bans, "kill session now") — use server-side [[Sessions]].
- When you have a **simple first-party same-origin web app** — sessions + HttpOnly cookies are simpler and more secure.
- When the payload would hold sensitive data you can't hide.
- When you have a single-instance server and no need for statelessness.

## Related Concepts

- [[Sessions]]
- [[OpenID Connect]]
- [[OAuth 2.0]]
- [[Security]]

## Case Study

**A stateless microservice chat backend.** The chat app issues short-lived (15-min) JWTs signed with RSA-256 after login. Each microservice validates the signature against the issuer's **public key** (from JWKS) — no session store, no shared secret, no DB lookup per request. This lets the team scale message-ingest services horizontally behind the gateway, all validating the same tokens. The known weakness is revocation: a banned user keeps a valid token for up to 15 minutes, so the gateway **also** checks a small in-memory denylist of `jti` (token IDs) for banned users — accepting a tiny bit of state to close the revocation gap while keeping most requests stateless. This is the realistic senior pattern: **JWTs for stateless scale + a minimal revocation check where needed.**

## Explain It Yourself
> Without looking at the note, explain: "What is a JWT, what are its three parts, and why is it stateless?" Then explain the tradeoff: why is a JWT hard to revoke, and how do you mitigate that?

## Common Wrong Mental Models
- **Wrong:** "A JWT is encrypted, so it's secret."
  **Correct:** A JWT is **signed, not encrypted** — the payload is base64 (readable by anyone). It proves integrity/authenticity (who issued it), not confidentiality. Don't put secrets in it.
- **Wrong:** "A JWT is a session."
  **Correct:** A JWT is a **stateless, self-contained token** — the server doesn't store it. A session is server-side state. This is why JWTs scale but are hard to revoke.
- **Wrong:** "JWTs never expire / are always valid."
  **Correct:** They have an `exp` claim and must be validated (signature, expiry, issuer, audience). A stolen JWT is valid until expiry unless you add a denylist.
- **Wrong:** "JWT is always better than sessions."
  **Correct:** JWTs scale (stateless) but are hard to revoke. Sessions are revocable but need shared state. Choose by your revocation and scaling needs.

## Scenarios

### Scenario 1: "A JWT was stolen"
**Situation:** An attacker has a valid JWT.

**Reasoning:** A JWT is valid until expiry; you can't delete it server-side.

**What you'd do:** Use **short expiry** + a refresh mechanism, and/or a denylist for revoked tokens.

### Scenario 2: "I need to revoke a user immediately"
**Situation:** A user must be logged out now.

**Reasoning:** JWTs are stateless — you can't invalidate them without a denylist or short expiry.

**What you'd do:** If revocation matters, use sessions or short-lived JWTs with a revocation/refresh mechanism. See [[Sessions]].

### Scenario 3: "The JWT contains sensitive data"
**Situation:** Someone put a secret in the JWT payload.

**Reasoning:** The payload is base64-readable by anyone.

**What you'd do:** Never put secrets in a JWT; keep the payload to non-sensitive claims (sub, exp, roles). Sign with a strong secret/algorithm.

## Progressive Exercises
1. **Beginner:** Decode a JWT and identify its three parts (header, payload, signature).
2. **Intermediate:** Implement JWT issuance + validation (signature, expiry, issuer).
3. **Advanced:** Reproduce a stolen-JWT scenario and design short-expiry + refresh + denylist.
4. **Engineering:** Design the token strategy for a chat app: JWT vs session, token lifetime/refresh, revocation, and leaked-token handling.

## Reasoning Quiz
<details>
<summary>1. Why is a JWT 'signed, not encrypted', and what does that mean for what you can put in it?</summary>
The payload is base64 (readable by anyone); the signature proves integrity/authenticity, not confidentiality. Don't put secrets in it — keep it to non-sensitive claims.
</details>

<details>
<summary>2. Why is a JWT hard to revoke, and how do you mitigate that?</summary>
It's stateless — the server doesn't store it, so you can't delete it. Mitigate with short expiry + refresh, and/or a denylist for revoked tokens.
</details>

<details>
<summary>3. What's the tradeoff between JWT and sessions?</summary>
JWTs scale (stateless, no shared store) but are hard to revoke. Sessions are revocable but need shared state. Choose by revocation needs and scaling model.
</details>

<details>
<summary>4. What must you validate when accepting a JWT?</summary>
The signature (authenticity), expiry (exp), issuer (iss), and audience (aud). A JWT is only as trustworthy as the validation you perform.
</details>

## Quiz

<details>
<summary>1. What are the three parts of a JWT and what does each contain?</summary>

Header (alg, kid), Payload (claims like sub/iss/aud/exp/scope), Signature (cryptographic signature or MAC over header.payload). The first two are base64url — readable by anyone.
</details>

<details>
<summary>2. Why does signing NOT hide the JWT's contents?</summary>

Signing only proves integrity and origin; the header and payload are base64url-encoded plaintext that anyone can decode. Only encryption (JWE) hides contents.
</details>

<details>
<summary>3. What is the `alg` confusion attack, and how do you prevent it?</summary>

The attacker manipulates the `alg` header — e.g., `none` (no signature) or forcing HS256 with a known public RSA key as the HMAC secret — to forge a token. Prevention: **pin the allowed algorithms** server-side and never accept `none` or attacker-chosen alg.
</details>

<details>
<summary>4. What is the core tradeoff of JWTs vs server-side sessions?</summary>

Statelessness and horizontal scalability vs revocability. JWTs carry the authority and can't be revoked server-side (valid until exp, or require a blacklist); sessions store state server-side so they can be revoked instantly.
</details>

<details>
<summary>5. When should you prefer sessions over JWTs?</summary>

When immediate revocation matters (logout, bans), or for simple first-party same-origin web apps where HttpOnly cookie sessions are simpler and more secure than carrying tokens.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You've standardized on stateless JWTs for a large chat platform, but product now demands **instant logout everywhere** when a user deletes their account, and security demands a **password change invalidates all existing tokens**. Since the tokens are stateless, a stolen token stays valid until expiry. Design a revocation strategy that keeps the statelessness benefits (no per-request DB hit on the hot path) but meets the instant-revocation requirement. Consider a global "token version" / denylist approach, and decide what gets cached, what's checked, and the tradeoff you accept.
>
> <details><summary>Reference approach</summary>
> Use a **token-versioned claims approach with a short-lived denylist** as a backstop. (1) Include a `tver` (token version) and `jti` claim in every JWT; store the user's current `tver` in Redis/DB. On password change/account deletion, **increment `tver`** — validation rejects any token whose `tver` is stale. To stay fast on the hot path, the gateway **caches the latest `tver` per user in memory/Redis with a short TTL** (e.g., 10–30s), so revocation propagates within the cache TTL without a DB hit per request; only the cache refresh touches storage. For deleted/blacklisted `jti`s (e.g., a specific stolen token), keep a **small denylist of jti with their expiry**, checked only when a token's `tver` passes — most requests skip it. Accepted tradeoff: revocation is "near-instant" (within cache TTL) and requires a little distributed cache state, sacrificing pure statelessness at the edge but keeping the hot path DB-free. This balances the JWT scaling win against product's instant-revocation requirement.
> </details>

---
> [!info] Next
> [[Password Hashing]] · Back to [[Software Architecture Roadmap]]
