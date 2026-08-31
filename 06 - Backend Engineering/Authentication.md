---
title: "Authentication"
type: concept
stage: "3 - Backend Engineering"
difficulty: advanced
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[Validation]]"
related:
  - "[[Authorization]]"
  - "[[OAuth 2.0]]"
  - "[[JWT]]"
tags:
  - concept
  - security
---

# Authentication

## Definition
The process of **verifying identity** — proving *who* the caller is. It answers "are you who you claim to be?" It is distinct from **authorization**, which answers "are you *allowed* to do this?" (see [[Authorization]]).

## Why It Exists
You cannot enforce permissions, audit actions, or personalize behavior without knowing who's acting. Authentication is the trust anchor: everything downstream (authorization, rate limiting, audit logs) assumes identity is correctly established.

## Mental Model
Authentication is a **bouncer checking ID at the door**. The bouncer verifies the ID is genuine (not forged) and matches the person. Once inside, a *different* person (authorization) decides which rooms you may enter. The bouncer's job is only "is this really you?" — not "may you enter the VIP room?"

## How It Works

### Sessions vs tokens
- **Session auth:** server stores a session (in memory or DB), gives the client a session ID cookie. Server-side state; easy to revoke; harder to scale horizontally (shared session store needed).
- **Token auth (JWT):** server signs a token containing claims (user ID, expiry). Stateless — no server-side store; scales trivially; but **hard to revoke** before expiry.

### Password hashing
- Never store plaintext or reversible hashes (MD5/SHA-1). Use a **slow, salted, adaptive** hash: **bcrypt**, **argon2**, or **scrypt**.
- **Salt** prevents rainbow-table attacks; **slowness** makes brute-force expensive.
- Always compare with a **constant-time** function to avoid timing attacks.

### Multi-factor authentication (MFA)
- Add a second factor: TOTP (authenticator app), SMS, hardware key (WebAuthn).
- Defeats credential theft: a stolen password alone is insufficient.

### OAuth 2.0 / OIDC
- **OAuth 2.0** is an *authorization* framework for delegating access (e.g., "let this app read my Google contacts"). **OIDC** adds an *identity* layer on top (returns an ID token proving who you are). See [[OAuth 2.0]] and [[JWT]].

## Example
A user logs into a chat app with email + password. The server hashes the password with bcrypt, compares, and issues a signed JWT. The client sends the JWT in the `Authorization: Bearer` header on every request. The server verifies the signature and expiry — no DB lookup needed.

## Code Example
```python
import bcrypt
import jwt
from fastapi import FastAPI, Depends, HTTPException, Header

app = FastAPI()
SECRET = "change-me"  # real apps: from config, never hardcoded

def hash_password(pw: str) -> str:
    return bcrypt.hashpw(pw.encode(), bcrypt.gensalt()).decode()

def verify_password(pw: str, hashed: str) -> bool:
    return bcrypt.checkpw(pw.encode(), hashed.encode())

def create_token(user_id: int) -> str:
    return jwt.encode({"sub": str(user_id), "exp": time.time() + 3600}, SECRET, algorithm="HS256")

def get_current_user(authorization: str = Header(...)):
    try:
        token = authorization.removeprefix("Bearer ")
        payload = jwt.decode(token, SECRET, algorithms=["HS256"])
        return payload["sub"]
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

@app.post("/login")
async def login(email: str, password: str):
    user = get_user_by_email(email)          # from DB
    if not user or not verify_password(password, user.password_hash):
        raise HTTPException(status_code=401, detail="Bad credentials")
    return {"access_token": create_token(user.id)}

@app.get("/me")
async def me(user_id: str = Depends(get_current_user)):
    return {"user_id": user_id}
```

## Architecture Example
A chat app uses **JWT for the API** (stateless, scales across many API servers) and **OAuth 2.0 + OIDC** to let users sign in with Google. Passwords are bcrypt-hashed. MFA (TOTP) is required for admin accounts. The auth middleware verifies the JWT on every protected route; authorization (see [[Authorization]]) then checks permissions.

## Tradeoffs
| Approach | Pros | Cons |
|----------|------|------|
| Session | Easy to revoke, server-controlled | Server state, needs shared store to scale |
| JWT | Stateless, scales, portable | Hard to revoke, can't invalidate before expiry |
| OAuth/OIDC | Delegation, no password storage | Complex, external dependency |

## Common Mistakes
- **Storing plaintext passwords** — the #1 unforgivable error.
- **Using fast hashes** (MD5/SHA-1) for passwords.
- **No rate limiting on login** → brute force.
- **Long-lived tokens with no expiry or refresh.**
- **No MFA on privileged accounts.**
- **Leaking tokens in logs or URLs.**
- **Timing attacks** from non-constant-time comparison.
- **Trusting the client** to tell you who they are (never trust a user-supplied `user_id`).

## When To Use
- Use authentication on every endpoint that touches user data.
- Use JWT for stateless, horizontally-scaled APIs.
- Use sessions when you need immediate revocation.
- Use OAuth/OIDC for third-party login.

