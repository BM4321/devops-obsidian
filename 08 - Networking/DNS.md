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

## Explain It Yourself
> Without looking at the note, explain: "How does a recursive resolver turn `www.example.com` into an IP address, walking the delegation tree?" Then explain what TTL is and why it causes 'DNS propagation' delays.

## Common Wrong Mental Models
- **Wrong:** "DNS is a single central database."
  **Correct:** DNS is a *distributed, delegated tree* — root → TLD → authoritative. Each domain owner controls their own records; no single table exists.
- **Wrong:** "Changing a DNS record takes effect instantly everywhere."
  **Correct:** Intermediate resolvers cache answers until the **TTL** expires. Lowering TTL *before* a change shortens the propagation window.
- **Wrong:** "DNS is just for humans; it's not important operationally."
  **Correct:** DNS is the first thing checked on any network issue, a load-distribution mechanism, and an attack surface (cache poisoning, rebinding, typosquatting).
- **Wrong:** "DNS can be used for load balancing or security."
  **Correct:** DNS round-robin is disrupted by caching and isn't a real load balancer; DNS is not identity/security — use TLS.

## Scenarios

### Scenario 1: "I changed the IP but the site still resolves the old one"
**Situation:** You updated an A record; clients still hit the old IP.

**Reasoning:** Resolvers cache the old answer until its TTL expires. The change isn't "propagating" — it's waiting out caches.

**What you'd do:** Before the change, lower the TTL (e.g., to 30s), wait for it to take effect, make the change, then raise TTL back. This is the standard "fast DNS flip" technique.

### Scenario 2: "The site is down but ping to the IP works"
**Situation:** `ping <ip>` works but the domain doesn't resolve.

**Reasoning:** The problem is at the DNS layer, not the server. Check whether the name resolves at all (`dig`/`nslookup`), whether the authoritative server is up, and whether a record is missing.

**What you'd do:**
```bash
dig example.com            # query the resolver
dig @8.8.8.8 example.com   # bypass local resolver
dig example.com @<authoritative-ns>   # query authoritative directly
```
This isolates whether the issue is local cache, the resolver, or the authoritative server.

### Scenario 3: "I want to point my domain at a CDN"
**Situation:** You want a CDN to serve your site.

**Reasoning:** Use a **CNAME** pointing your hostname to the CDN's edge hostname (e.g., `www.example.com CNAME example.cdn.net`). The CDN's anycast DNS answers with a nearby edge IP.

**What you'd do:** Create the CNAME record; the CDN handles the rest. This is how CDNs ([[CDN]]) are reached.

## Progressive Exercises
1. **Beginner:** Use `dig example.com` and identify the answer, TTL, and which resolver answered.
2. **Intermediate:** Trace the full delegation: `dig +trace example.com` and observe root → TLD → authoritative.
3. **Advanced:** Set up a local DNS record (or use a test domain) and observe how lowering TTL changes propagation timing.
4. **Engineering:** Design a DNS strategy for a service that needs to fail over between two IPs with minimal downtime — including TTL management.

## Reasoning Quiz
<details>
<summary>1. Why does lowering TTL before a DNS change help, and what's the risk of a very low TTL?</summary>
Lowering TTL makes caches expire sooner, so the new record propagates faster. Risk: a very low TTL means more queries hit authoritative servers (more load) and less caching benefit.
</details>

<details>
<summary>2. A domain resolves on your laptop but not on a colleague's. What's the likely cause?</summary>
Different resolvers/caches with different TTL states. One resolver may have cached the old answer while the other got the new one. Wait for TTL or query the authoritative server directly to confirm the true record.
</details>

<details>
<summary>3. Why is DNS a distributed tree rather than one central table?</summary>
Scale (a central table can't handle millions of changing names) and decentralization (each domain owner must control their own records). Delegation distributes both load and authority.
</details>

<details>
<summary>4. Why shouldn't you rely on DNS round-robin as your load balancer?</summary>
Clients and intermediate caches disrupt even distribution — a client may cache one IP and hammer it. Real load balancers (L4/L7) distribute per-connection with health checks.
</details>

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
