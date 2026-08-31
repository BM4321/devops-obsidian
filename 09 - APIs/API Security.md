---
title: "API Security"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[HTTP]]"
  - "[[Authentication]]"
  - "[[TLS]]"
related:
  - "[[API Design]]"
  - "[[Authentication]]"
  - "[[OAuth 2.0]]"
  - "[[Rate Limiting]]"
  - "[[Security Fundamentals]]"
  - "[[Secrets Management]]"
tags:
  - concept
  - api
  - security
---

# API Security

> [!abstract] One-line summary
> API security is defending the **boundary** where external code meets your system: authenticating callers, authorizing with least privilege, encrypting transport, validating input, protecting secrets, and resisting abuse.

## Definition

API security is the practice of ensuring that only **authenticated, authorized** callers can perform only the operations they're allowed to perform, over a **confidential and integrity-protected** channel, and that **malicious input** cannot compromise the service. It spans: authentication (who are you?), authorization (are you allowed to do this?), transport security (TLS), input validation, secret management, and abuse protection.

## Why It Exists

An API is a **direct, automated door** into your system — often more exposed than any UI, because attackers script against it at scale. The pains it prevents: a leaked credential draining your database; a `userId` in the URL letting one user read another's private messages (IDOR); an unvalidated field causing SQL injection or a buffer overflow; a request over plain HTTP being sniffed and tampered with; a missing check letting a free-tier user call a paid endpoint. Security isn't a feature — it's the property that the system still behaves *correctly under attack*.

## Mental Model

Think of an API as a **bank vault door with multiple independent locks**. Each lock must be open for entry, and a failure at *any* lock stops the attacker:
1. **Authentication** — is this the actual person (do you have the key/credential)?
2. **Authorization / least privilege** — is *this specific action* allowed for *this person* (the key opens the outer door, but your badge only opens some rooms)?
3. **Transport (TLS)** — the corridor is tamper-proof so the key you send can't be copied.
4. **Validation** — the vault rejects forged packages (malicious input) at the door.
5. **Abuse/rate** — a burglar can't try millions of keys.

Layered, independent locks: if one fails, the others still protect you.

## How It Works

### 1. Authentication — proving who you are
- **API keys** — a long random token identifying a caller. Simple; no identity, revocation is manual.
- **Bearer tokens / JWT** — after OAuth/OIDC login you get a signed token the server validates (signature, expiry, audience). Stateless, works across nodes.
- **OAuth 2.0 / OIDC** — the standard for letting apps access user data with consent. See [[OAuth 2.0]] and [[OpenID Connect]].

### 2. Authorization — least privilege
Decide *per resource + per action* what a subject may do. A user with `message:read` must not also have `message:write` unless granted. The critical **IDOR** check: never trust an object id from the client; verify the caller owns/permits that object.

```python
# BAD: trusts the id from the body → any user can read anyone's conversation
@app.get("/conversations/{cid}")
def get(cid: int):
    return conversations[cid]

# GOOD: check the authenticated user is a member first
@app.get("/conversations/{cid}")
def get(cid: int, current=Depends(get_current_user)):
    if cid not in membership(current.id):
        raise HTTPException(403)
    return conversations[cid]
```

### 3. Transport security (TLS)
Encrypt everything in transit; **never** accept plaintext API credentials over HTTP. Enforce HTTPS, set `Strict-Transport-Security`, and reject HTTP. See [[TLS]].

### 4. Input validation
- Never trust anything from the client. Validate types, lengths, ranges, enums **at the boundary**.
- Use a schema (Pydantic/OpenAPI) that rejects unexpected fields.
- Prefer **parameterized queries** to avoid SQL injection; treat *every* input as untrusted.

```python
# BAD: string interpolation into SQL → SQL injection
# GET /messages?conv_id="1 OR 1=1"
cursor.execute(f"SELECT * FROM messages WHERE conversation_id = '{conv_id}'")

# GOOD: parameterized
cursor.execute("SELECT * FROM messages WHERE conversation_id = %s", (conv_id,))
```

