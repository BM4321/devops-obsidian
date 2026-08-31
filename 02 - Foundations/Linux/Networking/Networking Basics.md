---
title: "Networking Basics"
type: concept
stage: "1 - Engineering Foundations"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux/Fundamentals/What is Linux]]"
related:
  - "[[TCP]]"
  - "[[Firewalls]]"
  - "[[SSH]]"
  - "[[Nginx]]"
tags:
  - concept
  - linux
---

# Networking Basics

> [!abstract] One-line summary
> Networking on Linux is about **interfaces** (NICs with IPs), **sockets** (endpoints that processes bind/listen/connect on), and **connectivity diagnostics** (`ss`, `ip`, `ping`, `traceroute`) — and the kernel's TCP/IP stack is what actually moves the bytes.

## Interfaces and IP

A **network interface** is the kernel's view of a network attachment point (a physical NIC like `eth0`/`en0`, or virtual like `lo` loopback, `docker0`, `eth0@ifN` in containers). Each interface can have an **IP address**.

```bash
ip addr        # list interfaces and their IPs
ip link        # interface states (up/down)
```

**The loopback interface `lo` (127.0.0.1)** is the machine's own network — it never leaves the host. Services bound to 127.0.0.1 are only reachable locally; bound to 0.0.0.0 they're reachable on any interface. This distinction matters for security (don't expose a service to the world unintentionally).

## Sockets: The Process Network Endpoint

A **socket** is the endpoint a process uses to communicate over the network. A TCP socket is identified by **IP:port**. Two kinds of operations:

- **Listen** — a server creates a socket, binds to an IP:port, and listens for connections.
- **Connect** — a client connects to a listening socket.

```bash
ss -tlnp        # listening TCP sockets: address, port, owning process
ss -tn          # established TCP connections
ss -tunap       # TCP+UDP, all
```
`ss` (replacing the older `netstat`) is the primary tool to answer "what's listening on which port, by which process?"

## The Kernel TCP/IP Stack

When an app does `read()`/`write()` on a socket, the **kernel's networking stack** handles TCP/IP: segmenting, sequencing, ACKs, retransmission, and moving packets through interfaces. Applications just see a reliable byte stream (for TCP). This abstraction is why "the stack" is a phrase — see [[TCP]] for the protocol details.

```mermaid
flowchart LR
    APP["app (socket read/write)"] --> K["kernel TCP/IP stack"] --> NIC["network interface"] --> NET["network"]
```

## Connectivity Diagnostics

```bash
ping <host>          # ICMP echo — is the host reachable at IP level? latency?
traceroute <host>    # path of hops to a host
ip route             # routing table (which interface/next-hop for destinations)
```

**Reading the results:**
- `ping` fails → reachability/latency problem at IP level (or ICMP blocked).
- `ping` works but a service doesn't → the service isn't listening, or a firewall blocks the port (see [[Firewalls]]).
- `ss -tlnp` tells you what's actually listening.

## `/etc/hosts` vs DNS

Name resolution can come from a static file or DNS:

```bash
cat /etc/hosts       # static name→IP mappings (checked first, typically)
# 127.0.0.1   localhost
# 192.168.1.5 myserver
```
`/etc/hosts` is a local, manual override; **DNS** ([[DNS]]) is the distributed system for name resolution. Resolution order is often `files → dns` (configurable in `/etc/nsswitch.conf`). This is why you can override a hostname locally for testing.

## The Firewall Interaction

Reachability involves several layers: the **interface/IP** (is it up?), the **socket** (is a process listening?), and the **firewall** (are packets allowed?). A common troubleshooting sequence:

1. Is the service listening? → `ss -tlnp`.
2. Is it on the right address (0.0.0.0 vs 127.0.0.1)?
3. Does a firewall block it? → check `ufw`/`firewalld`/iptables (see [[Firewalls]]).
4. Is the host reachable at all? → `ping`.

## Scenario: "I can connect locally but not from another machine"

```bash
ss -tlnp | grep <port>     # is it listening, and on WHAT address?
# if bound to 127.0.0.1 → only local; bind to 0.0.0.0 to accept remote
sudo ufw status            # is the port allowed through the firewall?
ip addr                   # is the interface up with a routable IP?
```
Almost always one of: bound to loopback only, firewall blocking, or service not listening.

## Explain It Yourself
> Explain to a peer: "What is a socket, and how would you diagnose 'works locally but not from another machine'?"

## Common Wrong Mental Models
- **Wrong:** "`netstat` is the tool to use."
  **Correct:** `ss` is the modern, faster replacement. `ss -tlnp` shows listening sockets and owning processes.
- **Wrong:** "127.0.0.1 and 0.0.0.0 are the same."
  **Correct:** 127.0.0.1 = loopback (local only); 0.0.0.0 = all interfaces (reachable from outside). Binding matters for exposure.
- **Wrong:** "If ping works, the service is reachable."
  **Correct:** ping only proves IP-level reachability. The service may not be listening, or a firewall may block the port.
- **Wrong:** "DNS is the only way to resolve names."
  **Correct:** `/etc/hosts` provides local static mappings, often consulted before DNS.

## Quiz
<details>
<summary>1. What command shows what's listening on which port by which process?</summary>
`ss -tlnp` — lists listening TCP sockets with address, port, and owning process. (`-u` for UDP, `-a` for all.)
</details>

<details>
<summary>2. Why does binding to 127.0.0.1 vs 0.0.0.0 matter?</summary>
127.0.0.1 = loopback, reachable only locally. 0.0.0.0 = all interfaces, reachable from outside. Binding determines external exposure (a security concern).
</details>

<details>
<summary>3. ping works but the web service is unreachable from another machine. What do you check next?</summary>
Whether the service is listening on a reachable address (ss -tlnp) and whether a firewall blocks the port (ufw/firewalld). ping only proves IP reachability, not service or firewall state.
</details>

<details>
<summary>4. What is /etc/hosts and how does it relate to DNS?</summary>
A local static name→IP mapping file, often consulted before DNS. It lets you override hostname resolution locally for testing or hosts not in DNS.
</details>

---
> [!info] Next
> Back to [[Linux]] · continue to [[Docker]] (containers) in the DevOps stage.
