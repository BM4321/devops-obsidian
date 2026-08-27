---
title: "Firewalls"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Internet Architecture]]"
  - "[[IP Addresses]]"
  - "[[HTTP]]"
related:
  - "[[Reverse Proxy]]"
  - "[[NAT]]"
  - "[[Security Fundamentals]]"
  - "[[WAF]]"
tags:
  - concept
  - networking
  - security
---

# Firewalls

## Definition
A **firewall** is a network-security device that **sits at a network boundary** and inspects traffic, **allowing or blocking** packets according to a policy. It is the first line of defense between an untrusted network (the internet) and a trusted one (your servers/LAN). Firewalls range from **stateless packet filters** to **stateful filters** to application-aware **WAFs** and **next-gen** appliances.

## Why It Exists

Not everything on the internet should reach every port of every machine. A firewall exists to enforce a **security boundary**: "only these sources may reach these ports," blocking attackers, scanners, and malformed traffic, while letting legitimate traffic through.

Concrete reasons:
- **Reduce attack surface** — close ports/services you don't expose.
- **Enforce the principle of least exposure** — expose only what must be public.
- **Block malicious/probing traffic** — DDoS, scans, exploits.
- **Segmentation** — restrict what the parts of your network can reach.

Firewalls are **not a complete security solution** (you still need TLS, authN/Z, patching, and a WAF for app-layer attacks), but they are an essential gate that shrinks what an attacker can even touch.

## Mental Model
A firewall is a **security guard at the door of a building**, checking everyone who enters:

- **Stateless guard** — checks only the visitor's badge (source/dest IP and port) against a simple list of allowed rules, with no memory of past visitors.
- **Stateful guard** — remembers who came in ("yes, this reply is for a request that left a moment ago") and allows only replies to established conversations.
- **Application-aware (WAF)** guard — actually looks at what the visitor *says* (the request body/payload), not just their badge, and blocks suspicious wording (SQL injection, XSS).

## How It Works

### Stateless filtering
- Inspects each packet's **IP + port** (and protocol) in isolation, no memory of the connection.
- Rules like: "allow inbound TCP/443 from anywhere; allow TCP/22 only from the office IP; drop everything else."
- Simple, fast, but **cannot tell a reply from a new connection** — it can't track state, so it allows any matching rule regardless of whether a session was requested.

### Stateful filtering
- Keeps a **connection/flow table** of established sessions (like NAT's table, see [[NAT]]).
- Can distinguish "this is a **reply** to an outbound request" (allow) from "this is an **unsolicited** inbound connection" (block).
- This is why most firewalls/NAT boxes only allow **response** traffic in, not arbitrary inbound — the table is the state.

### Application-layer / WAF
- Inspects **HTTP/application payloads**, not just IP/ports.
- Detects and blocks **OWASP-style attacks**: SQLi, XSS, CSRF, path traversal, malformed bodies, DDoS at the app layer.
- Runs rules against the request content. Typically placed at the edge, often in front of a reverse proxy or as part of a CDN.

### The boundary architecture

```mermaid
flowchart LR
    I[Internet] --> FW[Firewall / Security Group]
    FW --> RP[Reverse proxy / LB]
    RP --> W[App servers]
```
- Cloud **security groups** act as stateful firewalls (only allow established + explicitly-opened ports).
- Network ACLs are **stateless** filters at the subnet level.

## Example
- AWS **security group** on an app server: allow inbound `443/tcp` and `22/tcp` (from your IP only); the DB instance's SG only allows the app SG's range on `5432/tcp` — so the DB isn't publicly reachable at all.

## Code Example

```bash
# Ubuntu ufw — simple stateful firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp        # SSH
sudo ufw allow 443/tcp       # HTTPS
sudo ufw enable

# Linux iptables (stateless rules)
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -s 203.0.113.0/24 -j ACCEPT
sudo iptables -A INPUT -j DROP
```

```python
# No direct Python — firewalls are at the OS/network layer.
# But you can check open/listening ports from the app's perspective:
import socket
for port in (22, 80, 443):
    s = socket.socket()
    s.settimeout(1)
    try:
        s.connect(("127.0.0.1", port))
        print(port, "open")
    except Exception:
        print(port, "closed/filtered")
    finally:
        s.close()
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Security | Good baseline | shrinks attack surface |
| Complexity | Low-moderate | rules can become spaghetti |
| Performance | Slight | packet inspection overhead |
| Ops | Low | once configured |
| Depth | Shallow | layer 3/4 only; needs WAF for app layer |

## Common Mistakes
- **Opening ports too wide** (`0.0.0.0/0` to 22/5432) — exposing DB/SSH publicly.
- **Forgetting default-deny** — leaving ingress open by default.
- **Rule spaghetti** — overlapping/conflicting rules are hard to reason about.
- **Trusting the firewall as the only defense** — no TLS/auth/WAF.
- **Not filtering egress** — malware/scanning can call out freely.

## When To Use
- Every network boundary: your VPS, VPC subnets, cloud security groups.
- Restrict inbound to only the services you intend to expose.
- Segment DB/cache from public.

## When NOT To Use
- Firewalls don't protect against **application-layer** attacks (SQLi, XSS) — that's a **WAF**/app concern.
- They don't fix insecure protocols or unpatched software — defense in depth, not a silver bullet.
- Don't rely on them to enforce confidentiality — that's TLS.

## Related Concepts
- [[NAT]] — shares the boundary; NAT is translation, firewall is filtering.
- [[Reverse Proxy]] — the app-layer complement (terminates TLS, filters HTTP).
- [[CDN]] — provides edge WAF/DDoS filtering.
- [[Security Fundamentals]] — the broader security model.
- [[WAF]] — application-layer filtering.

## Case Study
A public FastAPI app: the firewall allows only `80/443` inbound; SSH restricted to the admin's IP; the DB port and Redis are **not** exposed (app connects over a private network / loopback). Even if the app has a vulnerability, the firewall's defense-in-depth shrinks what an attacker can reach. When the app had a SQLi bug, the **WAF** (Cloudflare/ModSecurity) in front caught it — a reminder that firewalls alone are not enough.

## Quiz
<details>
<summary>1. What's the difference between a stateless and a stateful firewall?</summary>
A stateless firewall inspects each packet alone (IP+port) without memory, so it can't tell a reply from an unsolicited connection. A stateful firewall tracks established flows in a table, so it allows responses to initiated sessions while blocking unsolicited inbound.
</details>

<details>
<summary>2. Why does exposing the database port publicly violate good firewall practice?</summary>
The DB should never be reachable from the internet — only the app needs it, over a trusted/private network. Exposing it publicly widens the attack surface so attackers can attempt brute-force/exploits directly.
</details>

<details>
<summary>3. Why is a firewall insufficient for application security?</summary>
It inspects network/IP/port (and maybe state), not the *meaning* of the HTTP payload. SQLi, XSS, and auth bypass occur at the application layer and need a WAF and secure app code, not just a firewall.
</details>

---
> [!info] Next
> [[Backend Architecture]] · Back to [[Software Architecture Roadmap]]
