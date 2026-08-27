---
title: "SSRF"
type: concept
stage: "10 - Security"
difficulty: advanced
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[HTTP]]"
related:
  - "[[Threat Modeling]]"
  - "[[OWASP Top Ten]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - ssrf
---

# SSRF (Server-Side Request Forgery)

> [!abstract] One-line summary
> SSRF lets an attacker make **your server** fetch an attacker-chosen URL — turning your trusted, network-connected server into a proxy to internal services, cloud metadata, and localhost; the defense is allowlisting, blocking private/internal ranges, and not trusting user-supplied URLs to reach internal resources.

## Definition

**Server-Side Request Forgery (SSRF)** is a vulnerability where an attacker controls a **URL that your server fetches**, and the server makes that request with its own (privileged) network position and credentials. Because the request originates *from inside your network*, it can reach:
- **Internal services** (databases, admin panels) not exposed to the internet.
- **Cloud metadata endpoints** (e.g., `http://169.254.169.254/latest/meta-data/`) that can hand out cloud credentials.
- **localhost / itself**, hitting admin or debug endpoints.
- **File:// and other schemes** to read local files.

It's the A10 in the [[OWASP Top Ten]] and is especially dangerous in cloud environments where the metadata service is one fetch away from IAM credentials.

## Why It Exists

Many legitimate features need the *server* to fetch a URL: webhooks, link/image previews, PDF generators, URL shorteners, SSO metadata, "fetch this remote resource" APIs. The pain before SSRF defense: developers naively did `fetch(userProvidedUrl)` and the server happily fetched *anything* — including their own internal metadata. Attackers realized the server's outbound request was a **privileged proxy**: they could scan internal IPs, read cloud credentials, hit internal admin panels, and read local files — all while looking like legitimate server traffic (often bypassing the WAF that only guards inbound). The threat-modeling lesson (see [[Threat Modeling]]): **a trust boundary exists between "the internet" and "your internal network," and SSRF crosses it on your server's behalf.**

## Mental Model

Your server is a **trusted courier with keys to the building**. Legitimate features ask it to "go pick up this package at an address (URL)." But if an attacker can supply the *address*, the courier will happily walk into the **restricted back rooms** (internal services, the safe where cloud credentials are stored at `169.254.169.254`) — because the courier is allowed in there and trusts the address. SSRF is **abusing a trusted insider to fetch from places outsiders could never reach**. The fix: tell the courier *which addresses are legitimate* (allowlist) and explicitly forbid the back rooms (block private/internal/metadata ranges) and forbid it from being redirected there.

## How It Works

```mermaid
sequenceDiagram
    participant Attacker
    participant App[Chat server / preview feature]
    participant Meta[Cloud metadata 169.254.169.254]
    participant Internal[Internal admin panel]
    Attacker->>App: POST /preview { url: "http://169.254.169.254/latest/meta-data/iam/..." }
    App->>Meta: server fetches internal metadata (it has privileges)
    Meta-->>App: returns IAM credentials
    App-->>Attacker: attacker reads the credentials in the preview response
```

### Common variants

- **Cloud metadata** — `http://169.254.169.254/...` returns the VM's IAM credentials (in AWS/GCP/Azure).
- **Internal scan** — iterate `http://10.0.0.1`, `10.0.0.2`, ... to map internal services.
- **Localhost** — `http://127.0.0.1:6379` (Redis), `http://127.0.0.1:8080` (admin UI).
- **Redirect** — a user-supplied URL that redirects to an internal address (defeats naive allowlists).
- **Other schemes** — `file:///etc/passwd`, `gopher://` (SMTP/Redis abuse).

## Code Example

Mitigations in a server-side URL fetcher — allowlist scheme+host, block private/internal ranges, and **resolve + re-check after redirects**:

```python
import ipaddress
import socket

ALLOWED_SCHEMES = {"https"}
PRIVATE_NETS = [ipaddress.ip_network(n) for n in
    ["127.0.0.0/8", "10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16",
     "169.254.0.0/16", "100.64.0.0/10", "::1/128", "fc00::/7"]]

def is_safe_url(url: str) -> bool:
    parsed = urlparse(url)
    if parsed.scheme not in ALLOWED_SCHEMES:
        return False                      # only https
    try:
        # Resolve the host — an allowlist on the hostname is NOT enough;
        # DNS can point a "safe" name at an internal IP.
        for info in socket.getaddrinfo(parsed.hostname, None):
            ip = ipaddress.ip_address(info[4][0])
            if any(ip in net for net in PRIVATE_NETS):
                return False              # never fetch internal/private/metadata IPs
    except Exception:
        return False
    return True

# After every redirect, re-run is_safe_url — redirects can jump to internal targets.
```

## Architecture Example

```mermaid
flowchart LR
    User -->|url| API[Preview / webhook service]
    API -->|allowlist scheme + host| URL[Outbound fetch]
    URL -->|recheck after redirect| BLOCK{Private / internal / metadata?}
    BLOCK -->|no| Target[(Legitimate public target)]
    BLOCK -->|yes| Reject[Reject request]
    API -->|no user URLs to internal| Internal[(Internal services)]
```

The principle: **user-supplied URLs should never reach internal resources.** Enforce at the fetch boundary with allowlists + private-range blocking + redirect re-checks, and prefer not to accept arbitrary user URLs at all where you can (e.g., require a signed/approved target).

## Tradeoffs

