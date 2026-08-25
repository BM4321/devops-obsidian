---
title: "Security Review Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Security Review Checklist

> [!tip] When to use
> Before release and after any change. See [[Security Fundamentals]] and [[OWASP Top Ten]].

## Authentication & Authorization
- [ ] Passwords hashed (bcrypt/argon2) — see [[Password Hashing]]
- [ ] AuthN ≠ AuthZ — permissions checked at every boundary — see [[Authorization]]
- [ ] Session/token expiry and revocation handled — see [[Sessions]], [[JWT]]
- [ ] Least privilege applied

## Input & Data
- [ ] All input validated — see [[Validation]]
- [ ] SQL injection prevented (parameterized queries) — see [[SQL Injection]]
- [ ] XSS prevented — see [[XSS]]
- [ ] CSRF protected — see [[CSRF]]
- [ ] SSRF mitigated — see [[SSRF]]

## Secrets & Crypto
- [ ] No secrets in code/repo — see [[Secrets Management]]
- [ ] TLS in transit — see [[HTTPS]]
- [ ] Encryption at rest where needed — see [[Encryption]]
- [ ] Keys managed and rotatable

## Operations
- [ ] Rate limiting / abuse prevention — see [[Abuse Prevention]]
- [ ] Least-privilege users, non-root services
- [ ] Dependency vulnerabilities scanned — see [[Security Testing]]
- [ ] Backup encryption + access control

## Threat Model
- [ ] Threat model documented — see [[Threat Modeling]]
- [ ] Top threats each have a mitigation

---
> [!info] Related
> [[Security Fundamentals]] · [[OWASP Top Ten]] · [[Checklists Index]]
