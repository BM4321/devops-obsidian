---
title: "HTTPS"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[TLS]]"
related:
  - "[[Reverse Proxy]]"
  - "[[Load Balancer]]"
  - "[[CDN]]"
  - "[[DNS]]"
tags:
  - concept
  - networking
  - security
  - protocol
---

# HTTPS

## Definition
**HTTPS** is **HTTP over TLS** — the plaintext HTTP protocol carried inside an encrypted, authenticated TLS session on port **443**. It adds confidentiality, integrity, and server authentication to every HTTP request, so that what travels between client and server is a TLS-protected tunnel with HTTP inside.

## Why It Exists
Plain **HTTP is a postcard**: any router, ISP, or eavesdropper on the path can read the entire request and response — including passwords, session cookies, and private data — and can modify them. HTTPS exists because almost everything on the web is sensitive in aggregate:

- Credentials and sessions.
- Payment and personal data.
- Trust: without authentication, a man-in-the-middle could present a fake site and steal everything.

HTTPS solves this by running HTTP over the TLS layer, which provides **confidentiality**, **integrity**, and **server authentication** (see [[TLS]]). It also enables modern web features that require a secure context (HTTP/2, service workers, geolocation, camera/mic, etc.).

## Mental Model
Think of HTTP as talking in **the open** in a crowded room. HTTPS is **entering a private soundproof booth first** (the TLS handshake), where both of you verify each other's identity and agree on a secret language, then you conduct the same conversation quietly inside the booth.

The useful data (the HTTP request/response) is wrapped in the TLS **record** layer, so to an observer it's opaque bytes. Only the server hostname may leak (via **SNI** or the IP) — and even that has mitigation (ECH).

## How It Works
1. **TCP** connects to port 443.
2. **TLS handshake** runs (see [[TLS]]): certificate verification, cipher suite negotiation, key exchange.
3. Once a session is established, the **HTTP request/response** flows as encrypted records.

The entire sequence (HTTPS):

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: TCP SYN
    S-->>C: SYN-ACK
    C->>S: ACK
    C->>S: ClientHello (TLS)
    S-->>C: ServerHello + Certificate
    C-->>S: key exchange + Finished
    S-->>C: Finished
    Note over C,S: TLS session established
    C->>S: Encrypted HTTP request
    S-->>C: Encrypted HTTP response
```

The critical piece beyond HTTP is the **certificate** that proves the server is who it claims, and **SNI** that lets one server host many TLS sites on one IP.

### Certificates
- A server presents a certificate (public key + identity) **signed by a CA**, chained to a root in the client's trust store.
- The client verifies (a) the chain signatures are valid and (b) the **hostname** matches the certificate's **Subject Alternative Name (SAN)**. Mismatch → browser warning.
- **ACME/Let's Encrypt** automates issuance/rotation so HTTPS is cheap and default.

### SNI (Server Name Indication)
Since a single IP often hosts many domains, TLS 1.2+ clients send the **hostname in plaintext** in the **ClientHello** (`SNI`) so the server can pick the right certificate before the handshake completes. This is why you must pass `-servername` with `openssl s_client` when the server uses multiple certs.

### Where it's terminated
HTTPS is often **terminated** at an edge (reverse proxy/load balancer/CDN) so the app server doesn't manage certs or do handshakes:

```mermaid
flowchart LR
    C[Client] -->|HTTPS 443| P[Reverse proxy / CDN]
    P -->|internal plaintext or mTLS| W[App server]
```
The client sees a valid certificate for the public hostname; internally the proxy talks to upstreams (either plaintext on a trusted net, or TLS/mTLS for defense).

## Code Example

```bash
# HTTPS via curl — automatic
curl -v https://example.com

# Inspect the certificate used, hostname, and TLS version
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Force HTTP (insecure) to see the difference — you should NOT do this in prod
curl http://example.com
```

```python
import requests, ssl, socket
# HTTPS via requests (automatic cert verification)
r = requests.get("https://example.com")
print(r.status_code)

# Manual: verify the cert chain and hostname with ssl
ctx = ssl.create_default_context()
with socket.create_connection(("example.com", 443)) as raw:
    with ctx.wrap_socket(raw, server_hostname="example.com") as tls:
        print(tls.version(), tls.getpeercert()["subjectAltName"])
```

## Architecture Example
Full modern edge:

```mermaid
flowchart LR
    C[Client] -->|"HTTPS (port 443)"| CDN[CDN edge - terminates TLS]
    CDN -->|internal TLS/mTLS| LB[Load balancer]
    LB --> W[App server]
```
The public edge does TLS termination and caching; internal links may add mTLS for defense-in-depth.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Security | Excellent | Auth + confidentiality + integrity |
| Performance | Good | TLS 1.3 = 1 RTT; bulk is fast AEAD |
| Complexity | Added | Cert lifecycle, termination, SNI |
| Cost | Negligible | Let's Encrypt is free |
| Observability | Reduced | Can't inspect encrypted payload without termination |

## Common Mistakes
- **Leaving an endpoint on plain HTTP** (e.g., only `http://` a critical API).
- **Letting certificates expire** — the #1 HTTPS outage.
- **Hostname/cert mismatch** — using the wrong SAN.
- **Sending secrets in GET/query or headers over HTTP** — leaks via logs and history.
- **Not terminating TLS at the edge** — every app server doing it is wasteful and inconsistent.

## When To Use
- **Every** public request, every credential, every API. There is no reason to ship HTTP-only in 2024+.

## When NOT To Use
- On a fully trusted, isolated private network you *may* use HTTP, but even there HTTPS/mTLS is cheap and recommended.
- Avoid if you have a pathological need for a one-RTT handshake — then consider HTTP/3 (QUIC) or TLS 1.3 0-RTT.

## Related Concepts
- [[HTTP]] — the protocol being protected.
- [[TLS]] — the security layer.
- [[Reverse Proxy]] — typical TLS terminator.
- [[CDN]] — edge that terminates TLS close to users.
- [[Load Balancer]] — may also terminate TLS.
- [[DNS]] — needed to reach the hostname the cert covers.

## Case Study
**Let's Encrypt + ACME** turned HTTPS from an expensive, manual chore into an automated default, and now most of the web is encrypted. In an enterprise, the architecture is: CDN/reverse proxy terminates TLS at the edge, free automated certs via ACME, hostname+SNI routing, and mTLS internally. The lesson: HTTPS is the **assumed default posture**; building it in from the start avoids painful retrofits.

## Quiz
<details>
<summary>1. What exactly does HTTPS add to plain HTTP?</summary>
It wraps HTTP in TLS, adding encryption (confidentiality), integrity (no tampering), and server authentication (certificates), plus enables secure-context web features. The HTTP messages themselves are unchanged — just inside a TLS record.
</details>

<details>
<summary>2. What is SNI and why is it needed?</summary>
SNI is a hostname sent in the TLS ClientHello so the server can pick the correct certificate when one IP hosts many virtual hosts. Without it, servers can't serve multiple certs on one address.
</details>

<details>
<summary>3. Why is it common to terminate TLS at a reverse proxy instead of the app server?</summary>
It centralizes certificate management/renewal, offloads the crypto handshake CPU, enables edge caching/compression, and keeps app servers simpler — especially behind a CDN or load balancer.
</details>

---
> [!info] Next
> [[WebSockets]] · Back to [[Software Architecture Roadmap]]
