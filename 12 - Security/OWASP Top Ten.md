---
title: "OWASP Top Ten"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[Threat Modeling]]"
related:
  - "[[XSS]]"
  - "[[CSRF]]"
  - "[[SQL Injection]]"
  - "[[SSRF]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - owasp
---

# OWASP Top Ten

> [!abstract] One-line summary
> The OWASP Top Ten is a regularly updated, consensus list of the most dangerous web-application security risks, each with concrete mitigations — the shared vocabulary for "what actually breaks web apps and how to defend it."

## Definition

The **OWASP Top Ten** is the Open Worldwide Application Security Project's periodically refreshed ranking of the most critical security risks to web applications. It is not a vulnerability database; it is a **risk-based awareness list** that tells teams *where to focus* — the categories of failures that cause the most real-world damage. Each entry describes the risk, how it's exploited, impact, and how to prevent/defend it.

This note covers the spirit and defenses of the main categories. Individual attacks are detailed in their own notes ([[XSS]], [[CSRF]], [[SQL Injection]], [[SSRF]]).

## Why It Exists

Web apps fail in the same ways, over and over: untrusted input reaches a query or a page, auth is weak or broken, secrets leak. The pain before a shared list: every team learned security through painful, ad-hoc experience, and there was no common language or priority ordering. OWASP gives a **standardized, prioritized checklist** backed by real-world data, so a team can say "we're clear on the Top Ten" and a reviewer can check against an agreed baseline. It also drives a *mindset*: don't trust input, fail safe, least privilege, and test for these classes before shipping.

## Mental Model

The Top Ten is the **"most-wanted list" of web-app failures** — the ten ways attackers most often break in. You don't need to memorize the exact order every year; you need to know the *families* and internalize that **most of them reduce to one rule: never trust untrusted input, and never assume your security checks are sufficient alone (defense in depth)**. Treat each item as a gate the code must pass before it's safe to ship.

## How It Works

The current (2021) Top Ten, with the essence of each and its primary defense:

| # | Category | Essence | Primary defense |
|---|----------|---------|-----------------|
| A01 | **Broken Access Control** | Users can access resources/actions they shouldn't (IDOR, missing checks) | Server-side authorization per object; least privilege; deny by default |
| A02 | **Cryptographic Failures** | Sensitive data exposed — weak crypto, plaintext storage, no TLS | Proper crypto, TLS everywhere, encrypt at rest, [[Secrets Management]] |
| A03 | **Injection** | Untrusted input executed as code/SQL (see [[SQL Injection]]) | Parameterized queries, ORMs, allowlists, validate input |
| A04 | **Insecure Design** | Flaws in the *design* (missing threat modeling, no rate limits) | [[Threat Modeling]], secure design patterns, abuse prevention |
| A05 | **Security Misconfiguration** | Default creds, verbose errors, unpatched, permissive headers | Hardened config, least privilege, security headers, patching |
| A06 | **Vulnerable Components** | Outdated/known-vulnerable libraries | Dependency scanning/updating, software bill of materials |
| A07 | **Identification & AuthN Failures** | Weak/brute-forceable login, session theft (see [[Sessions]]) | Strong [[Password Hashing]], MFA, rate limiting, secure sessions |
| A08 | **Software & Data Integrity** | Untrusted code/deserialization, CI/CD tampering | Sign artifacts, verify dependencies, secure build pipeline |
| A09 | **Security Logging & Monitoring** | No logs → can't detect/respond | Audit logging, monitoring, alerting |
| A10 | **SSRF** | Server fetches attacker-controlled URLs into internal resources | Allowlists, block private IPs, disable redirects (see [[SSRF]]) |

### The cross-cutting defenses that cover most of the list

- **Never trust input** — validate, allowlist, escape, parameterize.
- **Authorize server-side** for every resource access — don't rely on the client.
- **Least privilege** for users, services, and secrets.
- **Encrypt + hash correctly** — TLS, at-rest, [[Password Hashing]].
- **Harden config** — no default creds, minimal surface, security headers.
- **Keep components patched** and scan dependencies.
- **Log and monitor** so you can see and respond.
- **Threat model** at design time (A04) instead of reacting.

## Code Example

Addressing several Top Ten items in one handler — input validation (A03), server-side authorization (A01), parameterized queries (A03), and error handling that doesn't leak (A05):

```python
# GET /profile/<username>
def get_profile(username):
    # A01: authorize server-side — you may view only your own profile
    if session.user.username != username:
        return forbidden()          # deny by default, don't trust the path arg alone

    # A03: parameterized query — no string concatenation into SQL
    row = db.execute(
        "SELECT username, email FROM users WHERE username = ?", (username,)
    ).fetchone()
    if row is None:
        return not_found()          # generic 404, don't reveal via difference

    # A05: don't return raw exception details/stack traces to the client
    return {"username": row["username"], "email": row["email"]}
```

## Architecture Example

```mermaid
flowchart TD
    Req[Request] --> WAF[WAF + rate limiting<br/>A05/A04]
    WAF --> VAL[Input validation / allowlists<br/>A03]
    VAL --> AUTH[AuthN/AuthZ server-side<br/>A01/A07]
    AUTH --> SQL[Parameterized queries<br/>A03]
    SQL --> DB[(DB least-privilege role)]
    AUTH --> LOG[Audit logging + monitoring<br/>A09]
    Dep[Third-party deps] --> SCAN[Dependency scanning<br/>A06]
```

