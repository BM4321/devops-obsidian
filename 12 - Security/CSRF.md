---
title: "CSRF"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[HTTP]]"
  - "[[Sessions]]"
related:
  - "[[Sessions]]"
  - "[[XSS]]"
  - "[[OWASP Top Ten]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - csrf
  - web
---

# CSRF (Cross-Site Request Forgery)

> [!abstract] One-line summary
> CSRF makes the victim's browser send a **state-changing request to your site using the victim's own session** — tricking an authenticated user into actions they didn't intend; the defenses are anti-CSRF tokens, `SameSite` cookies, and requiring confirmation for dangerous actions.

## Definition

**Cross-Site Request Forgery (CSRF)** is an attack where a **malicious site causes the victim's browser to make a request to your application**, and because the request carries the victim's session cookie automatically, your app treats it as authorized. The attacker doesn't see the response and doesn't need your cookies — it just needs the browser to *send* a request *with* them. The classic target: **state-changing** requests (POST to change password, transfer money, delete account, send message).

Three things must be true for CSRF:
1. The victim is **authenticated** to your site (has a valid session cookie).
2. The action is **state-changing** (a GET that just reads isn't interesting; a POST that mutates is).
3. Your app **trusts the request** based on the cookie alone, with no proof the victim *intended* it.

## Why It Exists

Web browsers automatically attach cookies to requests for a domain — including requests that *originate from other sites*. A user logged into your chat app visits `evil.example`, which contains `<img src="https://chat.example/api/account/delete">` or an auto-submitted form to your endpoint. The browser dutifully sends the request **with the user's session cookie**, so your server sees a fully authenticated request and performs the action. The pain before CSRF defense: **any site could command a logged-in user's account to do anything that's cookie-authenticated**, and the victim never notices. CSRF is an *integrity* failure (and a confusion-of-request-origin problem).

## Mental Model

CSRF is **forging a signature without knowing it**. The victim's session cookie is like a pre-signed blank check sitting in their pocket. The attacker can't read or steal the check, but they *can* reach into the pocket (via the browser) and make it get *signed and submitted* to your bank for a transaction the victim never approved. Your app is the bank that accepts the check because it's signed — never verifying the *intent*. The fix: require the check to also carry a **watermark (CSRF token)** the attacker can't guess or attach, plus tell the browser (SameSite) not to submit the check cross-site.

## How It Works

```mermaid
sequenceDiagram
    participant Victim
    participant Evil as evil.example
    participant Chat as chat.example
    Victim->>Chat: login → gets session cookie
    Victim->>Evil: visits attacker's page
    Evil->>Evil: renders <form action="https://chat.example/api/message" method="POST"> auto-submit
    Evil-->>Victim: (browser auto-sends form)
    Victim->>Chat: POST /api/message with victim's session cookie (state-changing!)
    Chat->>Chat: sees valid session cookie → performs the action
    Chat-->>Victim: action done (e.g., message sent / password changed)
```

The attacker's site never reads the victim's cookie — it just triggers a request that carries it.

### Why GET-only is not enough

Attackers can auto-submit forms, `<img>`/`<script>`/`<iframe>` tags, and more. A form can POST to your endpoint. So CSRF applies to any state-changing verb the browser can auto-trigger.

## Code Example

Synchronizer token pattern — server issues a random CSRF token bound to the session, and requires it on every state-changing request:

```python
# On login / first render: issue a per-session CSRF token
def issue_csrf_token(session):
    token = secrets.token_urlsafe(32)
    session["csrf_token"] = token       # stored server-side, tied to the session
    return token

# Every state-changing request must include the token
def require_csrf(request, session):
    sent = request.form.get("csrf_token") or request.headers.get("X-CSRF-Token")
    if not sent or not hmac.compare_digest(sent, session.get("csrf_token", "")):
        raise CSRFError("invalid CSRF token")   # constant-time compare

@app.post("/api/message")
def send_message():
    require_csrf(request, session)       # attacker's cross-site form lacks this token
    # ... authorized to send
```

The HTML form embeds the token:

```html
<form action="/api/message" method="POST">
  <input type="hidden" name="csrf_token" value="{{ session.csrf_token }}" />
  ...
</form>
```

## Architecture Example

```mermaid
flowchart LR
    Browser -->|SameSite=Lax cookie| Chat[chat.example]
    Browser -.->|cross-site form<br/>no SameSite cookie, no CSRF token| Chat
    Chat --> Check{Validate CSRF token<br/>+ SameSite?}
    Check -->|valid + intended| Do[Perform action]
    Check -->|cross-site / missing token| Reject[Reject 403]
```

Defenses in depth: **SameSite=Lax** stops the cookie being sent on cross-site requests (most CSRF gone), and the **CSRF token** proves intent for any request that does carry the cookie.

## Tradeoffs

- **Advantage:** cheap, effective, and now largely automated via `SameSite` cookies; token is transparent to users.
- **Disadvantage:** tokens add a little complexity per state-changing form/request; `SameSite=None` (needed for cross-site cookies) *disables* the SameSite defense and requires stronger token enforcement; GET requests that mutate are still a design smell.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Framework middleware / SameSite header. |
| Complexity | Low | Middleware + token in forms/headers. |
| Performance | Low impact | A compare per state-changing request. |
| Scalability | High | Stateless if token derivable, or session-bound. |
| Reliability | High | Well-understood. |
| Security | High | When combined with SameSite + no GET mutation. |
| Operational burden | Low | Framework handles most. |
| Dev experience | Medium | Frameworks automate; raw setups add boilerplate. |

## Common Mistakes

- Relying on **`Referer`/`Origin` alone** without a token — headers can be stripped/spoofed in some contexts.
- Using **GET for state-changing operations** — makes CSRF trivial (`<img>`).
- Setting **`SameSite=None`** everywhere (e.g., to share cookies across domains) and losing the built-in defense without adding token enforcement.
- Using a **predictable or not-per-session CSRF token**, or a **single global token**.
- Comparing the token with **non-constant-time** comparison (timing).
- Forgetting CSRF on **JSON/custom headers** APIs and thinking only forms matter (attacker can't set custom headers cross-site without CORS, which is itself a defense — but don't assume).

## When To Use

- **Always** on any cookie-session–authenticated web app that performs state-changing operations.
- Use `SameSite=Lax` (default in modern browsers) as the baseline, plus anti-CSRF tokens for defense in depth.

## When NOT To Use

- If you use **no cookies for auth** (e.g., a bearer token in an `Authorization` header that the browser won't auto-attach) — CSRF doesn't apply, since the browser can't forge the header cross-site without CORS. But be sure no cookie auth is also in play.
- When the API is **stateless JWT in headers** and has no cookie-based session.
- Don't skip tokens *just* because you set `SameSite` — SameSite protects modern browsers but is a defense, not a guarantee (older browsers, cross-site cookie needs).

## Related Concepts

- [[Sessions]]
- [[XSS]]
- [[OWASP Top Ten]]
- [[Security]]

## Case Study

**A chat app "send message" CSRF.** A user logged into their chat account clicks a link on an attacker's forum. The attacker's page contains a hidden auto-submitting form that POSTs to the chat app's message endpoint. Because the browser sends the user's session cookie, the chat server — trusting only the cookie — sends a message (possibly phishing text) from the *victim's* account to everyone. Before the fix, the app had no CSRF token and relied on the session cookie alone. After: the app sets `SameSite=Lax` on the session cookie (browser won't send it cross-site) **and** requires an anti-CSRF token on every POST, so a cross-site form lacks both. The same session-cookie trust that made login simple is now scoped to genuinely user-intended requests.

## Quiz

<details>
<summary>1. What three conditions must hold for CSRF to succeed?</summary>

(1) The victim is authenticated (valid session cookie). (2) The action is state-changing. (3) The app trusts the request based on the cookie alone, with no proof of user intent.
</details>

<details>
<summary>2. Why doesn't the attacker need to read the victim's cookie to pull off CSRF?</summary>

The *browser* attaches the cookie automatically when sending a request to your domain. The attacker just triggers the request from another site; it carries the cookie without the attacker ever seeing it.
</details>

<details>
<summary>3. Name two defenses and how each stops CSRF.</summary>

SameSite=Lax: the browser doesn't send the session cookie on cross-site requests, so the forged request has no auth. Anti-CSRF token: a per-session random token the app requires on state-changing requests; the attacker's cross-site request can't include it (it can't guess it or read it cross-origin).
</details>