### 5. Secrets & least privilege
- **Never** put secrets/keys in code or logs or commit them. Use a secrets manager / env with proper rotation. See [[Secrets Management]].
- **Least privilege for the API itself**: the service's DB user shouldn't be admin; the API token should only reach the endpoints it needs.

### 6. Abuse protection
Rate limiting ([[Rate Limiting]]) stops brute force, credential stuffing, scraping, and DoS. Log + alert on anomalies.

```mermaid
flowchart TD
    Req[Incoming request] --> TLS[TLS termination]
    TLS --> Auth{Authenticated?}
    Auth -->|No| 401[401 Unauthorized]
    Auth -->|Yes| AuthZ{Authorized?<br/>least privilege}
    AuthZ -->|No| 403[403 Forbidden]
    AuthZ -->|Yes| Val{Input valid?}
    Val -->|No| 400[400 Bad Request]
    Val -->|Yes| Rate{Rate OK?}
    Rate -->|No| 429[429 + Retry-After]
    Rate -->|Yes| Biz[Business logic<br/>parameterized queries]
    Biz --> Res[Response]
```

## Example

Chat app security in practice:
- Users log in via OAuth → get a JWT. The JWT is sent as `Authorization: Bearer <token>` over **TLS**.
- Every endpoint resolves the **current user** from the token (authenticate), then checks **membership** of the conversation (authorize). A user not in a conversation gets `403`, never the data.
- Message `text` is validated (length cap, escaped), queries are parameterized → no injection.
- Send endpoint rate-limited per user ([[Rate Limiting]]) → no spam floods.

## Code Example

Python/FastAPI — authenticated + authorized + validated:

```python
from fastapi import FastAPI, Depends, HTTPException, Header
from pydantic import BaseModel, Field

app = FastAPI()
# In production: validate the JWT signature + expiry against OIDC keys
def get_current_user(authorization: str = Header(...)):
    token = authorization.removeprefix("Bearer ").strip()
    # decode/verify token, extract sub/roles
    if not token:
        raise HTTPException(401)
    return {"id": 1, "roles": ["member"]}

def require_membership(cid: int, user=Depends(get_current_user)):
    memberships = {1, 2, 3}
    if cid not in memberships:
        raise HTTPException(403)
    return cid

class SendMessage(BaseModel):
    text: str = Field(..., min_length=1, max_length=4000)

@app.post("/conversations/{cid}/messages", status_code=201)
def send(cid: int = Depends(require_membership), body: SendMessage = ...,
         user=Depends(get_current_user)):
    # parameterized insert; never trust body beyond validation
    return {"ok": True, "sender": user["id"], "text": body.text}
```

TypeScript — client sends credentials only over TLS, token in header:

```ts
const call = async (path: string, token: string, body?: unknown) => {
  const res = await fetch(path, {
    headers: { "authorization": `Bearer ${token}`, "content-type": "application/json" },
    body: body ? JSON.stringify(body) : undefined,
  });
  if (res.status === 401 || res.status === 403) throw new Error("authz");
  return res.json();
};
```

## Architecture Example

Security layers are **cross-cutting** — applied at the gateway and inside each service:

```mermaid
flowchart LR
    Client -->|TLS| WAF[WAF / Gateway]
    WAF -->|validate, authN| Auth[AuthN Service OAuth/OIDC]
    WAF -->|Authorized, least-priv| SVC1[Chat API]
    SVC1 -->|param queries| DB[(DB, least-priv DB user)]
    SVC1 --> RL[Rate Limiter / Redis]
    Secrets[(Secrets Manager)]
    WAF --> Secrets
    SVC1 --> Secrets
```

