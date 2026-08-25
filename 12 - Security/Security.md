---
title: "Security — Stage Index"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[HTTP]]"
  - "[[Backend Architecture]]"
  - "[[SQL]]"
related:
  - "[[Software Architecture Roadmap]]"
  - "[[API Security]]"
  - "[[Sessions]]"
  - "[[Encryption]]"
  - "[[Matrix E2EE]]"
tags:
  - index
  - stage
  - security
---

# Security — Stage 10

> [!abstract] Stage Goal
> Make systems attackers hate. By the end you can threat-model a system, defend the network and storage boundary, authenticate and authorize users without leaking credentials, store secrets safely, hash passwords correctly, and explain the top web vulnerabilities and their defenses at a senior level.

Part of [[Software Architecture Roadmap]] · **Prerequisite: STAGE 2 (Networking) + 3 (Backend).**

---

## Goal

Security is not a feature you bolt on; it is a property of the whole system — the mindset you apply to every request, every dependency, every line of SQL, every stored secret, every key. This stage turns "the paranoid developer" into a repeatable practice: threat modeling before you build, least privilege everywhere, defense in depth at every layer, and correct choices for authN/Z, hashing, secrets, encryption, and web-app abuse.

## Learning Objectives

By the end of this stage you can:

1. Think with a **security mindset**: model threats ([[Threat Modeling]], STRIDE), define your attack surface, and apply **defense in depth** and **least privilege**.
2. Explain **CIA** (confidentiality, integrity, availability) and which countermeasures protect which property.
3. Implement authentication with **sessions** and **tokens**, and know the tradeoffs of each.
4. Deeply understand **OAuth 2.0** flows (authorization code + PKCE, client credentials), scopes, and tokens.
5. Layer **OpenID Connect** identity on top of OAuth and explain **JWT** structure, signing, and its real weaknesses.
6. Hash passwords with **bcrypt/Argon2**, salt, and an appropriate work factor — never store plaintext or a fast hash.
7. Keep **secrets** out of code, use env vars and secret managers, rotate them, and grant least privilege.
8. Explain **symmetric vs asymmetric encryption**, **TLS**, **at-rest vs in-transit**, key management, and **E2EE**.
9. Enumerate and defend against the **OWASP Top Ten** and specifically **XSS, CSRF, SQLi, SSRF**.
10. Defend the boundary with **rate limiting**, CAPTCHA, WAF, quotas, and abuse prevention.

## Notes Index

| # | Note | Core question it answers |
|---|------|--------------------------|
| 1 | [[Security Fundamentals]] | What is the security mindset and the CIA triad? |
| 2 | [[Threat Modeling]] | How do I find threats systematically before they find me? |
| 3 | [[OAuth 2.0]] | How do third-party apps get delegated access without my password? |
| 4 | [[OpenID Connect]] | How do I do identity and SSO on top of OAuth? |
| 5 | [[Sessions]] | Server-held state vs stateless tokens for "who is logged in?" |
| 6 | [[JWT]] | Signed, stateless tokens — when they shine and where they bleed. |
| 7 | [[Password Hashing]] | Storing passwords so a breach does not leak them. |
| 8 | [[Secrets Management]] | Keys, tokens, DB passwords — where they live and how they rotate. |
| 9 | [[Encryption]] | Symmetric/async, TLS, at-rest/in-transit, and E2EE. |
| 10 | [[OWASP Top Ten]] | The ten most dangerous web-app risks and how to fix them. |
| 11 | [[XSS]] | Running attacker JavaScript in your origin. |
| 12 | [[CSRF]] | Riding a victim's browser on an authenticated request. |
| 13 | [[SQL Injection]] | Taming untrusted input that becomes a query. |
| 14 | [[SSRF]] | Your server making requests to places it should not. |
| 15 | [[Abuse Prevention]] | Bots, credential stuffing, rate limits, CAPTCHA, WAF, quotas. |

```mermaid
flowchart LR
    subgraph Mindset
        F[Security Fundamentals]
        T[Threat Modeling]
    end
    subgraph Identity
        O[OAuth 2.0]
        OC[OpenID Connect]
        S[Sessions]
        J[JWT]
    end
    subgraph Data
        P[Password Hashing]
        K[Secrets Management]
        E[Encryption]
    end
    subgraph WebDefense
        OW[OWASP Top Ten]
        X[XSS]
        C[CSRF]
        Q[SQL Injection]
        R[SSRF]
        A[Abuse Prevention]
    end
    F --> T --> O --> OC
    T --> S
    OC --> J
    S --> P --> K
    O --> E
    F --> OW --> X
    OW --> C
    OW --> Q
    OW --> R
    OW --> A
```

## Lab

- **[[LAB — Implement Authentication]]** — build full auth for the chat app:
  - user registration + login with **bcrypt/Argon2** password hashing
  - **session** login + logout with cookie and secure storage
  - **OAuth 2.0 authorization-code + PKCE** login
  - **OIDC** to get an ID token and user profile
  - **JWT** access tokens with scopes
  - rate limiting on the auth endpoints, secrets via env vars
  - parameterized SQL throughout, output encoding on the client.

## Project

- **[[Project 6 — Hardened Chat App]]** — productionize security across the whole chat app:
  - TLS end to end, all secrets in a manager with rotation
  - abuse protection (rate limits, quotas, CAPTCHA on signup)
  - audit logging of sensitive actions
  - **E2EE** (see [[Matrix E2EE]]) for direct messages — key exchange, no server-readable plaintext
  - a written **threat model** and **security review** of the OWASP Top Ten.

## Final Assessment

You must **write a security review + threat model for the chat app** and implement the fixes. A reviewer (or your future self) should be able to read it and confirm:

Pass checklist:

- [ ] Threat model uses STRIDE and covers the app's attack surface.
- [ ] Passwords hashed with a slow KDF (Argon2/bcrypt) and salted; no plaintext anywhere.
- [ ] AuthN/Z with least privilege; tokens/scopes restrict what an actor can do.
- [ ] No secrets in code, config, or repo — all via env/secret manager.
- [ ] TLS in transit; at-rest encryption chosen appropriately; E2EE for DMs.
- [ ] Every OWASP category is addressed: no SQLi, output encoded, CSRF protected, SSRF mitigated, etc.
- [ ] Boundary defended: rate limits, quotas, abuse controls on signup/auth.
- [ ] Session/token strategy chosen deliberately with reasons.

---

> [!info] Continue
> Next stage: [[DevOps]] (STAGE 11) — deploy and operate this hardened system. Deeper real-time/E2EE depth: [[Matrix E2EE]] (STAGE 19).

## Related Concepts
[[Software Architecture Roadmap]] · [[HTTP]] · [[API Security]] · [[Backend Architecture]] · [[TLS]] · [[Rate Limiting]] · [[Matrix E2EE]]
