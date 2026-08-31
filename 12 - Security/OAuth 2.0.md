---
title: "OAuth 2.0"
type: concept
stage: "10 - Security"
difficulty: advanced
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[HTTP]]"
  - "[[Sessions]]"
related:
  - "[[OpenID Connect]]"
  - "[[JWT]]"
  - "[[Security]]"
  - "[[Sessions]]"
tags:
  - concept
  - security
  - auth
  - oauth
---

# OAuth 2.0

> [!abstract] One-line summary
> OAuth 2.0 is an authorization framework that lets a third-party app obtain **limited, scoped, delegated access** to a user's resources *without the user handing over their password*, using tokens issued by an authorization server.

## Definition

OAuth 2.0 is a protocol for **delegated authorization**. It defines how a *client* (app) can obtain a token that grants it access to a *resource server* on behalf of a *resource owner* (user), with the token scoped to only the permissions the user approved. Critically, the client **never sees the user's password** — it gets a token instead. It is a framework of *roles, endpoints, and flows (grant types)* rather than a single rigid flow.

The four **roles**:

- **Resource owner** — the entity that can grant access to a protected resource (usually the end user).
- **Client** — the application requesting access (e.g., a web app, mobile app, or server-side service).
- **Authorization server** — issues tokens after authenticating the resource owner and getting consent.
- **Resource server** — hosts the protected resources and validates tokens to serve requests.

## Why It Exists

Before OAuth, if a third-party app (e.g., "import my photos" service) wanted access to your data on another service (e.g., your email/cloud), it would ask for **your username and password** and use them directly. This was catastrophic:

- The third party learned your **credentials** and could do *anything*, forever.
- You could not revoke just that app's access without changing your password.
- You could not grant *limited* access ("only read photos, not delete").

OAuth replaces "give away my password" with "issue a **scoped, revocable token**." The user authenticates directly to the authorization server, consents to a specific scope, and the client gets a token valid only for that scope. This is why tokens, not credentials, are passed around: **a token is a limited, revocable bearer of delegated authority; a password is total, permanent authority.**

## Mental Model

Think of a **hotel key card**. You are the resource owner. The hotel (authorization server) verifies you are a guest, then issues a key card (token) that only opens **your room and the gym** (scoped permissions) for **3 days** (expiry). You give that card to a friend (the client) so they can fetch your luggage (the resource) — they never learn your passport (password). When they're done, you tell the front desk to invalidate the card, and the friend can no longer access the room. Compare with the old model: you'd hand your friend your actual passport and let them impersonate you for everything.

## How It Works

There are several **grant types (flows)**. The two most important:

### Authorization Code + PKCE (recommended for most apps, especially mobile/public clients)

```mermaid
sequenceDiagram
    participant User as Resource Owner (User)
    participant Client as Client App
    participant AS as Authorization Server
    participant RS as Resource Server

    User->>Client: "Log in with provider"
    Client->>AS: 1. Authorization request + PKCE code_verifier challenge
    AS->>User: 2. Authenticate user + show consent (scope)
    User->>AS: 3. Approve scope
    AS-->>Client: 4. Redirect with authorization code (to client's redirect_uri)
    Client->>AS: 5. Exchange code + code_verifier + client_id for tokens
    AS->>AS: 6. Verify code_verifier; issue access_token (+ optional refresh_token)
    AS-->>Client: 7. access_token, expires_in, refresh_token
    Client->>RS: 8. GET /resource with Authorization: Bearer access_token
    RS->>RS: 9. Validate token (signature/expiry/scope)
    RS-->>Client: 10. Protected resource
```

Steps in plain English:

1. The client redirects the user to the authorization server, asking for a specific **scope**, and includes a **PKCE** code challenge (a hash of a random `code_verifier`).
2. The authorization server **authenticates the user directly** and shows a consent screen listing the requested permissions.
3. The user approves.
4. The server redirects the user's browser back to the client's registered `redirect_uri` with a short-lived, single-use **authorization code**.
5. The client exchanges the code (plus the `code_verifier`, proving it is the same app that started the flow) for tokens. The code is useless without the verifier — this is **PKCE**, which prevents a malicious app that intercepts the redirect from using a stolen code.
6. The authorization server returns an **access token** (and often a **refresh token**).
7. The client calls the **resource server** with `Authorization: Bearer <access_token>`.
8. The resource server validates the token and serves the scoped resource.

### Client Credentials (for machine-to-machine, no user present)

The client authenticates *itself* to the authorization server with its `client_id` + `client_secret`, and directly receives an access token for its own resources. No user, no consent screen, no authorization code.

```mermaid
sequenceDiagram
    participant SVC as Service (client_id + secret)
    participant AS as Authorization Server
    participant RS as Resource Server
    SVC->>AS: POST /token (client_credentials grant)
    AS->>AS: Verify client_id + secret
    AS-->>SVC: access_token
    SVC->>RS: GET /resource with Bearer token
    RS-->>SVC: data
```

### Tokens, Scopes

- **Access token** — what the client presents to the resource server; short-lived; grants the authorized scope.
- **Refresh token** — long-lived credential the client uses to get new access tokens after they expire, *without* re-prompting the user. Must be stored securely; can be revoked.
- **Scope** — a string of permissions (e.g., `read:messages write:messages`) the user approved. The resource server must enforce scope on every request, not just trust the token.

## Code Example

A client exchanging an authorization code + PKCE for tokens (Python with `httpx`):

```python
import hashlib
import base64
import secrets
import httpx

# 1. Generate a PKCE code_verifier and its challenge (before redirecting the user)
code_verifier = secrets.token_urlsafe(64)
challenge = base64.urlsafe_b64encode(
    hashlib.sha256(code_verifier.encode()).digest()
).rstrip(b"=").decode()

# ... redirect user to auth server with code_challenge=challenge ...

# 2. After the user approves and we receive ?code=...
code = "the_authorization_code_from_redirect"

# 3. Exchange code + code_verifier for tokens (server-side, over TLS)
resp = httpx.post(
    "https://auth.example.com/token",
    data={
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": "https://app.example.com/callback",
        "client_id": "my_app_id",
        "code_verifier": code_verifier,   # proves we started the flow
    },
)
tokens = resp.json()
access_token = tokens["access_token"]
refresh_token = tokens.get("refresh_token")

# 4. Call the resource server with the access token
r = httpx.get(
    "https://api.example.com/me",
    headers={"Authorization": f"Bearer {access_token}"},
)
```

## Architecture Example

```mermaid
flowchart LR
    U[User]
    C[Client App]
    A[Authorization Server]
    R[Resource Server]
    U -->|login/consent| A
    C <-->|code + PKCE| A
    C -->|Bearer access_token| R
    A -.->|keys / discovery| R
    R -->|validate token| V[Token validation]
```

