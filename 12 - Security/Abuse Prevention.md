---
title: "Abuse Prevention"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[API Security]]"
related:
  - "[[Rate Limiting]]"
  - "[[Security Fundamentals]]"
  - "[[OWASP Top Ten]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - abuse
  - rate-limiting
  - bots
---

# Abuse Prevention

> [!abstract] One-line summary
> Abuse prevention defends a system against *human and automated* misuse — bots, credential stuffing, scraping, spam, and resource exhaustion — using rate limiting, CAPTCHA, quotas, WAFs, and behavioral detection, layered for defense in depth.

## Definition

**Abuse prevention** is the practice of stopping **legitimate-looking but unwanted** traffic and actions — as opposed to classic security attacks. It targets:

- **Bots** — automated traffic scraping content, inflating metrics, posting spam.
- **Credential stuffing** — replaying breached username/password pairs against your login.
- **Brute force** — guessing passwords.
- **Spam / fraudulent signups** — creating fake accounts at scale.
- **Resource exhaustion** — hammering endpoints to raise costs or deny service (overlaps with DoS).

The core tool is **rate limiting** (limiting how many requests an actor may make in a time window), complemented by **CAPTCHA** (separating humans from bots), **quotas** (per-account/per-IP budgets), and **WAFs** (Web Application Firewalls) plus behavioral/heuristic detection.

> [!note] Related note
> See [[Rate Limiting]] (in [[APIs]]) for the *algorithmic* mechanics of rate limiting (token bucket, sliding window, Redis implementation). This note focuses on the **security/abuse** application: what you protect, how to identify the abuser, and the layered controls.

## Why It Exists

Even a *correctly coded, well-authenticated* app can be destroyed by **volume**: an attacker doesn't need to break cryptography — they can just try every password, fill the signup form a million times, scrape every message, or hammer an expensive endpoint. The pain before abuse prevention:

- Login endpoints brute-forced/credential-stuffed until accounts were compromised.
- Signup flooded with spam accounts that poison the user base.
- Scrapers stole content and cost real bandwidth/compute.
- A single user or script could consume the whole resource budget, degrading service for everyone (an availability problem — the "A" in CIA, see [[Security Fundamentals]]).

Abuse prevention makes misuse **uneconomical**: by adding friction (CAPTCHA), constraining rates (rate limits), and capping usage (quotas), you raise the cost per abuse attempt until the attack is no longer worth it — protecting availability, cost, and data.

## Mental Model

Abuse prevention is the **bouncer and the crowd control** at a venue. Rate limiting is the **turnstile** that only lets N people in per minute (even if a thousand line up). Quotas are **membership limits** — each account gets a ticket budget per day. CAPTCHA is the **"are you human?"** gate that turns away automated bots without stopping real guests. The WAF is the **metal detector** that catches obviously hostile items at the door. No single control stops everything — the bouncer uses them *together* (a bot that gets past the turnstile still hits the human check, still has a quota, still trips the detector). Abuse prevention is defense in depth against volume.

## How It Works

```mermaid
flowchart TD
    Req[Incoming request] --> WAF[WAF<br/>blocks known attack signatures]
    WAF --> RL[Rate limiter<br/>per IP / per account / per key]
    RL --> CAP[CAPTCHA<br/>on risky actions: login, signup]
    CAP --> QUOTA[Quota / budget per account]
    QUOTA --> BEHAVE[Behavioral detection<br/>velocity, anomalies]
    BEHAVE -->|allowed| OK[Process request]
    BEHAVE -->|suspicious| TARPIT[Tarpit / challenge]
```

### Key controls

- **Rate limiting** — constrain requests per time window, keyed by IP, account, and/or API key. Prevents brute force, stuffing, and hammering. Return `429 Too Many Requests` + `Retry-After` (see [[Rate Limiting]]).
- **CAPTCHA** — a proof-of-humanity challenge (reCAPTCHA, hCaptcha, Proof-of-Work) on signup/login/contact forms where bots cluster. Adds friction bots can't cheaply pass.
- **Quotas** — per-account daily/weekly budgets (e.g., "500 API calls/day", "100 messages/hour"). Stops a legitimately-authenticated abuser from exhausting resources.
- **WAF** — filters known malicious traffic patterns (SQLi/XSS signatures, bot signatures, bad IPs) at the edge.
- **Behavioral detection** — velocity checks (too many logins, too many new accounts from one IP), device/IP heuristics, and anomaly detection.
- **Tarpitting / escalating challenge** — instead of hard-failing, slow down or challenge suspicious actors.