Each Top Ten category maps to a specific layer; together they are **defense in depth** against the most-wanted list.

## Tradeoffs

- **Advantage:** a prioritized, shared checklist; drives the right mindset; backed by real-world breach data; forces design-time thinking.
- **Disadvantage:** it's a **floor, not a ceiling** — being "Top Ten clean" doesn't mean secure (it's 10 categories, not exhaustive); categories change between editions; teams can treat it as a box-ticking exercise and skip the deeper defense-in-depth.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | It's a checklist, not software. |
| Complexity | Low | Awareness + mapping to your app. |
| Performance | None | Guidance only. |
| Scalability | High | Applies at any scale. |
| Reliability | Medium | Only as good as the enforcement/tests. |
| Security | Medium-High | Strong foundation but not sufficient alone. |
| Operational burden | Low-Medium | Testing, scanning, reviews. |
| Dev experience | Medium | Adds review requirements. |

## Common Mistakes

- Treating the Top Ten as a **complete security program** — it's awareness, not a guarantee.
- **Box-ticking** — checking "we validated input" without actually testing each category.
- Ignoring **A09 (logging/monitoring)** — you can't respond to attacks you can't see.
- Focusing only on **backend** while forgetting client-side, config, and dependencies.
- **Not re-running** reviews when categories change or when you add features.
- Skipping **[[Threat Modeling]]** (A04) — the Top Ten mitigates known risks, but threat modeling finds *your* unknown ones.

## When To Use

- As the **baseline security review** for any web application before launch.
- As the **common vocabulary** in security reviews, audits, and incident retrospectives.
- During **code review and design** — map new features to the categories.

## When NOT To Use

- As a **substitute** for threat modeling, penetration testing, or deep per-vulnerability analysis.
- For non-web systems (embedded, desktop-only) where other frameworks apply.
- When you need exhaustive coverage — the Top Ten is a starting list, not exhaustive.

## Related Concepts

- [[XSS]]
- [[CSRF]]
- [[SQL Injection]]
- [[SSRF]]
- [[Security Fundamentals]]
- [[Threat Modeling]]
- [[Security]]

## Case Study

**A chat app scored against the Top Ten.** Reviewers found: **A01** — a message endpoint returned any channel's messages if you guessed the ID (missing membership check); **A07** — login had no rate limit, enabling brute force; **A10** — the "share preview" feature fetched user-supplied URLs server-side, enabling SSRF to internal metadata; **A09** — no audit log of admin actions. Fixing these mapped exactly to the list: server-side membership authorization (A01), rate limiting + MFA (A07), URL allowlist + block private IPs (A10), and audit logging (A09). The lesson: the Top Ten gives a fast, high-value triage, but each fix must be **validated with tests** and combined with threat modeling for coverage beyond the list.

## Quiz

<details>
<summary>1. Why is the OWASP Top Ten a "risk-based awareness list" rather than an exhaustive vulnerability list?</summary>

It ranks the categories of web-app failures that cause the most real-world damage, to prioritize where teams should focus — it's a starting baseline for security thinking, not a complete or exhaustive security program.
</details>

<details>
<summary>2. Which Top Ten category is "a server-side authorization check is missing so you can read other users' messages," and what's the fix?</summary>

A01 — Broken Access Control. Fix: enforce server-side authorization per object/resource, deny by default, least privilege.
</details>

<details>
<summary>3. Which cross-cutting defense addresses A03 (injection)?</summary>

Never trust untrusted input: parameterized queries/ORMs (for SQL), allowlists/escaping (for XSS/commands), and validate all input server-side.
</details>

<details>
<summary>4. Why is A09 (logging & monitoring) in the list even though it's not a direct injection?</summary>

Without logging and monitoring you cannot detect or respond to any attack, so every other mitigation is blind. It's a detection/response foundation.
</details>

<details>
<summary>5. What is the single most important mindset the Top Ten teaches, beyond the specific items?</summary>

Never trust untrusted input, and rely on defense in depth — no single control is sufficient; validate, authorize, encrypt, harden, monitor, and threat-model at design time.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A new teammate proposes "we can clear the OWASP Top Ten review by adding a WAF in front of everything and marking the checklist done." You know the Top Ten is awareness, not a guarantee. Argue, with at least two concrete scenarios the WAF would miss (because they're *application-logic* or *design* issues, not signature-detectable), why this approach fails, and describe what a real "we're not broken" review must include beyond the checklist.
>
> <details><summary>Reference approach</summary>
> A WAF detects signature/pattern-based attacks but misses **application-logic flaws** the Top Ten itself flags: (1) **A01 Broken Access Control (IDOR)** — a user requests another user's message by ID; this is a missing server-side membership check, not a signature — a WAF sees two identical-looking valid requests. (2) **A04 Insecure Design** — a business rule like "any user can delete any message in a group" is a design flaw, invisible to a pattern-matching WAF. (3) **A07** — a WAF may not stop a slow distributed credential-stuffing campaign if rates look normal. A real review must include: server-side authorization tests per object, threat modeling of the specific design, dependency/component scanning, configuration hardening review, and validated tests (not just a checklist), plus logging/monitoring so you can actually detect the WAF's misses. The WAF is one layer of defense in depth, not the whole program.
> </details>

---
> [!info] Next
> [[XSS]] · Back to [[Software Architecture Roadmap]]
