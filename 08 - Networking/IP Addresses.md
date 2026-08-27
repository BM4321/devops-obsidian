---
title: "IP Addresses"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Internet Architecture]]"
related:
  - "[[DNS]]"
  - "[[TCP]]"
  - "[[NAT]]"
  - "[[CDN]]"
tags:
  - concept
  - networking
---

# IP Addresses

## Definition
An **IP address** is a globally routable identifier for a network interface, used by the **network layer (IP)** to deliver packets across internetworks. **IPv4** is a 32-bit address (e.g. `203.0.113.10`); **IPv6** is 128-bit (e.g. `2001:db8::1`). Addresses are hierarchical: they encode a **network portion** and a **host portion**, so routers can aggregate and route by prefix rather than by individual host.

## Why It Exists

To deliver a packet, the network needs an identifier that (a) is consistent across many heterogeneous networks, (b) is hierarchical so routing can scale, and (c) lets the packet be forwarded hop-by-hop. A flat, global "MAC-like" identifier would force every router to know every host — impossible at Internet scale.

IP solves this by **hierarchy and aggregation**:

- Addresses carry a *network prefix* that can be summarized. A router at a transit point only needs to know "send anything with prefix `93.184.0.0/16` toward this peer," not "send `93.184.216.34` to this specific link."
- **IPv4** gives ~4.3 billion addresses — too few for the planet, which is why **NAT** and then **IPv6** exist. IPv6's 128 bits (~340 undecillion) restore the original ideal of "one globally routable address per device."

## Mental Model

An IP address is like the **street + number** on a house, where the street name is the *network* and the house number is the *host*. The **subnet mask** tells you which part of the street name belongs to your street and which part is your house. To send a letter within your street, the postal worker just walks; to send it to another street, the letter goes to the town post office (the **gateway/router**), which forwards it toward that street.

**CIDR notation** is just "street name + how much of the name is the street": `192.168.1.0/24` means the first 24 bits identify the network, leaving 8 bits for ~254 usable hosts.

## How It Works

### IPv4 structure
- 32 bits, written in dotted-decimal: 4 octets, `a.b.c.d`.
- Two logical parts, split by a **subnet mask**:
  - **Network bits** (left of the mask) — identifies the subnet.
  - **Host bits** (right of the mask) — identifies the host within the subnet.
- `192.168.1.0/24` → mask `255.255.255.0` (24 one-bits) → 254 usable hosts (`192.168.1.1`–`192.168.1.254`). `.0` is the network address, `.255` is the broadcast address.

### IPv6 structure

- 128 bits, written in **8 groups of 4 hex digits** with `::` collapsing consecutive zeros.
  - `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
  - shorthand: `2001:db8:85a3::8a2e:370:7334`
- Every interface has multiple addresses (link-local `fe80::/10`, global unicast, etc.) and often a **unique local** `fc00::/7`.
- No broadcast; multicast and **solicited-node multicast** for ND (neighbor discovery) instead of ARP.
- No NAT required in principle — every device can be globally addressable.

### Private vs public addresses

RFC 1918 reserves **private IPv4** ranges that are never routed on the public internet:

| RFC 1918 range | CIDR | Common use |
|----------------|------|-----------|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | Large internal nets / cloud VPCs |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | Medium internal nets |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | Home/SMB LANs, Docker |

These are **not unique globally** and are translated by **NAT** at the edge. Public IPs are registered and globally routable.

IPv6 equivalents: `fc00::/7` (ULA — unique local), `fe80::/10` (link-local).

### Routing basics

- **Longest-prefix match:** a router has a routing table of (prefix, next hop). For each packet it picks the **most specific** matching prefix. If a table has `0.0.0.0/0` (default) and `10.0.0.0/8`, a packet to `10.1.2.3` matches the `/8`, not the default.
- **Route summarization:** advertising `10.0.0.0/8` in one line replaces hundreds of individual subnets, shrinking tables.
- Routers are **layer 3**; they strip frames (data link) and forward by IP. Your device uses its **default gateway** for anything not on its own subnet.

### How a host decides

```mermaid
flowchart TD
    A[Outgoing packet] --> B{Same subnet as<br/>destination?}
    B -- Yes --> C[ARP: find dest MAC,<br/>send directly]
    B -- No --> D[Send to default gateway<br/>router MAC]
    D --> E[Router looks up longest<br/>prefix, forwards to next hop]