## When NOT To Use
- Don't build your own auth protocol — use a well-tested library.
- Don't use JWT for short-lived, easily-revocable internal sessions if you need instant logout.
- Don't store tokens in `localStorage` if XSS is a concern (cookies with `HttpOnly` are safer).

## Related Concepts
[[Authorization]] · [[OAuth 2.0]] · [[JWT]] · [[Validation]] · [[Secrets Management]]

## Case Study
A chat app stored passwords as unsalted SHA-256. A DB leak exposed all hashes, and attackers cracked most of them with rainbow tables. Remediation: (1) migrated to bcrypt with per-user salts, (2) forced password reset for all users, (3) added MFA for admins, (4) added login rate limiting. The lesson: hashing choice is a security boundary, not an implementation detail.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between authentication and authorization, and why must passwords use a slow, salted hash?" Then explain the tradeoff between session-based and token-based (JWT) auth.

## Common Wrong Mental Models
- **Wrong:** "Authentication and authorization are the same."
  **Correct:** Authentication proves *who you are*; authorization proves *what you may do*. AuthN comes first, then authZ on each resource.
- **Wrong:** "A fast hash like SHA-256 is fine for passwords."
  **Correct:** Fast hashes let attackers brute-force millions of guesses/sec and are vulnerable to rainbow tables. Use a slow, salted hash (bcrypt/argon2) so each guess is expensive and unique per user.
- **Wrong:** "JWT is always better than sessions."
  **Correct:** JWTs are stateless (scale well) but hard to revoke; sessions are revocable but need server-side state. Choose by your revocation and scaling needs.
- **Wrong:** "Hashing choice is an implementation detail."
  **Correct:** It's a security boundary. A bad hash choice turns a DB leak into a mass account compromise.

## Scenarios

### Scenario 1: "A DB leak exposed all password hashes"
**Situation:** Passwords were stored as unsalted SHA-256; attackers cracked most.

**Reasoning:** Fast, unsalted hashes are brute-forceable and rainbow-table vulnerable.

**What you'd do:** Migrate to bcrypt/argon2 with per-user salts, force password reset, add MFA for admins, and add login rate limiting. See the Case Study above.

### Scenario 2: "I need to revoke a user's access immediately"
**Situation:** A token/session must be revoked.

**Reasoning:** Sessions are revocable (delete server-side); JWTs are stateless and hard to revoke (you'd need a denylist or short expiry).

**What you'd do:** If revocation matters, use sessions or short-lived JWTs with a refresh/revocation mechanism. See the Senior Challenge above.

### Scenario 3: "I need to scale auth horizontally"
**Situation:** Auth must scale across many nodes.

**Reasoning:** Stateless JWTs scale easily (no shared session store); sessions need a shared store (Redis/DB).

**What you'd do:** Choose based on your revocation needs and scaling model. See [[Sessions]] and [[JWT]].

## Progressive Exercises
1. **Beginner:** Implement password hashing with bcrypt (hash + verify).
2. **Intermediate:** Implement a login flow with a session or JWT; verify authN vs authZ.
3. **Advanced:** Reproduce the unsalted-hash failure and migrate to salted slow hashing.
4. **Engineering:** Design the full auth flow for a chat app (email/password + MFA, OAuth, mobile + web) — session vs JWT, token lifetime/refresh, revocation, and leaked-token handling.

## Reasoning Quiz
<details>
<summary>1. Why is a salted, slow hash required for passwords instead of a fast hash like SHA-256?</summary>
Fast hashes let attackers brute-force millions of guesses/sec and are vulnerable to rainbow tables. A slow, salted hash makes each guess expensive and unique per user, so cracking is impractical even if the DB leaks.
</details>

<details>
<summary>2. What's the difference between authentication and authorization?</summary>
Authentication proves who you are; authorization proves what you may do. AuthN comes first, then authZ is checked on each resource.
</details>

<details>
<summary>3. What's the tradeoff between sessions and JWTs?</summary>
Sessions are revocable but need server-side state (shared store to scale). JWTs are stateless (scale easily) but hard to revoke. Choose by revocation needs and scaling model.
</details>

<details>
<summary>4. Why is hashing choice a security boundary?</summary>
A bad hash choice (fast, unsalted) turns a DB leak into a mass account compromise. A slow, salted hash makes the leak much less damaging.
</details>

## Quiz
<details>
<summary>Why is a salted, slow hash (bcrypt/argon2) required for passwords instead of a fast hash like SHA-256?</summary>
Fast hashes let attackers brute-force millions of guesses per second and are vulnerable to rainbow tables. A slow, salted hash makes each guess expensive and unique per user, so cracking is impractical even if the DB leaks.
</details>

> [!challenge]
> Senior Engineer Challenge: Design a full auth flow for a chat app that must support (a) email/password with MFA, (b) Google OAuth login, and (c) mobile + web clients. Decide session vs JWT, token lifetime and refresh strategy, revocation, and how you'd handle a leaked token. Justify each choice under the constraint of horizontal scaling.

---
> [!info] Next
> [[Authorization]] · Back to [[Software Architecture Roadmap]]