The client and resource server are often *different* applications; the authorization server is a trusted third party (or your own auth service). The resource server must validate tokens *independently* (via the auth server's public keys or an introspection endpoint) rather than trusting the client.

## Tradeoffs

- **Advantage:** no credential sharing; scoped, revocable, expiring tokens; well-standardized; enables third-party integration and SSO.
- **Disadvantage:** complex; many moving parts (endpoints, grants, PKCE, refresh tokens); easy to misconfigure (e.g., wrong grant type, missing PKCE, trusting client_id from a redirect).

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium-High | Run your own AS or pay for a provider. |
| Complexity | High | Many flows and states; protocol subtleties. |
| Performance | Medium | Redirects, extra HTTP round-trips. |
| Scalability | High | Tokens can be stateless/validated at edge. |
| Reliability | Medium | External AS = dependency; token expiry needs refresh handling. |
| Security | Medium-High | Secure *only if* flows implemented correctly (PKCE, redirect_uri validation). |
| Operational burden | Medium-High | Token/secret management, scope governance, AS ops. |
| Dev experience | Medium | Onboarding complexity for integrators. |

## Common Mistakes

- Using the **implicit flow** (token directly in redirect) — insecure for public clients; use authorization code + PKCE.
- **Omitting PKCE** on mobile/SPA clients, enabling code interception attacks.
- Not validating the **`redirect_uri`** — an attacker can redirect the code to their own server.
- Storing **refresh tokens** insecurely (localStorage on a browser) — they are long-lived credentials.
- Treating the **access token as the user identity** without checking scope — a token for `read` must not allow `write`.
- Using OAuth (authorization) when you actually need **identity** (that is [[OpenID Connect]]).
- Reusing the **resource owner password credentials grant** — it re-introduces password sharing and is discouraged.

## When To Use

- Delegating access to third-party applications (e.g., "sign in with Google", "import my contacts").
- Giving your own apps granular, revocable API access (SPAs, mobile, server-to-server).
- Building your own authorization server / identity provider.
- Machine-to-machine service authorization (client credentials).

## When NOT To Use

- For **first-party, same-origin** web apps where a simple **session cookie** is simpler and more secure (see [[Sessions]]).
- When you need **identity / "who is the user"** — OAuth is authorization; add [[OpenID Connect]].
- When you only need to authenticate a single user to a single app with no delegation — sessions or a plain login is far simpler.
- For anything where a bearer token adds complexity without a delegation or cross-origin need.

## Related Concepts

- [[OpenID Connect]]
- [[JWT]]
- [[Sessions]]
- [[Security Fundamentals]]
- [[Security]]

## Case Study

**Google Sign-In on a third-party chat app.** The chat app (client) redirects the user to Google's authorization server. The user authenticates to Google and approves "read your email address and profile" (scope `openid email profile`). Google redirects back with an authorization code; the app exchanges it (with PKCE) for tokens. The app can now call Google's API *only* for profile/email — it cannot read the user's emails, cannot delete their Drive files, and cannot act after the user revokes the consent in their Google account. Google never revealed the user's Google password to the chat app. This is delegated authorization in action.

## Explain It Yourself
> Without looking at the note, explain: "What problem does OAuth 2.0 solve, and what are the four roles?" Then explain the authorization code flow and why the client never sees the user's password.

## Common Wrong Mental Models
- **Wrong:** "OAuth is a way to log users in."
  **Correct:** OAuth 2.0 is an **authorization** framework — it grants a client *scoped access* to a user's resources without sharing the password. Login (identity) is OIDC's job ([[OpenID Connect]]).
- **Wrong:** "The client sees the user's password."
  **Correct:** In the authorization code flow, the user authenticates with the **authorization server**, not the client. The client gets an authorization code, then a token — never the password.
- **Wrong:** "OAuth tokens are the same as user sessions."
  **Correct:** OAuth tokens grant scoped access to resources; they're not a general user session. They have scopes, expiry, and are tied to a specific client.
- **Wrong:** "OAuth is a single flow."
  **Correct:** OAuth 2.0 has multiple grant types (authorization code, client credentials, etc.) for different scenarios (user delegation vs machine-to-machine).

## Scenarios

### Scenario 1: "A third-party app wants access to a user's data"
**Situation:** An app wants to read a user's profile without the password.

**Reasoning:** This is OAuth's purpose — scoped, delegated authorization.

**What you'd do:** Use the **authorization code flow**: the user authenticates with the auth server, grants scopes, and the client gets a token. The client never sees the password.

### Scenario 2: "A service needs to call another service"
**Situation:** Machine-to-machine access.

**Reasoning:** No user is involved.

**What you'd do:** Use the **client credentials** grant — the client authenticates directly and gets a token.

### Scenario 3: "I need to know who the user is, not just grant access"
**Situation:** Login/identity is needed.

**Reasoning:** OAuth grants access; identity is OIDC.

**What you'd do:** Use **OpenID Connect** on top of OAuth to get an ID token with identity claims. See [[OpenID Connect]].

## Progressive Exercises
1. **Beginner:** Identify the four OAuth roles in a real flow.
2. **Intermediate:** Walk through the authorization code flow and identify where the password is (and isn't) used.
3. **Advanced:** Implement a client using the authorization code flow against a provider.
4. **Engineering:** Design the OAuth strategy for a chat app supporting third-party login and scoped access.

## Reasoning Quiz
<details>
<summary>1. What problem does OAuth 2.0 solve, and what does it NOT do?</summary>
It grants a client scoped access to a user's resources without sharing the password (authorization). It does NOT provide identity/login — that's OIDC.
</details>

<details>
<summary>2. Why does the client never see the user's password in the authorization code flow?</summary>
The user authenticates with the authorization server, not the client. The client gets an authorization code, then a token — the password stays with the auth server.
</details>

<details>
<summary>3. What's the difference between the authorization code and client credentials grants?</summary>
Authorization code is for user delegation (a client acting on a user's behalf). Client credentials is for machine-to-machine (the client authenticates directly, no user).
</details>

<details>
<summary>4. Why is OAuth authorization, not authentication?</summary>
It grants scoped access to resources (what a client may do), not proof of identity (who the user is). Identity is OIDC's job.
</details>

## Quiz

<details>
<summary>1. What are the four OAuth 2.0 roles, and what does each do?</summary>

Resource owner (user who grants access), Client (the app requesting access), Authorization server (authenticates the owner, gets consent, issues tokens), Resource server (hosts the protected resources, validates tokens).
</details>

<details>
<summary>2. Why are tokens used instead of credentials, and what does "scoped" mean?</summary>

Credentials give total, permanent, non-revocable access and teach the client the password. Tokens are limited (scoped), expiring, and revocable bearer of delegated authority. "Scoped" means the token only grants the specific permissions the user approved (e.g., read but not write).
</details>

<details>
<summary>3. What problem does PKCE solve, and in the authorization-code flow where does the client prove it started the flow?</summary>

PKCE prevents an attacker who intercepts the authorization code (e.g., in the redirect) from exchanging it for tokens, because the attacker lacks the code_verifier. The client proves ownership by sending the code_verifier when exchanging the code at the /token endpoint.
</details>

<details>
<summary>4. When would you use client credentials instead of authorization code, and what role is absent?</summary>

Client credentials is for machine-to-machine where no user is involved (the client authenticates itself). The resource owner (user) role is absent — there is no consent screen and no authorization code.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Design the auth for a **mobile chat app** that must integrate with a third-party identity provider ("Sign in with Provider"), and also expose a **server-to-server API** for a nightly analytics service. Choose the OAuth grants, the token lifetimes, and the refresh strategy for each. How do you prevent code interception on the mobile client, and how do you stop a leaked access token from being useful? What do you do about scope on the analytics service?
>
> <details><summary>Reference approach</summary>
> Mobile chat app: **authorization code + PKCE**. The PKCE code_verifier (random, stored in secure storage) proves the app owns the code; redirect_uri is validated to the app's registered scheme. Access token short-lived (minutes), stored in secure storage (not localStorage); refresh token stored securely and used to obtain new access tokens, never sent to the resource server. Analytics service: **client credentials** with its own client_id/secret from the secret manager; token scoped to the analytics API only. Leaked access token is low-value due to short lifetime + scope; rely on TLS, secure storage, and revocation via refresh-token invalidation. Scope enforcement: the resource server checks the token's `scope` claim on every request — analytics token cannot call chat mutation endpoints.
> </details>

---
> [!info] Next
> [[OpenID Connect]] · Back to [[Software Architecture Roadmap]]
