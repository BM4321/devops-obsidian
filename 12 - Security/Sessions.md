---
title: "Sessions"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[HTTP]]"
related:
  - "[[JWT]]"
  - "[[OAuth 2.0]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - auth
  - sessions
---

# Sessions

> [!abstract] One-line summary
> Session-based authentication keeps **server-side state** about "who is logged in," identified by an opaque session ID held in a cookie, enabling the server to revoke and expire sessions instantly — the classic alternative to stateless [[JWT]] tokens.

## Definition

A **session** is a server-stored record that a user is authenticated and what their state is, linked to a random, opaque **session identifier** the client holds (usually in an `HttpOnly` cookie). On each request the client sends the session ID; the server looks it up, finds the matching session record (user ID, expiry, data), and treats the request as authenticated.

This is **stateful** authentication: the server holds the authoritative record, so it can revoke a session immediately, enforce server-side expiry, and change session data. Compare with stateless [[JWT]] tokens where the *token itself* carries the authority and the server keeps no state.

## Why It Exists

HTTP is **stateless** — each request is independent and the server has no memory of who sent it. The original problem: how does the server know a request is from a user who logged in five minutes ago? Sessions solve this by giving the server a memory (the session store) and the client a key to it (the session cookie). The pain before sessions: either every request re-authenticated (terrible), or the server trusted client-supplied identity (insecure — anyone could claim to be admin).

Sessions also solve a problem tokens make hard: **immediate revocation**. Because the server owns the session record, it can delete it the instant you log out, ban a user, or detect that a session was stolen. There is nothing to wait to expire.

## Mental Model

A session is like a **coat-check ticket**. When you log in (enter the venue), the coat-check (server) keeps your coat (your authenticated identity and state) and gives you a **ticket** (session ID). You present the ticket at each door (request). The venue *still has your coat* — it controls when you leave, can cancel your ticket at any moment (revocation), and knows exactly how long you've been in (expiry). If your ticket is stolen, the venue can invalidate the original and issue a new one.

## How It Works

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Server
    participant Store[Session Store (Redis/DB)]

    User->>Browser: submit credentials
    Browser->>Server: POST /login (username + password)
    Server->>Server: verify credentials, hash compare
    Server->>Store: create session {userId, expiresAt}
    Store-->>Server: session_id
    Server-->>Browser: Set-Cookie: session_id=...; HttpOnly; Secure; SameSite=Lax
    User->>Browser: click "view messages"
    Browser->>Server: GET /messages (Cookie: session_id=...)
    Server->>Store: lookup session_id
    Store-->>Server: {userId}
    Server->>Server: authorize based on session.userId
    Server-->>Browser: messages
```

### Session storage

- **Where:** Redis (fast, distributed, auto-expiry), a database, or in-memory (single instance only).
- **Contents:** user ID, expiry, creation time, maybe IP/User-Agent fingerprint, maybe a CSRF token.
- **Expiry:** the server sets an absolute and/or idle timeout; Redis TTL enforces it.

### Session ID (cookie) security flags

- **`HttpOnly`** — JavaScript cannot read it → mitigates XSS token theft ([[XSS]]).
- **`Secure`** — only sent over HTTPS.
- **`SameSite=Lax`** (or `Strict`) — not sent on cross-site requests → mitigates [[CSRF]].
- **Random, high-entropy, opaque** — unguessable; never your user ID or a sequential number (an attacker must not be able to *guess* another user's session ID = **session prediction/hijacking**).
- Regenerate the session ID on **login** (prevents **session fixation**).

### Attacks sessions must resist

- **Session hijacking** — attacker steals a valid session ID (via XSS, network sniffing, or leaked cookie) and impersonates the user. Mitigation: HttpOnly, Secure, TLS, fingerprinting, rotation.
- **Session fixation** — attacker sets a victim's session ID to one the attacker knows, then waits for the victim to log in (attacker now shares the authenticated session). Mitigation: **regenerate the session ID on login** so the attacker's known value is discarded.
- **Session expiration** — without it, a stolen cookie works forever; enforce idle + absolute expiry.

## Code Example

Secure session login with rotation and `HttpOnly` cookie (Node/Express + `express-session`):

```typescript
import session from "express-session";
import RedisStore from "connect-redis";

app.use(
  session({
    store: new RedisStore({ client: redisClient }),
    secret: process.env.SESSION_SECRET!,      // from secrets manager, never in code
    name: "chat_sid",                          // not the default 'connect.sid'
    resave: false,
    saveUninitialized: false,                  // don't create sessions for anonymous users
    cookie: {
      httpOnly: true,                          // JS can't read it (XSS)
      secure: process.env.NODE_ENV === "production", // HTTPS only
      sameSite: "lax",                         // CSRF mitigation
      maxAge: 30 * 60 * 1000,                  // idle timeout
    },
  }),
);

// On login: regenerate the session ID to prevent session fixation
app.post("/login", async (req, res) => {
  const user = await authenticate(req.body.username, req.body.password);
  req.session.regenerate((err) => {            // new session ID, drops any attacker-fixed ID
    req.session.userId = user.id;
    res.redirect("/");
  });
});

