---
title: "OpenID Connect"
type: concept
stage: "10 - Security"
difficulty: advanced
status: learning
prerequisites:
  - "[[OAuth 2.0]]"
  - "[[JWT]]"
related:
  - "[[OAuth 2.0]]"
  - "[[JWT]]"
  - "[[Sessions]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - auth
  - oidc
  - identity
---

# OpenID Connect

> [!abstract] One-line summary
> OpenID Connect (OIDC) is an **identity layer on top of OAuth 2.0** that lets a client verify who a user is and get basic profile information, by adding an **ID token** (a signed JWT) to the authorization flow — enabling **single sign-on (SSO)**.

## Definition

OAuth 2.0 solves **authorization** ("what may this app access?") but not **identity** ("who is this user?"). OpenID Connect builds on OAuth 2.0 to solve authentication: when a user logs in via OIDC, the authorization server issues a signed **ID token** that contains claims about the user's identity (subject, email, name), plus an **access token** for calling user-info APIs. OIDC also defines **Discovery** (a well-known metadata endpoint) and lets one login work across many apps → **SSO**.

Key OIDC additions over OAuth 2.0:

- **ID token** — a JWT whose claims (sub, email, exp, iss, aud, nonce) assert *who* the user is.
- **UserInfo endpoint** — returns additional profile claims when called with the access token.
- **Discovery** — `/.well-known/openid-configuration` describes the issuer's endpoints and supported features.
- **`nonce`** — a value bound to the session to prevent replay of the ID token.
- Standardized scope `openid` — requesting it turns OAuth into OIDC.

## Why It Exists

OAuth 2.0 was designed for delegation, and a common (broken) pattern was using the access token to guess the user's identity by calling the API with it — ad hoc, unscoped, and inconsistent. The pain before OIDC:

- Every app invented its own way to figure out "who just logged in," leading to inconsistent identity handling.
- **No SSO** — the user had to log in separately to every app, and every app stored credentials.
- No standard way to verify the user's identity cryptographically (an access token alone doesn't prove identity the way a signed ID token does).

OIDC standardized authentication on top of the OAuth machinery everyone already used, giving: a **verifiable identity claim** (signed ID token), a standard discovery mechanism, and **federated SSO** — log in once with your identity provider and every trusting app knows who you are.

## Mental Model

OAuth 2.0 is the **key card** (access), OIDC is the **passport** (identity). When you log in with an identity provider, the provider does two things: it gives the app a key card (access token) *and* it stamps a signed passport (ID token) that says "this is person X, verified." Because the passport is signed by the issuer, any app that trusts the issuer can read it and know who you are without asking again. That single verified identity, trusted across many apps, is **SSO**: you show your passport once, and every door that trusts the issuer lets you in.

## How It Works

OIDC reuses the OAuth 2.0 **authorization code flow**, with the client requesting the `openid` scope. The authorization server returns an **ID token** (JWT) alongside the access token.

```mermaid
sequenceDiagram
    participant User
    participant Client as Client App (RP)
    participant IdP as Identity Provider (OP)

    User->>Client: "Log in"
    Client->>IdP: 1. GET /authorize?scope=openid%20email&nonce=xyz&client_id=...
    IdP->>User: 2. Authenticate (username/password, MFA)
    User->>IdP: 3. Credentials verified
    IdP-->>Client: 4. Redirect with authorization code
    Client->>IdP: 5. POST /token (code, client_secret, nonce)
    IdP-->>Client: 6. access_token + ID token (signed JWT)
    Client->>Client: 7. Validate ID token (signature, iss, aud, nonce, exp)
    Client->>IdP: 8. OPTIONAL: GET /userinfo (Bearer access_token)
    IdP-->>Client: 9. Profile claims (email, name, ...)
```

### The ID token (a JWT)

```mermaid
flowchart LR
    A[JWT Header<br/>alg, kid, typ=JWT] --> B[Payload<br/>iss, sub, aud, exp, iat, nonce, email]
    B --> C[Signature<br/>HMAC-SHA256 / RSA / ECDSA]
    C --> D[Verified ID token]
```

Claims the client **must** validate:

- `iss` (issuer) matches the expected identity provider.
- `aud` (audience) is the client's own `client_id`.
- `exp` is in the future; `iat` is reasonable.
- `nonce` matches the one the client sent — **prevents replay** of a stolen ID token.
- `sub` is the user's unique, immutable subject identifier.

### Discovery

The issuer exposes `https://idp.example.com/.well-known/openid-configuration` returning JSON describing endpoints (`authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`, `jwks_uri`) and supported algorithms. A client **discovers** how to talk to any OIDC provider instead of hardcoding URLs — this is what makes federated SSO pluggable.

### SSO

Because many applications trust the same issuer (via discovery + shared keys), a user logs into the identity provider **once**; subsequent apps redirect there, the provider recognizes an existing session, and no re-login is needed. The user is authenticated across all of them from a single sign-in.

## Code Example