### Credential stuffing & brute force specifically

```mermaid
sequenceDiagram
    participant Attacker
    participant API as Login endpoint
    Attacker->>API: attempt 1 (email: bob@x.com, pass: guess1)
    Attacker->>API: attempt 2 (pass: guess2) ... repeated
    API->>API: rate limit per account + per IP
    API->>API: trigger CAPTCHA after N failures
    API->>API: exponential backoff / lockout window
    API-->>Attacker: 429 / CAPTCHA challenge / lockout
```

Defenses: rate limit **per account** (stops brute force) and **per IP** (stops stuffing from one source); require CAPTCHA after repeated failures; use **MFA** to defeat credential stuffing even when passwords are guessed; and log/detect.

## Code Example

A rate-limited, CAPTCHA-escalating login (conceptual, using Redis counters):

```python
import time
import redis

r = redis.Redis()

def login_attempt(account_id, ip, password):
    # Per-account + per-IP rate limiting (sliding window)
    acct_key = f"login:{account_id}"; ip_key = f"login_ip:{ip}"
    attempts = r.incr(acct_key)             # count attempts
    r.expire(acct_key, 900)                 # 15-min window
    if attempts > 5:
        # Too many attempts: require a CAPTCHA before proceeding
        return {"need_captcha": True}
    ip_attempts = r.incr(ip_key); r.expire(ip_key, 300)
    if ip_attempts > 20:                     # stop credential stuffing from one IP
        return {"too_many": True}

    if verify_credentials(account_id, password):
        # success → reset the attempt counters
        r.delete(acct_key); r.delete(ip_key)
        return {"ok": True}
    return {"failed": True, "retry_after": 5}
```

## Architecture Example

```mermaid
flowchart LR
    Edge[Edge: WAF + global rate limit] --> Gateway[API Gateway<br/>per-key rate limiting]
    Gateway --> Auth[Auth: per-account limits + CAPTCHA + MFA]
    Auth --> Services[Services: per-account quotas]
    Services --> Log[Abuse telemetry → behavioral detection]
```

Layering: the **edge** stops bots/scrapers cheaply; the **gateway** enforces per-key limits; **auth** hardens login against brute force/stuffing; **services** cap per-account usage; **telemetry** feeds detection and auto-escalation. Defense in depth against volume.

## Tradeoffs

- **Advantage:** protects availability, cost, and data; mostly cheap to add; makes abuse uneconomical.
- **Disadvantage:** false positives block real users; CAPTCHA and limits add friction; distributed attackers are hard to key (per-IP fails against botnets); rate limits need tuning to not break legit bursts.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | Redis counters, CAPTCHA/WAF services. |
| Complexity | Medium | Keying strategy, tuning, edge cases. |
| Performance | Medium | Per-request checks + CAPTCHA on risky actions. |
| Scalability | High | Redis-based limits scale well. |
| Reliability | Medium | Over-limiting can hurt legitimate users. |
| Security | Medium-High | Strong defense against volume abuse. |
| Operational burden | Medium | Monitoring, tuning, handling false positives. |
| Dev experience | Medium | Adds friction and config. |

## Common Mistakes

- **Rate limiting only by IP** — a botnet with many IPs bypasses it; combine IP + account + API key.
- **No rate limit on login/signup** — leaves brute force and credential stuffing wide open.
- **Revealing account existence** — a login error that says "user not found" vs "wrong password" aids enumeration.
- **Treating rate limits as the *only* control** — no CAPTCHA, quotas, or detection (no defense in depth).
- **Hard-coded limits that break legitimate bursts** — needs tuning per endpoint and user behavior.
- **Ignoring costs** — not limiting expensive endpoints (search, preview fetch, report generation), so abuse blows the budget.
- **No exponential backoff / lockout** — attackers keep hammering after failures.
- **CAPTCHA that blocks real users** too aggressively (friction vs security balance).

## When To Use

- **Always** on login/registration and any expensive or sensitive endpoint.
- Whenever you have a public, unauthenticated or per-account surface that bots can hit at volume.
- On any endpoint whose cost scales with abuse (previews, search, bulk ops).

## When NOT To Use

