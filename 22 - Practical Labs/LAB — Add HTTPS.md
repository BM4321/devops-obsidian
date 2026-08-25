---
title: "LAB — Add HTTPS"
type: lab
stage: "6 - DevOps"
difficulty: medium
status: pending
prerequisites:
  - "[[HTTPS]]"
  - "[[Nginx]]"
  - "[[TLS]]"
  - "[[DNS]]"
related:
  - "[[HTTPS]]"
  - "[[TLS]]"
  - "[[Nginx]]"
  - "[[Certificates]]"
tags:
  - lab
  - devops
  - https
  - security
---

# LAB — Add HTTPS

> [!abstract] Objective
> Put HTTPS on a deployed app: obtain a certificate, configure Nginx to terminate TLS, redirect HTTP to HTTPS, and verify the handshake. You'll understand certificates, Let's Encrypt, and TLS termination — not just run a wizard.

## Prerequisites
- [[HTTPS]] — what it protects and how.
- [[TLS]] — the handshake and certificates.
- [[Nginx]] — the TLS terminator.
- [[DNS]] — the domain you need for a valid cert.

## Goal
Build: a domain-served app with a valid Let's Encrypt certificate, automatic renewal, and HTTP→HTTPS redirect.

## Requirements
- [ ] A domain name pointing at your server (A record).
- [ ] A valid certificate from Let's Encrypt.
- [ ] Nginx terminates TLS and serves HTTPS.
- [ ] HTTP requests redirect to HTTPS.
- [ ] Automatic certificate renewal.
- [ ] The handshake verifies with no warnings.

## Step-by-Step

### Step 1: Point DNS at your server
Add an A record for `myapp.example.com` → your VPS IP. Wait for it to propagate:
```bash
dig +short myapp.example.com
```

### Step 2: Install certbot
```bash
sudo apt update && sudo apt install -y certbot python3-certbot-nginx
```

### Step 3: Obtain a certificate
```bash
sudo certbot --nginx -d myapp.example.com
```
Certbot obtains the cert and rewrites your Nginx config to serve HTTPS.

### Step 4: Verify the Nginx config
```nginx
server {
    listen 443 ssl;
    server_name myapp.example.com;

    ssl_certificate     /etc/letsencrypt/live/myapp.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/myapp.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name myapp.example.com;
    return 301 https://$host$request_uri;   # redirect HTTP -> HTTPS
}
```

### Step 5: Test renewal
```bash
sudo certbot renew --dry-run
```

### Step 6: Verify the handshake
```bash
curl -v https://myapp.example.com/
openssl s_client -connect myapp.example.com:443 -servername myapp.example.com
```

## Deliverables
- A valid certificate and HTTPS-enabled Nginx config.
- HTTP→HTTPS redirect.
- Working automatic renewal.
- A short note on what TLS protects and what it doesn't.

## Verification
- [ ] `curl https://myapp.example.com/` returns the app with no cert warning.
- [ ] `curl http://myapp.example.com/` redirects (301) to HTTPS.
- [ ] `certbot renew --dry-run` succeeds.
- [ ] `openssl s_client` shows a valid chain and the right domain.
- [ ] The cert is not expired.

## Stretch Goals
- Enforce TLS 1.2+ and disable weak ciphers.
- Add HSTS headers.
- Add a wildcard cert for subdomains.

## Common Pitfalls
- No DNS record — certbot can't validate the domain.
- Not forwarding `X-Forwarded-Proto` — the app thinks it's on HTTP.
- Forgetting to reload Nginx after config changes.
- Letting the cert expire — no renewal cron.
- Serving mixed content (HTTPS page loading HTTP assets).

## Reflection Questions
- What does TLS encrypt, and what stays visible?
- Why does the app need `X-Forwarded-Proto`?
- What happens when a certificate expires?

---
> [!info] Related
> [[LAB — Deploy to a VPS]] · [[LAB — Trace a Request End to End]] · [[HTTPS]]