Validating an ID token (JWT) on the server (Python, using `PyJWT` and provider keys):

```python
import jwt
import httpx

# 1. Discover the provider's config and signing keys
cfg = httpx.get("https://idp.example.com/.well-known/openid-configuration").json()
jwks = httpx.get(cfg["jwks_uri"]).json()

# 2. ID token we received at the /token endpoint
id_token = "eyJhbGciOiJSUzI1NiIs..."  # from the token response

# 3. Validate signature, iss, aud, and nonce
claims = jwt.decode(
    id_token,
    key=jwks,               # public keys from discovery
    algorithms=["RS256"],
    audience="my_client_id",
    issuer="https://idp.example.com",
    options={"require": ["exp", "iat", "nonce"]},
)

expected_nonce = "xyz"      # what we sent in step 1
if claims["nonce"] != expected_nonce:
    raise ValueError("nonce mismatch — replay!")
user = {"id": claims["sub"], "email": claims.get("email")}
```

## Architecture Example

```mermaid
flowchart LR
    subgraph IdP[Identity Provider]
        AUTH[Authorize]
        TOKEN[Token endpoint]
        USERINFO[UserInfo]
        KEYS[JWKS]
        DISC[Discovery]
    end
    subgraph Apps[Client Apps - all trust IdP]
        App1[Web App]
        App2[Mobile App]
        App3[Internal Tool]
    end
    App1 --> DISC
    App1 --> AUTH --> TOKEN
    App2 --> AUTH --> TOKEN
    App3 --> AUTH --> TOKEN
    TOKEN --> USERINFO
    TOKEN --> KEYS
```

All three apps trust the same IdP via shared discovery + keys → one login gives SSO across all of them.

## Tradeoffs

- **Advantage:** standard, interoperable, SSO, verifiable identity (signed ID token), easy provider switching via discovery.
- **Disadvantage:** depends on the IdP (third-party availability/trust), more complexity than plain sessions, ID-token validation must be correct or you accept forged identities.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium-High | IdP subscription or run-your-own. |
| Complexity | High | Discovery, JWKS, nonce, token validation. |
| Performance | Medium | Extra redirects and validation round-trips. |
| Scalability | High | IdP scales; tokens are stateless. |
| Reliability | Medium | Outage of IdP blocks login (mitigate with caching/sessions). |
| Security | Medium-High | Strong if validated properly; weak if nonce/aud skipped. |
| Operational burden | Medium-High | IdP ops, key rotation, consent management. |
| Dev experience | Medium | Great SDKs but subtle protocol details. |

## Common Mistakes

- **Not validating `nonce`** → replay of a stolen ID token.
- Not checking `aud` is *your* client_id → accepting a token meant for another app.
- Not checking `iss` → accepting tokens from the wrong/forged issuer.
- Treating the **access token** as the identity when you should use the ID token.
- Trusting the **UserInfo endpoint** response without TLS / without verifying it's the same user (`sub` match with the ID token).
- Using OIDC without **PKCE** on public/mobile clients (reusing the OAuth flaw).
- Storing the ID token long-term insecurely; it is a signed credential.

## When To Use

- When you need to know **who** a user is and want **SSO / federated identity** (Google, GitHub, Okta, Auth0, Keycloak).
- When building an identity provider yourself or consuming a third-party one.
- When a web/mobile app needs "log in with X" plus profile data.

## When NOT To Use

- For **first-party, same-origin** apps with no third-party identity need — a session cookie is simpler (see [[Sessions]]).
- When you only need authorization delegation without identity — plain [[OAuth 2.0]].
- When the app is internal with no federated login requirement.

## Related Concepts

- [[OAuth 2.0]]
- [[JWT]]
- [[Sessions]]
- [[Security]]

## Case Study

**Enterprise SSO with a single identity provider.** A company runs **Keycloak** (OIDC IdP). Employees log in once; the HR portal, the internal chat app, and the CI dashboard all redirect to Keycloak, which authenticates (with MFA) and returns a signed ID token to each app. Each app validates the token (iss, aud, nonce, exp) via Keycloak's discovery/JWKS and knows the user's identity — no app stores a password. When an employee leaves, IT disables their account **once** in Keycloak, and their access is revoked everywhere instantly — a single point of revocation that is the entire point of federated SSO.

## Explain It Yourself
> Without looking at the note, explain: "What does OpenID Connect add to OAuth 2.0, and what is an ID token?" Then explain why OIDC is for authentication (identity) while OAuth is for authorization (access).

## Common Wrong Mental Models
- **Wrong:** "OIDC and OAuth are the same thing."
  **Correct:** OIDC is built **on top of** OAuth 2.0 and adds **authentication** (identity) via an ID token. OAuth alone is authorization (access); OIDC answers "who is the user?"
- **Wrong:** "The access token tells you who the user is."
  **Correct:** The access token grants access to resources; the **ID token** (a JWT) carries identity claims (sub, name, email). Don't use the access token for identity.
