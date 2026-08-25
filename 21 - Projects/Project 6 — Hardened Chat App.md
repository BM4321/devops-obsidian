---
title: "Project 6 — Hardened Chat App"
type: project
stage: "10 - Security"
status: not-started
prerequisites:
  - "[[Security]]"
  - "[[Project 5 — Chat Application]]"
related:
  - "[[Project Index]]"
tags:
  - project
---

# PROJECT 6 — Hardened Chat App

> [!abstract] Outcome
> Harden the chat app against real attacks and add end-to-end encryption. Proves you understand the Security stage and can defend a system, not just build it.

## Requirements
Take the Project 5 chat app and make it genuinely secure: TLS end-to-end, secure secrets handling, abuse protection, audit logging, and E2EE for direct messages.

## Feature List
- [ ] TLS end-to-end (in transit) — see [[HTTPS]]
- [ ] All secrets in a manager with rotation — see [[Secrets Management]]
- [ ] Abuse protection: rate limits, quotas, CAPTCHA on signup — see [[Abuse Prevention]], [[Rate Limiting]]
- [ ] Audit logging of sensitive actions
- [ ] **E2EE for direct messages** — see [[Encryption]], [[Matrix E2EE]]
- [ ] Threat model documented — see [[Threat Modeling]]

## Architecture
Add security as cross-cutting concerns across the existing modular monolith, plus an E2EE layer in the client-server protocol.

## Implementation Tasks
- [ ] Run the [[Security Review Checklist]]
- [ ] Harden the auth flow (rate limit, lockout, hashing)
- [ ] Add E2EE key exchange + per-message encryption
- [ ] Add audit log storage
- [ ] Set up secret rotation

## Testing Requirements
- [ ] Security scans (SAST/DAST) — see [[Security Testing]]
- [ ] Attack simulation (SQLi, XSS attempts rejected)
- [ ] Verify server can't read E2EE message plaintext

## Security Requirements
- [ ] Defense in depth, least privilege
- [ ] No secrets in code
- [ ] TLS everywhere

## Final Assessment
Run the [[Security Review Checklist]] against the hardened app and pass it. Demonstrate the server cannot decrypt E2EE messages.

---
> [!info] Related
> [[Project 6 — Production Deployment]] · [[Project Index]]
