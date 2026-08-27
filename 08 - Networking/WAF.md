---
title: "WAF"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Firewalls]]"
  - "[[HTTP]]"
related:
  - "[[Abuse Prevention]]"
  - "[[OWASP Top Ten]]"
tags:
  - concept
---

# Web Application Firewall (WAF)

## Definition
A security layer that sits in front of a web application and inspects HTTP traffic — filtering malicious requests such as SQL injection, XSS, and bot traffic before they reach the app.

## Why It Exists
Application code can't always catch every attack vector. A WAF provides a layer of defense outside the app, blocking known attack patterns centrally — often as a managed service (Cloudflare, AWS WAF) that also absorbs DDoS.

## Mental Model
A bouncer at the door who checks IDs and weapons *before* guests enter the building, rather than relying on the hosts inside to fend off troublemakers. It's defense in depth — the app is still responsible, but the WAF catches the obvious threats first.

## How It Works
- **Signature-based:** matches requests against known attack patterns (SQLi, XSS payloads).
- **Anomaly-based:** flags behavior deviating from normal.
- **Rate limiting:** blocks floods (see [[Rate Limiting]]).
- Sits in front (often at the CDN/edge or via Nginx), inspecting `GET/POST`, headers, body.

## Common Mistakes
- Treating the WAF as a substitute for secure app code (defense in depth, not the only layer).
- Blocking legitimate traffic with overly aggressive rules.
- Not updating rules, so new attacks pass.

## When To Use
- Public-facing apps, especially behind a CDN/proxy.
- As a first-line defense to buy time while app fixes roll out.

## When NOT To Use
- As the *only* security control — always fix the app too.

## Related Concepts
[[Firewalls]] · [[Abuse Prevention]] · [[OWASP Top Ten]] · [[Security Fundamentals]]

## Quiz
<details>
<summary>Why shouldn't a WAF replace secure application code?</summary>
WAFs catch known/general patterns but can't understand your app's specific logic or all novel attacks. The app must validate and sanitize input itself; the WAF is an additional layer, not the whole defense.
</details>

---
> [!info] Next
> [[Firewalls]] · Back to [[Software Architecture Roadmap]]