- **Wrong:** "OIDC is a separate protocol."
  **Correct:** It's an extension of OAuth 2.0 — same flows, plus an ID token and a discovery/userinfo mechanism.
- **Wrong:** "Any OAuth provider is an OIDC provider."
  **Correct:** OIDC requires the provider to support the OIDC extensions (ID token, discovery, userinfo). Not all OAuth providers do.

## Scenarios

### Scenario 1: "I need to know who logged in"
**Situation:** A user logs in via a third party; you need their identity.

**Reasoning:** OAuth grants access; identity is OIDC.

**What you'd do:** Use OIDC to get an **ID token** with identity claims (sub, name, email).

### Scenario 2: "I'm using the access token for identity"
**Situation:** The app reads user info from the access token.

**Reasoning:** The access token grants access; it's not for identity.

**What you'd do:** Use the ID token for identity claims, or the userinfo endpoint. Don't rely on the access token for who the user is.

### Scenario 3: "I need to validate the ID token"
**Situation:** The app must trust the ID token.

**Reasoning:** ID tokens are JWTs; you must validate signature, issuer, audience, and expiry.

**What you'd do:** Validate the ID token's signature (via the provider's JWKS), issuer, audience, and exp. See [[JWT]].

## Progressive Exercises
1. **Beginner:** Identify the difference between an access token and an ID token.
2. **Intermediate:** Walk through an OIDC flow and identify where the ID token is issued.
3. **Advanced:** Validate an ID token (signature, issuer, audience, expiry).
4. **Engineering:** Design the OIDC strategy for a chat app supporting third-party login, with proper ID token validation.

## Reasoning Quiz
<details>
<summary>1. What does OIDC add to OAuth 2.0?</summary>
Authentication (identity) via an ID token, plus discovery and userinfo. OAuth grants access; OIDC answers "who is the user?"
</details>

<details>
<summary>2. Why shouldn't you use the access token for identity?</summary>
The access token grants access to resources; the ID token carries identity claims. Using the access token for identity is a misuse.
</details>

<details>
<summary>3. What must you validate in an ID token?</summary>
Signature (via the provider's JWKS), issuer, audience, and expiry. An ID token is only trustworthy if properly validated.
</details>

<details>
<summary>4. Why is OIDC authentication while OAuth is authorization?</summary>
OIDC adds the ID token proving identity (who the user is); OAuth grants scoped access (what a client may do). They're complementary layers.
</details>

## Quiz

<details>
<summary>1. What does OIDC add on top of OAuth 2.0, and what is the primary artifact it introduces?</summary>

An identity layer: it adds the **ID token** (a signed JWT with identity claims), the UserInfo endpoint, Discovery, the `openid` scope, and the `nonce` mechanism. The primary artifact is the ID token.
</details>

<details>
<summary>2. Why must the client validate `nonce`, `iss`, and `aud` in the ID token?</summary>

`nonce` prevents replay of a stolen ID token; `iss` ensures the token came from the expected identity provider (not a forged one); `aud` ensures the token was issued to this client, not another app.
</details>

<details>
<summary>3. What is OIDC Discovery, and why does it enable pluggable SSO?</summary>

A `/.well-known/openid-configuration` endpoint that lists the issuer's endpoints and keys. Because clients discover how to talk to any OIDC provider rather than hardcoding it, any provider that implements the standard can be plugged in, enabling federation across apps and providers.
</details>

<details>
<summary>4. What is the difference between an ID token and an access token in OIDC?</summary>

The ID token is a signed JWT proving the user's identity (who they are) to the client. The access token is a bearer credential the client presents to a resource server to access the user's data (what they may do) — it does not itself establish identity.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You're building SSO for a chat app used across many companies. You must support multiple identity providers (Google, GitHub, and customers' own OIDC providers), each with its own keys. Design the token-validation path so that a *mismatched* `iss` for a customer's private OIDC provider cannot be accepted, and describe how you'd handle provider **key rotation** without locking users out. How do you map a user from many `sub` values (one per provider) into a single internal user record without collision?
>
> <details><summary>Reference approach</summary>
> Maintain a **per-issuer allowlist** derived from discovery: for each configured provider, store its `issuer`, `jwks_uri`, and accepted algorithms. Validation: resolve the token's `iss` to its registered provider entry; fail closed if the issuer is unknown. Fetch keys from that provider's JWKS (keyed by `kid` in the header), validate signature against the *issuer-matching* key, then check `aud`, `exp`, `nonce`. For key rotation: providers publish multiple keys in JWKS; rotate the *old* key out only after a grace period, and refresh JWKS with caching, so a token signed by either the old or new key validates during overlap. For user identity: never use the raw `sub` alone — use the composite **`(provider_id, sub)`** as the external identity, and upsert an internal `user` row keyed by that composite; two different providers with the same `sub` must not collide.
> </details>

---
> [!info] Next
> [[Sessions]] · Back to [[Software Architecture Roadmap]]