```

## Example

- Home network: `192.168.1.0/24`. Your phone gets `192.168.1.24` (private). The home router's WAN side has a **public IP** (e.g. `203.0.113.5`) and NAT maps your private address to that public one so you can reach the internet.
- A cloud VPC: `10.0.0.0/16` split into subnets `10.0.0.0/24` (web) and `10.0.1.0/24` (db), each with its own routing rules.

## Code Example

```bash
# Show local interfaces and addresses (macOS)
ifconfig
# Addresses + netmasks
ipconfig getifaddr en0          # IPv4
# Linux
ip addr show
ip route                         # show routing table

# Look up the address of a name
dig +short example.com A
host example.com

# Find which interface handles a subnet (route to a host)
route -n get 10.0.0.5
```

```python
import socket
# Resolve a hostname to an IP
print(socket.gethostbyname('example.com'))
# IPv6 too
print(socket.getaddrinfo('example.com', 443, socket.AF_INET6))
```

## Architecture Example

```mermaid
flowchart LR
    subgraph Public
        P[Public IP 203.0.113.5]
    end
    subgraph LAN 192.168.1.0/24
        GW[Router/gateway<br/>192.168.1.1]
        A[Host .10]
        B[Host .11]
    end
    P --- GW
    GW --- A
    GW --- B
```

- LAN hosts use private RFC-1918 addresses.
- The router translates them to the public IP via **NAT**.
- Each subnet has a default gateway; routing tables, not broadcast, move packets between subnets.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| IPv4 space | Exhausted | ~4.3B addresses, globally exhausted → NAT reliance |
| NAT complexity | High | Breaks end-to-end addressing; needs port-forwarding, STUN |
| IPv6 adoption | Slow | Dual-stack complexity, no NAT, old equipment |
| Aggregation | Excellent | CIDR lets routers summarize huge blocks |
| Mobility | Poor | Addresses bind to location; mobile IP/v6 solves poorly |

## Common Mistakes

- **Confusing private/public** — putting private IPs in a public doc, or vice versa.
- **Miscomputing usable hosts** — `/24` gives 254 usable hosts, not 256 (network + broadcast).
- **Using the wrong gateway** — a host on one subnet can't reach another unless it routes via the gateway.
- **Static-IP everyone** — DHCP exists to avoid duplicate-address conflicts.
- **Assuming IPv4 public reachability** — behind NAT, a device is not directly reachable unless port-forwarded.

## When To Use

- Any time you need to refer to a device/network, choose public vs private based on reachability needs.
- Subnets to isolate traffic domains in VPCs and LANs.

## When NOT To Use

- Don't hand-address an IPv4 subnet if you can use DHCP/cloud-managed addressing.
- Don't put your address in a proxy/HTTP request when you only need a hostname (use DNS).

## Related Concepts

- [[Internet Architecture]] — the routing model this addressing supports.
- [[DNS]] — maps hostnames to addresses.
- [[NAT]] — why private addresses stay usable.
- [[TCP]] · [[UDP]] — the transport that carries these addresses.
- [[CDN]] · [[Reverse Proxy]] — address-based edge/load-balancing.

## Case Study

When the COVID-era traffic spiked, cloud providers ran out of IPv4 addresses and many new cloud instances came **dual-stack** (IPv4 + IPv6) or IPv6-only with NAT64. Because **IPv4 exhaustion is real**, architects must plan around IPv6 or aggressive NAT usage. Meanwhile, Docker's default bridge uses `172.17.0.0/16`, and Kubernetes services use virtual cluster-IP CIDRs — all examples of private addressing + routing inside a host. Understanding IP addressing and longest-prefix matching is what lets you reason about a VPC, a Docker network, and a VPN subnet correctly.

## Quiz

<details>
<summary>1. How many usable hosts in a `192.168.10.0/24` subnet?</summary>
254. The 256 addresses total, minus the network address (`.0`) and broadcast (`.255`).
</details>

<details>
<summary>2. You have `10.0.0.0/8` split into `10.0.0.0/24` and `10.0.1.0/24`. Is `10.0.0.9` on the same subnet as `10.0.1.9`?</summary>
No. `/24` means 24 fixed bits; the third octet differs (0 vs 1), so they're different subnets. They can only talk through a router.
</details>

<details>
<summary>3. Why can't a private IP like `192.168.1.10` be routed on the public internet?</summary>
Because it's in RFC 1918 space, reserved for private use and not globally routable; public routers drop it. It must be NAT'd to a public address.
</details>

---
> [!info] Next
> [[DNS]] · Back to [[Software Architecture Roadmap]]
