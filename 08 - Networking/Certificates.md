---
title: "Certificates"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[TLS]]"
  - "[[HTTPS]]"
related:
  - "[[LAB — Add HTTPS]]"
tags:
  - concept
---

# Certificates (TLS/SSL)

## Definition
Digital documents that bind a public key to an identity (a domain name), enabling authenticated, encrypted connections. Issued by Certificate Authorities (CAs).

## Why It Exists
Encryption alone doesn't stop a man-in-the-middle who could present their own key. A certificate lets a client verify it's really talking to the expected server, signed by a trusted CA.

## How It Works
- **Certificate:** contains the server's public key + domain + CA signature.
- **Chain of trust:** the CA's own cert (root) signs the server cert; browsers trust roots.
- **Validation:** the client checks the cert's signature, validity dates, and that the hostname matches.
- Issued/automated via **Let's Encrypt** (free, automated).

```bash
# Issue a cert with certbot (Nginx)
sudo certbot --nginx -d example.com
```

## Common Mistakes
- Using self-signed certs (browsers warn).
- Cert expiry (not automating renewal).
- Mismatched hostname → TLS errors.

## When To Use
Every public HTTPS endpoint. Automate renewal with certbot.

## Related Concepts
[[TLS]] · [[HTTPS]] · [[LAB — Add HTTPS]] · [[Reverse Proxy]]

## Quiz
<details>
<summary>What problem does a certificate solve that TLS encryption alone doesn't?</summary>
Authentication of the server. Encryption hides content, but without a certificate the client can't verify who it's talking to — a MITM could present their own key. The cert binds the key to a verified domain.
</details>

---
> [!info] Next
> [[TLS]] · Back to [[Software Architecture Roadmap]]
