---
title: "DNS"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Internet Architecture]]"
  - "[[IP Addresses]]"
related:
  - "[[HTTP]]"
  - "[[HTTPS]]"
  - "[[CDN]]"
tags:
  - concept
  - networking
---

# DNS

## Definition
The **Domain Name System (DNS)** is the Internet's distributed phonebook: it maps human-readable hostnames (`example.com`) to machine addresses (IPs), and more, via a **hierarchical, delegated, caching** namespace. It is not a single server but a worldwide tree of servers that cooperate, with no single point of failure.

## Why It Exists

Humans remember names, machines remember numbers. But a simple phonebook table doesn't work at Internet scale because:
1. **Scale** — billions of names, changing constantly.
2. **Decentralization** — no single organization owns every name; each domain is owned by its registrant and DNS must respect that authority.
3. **Latency** — every lookup must be fast; answers must be cached.

So DNS is designed as a **distributed, hierarchical, delegated, and heavily cached** system: it uses a tree of domain labels, delegates each sub-tree to whoever owns it, and lets intermediate resolvers cache answers for a **TTL**.

## Mental Model

DNS is like a **phone book that is never stored in one place**. Instead:
- There is a single top-level "index" (the **root servers**) that knows who answers for `.com`, `.org`, etc.
- `.com` knows who answers for `example.com`.
- `example.com` (the **authoritative** server) knows `example.com → 93.184.216.34`.

A resolver is like a receptionist: you hand it "example.com," and it either already has it in a **sticky note** (cache) or it makes the tree walk: root → `.com` → `example.com`, asks for the answer, and then **writes it on a sticky note with an expiry (TTL)** so the next call is instant.

## How It Works

### The resolution tree

```mermaid
flowchart TD
    R[Recursive resolver<br/>(you / ISP / 8.8.8.8)] --> ROOT["Root servers<br/>(13 logical, ~a.root-servers.net)"]
    ROOT -->|"where is .com?"| R
    R -->|"who is TLD .com"| COM["TLD servers<br/>(.com)"]
    COM -->|"ask example.com's NS"| R
    R -->|"who is example.com?"| AUTH["Authoritative<br/>example.com"]
    AUTH -->|"93.184.216.34 A record"| R
    R -->|answer| CLIENT[You]
```

### Step by step

1. **You** call the OS resolver (or your browser's), asking "what's the IP of `www.example.com`?"
2. It checks **local cache** (TTL may still be valid). If found, done.
3. Otherwise it sends a **UDP query** to a configured **recursive resolver** (usually your ISP's, or a public one like `8.8.8.8` / `1.1.1.1`).
4. The recursive resolver (if it doesn't have it cached) performs the **tree walk**:
   - Queries a **root server** for `www.example.com` → gets a referral to the `.com` TLD servers.
   - Queries a **TLD server** for `.com` → gets the **authoritative nameservers** for `example.com` (the NS records).
   - Queries the **authoritative server** for `www.example.com` → gets the **A/AAAA record**.
5. Resolver returns the answer to you and **caches** it for the record's **TTL**.

### Important record types

| Type | Purpose |
|------|---------|
| A | Hostname → IPv4 |
| AAAA | Hostname → IPv6 |
| CNAME | Alias → another name (e.g. `www` → `example.com`) |
| NS | Nameservers authoritative for a domain |
| MX | Mail server for the domain |
| TXT | Arbitrary text (SPF, DKIM, verification) |
| SOA | Start of authority, zone metadata |

### Caching & TTL

- Every record carries a **TTL (time-to-live)**, the max seconds any resolver may cache it.
- Shorter TTL = changes propagate faster but more queries; longer TTL = fewer queries but stale answers after a change.
- When you "update DNS," you edit records on the **authoritative** server; caches across the internet pick up the change only after their TTLs expire.

## Code Example

```bash
# Resolve an A record
dig example.com A

# Show the full resolution tree (root -> TLD -> authoritative)
dig +trace example.com A

# Show TTL of a record
dig +noall +answer example.com A

# Query a specific server directly
dig @8.8.8.8 example.com A

# nslookup / host are simpler alternatives
nslookup example.com
host example.com
```

```python
import socket
# resolve and print addresses
print(socket.gethostbyname_ex('example.com'))
# getaddrinfo returns full address info
socket.getaddrinfo('example.com', 443, proto=socket.IPPROTO_TCP)
```

## Architecture Example

Where DNS sits in front of everything:

```mermaid
sequenceDiagram
    participant You
    participant R as Recursive resolver
    participant Root
    participant COM as .com TLD
    participant AUTH as example.com NS
    participant S as Web server
    You->>R: "www.example.com?"
    R->>Root: "www.example.com?"
    Root-->>R: "ask .com"
    R->>COM: "www.example.com?"
    COM-->>R: "ask ns1.example.com"
    R->>AUTH: "www.example.com?"
    AUTH-->>R: "93.184.216.34 (TTL 3600)"
    R-->>You: "93.184.216.34"
    You->>S: HTTP (uses that IP)
```

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Availability | High | Distributed + cached; survives many failures |
| Speed | Fast | Caching and UDP make lookups cheap |
| Consistency | Eventual | TTL-based propagation; changes lag |
| Security | Weak by default | Cleartext UDP, spoofable; DNSSEC/DNS-over-HTTPS mitigate |
| Op burden | Low | You manage records; resolvers are someone else's |

## Common Mistakes

- **Changing DNS and expecting instant global effect** — everyone must wait for TTLs.
- **Using A records instead of CNAME where CNAME is correct** (e.g., hosting behind a provider).
- **TTL too long for frequent changes** — flip-flop configs propagate slowly.
- **Not realizing DNS is the first thing checked on any network issue.**
- **Ignoring DNS as an attack surface** — DNS rebinding, typosquatting, cache poisoning.

## When To Use

- Name-to-address resolution for any host, from a single service to a CDN (CNAME to edge).
- Load distribution via multiple A records (round-robin), though L4/L7 balancing is more robust.

## When NOT To Use

- DNS is not a substitute for a real load balancer; clients and caches disrupt even distribution.
- Do not rely on DNS for security or identity — use TLS.

## Related Concepts

- [[Internet Architecture]]
- [[IP Addresses]]
- [[HTTP]] / [[HTTPS]]
- [[CDN]] — CDNs are reached via CNAMEs pointing to their edge.
- [[Reverse Proxy]] — often the first server a resolved address hits.

## Case Study

Cloudflare famously runs authoritative DNS as a global anycast service: your query to Cloudflare's authoritative NS is answered by a server near you. DNS resolution of a popular site may be served from cache by the recursive resolver in under 1ms, which is why "DNS propagation" is the classic source of "why isn't my change live yet?" — the answer is almost always TTL. Knowing TTL is the difference between "flip DNS and wait" and "drop TTL to 30 seconds, flip, then raise it back."

## Quiz

<details>
<summary>1. In what order does a recursive resolver reach out when it has no cache for a brand-new domain?</summary>
Root → TLD (.com/.net…) → authoritative for the specific domain → answer record.
</details>

<details>
<summary>2. Why does "change the IP and it still resolves the old one" happen right after you edit your DNS?</summary>
Because intermediate resolvers still hold the old answer in cache until its TTL expires. Lowering the TTL before the change shortens the window.
</details>

<details>
<summary>3. Name two reasons DNS is designed as a distributed, delegated tree rather than one central table.</summary>
Scale (central table can't handle millions of changing names) and decentralization (each domain owner must control their own records).
</details>

---
> [!info] Next
> [[TCP]] · Back to [[Software Architecture Roadmap]]
