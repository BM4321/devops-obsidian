---
title: "Security References"
type: reference
related:
  - "[[Security Fundamentals]]"
  - "[[Authentication]]"
  - "[[OAuth 2.0]]"
tags:
  - reference
  - security
---

# Security References

> [!abstract] What this covers
> The authoritative sources for application security: the OWASP risk lists and cheat sheets, plus the standards that define modern authentication and authorization (OAuth 2.0, OpenID Connect, and JWT). Consult these when hardening a system or implementing auth.

## Core References

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| OWASP Top Ten | https://owasp.org/Top10/ | The canonical list of the most critical web application security risks. The starting point for any security review — consult it to know what to look for and prioritize. |
| OWASP Cheat Sheets | https://cheatsheetseries.owasp.org/ | Concise, actionable guidance for specific security topics (auth, injection, CSRF, etc.). The practical companion to the Top Ten — open the relevant sheet when implementing a feature. |
| OAuth 2.0 (RFC 6749) | https://datatracker.ietf.org/doc/html/rfc6749 | The authorization framework standard: grant types, tokens, and flows. The foundation of modern delegated authorization. Consult before designing any auth flow. |
| OpenID Connect Core | https://openid.net/specs/openid-connect-core-1_0.html | The identity layer on top of OAuth 2.0 that adds authentication and ID tokens. Essential for understanding how "log in with Google/GitHub" works. |
| OAuth 2.0 for Native Apps (RFC 8252) | https://datatracker.ietf.org/doc/html/rfc8252 | Best practices for OAuth in native/mobile apps — the loopback redirect and PKCE. Directly relevant to the Flutter client in the Matrix stage. |
| JSON Web Token (RFC 7519) | https://datatracker.ietf.org/doc/html/rfc7519 | The JWT standard: structure, claims, and signing. Consult when implementing or debugging token-based sessions. |

## Supplementary

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| OWASP API Security Top Ten | https://owasp.org/API-Security/ | The API-specific risk list. Consult when reviewing the security of the REST/WebSocket APIs built in this vault. |
| PKCE (RFC 7636) | https://datatracker.ietf.org/doc/html/rfc7636 | Proof Key for Code Exchange — the mitigation for authorization code interception. Read alongside RFC 8252 for native apps. |

## When to Consult

- **Reviewing a system's risks:** OWASP Top Ten.
- **Implementing a specific control:** OWASP Cheat Sheets.
- **Designing login/authorization:** RFC 6749 + OpenID Connect.
- **Building a mobile client that logs in:** RFC 8252 + RFC 7636.
- **Debugging a token:** RFC 7519.

## Related

- [[Security Fundamentals]] · [[Authentication]] · [[OAuth 2.0]]