The gateway terminates TLS, enforces auth + rate limits; the service enforces authorization + validation; secrets come from a manager, never the repo.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | More design, tooling (OAuth, secrets) |
| Complexity | Medium-High | Many moving parts |
| Performance | Low impact | TLS + token validation are cheap |
| Scalability | High | Stateless JWT scales across nodes |
| Reliability | High | Defends against outages/attacks |
| Security | High | Defense in depth is essential |
| Operational burden | Medium | Key rotation, monitoring |
| Dev experience | Medium | More ceremony to integrate |

## Common Mistakes

- **Trusting the client's user id / object id** → IDOR, reading others' data.
- **Secrets in code or logs / in version control** → instant compromise.
- **Skipping TLS or allowing mixed HTTP** → credential/data theft on the wire.
- **No input validation at the boundary** → injection, malformed data, DoS.
- **Broad, unchecked authorization** ("authenticated is enough") → one user does everything.
- **Roll-your-own auth** instead of using proven OAuth/OIDC + well-vetted libs.
- **Rate limiting missing or only after expensive work** → abuse reaches the DB.
- **Global error messages leaking internals** (stack traces, SQL) to attackers.

## When To Use

- **Always** for any API that accepts untrusted external input or holds user data.
- Public/partner-facing APIs — non-negotiable.
- Even internal services that are reachable from outside a trusted network (least privilege anyway).

## When NOT To Use

- Short-lived throwaway prototypes/localhost with no real data — defer, but still don't hardcode secrets.
- Never "turn off" security for an API that touches production data.

## Related Concepts
[[Security Fundamentals]] · [[Authentication]] · [[OAuth 2.0]] · [[OpenID Connect]] · [[JWT]] · [[TLS]] · [[Rate Limiting]] · [[Secrets Management]] · [[OWASP Top Ten]]

## Case Study

The chat app had a public API flaw: the mobile client sent the target conversation id in the body, and the server trusted it — any logged-in user could fetch/insert into *any* conversation by changing that id (an **IDOR** vulnerability). The fix:
1. Every message/conversation endpoint first resolved the **authenticated user** from the JWT, then checked **membership** — returning `403` for non-members.
2. TLS enforced end-to-end; HTTP rejected at the gateway.
3. `text` validated and bounded; SQL fully parameterized.
4. Per-user rate limiting stopped a bot that was dumping messages to burn quota.
5. The service's DB user was reduced to least privilege (only what the API needs).

## Explain It Yourself
> Without looking at the note, explain: "What is IDOR, and why must you never trust an object id from the request?" Then explain why input validation must happen everywhere, not just at the API boundary.

## Common Wrong Mental Models
- **Wrong:** "If the user is authenticated, they can access any resource."
  **Correct:** Authentication proves *who* you are; **authorization** proves *what you may do*. An authenticated user must still be checked for permission on each specific resource (membership, ownership).
- **Wrong:** "Validating input once at the API boundary is enough."
  **Correct:** Validation must happen **everywhere** data is used — at the boundary, in services, at the DB layer. Defense in depth; a boundary check can be bypassed or missed.
- **Wrong:** "The object id in the request is trustworthy."
  **Correct:** Never trust it. An attacker can change `conversation_id` to access resources they don't own (IDOR). Always verify permission for that specific resource.
- **Wrong:** "API security is just about authentication."
  **Correct:** It spans authN, authZ, input validation, rate limiting, TLS, secrets, and least privilege — a layered concern.

## Scenarios

### Scenario 1: "A user can read another user's conversation"
**Situation:** An endpoint takes `conversation_id` and returns it without checking membership.

**Reasoning:** This is **IDOR** — the attacker changes the id to access a resource they don't own.

**What you'd do:** Never trust the object id; verify the authenticated user has permission (membership) for that specific resource before acting. See the Quiz above.

### Scenario 2: "Input validation is only at the boundary"
**Situation:** A service trusts data that passed the boundary check.

**Reasoning:** A boundary check can be bypassed or missed; data may come from another path.

**What you'd do:** Validate everywhere data is used — boundary, services, DB layer. Defense in depth.

