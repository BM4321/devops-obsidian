---
title: "TLS"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[TCP]]"
  - "[[HTTP]]"
related:
  - "[[HTTPS]]"
  - "[[Firewalls]]"
  - "[[Load Balancer]]"
  - "[[Security Fundamentals]]"
tags:
  - concept
  - networking
  - security
  - protocol
---

# TLS

## Definition
**Transport Layer Security (TLS)** encrypts and authenticates a communication channel between two endpoints. It runs on top of a reliable transport (normally **TCP**) and below application protocols (**HTTP → HTTPS**, but also IMAPS, FTPS, WebSockets-over-TLS/wss). It provides **confidentiality** (encryption), **integrity** (tamper detection), and **authenticity** (proving who you're talking to via certificates).

## Why It Exists

The raw internet is a **postcard factory**: anything you send can be read by any router, ISP, or snooper on the path, and it can be modified in transit. For decades HTTP, email, and other protocols were plaintext — anyone on a shared Wi-Fi or a hostile router could read passwords, hijack sessions, or inject content.

TLS solves three distinct problems at once:
1. **Confidentiality** — only the intended peer can read it (encryption).
2. **Integrity** — if anyone tampers, the receiver detects it (MAC).
3. **Authenticity** — you know you're talking to the real server, not an impersonator (certificates / PKI).

These are non-negotiable for the modern web: without TLS there is no HTTPS, no secure sessions, no e-commerce.

## Mental Model
TLS is a **meeting where the two parties first verify identity and agree on a secret, then communicate in a private language nobody else understands.**

- **Handshake phase** (before any useful data): they exchange identity documents (certificates), prove the documents are genuine (public-key crypto), and agree on a shared *session key* (perfect forward secrecy) plus *cipher suite* (algorithm choices). This costs one or two round-trips.
- **Record phase** (the actual data): every record is encrypted and MAC'd with the session key — fast symmetric crypto — so the bulk of the conversation is cheap.

The genius is using **slow public-key crypto only once** (handshake) to set up **fast symmetric crypto** for the bulk, plus a *MAC* for integrity.

## How It Works

### TLS 1.2 handshake (the classic)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP established already
    C->>S: ClientHello (TLS version, cipher suites, random)
    S-->>C: ServerHello (chosen cipher, random), Certificate chain, ServerKeyExchange, ServerHelloDone
    C->>S: ClientKeyExchange (pre-master secret encrypted), ChangeCipherSpec, Finished
    S-->>C: ChangeCipherSpec, Finished
    Note over C,S: Records now encrypted with session keys
```

Steps in words:
1. **ClientHello** — "I support these TLS versions and cipher suites; here's a random number."
2. **ServerHello** — the server picks a cipher suite, sends its **certificate chain** and public key, and a **ServerHelloDone**.
3. **Client verifies** the certificate chain against a **trusted CA** (root store) and checks the domain (CN/SAN) matches the hostname.
4. **Client** generates a *pre-master secret*, encrypts it with the server's **public key**, sends it back.
5. **Both sides derive** the same symmetric session keys from the pre-master secret + both randoms.
6. **ChangeCipherSpec + Finished** — both confirm they can decrypt; now data flows encrypted.

### Perfect Forward Secrecy (PFS) & the key exchange

- With classic RSA key exchange, if the server's **long-term private key** is ever leaked, past traffic can be decrypted retroactively.
- **Perfect forward secrecy** uses **ephemeral key exchange (ECDHE/DHE)**: each session generates a *temporary* key pair, so a leaked long-term key cannot decrypt old sessions. ECDHE (Elliptic Curve Diffie-Hellman Ephemeral) is the standard today.
- With ECDHE the client and server **don't encrypt a pre-master secret**; instead they each contribute a public value to derive a shared secret via DH, so even a passive wiretap can't recover it without both ephemeral secrets.

### TLS 1.3 (modern, faster)

- **Reduced handshake to 1 RTT** (0-RTT optional): the client sends its key-share (DH public) in the *first* flight, so session keys exist after a single RTT.
- Only forward-secret key exchanges (ECDHE), no legacy RSA key exchange.
- Removes dangerous options (renegotiation, older hashes, CBC modes).
- Uses AEAD ciphers (AES-GCM / ChaCha20-Poly1305) — authenticated encryption handles both confidentiality and integrity.

```mermaid
sequenceDiagram
    participant C
    participant S
    C->>S: ClientHello (key_share, supported ciphers)
    S-->>C: ServerHello (key_share), encrypted Finished
    Note over C,S: Session keys established in 1 RTT
    C->>S: Finished (encrypted) + Application Data
```

### Certificates & the chain of trust

- A **certificate** is a public key + identity (domain) signed by a **Certificate Authority (CA)**.
- The server sends a **chain**: leaf → intermediate → root CA. The client has a **trust store** of root CAs and verifies each signature up to a trusted root.
- The **subject name / SAN** must match the hostname (this is what stops someone presenting someone else's cert).
- **TLS pinning / ACME (Let's Encrypt)** manage issuance.

## Code Example

```bash
# Inspect a server's certificate chain and handshake
openssl s_client -connect example.com:443 -servername example.com -showcerts
# Pretty-print the cert
openssl s_client -connect example.com:443 </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Test with curl -v and watch the TLS handshake lines
curl -v https://example.com 2>&1 | grep -E "TLS|SSL|subject|ALPN"
```

```python
import ssl, socket
ctx = ssl.create_default_context()          # trusts the system root CAs
with socket.create_connection(("example.com", 443)) as raw:
    with ctx.wrap_socket(raw, server_hostname="example.com") as tls:
        print(tls.version())                # TLSv1.3
        print(tls.cipher())                # chosen cipher suite
        cert = tls.getpeercert()
        print(cert["subjectAltName"])      # verify hostname match
```

## Architecture Example

Where TLS lives in a deployment:

```mermaid
flowchart LR
    C[Client] -->|HTTPS / wss| P[Reverse proxy / LB]
    P -->|mTLS or plaintext internal| W[App servers]
```

Often the **reverse proxy / load balancer / CDN terminates TLS** so the app servers don't each need to manage certs or do the CPU-heavy handshake; inside a trusted network internal traffic may be plaintext (or mTLS for defense-in-depth).

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Security | Excellent (modern) | Auth + confidentiality + integrity |
| Latency | 1–2 RTT | 1.3 = 1 RTT; 0-RTT available |
| CPU | Slight | Handshake is public-key; bulk is fast AEAD |
| Operations | Real | Cert lifecycle, expiry, renewal |
| Compatibility | Mostly solved | Old clients force older suites |

## Common Mistakes
- **Not enabling TLS at all** or leaving it off internal services.
- **Using outdated protocols** (TLS 1.0/1.1, weak ciphers) that get pwned.
- **Ignoring certificate expiry** — a classic production outage.
- **Terminating TLS and sending plaintext over an untrusted hop** (e.g., proxy to server over public net).
- **Certificate/hostname mismatch** — browser still warns.

## When To Use
- Every user-facing request (HTTPS), every credential, every session.
- Any traffic crossing an untrusted network boundary.
- WebSockets (wss), mail (IMAPS), etc.

## When NOT To Use
- TLS only makes sense where confidentiality/integrity matters; on a closed, trusted private network plaintext may be fine, but TLS is still cheap and better practice.
- Avoid when you need a very early packet and can't afford a handshake — that's where QUIC/TLS 1.3 0-RTT step in.

## Related Concepts
- [[HTTPS]] — HTTP over TLS.
- [[TCP]] — the transport TLS typically runs on.
- [[Reverse Proxy]] — the typical TLS terminator.
- [[HTTP]] — the protocol being protected.
- [[Security Fundamentals]] — broader cryptography.

## Case Study
- **Let's Encrypt + ACME** automated HTTPS issuance so nearly all traffic is now encrypted, shifting default posture to TLS.
- **HTTP/2 + TLS** requires TLS 1.2+; modern browsers won't do HTTP/2 without TLS.
- **mTLS in microservices** — mutual TLS where the client also presents a cert, used for service-to-service auth.
- The 2021 ~25% IPv6/TLS stats aside, the big lesson: TLS moved from optional to *mandatory*. Every architecture should assume a TLS terminator exists and that all external edges are encrypted.

## Explain It Yourself
> Without looking at the note, explain: "What does the TLS handshake accomplish, and why does it use asymmetric crypto to set up symmetric crypto?" Then explain perfect forward secrecy and why it matters.

## Common Wrong Mental Models
- **Wrong:** "TLS encrypts the whole connection with the server's public key."
  **Correct:** TLS uses asymmetric crypto only to *authenticate* and to *exchange a session key*; the actual data is encrypted with a fast **symmetric** key established during the handshake.
- **Wrong:** "A valid certificate means the site is trustworthy."
  **Correct:** A certificate proves the server *is who it claims to be* (identity/authenticity), not that the content is safe. It's about encryption and identity, not content trust.
- **Wrong:** "TLS and HTTPS are the same thing."
  **Correct:** HTTPS is HTTP *over* TLS. TLS is the general encryption layer; HTTPS is its application to HTTP.
- **Wrong:** "TLS 1.2 and 1.3 are basically the same."
  **Correct:** TLS 1.3 is faster (1-RTT handshake, 0-RTT for repeat) and more secure (forces forward secrecy, AEAD ciphers, removes weak options).

## Scenarios

### Scenario 1: "The browser says the certificate is invalid"
**Situation:** A user gets a certificate warning.

**Reasoning:** The certificate chain isn't trusted — expired cert, wrong hostname (CN/SAN mismatch), self-signed, or an untrusted CA.

**What you'd do:** Check the cert's validity dates, hostname, and issuer. For a real site, use a trusted CA (Let's Encrypt). For internal services, install the CA in the client's trust store. See [[Certificates]].

### Scenario 2: "I need to encrypt traffic between two internal services"
**Situation:** Service-to-service communication should be encrypted.

**Reasoning:** Options: terminate TLS at a proxy, or use **mTLS** (mutual TLS) where both sides present certs — the standard for service-to-service auth.

**What you'd do:** For internal, consider mTLS or a service mesh; at minimum, encrypt the transport. Don't assume the internal network is trusted.

### Scenario 3: "Why is my HTTPS handshake slow on first load?"
**Situation:** First connection is slow, subsequent are fast.

**Reasoning:** The TLS handshake costs 1 RTT (TLS 1.3) or 2 RTTs (1.2) on top of TCP's handshake. Session resumption (session tickets) skips the full handshake on repeat connections.

**What you'd do:** Enable session resumption; use HTTP/2 (which multiplexes over one TLS connection). This is why connection reuse matters.

## Progressive Exercises
1. **Beginner:** Use `curl -v https://example.com` and observe the TLS handshake (ClientHello, ServerHello, certificate).
2. **Intermediate:** Inspect a site's certificate with `openssl s_client -connect example.com:443` — identify issuer, validity, and cipher suite.
3. **Advanced:** Set up a self-signed cert and a local HTTPS server; observe the browser warning and how to trust it.
4. **Engineering:** Design the TLS strategy for a service: where to terminate TLS (edge proxy vs app), how to handle internal service-to-service encryption, and how to manage cert rotation.

## Reasoning Quiz
<details>
<summary>1. Why does TLS use asymmetric crypto only for the handshake, not for the data?</summary>
Asymmetric crypto is slow. TLS uses it to authenticate and exchange a symmetric session key, then encrypts the bulk data with fast symmetric crypto. This is the standard hybrid approach.
</details>

<details>
<summary>2. What does a certificate actually prove, and what doesn't it prove?</summary>
It proves the server's identity (that it holds the private key matching the cert, issued by a trusted CA for that hostname). It does NOT prove the content is safe or trustworthy.
</details>

<details>
<summary>3. Why does perfect forward secrecy matter?</summary>
With PFS (ephemeral ECDHE keys), each session's keys are unique and discarded. If the server's long-term private key leaks later, previously captured sessions can't be decrypted.
</details>

<details>
<summary>4. Why is the first HTTPS connection slower than subsequent ones?</summary>
The handshake costs RTTs (1 for TLS 1.3, 2 for 1.2) on top of TCP. Session resumption skips the full handshake on repeat connections, making them faster.
</details>

## Quiz
<details>
<summary>1. What does the TLS handshake accomplish before any data is sent?</summary>
It authenticates the server (certificate chain), agrees on a cipher suite, and establishes shared symmetric session keys with perfect forward secrecy. Then data flows encrypted and integrity-protected.
</details>

<details>
<summary>2. What is perfect forward secrecy, and why does it matter?</summary>
PFS uses ephemeral (per-session) key exchange (ECDHE), so even if a server's long-term private key leaks later, previously captured sessions can't be decrypted because each session's ephemeral keys are gone.
</details>

<details>
<summary>3. How does TLS 1.3 improve over 1.2?</summary>
It does the handshake in 1 RTT (or 0-RTT for repeat) by moving key-share into the ClientHello, it forces forward-secret key exchange, uses AEAD ciphers, and removes weak legacy options — both faster and more secure.
</details>

---
> [!info] Next
> [[HTTP]] · Back to [[Software Architecture Roadmap]]