<details>
<summary>4. Why is doing state changes via GET a bad idea from a CSRF perspective?</summary>

GET can be triggered by simple `<img>`, `<script>`, or `<a>` tags with no user interaction — making CSRF trivial and also causing unintended side effects like browser prefetching.
</details>

<details>
<summary>5. When does CSRF not apply?</summary>

When authentication is **not cookie-based** (e.g., a bearer token in an Authorization header the browser won't auto-attach cross-site) and there's no other cookie session. Then the browser cannot forge the cross-site request's auth.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You're migrating your chat app's auth to **cross-site** usage (embedded widgets on partner sites) which forces `SameSite=None` on the session cookie — disabling the built-in CSRF defense. Meanwhile the API is a mix of cookie-authenticated endpoints and header-token endpoints, and some legacy endpoints mutate via GET. Design the CSRF defense strategy for this reality: how do you protect the cookie-authenticated cross-site endpoints, what do you do about the GET-mutation endpoints, and how do you ensure the header-token endpoints don't accidentally become cookie-authenticated too?
>
> <details><summary>Reference approach</summary>
> (1) For the cookie-authenticated cross-site endpoints, **mandate anti-CSRF tokens on every state-changing request**, verified constant-time per session, since SameSite=None removes the browser-level defense. Use a double-submit or synchronizer pattern. (2) **Refactor all state-changing operations off GET** to POST/PUT/DELETE — this removes the trivial `<img>`-triggered CSRF and is the correct REST design regardless. (3) For header-token endpoints, **never accept a session cookie as an alternative auth method on the same route**, or an attacker's cross-site form would carry the cookie and satisfy "authenticated" — enforce that these endpoints accept *only* the header token (no cookie fallback) so the browser can't auto-attach auth. (4) Add defense in depth: validate Origin/Referer where feasible and set `Content-Type` requirements. Test each category explicitly (cookie cross-site, cookie same-site, header-only) so no route silently weakens the boundary.
> </details>

---
> [!info] Next
> [[SQL Injection]] · Back to [[Software Architecture Roadmap]]
