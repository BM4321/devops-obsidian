---
title: "NAT"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[IP Addresses]]"
  - "[[Internet Architecture]]"
related:
  - "[[Firewalls]]"
  - "[[Reverse Proxy]]"
  - "[[Load Balancer]]"
  - "[[TCP]]"
tags:
  - concept
  - networking
---

# NAT

## Definition
**Network Address Translation (NAT)** rewrites the source (or destination) address — and typically the port — of packets as they cross a network boundary. Its most common form is **masquerading**: a home router takes many private LAN devices (`192.168.x.x`) and maps them all onto a **single public IP**, distinguishing them by **port**. It lets an entire private network share one public address and be reachable (outbound) from the internet.

## Why It Exists

Two intertwined reasons:

1. **IPv4 exhaustion.** There simply aren't enough public IPv4 addresses (4.3B) for every device. NAT lets one public IP serve an entire LAN of devices via port multiplexing — an enormous address-saving trick that bought decades of IPv4 lifetime.

2. **Security / topology hiding.** Private RFC-1918 addresses are not routable publicly, so from the outside a NAT'd network looks like a single host. This gives a natural (if not strong) boundary and means external parties can't directly address an internal device.

Note: NAT is a **workaround**, not a design ideal — it breaks the end-to-end principle (see IPv6). IPv6 largely removes the need for NAT.

## Mental Model
NAT is like an **office switchboard with one public phone line**:

- Every desk (device) has an **internal extension** (`192.168.1.10`) but the office has **one public number** (`203.0.113.5`).
- When a desk calls out, the switchboard assigns a **unique line/port** for that call and writes it in a log (the NAT table).
- Replies come back to the public line, the switchboard looks up the log, and routes the call to the right desk (extension + which call).

Because the "phone log" (NAT **state table**) tracks which internal host+port maps to which public port, outbound responses are correctly routed back.

## How It Works

### Outbound (masquerade / NAPT)
```mermaid
flowchart LR
    A[Host 192.168.1.10<br/>src :3000] --> R[NAT router<br/>192.168.1.1]
    R --> P[Public IP 203.0.113.5<br/>src :45000]
    P --> I[Internet]
```
- Internal host sends `src=192.168.1.10:3000 → dest=8.8.8.8:53`.
- Router rewrites `src` to its own public `203.0.113.5:45000`, records the mapping in its NAT table.
- Response `src=8.8.8.8:53 → dest=203.0.113.5:45000` arrives; router looks up the table → rewrites `dest` back to `192.168.1.10:3000` → delivers.
- The internal host is never publicly addressable; only outbound sessions (or configured forwards) are reachable.

### Port forwarding (inbound)
To reach an internal host from the internet you configure **port forwarding** (a static NAT mapping):

```mermaid
flowchart LR
    I[Internet → 203.0.113.5:22] --> R[NAT router]
    R -->|forwards to| S[192.168.1.20:22]
```
Only the explicitly forwarded ports are reachable; everything else is dropped.

### NAT types / behavior
- **Full-cone, restricted, symmetric** — vary in which external peers can send to you through the NAT; matters for **NAT traversal** (STUN/TURN in WebRTC, gaming).
- **Double NAT** — when a modem+router both NAT (e.g., your router behind an ISP CGN), complicating port forwarding.

## Example
- **Home Wi-Fi**: phone (192.168.1.20) and laptop (192.168.1.21) both share the home router's one public IP. Each browser tab's connections get distinct source ports, so responses route to the right device.
- **Cloud NAT gateway**: a VPC with private instances uses a NAT gateway to reach the internet for updates while staying non-public.

## Code Example

```bash
# See NAT'd public IP vs private IP
curl -s ifconfig.me          # your public IP (shared by many)
ipconfig getifaddr en0       # your private IP

# OS-level NAT tables (on a router)
# Linux: conntrack
conntrack -L | head
# macOS:
sysctl net.inet.ip.forwarding   # is IP forwarding on?
```

```python
import socket, urllib.request
# Private vs public address
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.connect(("8.8.8.8", 80))          # trick: no packets sent, just UDP connect
print("Local/private IP:", sock.getsockname()[0])
# Public IP as seen externally
print("Public IP:", urllib.request.urlopen("https://api.ipify.org").read().decode())
```

## Architecture Example
```
[ LAN 192.168.1.0/24 ] ---- [ Home router: NAT + firewall + DHCP ] ---- [ ISP: CGNAT ] ---- Internet
```
- **CGNAT** (carrier-grade NAT) when your ISP itself NATs many subscribers behind a shared public IP — which then breaks port-forwarding entirely.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Address conservation | Huge | many-to-one NAT saves IPv4 |
| Simplicity | Simple for outbound | transparent to most apps |
| Inbound reachability | Hard | needs port-forward/STUN/TURN |
| End-to-end | Broken | NAT violates end-to-end; breaks peer protocols |
| State | Stateful | NAT table = memory + rebinding |
| Performance | Slight | rewrite cost per packet |
| IPv6 | Unneeded | IPv6 doesn't need NAT |

## Common Mistakes
- **Expecting inbound connections to "just work"** through NAT — they don't without port-forwarding/traversal.
- **Port conflicts** — NAT relies on unique public-port mappings.
- **NAT timeouts breaking long idle connections** (TCP keep-alives).
- **Confusing NAT with a firewall** — NAT is address translation, not a security filter (though it has that side-effect).
- **A server behind NAT** not being reachable when you need it reachable.

## When To Use
- Home/office/cloud networks needing a single public IP while exposing many devices.
- When conserving public IPv4 addresses matters.

## When NOT To Use
- On IPv6 — it's designed for global addressing without NAT.
- When you need true inbound reachability (real servers) — use public IPs, or port-forwarding + load balancers.

## Related Concepts
- [[IP Addresses]] — private ranges NAT maps.
- [[Firewalls]] — the security complement at the boundary.
- [[Reverse Proxy]] / [[Load Balancer]] — also mediate between networks.
- [[TCP]] — connections NAT tracks.

## Case Study
A home office serves a website from a dev laptop. The laptop is behind the home router (NAT). To expose it, the architect uses a **reverse tunnel / port-forward** (or better, a cloud reverse proxy like a VPS/tunnel) because NAT makes inbound reachability fragile. This is precisely why production apps never run directly behind home NAT — they run on a VPS with a **public IP** and a reverse proxy, sidestepping NAT entirely.

## Quiz
<details>
<summary>1. How does NAT let one public IP serve hundreds of private devices?</summary>
NAT multiplexes by port: it rewrites the source port to a unique public port and logs the mapping in a NAT table, so responses route back to the right internal device. It's NAPT (port-address translation).
</details>

<details>
<summary>2. Why can't the internet reach a device behind NAT without help?</summary>
Because the device only has a private, non-routable IP. Inbound packets arrive at the public IP with no mapping unless port-forwarding (static NAT) or NAT traversal (STUN/TURN) is used.
</details>

<details>
<summary>3. Is NAT a firewall?</summary>
Not really — it's address translation. But because it drops unsolicited inbound packets (no NAT mapping), it behaves like a restrictive firewall. It's not a real security filter.
</details>

---
> [!info] Next
> [[Firewalls]] · Back to [[Software Architecture Roadmap]]