// Logout: destroy the session server-side (immediate revocation)
app.post("/logout", (req, res) => {
  req.session.destroy(() => {
    res.clearCookie("chat_sid");
    res.redirect("/login");
  });
});
```

## Architecture Example

```mermaid
flowchart LR
    LB[Load Balancer]
    API[API Server]
    REDIS[(Redis Session Store)]
    DB[(Database)]

    Client -->|cookie session_id| LB --> API
    API -->|lookup/validate session| REDIS
    REDIS -.->|userId| API --> DB
```

Sessions in a **shared Redis** allow any API instance to validate a request (stateless *servers*, stateful *sessions*) — important for horizontal scaling and revocation that works across all instances.

## Tradeoffs

- **Advantage:** immediate revocation, server-controlled expiry, mutable server-side state, opaque IDs hide info, naturally works with HTTP-only cookies, easy CSRF protection.
- **Disadvantage:** server must store state (Redis/DB), needs sticky sessions or a shared store, each request hits the store (a little latency), harder for native/mobile clients that don't do cookies.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | A Redis/DB store. |
| Complexity | Low-Medium | Simpler to reason about than stateless tokens. |
| Performance | Medium | Extra lookup per request (cacheable). |
| Scalability | High | With a shared store (Redis) across instances. |
| Reliability | Medium | Store is a dependency; its failure kills sessions. |
| Security | Medium-High | Strong if HttpOnly/SameSite/rotation done right. |
| Operational burden | Low-Medium | Session store ops + expiry cleanup. |
| Dev experience | High | Familiar, easy revocation, no token plumbing. |

## Common Mistakes

- Not setting **HttpOnly** / **Secure** / **SameSite** → XSS and CSRF and sniffing exposure.
- **Not regenerating the session ID on login** → session fixation.
- Using a **guessable or low-entropy session ID** (e.g., sequential user IDs, timestamps) → session prediction.
- **No idle or absolute expiry** → a stolen cookie works forever.
- Storing **secrets or the password hash in the session** → unnecessary exposure.
- Using an in-memory store with multiple instances → sessions randomly lost (or sticky sessions that break scaling/eviction).
- Treating sessions as only web-cookie-bound when you also need mobile/native clients.

## When To Use

- **First-party, same-origin web apps** — the classic default; simple, secure, revocable.
- When you need **immediate logout/revocation/ban** — server controls it.
- When session state is genuinely useful (e.g., server-side flags, MFA-in-progress).
- Server-rendered or same-origin SPAs that don't need cross-origin token sharing.

## When NOT To Use

- When you need **cross-origin / third-party / mobile API clients** that don't handle cookies well — consider [[JWT]].
- When you need **delegation to third-party apps** — that's [[OAuth 2.0]].
- When you must be **stateless** across many servers with no shared store and no sticky sessions.
- When you need to share auth across many different domains easily (though a shared store can still do this).

## Related Concepts

- [[JWT]]
- [[OAuth 2.0]]
- [[XSS]]
- [[CSRF]]
- [[Security]]

## Case Study

**A chat app's web login.** A user logs in; the server hashes the password with Argon2 (see [[Password Hashing]]), creates a Redis session `{userId, expiresAt}` with a 30-minute idle timeout, and sets an HttpOnly, Secure, SameSite=Lax cookie. Every request to send a message presents the cookie; the server looks up the session in Redis, checks expiry, and authorizes. When the user clicks **Logout**, the server deletes the Redis key immediately — the session ID is dead even though the browser still has the cookie. If the user is banned for abuse, the admin deletes the session key (and all the user's other sessions) server-side, locking them out instantly. This instant, server-side revocation is the defining advantage over stateless JWT.

## Explain It Yourself
> Without looking at the note, explain: "What is a session, and how does a session ID differ from a JWT?" Then explain why sessions are revocable and what that means for scaling.

## Common Wrong Mental Models
- **Wrong:** "A session is the same as a JWT."
  **Correct:** A session is server-side state referenced by an opaque session ID; a JWT is a self-contained, stateless token. Sessions are revocable (delete server-side); JWTs are hard to revoke.
- **Wrong:** "Sessions can't scale."
  **Correct:** They scale if the session store is **shared** (Redis/DB), not per-node. Sticky sessions or per-node memory break scaling.
- **Wrong:** "A session ID is just a random number with no security role."
  **Correct:** The session ID is the bearer credential — if stolen, the attacker is authenticated. It must be random, unguessable, and transmitted securely (HTTPS, HttpOnly cookie).
- **Wrong:** "Sessions and tokens are mutually exclusive."
  **Correct:** They're a spectrum. Sessions (revocable, stateful) vs JWTs (stateless, hard to revoke). Many systems use short-lived JWTs + a session/refresh mechanism.

## Scenarios

### Scenario 1: "I need to revoke a user's session immediately"
**Situation:** A user's device is compromised; you must log them out.

**Reasoning:** Sessions are revocable — delete the server-side session.

**What you'd do:** Delete the session from the store; the session ID becomes invalid. This is the key advantage over stateless JWTs.

### Scenario 2: "Sessions break when I scale to multiple servers"
**Situation:** A user logs in on server A, but server B doesn't recognize the session.

**Reasoning:** Session state is per-node (in-memory) or sticky sessions are used.

**What you'd do:** Move sessions to a **shared store** (Redis/DB) so all nodes validate against the same state.

### Scenario 3: "A session ID was stolen"
**Situation:** An attacker uses a stolen session ID.

**Reasoning:** The session ID is the bearer credential.

**What you'd do:** Revoke the session, ensure IDs are random/unguessable, and transmit over HTTPS with HttpOnly cookies.

## Progressive Exercises
1. **Beginner:** Implement a session (create, store, validate, revoke).
2. **Intermediate:** Move sessions to a shared store and verify multi-node validation.
3. **Advanced:** Reproduce a stolen-session scenario and design revocation + secure transmission.
4. **Engineering:** Design the session strategy for a chat app: shared store, revocation, cookie security, and scaling.

## Reasoning Quiz
<details>
<summary>1. What is the key advantage of sessions over stateless JWTs?</summary>
Revocability — you can delete a server-side session to invalidate it immediately. JWTs are stateless and hard to revoke (need a denylist or short expiry).
</details>

<details>
<summary>2. Why do sessions need a shared store to scale?</summary>
If session state is per-node (in-memory) or sticky, a request hitting a different node won't recognize the session. A shared store (Redis/DB) lets all nodes validate against the same state.
</details>

<details>
<summary>3. Why is the session ID a security-sensitive value?</summary>
It's the bearer credential — whoever holds it is authenticated. It must be random, unguessable, and transmitted securely (HTTPS, HttpOnly cookie).
</details>

<details>
<summary>4. How do sessions and JWTs combine in practice?</summary>
Many systems use short-lived JWTs for stateless requests plus a session/refresh mechanism for revocation and renewal — a hybrid balancing statelessness and revocability.
</details>

## Quiz

<details>
<summary>1. What problem do sessions solve, and why is HTTP's statelessness relevant?</summary>

HTTP is stateless, so the server has no memory between requests. Sessions give the server a store and the client an opaque session ID, so the server knows who is making each request.
</details>

<details>
<summary>2. What is session fixation, and what single mitigation defeats it?</summary>

An attacker fixes the victim's session ID to a value the attacker knows, then waits for the victim to authenticate so they share the session. Mitigation: **regenerate the session ID on login**, discarding any attacker-controlled value.
</details>

<details>
<summary>3. List three cookie flags that protect a session cookie, and the attack each mitigates.</summary>

HttpOnly (XSS cannot read it via JS), Secure (only sent over HTTPS — anti-sniffing), SameSite=Lax/Strict (not sent on cross-site requests — CSRF).
</details>

<details>
<summary>4. Why is it important that the session ID be opaque and high-entropy?</summary>

So an attacker cannot **guess or predict** another user's session ID (session prediction/hijacking). An opaque random ID reveals no user info and is computationally infeasible to guess.
</details>

<details>
<summary>5. How does a shared Redis session store enable scaling, and what does it add over in-memory sessions?</summary>

It lets any API instance validate any session regardless of which instance created it, so requests can be load-balanced freely (no sticky sessions) and sessions survive instance restarts/evictions. The tradeoff: Redis is a dependency whose failure breaks authentication.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app gets a **second web frontend** on a different subdomain and a **native mobile app**, and you're told "just reuse the same sessions." Sessions are cookie-based with SameSite=Lax and an in-memory store. Identify the problems this creates (domain, SameSite, mobile, scaling), and design a session architecture that works across all three clients while keeping immediate revocation. Would you keep sessions or switch to tokens for any of the clients — and why?
>
> <details><summary>Reference approach</summary>
> Problems: (1) SameSite=Lax won't send the cookie cross-site for the mobile client / different subdomain; (2) native clients don't manage cookies; (3) in-memory store breaks with multiple instances. Design: keep **server-side sessions** but (a) move the store to a **shared Redis** so any instance validates any session and revocation is global; (b) for the web subdomains, either set the cookie domain to the shared parent domain with SameSite=None + Secure (accept the CSRF burden and handle it with tokens) or use a **token-style bearer session ID** returned in the auth response and stored securely on each client (mobile: keychain; web SPA: memory/secure storage, not localStorage). The mobile app sends `Authorization: Bearer <session_id>` against the same Redis session store. This keeps the single source of truth (server-side, revocable) while adapting the *carrier* (cookie vs bearer header) per client. Switch to [[JWT]] only if you need to be stateless and accept slower/revocation-free invalidation — for a chat app, server-side sessions in Redis are almost always the better fit.
> </details>

---
> [!info] Next
> [[JWT]] · Back to [[Software Architecture Roadmap]]