### Scenario 3: "The DB user has too much privilege"
**Situation:** The app's DB user can drop tables.

**Reasoning:** Least privilege violated — a compromised app escalates to full DB control.

**What you'd do:** Reduce the DB user to least privilege (only what the API needs). See the Case Study above.

## Progressive Exercises
1. **Beginner:** Identify IDOR in a sample endpoint and describe the fix.
2. **Intermediate:** Implement authorization checks (membership/ownership) on a resource endpoint.
3. **Advanced:** Apply defense-in-depth validation at boundary + service + DB layers.
4. **Engineering:** Design the security posture for a chat API: authN, authZ per resource, input validation, rate limiting, TLS, and least-privilege DB access.

## Reasoning Quiz
<details>
<summary>1. Your endpoint takes a conversation_id and returns it without checking the caller is a member. What vulnerability is this, and what's the fix?</summary>
IDOR (Insecure Direct Object Reference) — an attacker changes the object id to access resources they don't own. Fix: never trust the object id; verify the authenticated user has permission for that specific resource.
</details>

<details>
<summary>2. Is validating input once at the API boundary enough?</summary>
No — validation must happen everywhere data is used (boundary, services, DB). A boundary check can be bypassed or missed; defense in depth is required.
</details>

<details>
<summary>3. Why is authentication not enough for API security?</summary>
Authentication proves who you are; authorization proves what you may do. An authenticated user must still be checked for permission on each specific resource.
</details>

<details>
<summary>4. Why should the app's DB user have least privilege?</summary>
So a compromised app can only do what the API needs, not drop tables or read unrelated data. Least privilege limits the blast radius of a breach.
</details>

## Quiz

<details>
<summary>1. Your endpoint takes a `conversation_id` from the request and returns it without checking the caller is a member. What vulnerability is this, and what's the fix?</summary>
**IDOR** (Insecure Direct Object Reference) — an attacker changes the object id to read/act on resources they don't own. Fix: **never trust the object id**; verify the authenticated user has permission (membership) for that specific resource before acting.

</details>

<details>
<summary>2. Is validating input once at the API boundary enough, or must it be everywhere?</summary>
You must validate at the **boundary** (reject bad input early), but *never trust* data internally either — treat every value as untrusted at the point of use (parameterized queries, escaping) since defense in depth matters if one layer is bypassed.

</details>

<details>
<summary>3. Should you accept API requests over plain HTTP? What does TLS protect?</summary>
No — enforce HTTPS only. TLS provides **confidentiality** (no one can read the request) and **integrity** (no one can tamper with it) in transit, protecting credentials/tokens and data from being intercepted.

</details>

<details>
<summary>4. An API key grants access to everything. Why is this bad, and what's better?</summary>
It violates **least privilege** — a single compromised key exposes everything. Better: scoped keys per capability/resource, short-lived tokens (JWT/access tokens), and revocation. Even a service's DB user should have least privilege.

</details>

<details>
<summary>5. A user without a valid session is rejected. Is that the same as a user who *is* a member? What codes do you use?</summary>
No — that's **authentication** vs **authorization**. No valid identity → `401 Unauthorized`. Valid identity but no permission on this action → `403 Forbidden`. Conflating them breaks clients and hides authorization bugs.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> The chat app will expose a **public partner API** (third parties push and pull messages) in addition to the authenticated mobile app. You must decide between API keys, OAuth2 client-credentials, and per-partner scopes — and handle the fact that a partner may leak or lose its credential.
> Design: (a) the authentication scheme for partners vs users, (b) the **scoping** model so a partner can only read/write its own conversations (least privilege, no cross-tenant data), (c) a **revocation + rotation** story, and (d) how you detect and respond to an abused credential. Cross-link to [[OAuth 2.0]] and [[Secrets Management]]. Write the reasoning, not just the endpoints.

---
> [!info] Next
> [[WebSockets API]] · Back to [[Software Architecture Roadmap]]