- Don't apply aggressive CAPTCHA/rate limits on **trusted, first-party internal services** where they add friction for no benefit.
- Don't rate-limit so tightly that legitimate high-volume integrations break — tune per consumer.
- A WAF is overkill for a tiny internal tool with no public exposure; per-endpoint rate limits may suffice.

## Related Concepts

- [[Rate Limiting]]
- [[Security Fundamentals]]
- [[OWASP Top Ten]]
- [[Sessions]]
- [[Security]]

## Case Study

**Credential stuffing against a chat app's login.** After a public breach elsewhere, an attacker ran breached email/password pairs against the chat app's login. Because login had **no rate limit and no CAPTCHA**, a botnet hammered it from thousands of IPs; accounts whose users reused passwords were taken over, and the app saw a spike of "password reset" and spam messages from compromised accounts. The fix applied layered abuse prevention: per-account login rate limit + exponential backoff, per-IP limits + CAPTCHA escalation after repeated failures, MFA for high-risk logins, and velocity detection on login/signup. Crucially, per-IP alone would have failed (botnet = many IPs), so per-**account** limits + CAPTCHA + MFA were the load-bearing layers. This is the textbook reason abuse prevention must be defense in depth.

## Quiz

<details>
<summary>1. How does abuse prevention differ from "classic" security attacks?</summary>

Classic attacks exploit coding flaws (injection, XSS); abuse prevention targets *volume and misuse* — bots, brute force, credential stuffing, spam, scraping — which are legitimate-looking but unwanted, stopped by friction and limits rather than patching a bug.
</details>

<details>
<summary>2. Why is rate limiting *by IP alone* insufficient against credential stuffing?</summary>

A botnet distributes attempts across thousands of IPs, so each IP stays under any per-IP threshold. You must also limit **per account** (and per API key) and use CAPTCHA/MFA, which are independent of the source IP.
</details>

<details>
<summary>3. Name four abuse-prevention controls and what each does.</summary>

Rate limiting (cap requests per actor/time), CAPTCHA (separate humans from bots on signup/login), quotas (per-account budgets preventing resource exhaustion), and WAF (filter known malicious traffic at the edge).
</details>

<details>
<summary>4. What makes abuse uneconomical for the attacker, conceptually?</summary>

By adding friction and caps, the *cost per useful attempt* rises until the attack is not worth it — CAPTCHA and rate limits add time/compute, quotas cap the yield, and detection raises the risk of being blocked.
</details>

<details>
<summary>5. Give one example of a "false positive" of abuse prevention and a way to mitigate it.</summary>

A legitimate user with a shared office IP or heavy legitimate usage gets rate-limited or CAPTCHA'd. Mitigate by keying on accounts/keys in addition to IP, tuning limits, and providing clear error/retry handling so legitimate users aren't permanently blocked.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Design abuse prevention for a chat app that allows **guest access** (no account) — so per-account limits don't apply to guests, and a scraper can flood the guest channel with spam without registering. Guests are only identified by IP/cookie. Yet you also can't block an entire shared public network (a university/coffee shop) because a few guests abuse it. Design a defense that works for guests *without* punishing legitimate shared-IP users, and explain how you'd distinguish a distributed scraper from a small number of genuine users behind NAT. What is the tradeoff you accept?
>
> <details><summary>Reference approach</summary>
> Layer guest abuse prevention on multiple signals rather than raw IP alone: (1) **Rate limit by IP** with generous-but-bounded limits (stopping a single scraper), combined with (2) **behavioral/velocity detection** — a scraper sends many messages to *many distinct* channels or posts identical/URL-heavy content rapidly, whereas a legit user sends to few channels with varied content; flag those patterns. (3) **Escalating challenge**: when an IP exceeds the guest rate *and* shows bot behavior, require a **CAPTCHA** before more posts — this stops bots while letting a real NAT-shared human solve it once. (4) Use **cookie-based identity** for guests to track per-device behavior, so a legitimate browser behind NAT is distinguished from a headless scraper (which often lacks the cookie/JS). (5) **Content heuristics + quotas** (identical-message spam, URL frequency, per-cookie daily caps). Accepted tradeoff: legitimate heavy shared-IP users may occasionally see a CAPTCHA or brief rate limit — a small UX cost that preserves the service for everyone; and sophisticated distributed scrapers (many IPs, many cookies) will get further, which you accept as residual risk while capping the damage with quotas and content detection.
> </details>

---
> [!info] Next
> [[Docker]] · Back to [[Software Architecture Roadmap]]