- **Advantage:** blocking SSRF is cheap and high-value; prevents cloud-credential theft and internal-network pwnage.
- **Disadvantage:** allowlists can break legitimate use (public hosts whose DNS resolves to CDN/cloud ranges), redirects and DNS rebinding make enforcement tricky, and it adds latency (DNS resolution checks).

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Allowlist + IP-range checks. |
| Complexity | Medium | DNS rebinding, redirects, proxy edge cases. |
| Performance | Medium | Extra DNS resolution + re-checks. |
| Scalability | High | Stateless validation. |
| Reliability | Medium | Allowlist false-negatives can break features. |
| Security | High | Essential in cloud. |
| Operational burden | Medium | Maintain allowlists, handle cloud IP churn. |
| Dev experience | Medium | More validation to get right. |

## Common Mistakes

- Only checking the **hostname against an allowlist** (DNS can resolve to a private IP — must resolve and check the actual IP).
- **Allowing redirects without re-checking** the final target.
- Allowing **schemes** beyond `https` (e.g., `file:`, `gopher:`).
- Forgetting **IPv6**, **decimal/alternate IP encodings**, and **DNS rebinding**.
- Blocking `127.0.0.1` but not `169.254.169.254` (cloud metadata) or the private ranges.
- Making **user-supplied URLs** a feature at all when a safer alternative (e.g., a fixed/signed resource reference) exists.
- Relying on the **WAF** (inbound) to stop an outbound server-side fetch.

## When To Use

- **Always** when your server fetches any URL influenced by user input: previews, webhooks, PDF/report generation, URL shorteners, SSO metadata import.

## When NOT To Use

- Don't accept **arbitrary user URLs for server-side fetch** at all when you can avoid it — prefer a constrained reference (e.g., an ID the server maps to a known location, or signed URLs).
- Don't block SSRF with a **WAF/inbound filter alone** — the outbound request is on the server, not the client.

## Related Concepts

- [[Threat Modeling]]
- [[OWASP Top Ten]]
- [[Security Fundamentals]]
- [[Security]]

## Case Study

**Capital One / SSRF-class cloud-metadata theft (pattern).** In several documented cloud incidents, an attacker who found an SSRF in a public-facing service pointed the server's fetch at the **cloud metadata service** (`169.254.169.254/latest/meta-data/iam/security-credentials/...`). Because the request came from *inside* the cloud VPC, the metadata service returned the **IAM role's temporary credentials**, which the attacker used to read S3 buckets and other data. The SSRF turned one web-app bug into cloud-wide data theft. The definitive fix is to make it impossible for the server to reach metadata/internal ranges from user-supplied URLs (block the ranges at the fetch layer and/or at the network/IMDSv2 level), and to avoid letting user input drive outbound fetches at all where possible.

## Quiz

<details>
<summary>1. What is SSRF, and why does the server's network position make it dangerous?</summary>

SSRF is when an attacker controls a URL the server fetches. The server's outbound request originates from inside the trusted network with its own privileges, so it can reach internal services and cloud metadata that are inaccessible from the internet.
</details>

<details>
<summary>2. What is the cloud metadata service, and why is it a prime SSRF target?</summary>

`169.254.169.254` is a link-local endpoint that returns the VM's IAM/temporary cloud credentials. An SSRF that reaches it hands the attacker the cloud role's credentials.
</details>

<details>
<summary>3. Why is checking only the hostname against an allowlist insufficient?</summary>

An allowed hostname's DNS can resolve to a private/internal IP, or an allowed URL can **redirect** to an internal target. You must resolve the actual IP and re-check after every redirect, blocking private/internal/metadata ranges.
</details>

<details>
<summary>4. Name three things SSRF can reach from inside a network.</summary>

Internal services/admin panels (10.x, localhost), cloud metadata (169.254.169.254) for IAM credentials, and local files via non-HTTP schemes (file://).
</details>

<details>
<summary>5. What is the most robust design-level mitigation for SSRF?</summary>

Don't let user input drive server-side fetches at all — use constrained references (IDs/signed URLs the server maps to known locations). When a fetch is unavoidable, enforce scheme+IP allowlists, block private/internal ranges, re-check after redirects, and reject non-https schemes.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app adds a feature: users paste any URL, and the server fetches it to render a preview (title, image, description). You must allow this but prevent SSRF. The challenge: many public websites use CDNs/cloud IP ranges that overlap your "blocked" private ranges, and users will paste URLs that redirect. Design the SSRF-safe fetcher: what exactly do you validate (scheme? hostname? resolved IP? final IP after redirects?), how do you handle CDN/cloud ranges that legitimately overlap blocked ranges, and what do you do about DNS rebinding? What residual risks remain and how do you accept or mitigate them?
>
> <details><summary>Reference approach</summary>
> Validate in layers: (1) **Scheme** — only `https`; reject others. (2) **Resolve** the hostname and block any IP in private/link-local/metadata/loopback ranges (IPv4 and IPv6); require all resolved addresses to be public. (3) **Fetch with redirects disabled**, or re-run the full IP check after *each* hop (redirects can jump internal) — cap the number of hops. (4) **DNS rebinding**: resolve and check immediately before connecting, and pin the IP you connect to (don't re-resolve after validation, or use a single socket connect to the checked IP) so the host can't swap DNS mid-request. CDN overlap: allow known public CDN IP ranges via an allowlist *of ranges*, but never allow the metadata/private/link-local ranges; if a legitimate target is blocked, that's an acceptable false-negative (better safe). Residual risks: (a) an allowlisted CDN range *could* theoretically host a malicious internal service — mitigate by only fetching from a **dedicated, isolated egress** (separate network namespace/subnet with no route to internal services/metadata) as a second line; (b) preview content can still be malicious (XSS) — treat fetched content as untrusted data and never inject it as HTML without the [[XSS]] defenses (fetch as text, render sanitized). Accept that you cannot perfectly know the internet; combine allowlists + IP-range blocking + isolated egress + treating fetched content as untrusted.
> </details>

---
> [!info] Next
> [[Abuse Prevention]] · Back to [[Software Architecture Roadmap]]
