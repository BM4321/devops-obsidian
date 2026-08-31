---
title: "Internet Architecture"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: beginner
status: learning
prerequisites:
  - "[[Foundations]]"
related:
  - "[[IP Addresses]]"
  - "[[DNS]]"
  - "[[TCP]]"
  - "[[Load Balancer]]"
  - "[[CDN]]"
tags:
  - concept
  - networking
---

# Internet Architecture

## Definition
The Internet is a **network of networks** — a global mesh of independently owned networks (ASes) that agree to interconnect and route packets to one another. Software sees it through a set of layered protocols; the most useful mental frame is the OSI/TCP/IP layered model.

## Why It Exists

Before the Internet, you had isolated networks: a university LAN, a corporate network, a phone network. If you wanted to reach another network, you needed a dedicated, pre-built path — like dialing a specific number to a specific switch. This did not scale.

The insight of packet switching (1960s, ARPANET) was: **break messages into packets, and let each packet find its own way hop by hop.** No network needs to know about all networks — it only needs to know its neighbors and how to forward packets toward a destination. This gave us a network that is fault-tolerant, open, and built from many cooperating providers rather than one giant monopoly.

The layered model exists for a deeper reason: **each layer solves one problem, and upper layers don't care how lower layers are implemented.** You can swap the physical medium (copper → fiber → radio) without rewriting TCP/IP. That's the whole trick that made the Internet evolve for 40+ years.

## Mental Model

A **postal system layered on top of the road network:**

- **Physical layer** — the roads themselves (cables, radio waves).
- **Data link** — the street/address within one town (MAC addresses, one "hop").
- **Network** — the postal routing: I only know the next town to send your letter to, not the whole route (IP).
- **Transport** — the type of mail: a letter vs a tracked, signed-for parcel (TCP = reliable, UDP = best-effort).
- **Application** — the content: a letter asking for the menu, a parcel of groceries (HTTP, DNS, SMTP…).

You don't need to know how the plane/flight/train works to mail a letter — you trust the postal system to route it. Similarly, an application just says "send these bytes to IP X" and the lower layers do the routing.

## How It Works

### The layered model

| OSI Layer | Internet equivalent | What it solves | Example |
|-----------|--------------------|----------------|---------|
| Application | Application | User-facing protocols | HTTP, DNS, SMTP, WebSocket |
| Presentation/ | (folded into app) | Encoding, TLS | TLS, JSON |
| Session | | Connection state | TLS session, WebSocket |
| Transport | Transport | Reliable/best-effort delivery, ports | TCP, UDP |
| Network | Internet | Addressing + routing between networks | IP |
| Data Link | Network | Framing on one link | Ethernet, Wi-Fi, PPP |
| Physical | Physical | Electrical/radio bits | Fiber, copper, RF |

**Interfaces go up-down; only the peer layers on each host talk "virtually" to each other.** Your HTTP client never talks to the router's HTTP — it talks peer-to-peer with the server's HTTP, using the lower layers purely as plumbing.

### Autonomous Systems (AS) and ISPs

- The Internet is a collection of **Autonomous Systems** (ASNs). Each AS owns a block of IP addresses and routers and has a business policy about who it peers/transits with.
- **ISPs** at tiers:
  - **Tier 1** (backbone): connect the whole Internet; settle peering for free (no transit fees).
  - **Tier 2/3 (regional/local):** buy transit from upstream ISPs and provide connectivity to end users and businesses.
  - **Access ISPs / home providers:** the ones you pay.
- Your home LAN connects to your ISP's AS; your ISP peers or transits to other ASNs; **BGP** (Border Gateway Protocol) is the routing protocol that advertises "I can reach network X" to neighbors and propagates those reachability announcements across the whole internet.

### How a packet travels (WAN/LAN/client-server)

```mermaid
flowchart LR
    A[Your device<br/>LAN] -->|1 hop / Ethernet-WiFi| B[Home Router<br/>default gateway]
    B -->|ISP access network| C[ISP edge router]
    C -->|BGP between ASNs| D[Transit/backbone<br/>routers]
    D -->|routed hops| E[Server's edge router]
    E -->|LAN| F[Web server]
```

1. Your device has an **IP** and a **default gateway** (the router).
2. To reach anything off-LAN, the device ARPs for the MAC of the default gateway and hands the frame off.
3. The router strips the frame, looks at the **destination IP**, consults its **routing table**, picks the next hop, and re-encapsulates.
4. Each router repeats: "longest-prefix match" destination → next hop → forward. This continues until the packet reaches the destination network.
5. Each hop is a **hop**; a typical cross-continent path is 15–30 hops, each adding latency.

### Client-server model

The Web is **client-server** (a subset of the broader peer-to-peer possibility): clients *request*, servers *respond*. Servers have well-known **ports** and public addresses; clients are many, ephemeral, and behind NAT.

## Example

You open `curl https://example.com`:
- OS checks local cache → sends DNS query ([[DNS]]) to resolver.
- Resolver walks root → TLD → authoritative → returns `93.184.216.34`.
- Your device wraps the HTTP request in TCP (SYN, SYN-ACK, ACK), which IP-wraps into packets, which go hop by hop to that address.
- The server's stack unwraps each layer and the web server responds. The response packetizes back to you.
- **Three handshakes happen, layered:** DNS (UDP query/response), TCP (SYN/ACK), TLS (ClientHello…Finished), then HTTP request/response. Each is a separate protocol at a separate layer.

## Code Example

### See every layer with `curl -v`

```bash
curl -v https://example.com 2>&1 | head -40
```

Observe in the output, in order: `Trying 93.184.216.34` (DNS answered), `Connected to example.com` (TCP handshake done), `ALPN, server accepted to use h2` (TLS), and the `GET / HTTP/2` request line.

### Resolve one name through the resolver tree

```bash
dig example.com A            # default resolver, full resolution
dig +trace example.com A     # show the recursive walk root -> TLD -> authoritative
```

## Architecture Example

```mermaid
flowchart TD
    subgraph Client
        B[Browser/app]
    end
    subgraph ISP/Transit
        R[Routers, BGP]
    end
    subgraph "Hosted app"
        D[CDN edge] --> LB[Load balancer]
        LB --> W[Web server]
    end
    B -->|HTTP over TLS over TCP| C
    C -->|routed| D
```

## Tradeoffs

The layered model is a set of engineering tradeoffs:

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | No single owner; ISPs share; cheap per bit |
| Complexity | High | Layers, BGP, NAT, middleboxes add op burden |
| Performance | Good | Connection-oriented overhead; stateless routing |
| Scalability | Excellent | BGP and IP scale to global via hierarchy |
| Reliability | Good | TCP/IP heals around link failures; BGP reconverges |
| Security | Weak by default | Cleartext IP; needs TLS on top |
| Operational burden | High | Ops of BGP, DNS, addressing, NAT |

## Common Mistakes

- **Confusing MAC/IP.** MAC is link-local and changes each hop; IP identifies the destination globally.
- **Thinking "the Internet is one network."** It's thousands of ASes loosely cooperating; there is no central routing authority, which is why outages and BGP misconfigurations happen.
- **Ignoring NAT.** Most devices don't have a public IP; they are translated at the home router. This is why a device can't always be reached directly from the Internet.
- **Assuming the tracepath matches the contract.** Hops change over time; the path a packet takes today is not necessarily tomorrow's.
- **Calling everything "a router."** Home "routers" are actually router+NAT+firewall+switch+Wi-Fi AP all-in-one; each role is distinct.

## When To Use

- As the **mental model** for every networking problem: "which layer is at fault?"
- Any time you deploy anything and need to understand where a request goes.

## When NOT To Use

- When designing internal details, you don't usually touch the raw internet — you use DNS, load balancers, CDNs, and proxies on top of it.
- For sub-ms intra-DC traffic you bypass most of this (direct datacenter routing, VPCs).

## Related Concepts

- [[IP Addresses]] — the addressing scheme this architecture routes on.
- [[DNS]] — the name → address resolution layer.
- [[TCP]] · [[UDP]] — transport choices.
- [[HTTP]] — the dominant application protocol.
- [[Reverse Proxy]] · [[Load Balancer]] · [[CDN]] — pieces that live between client and server.
- [[NAT]] · [[Firewalls]] — what sits at network boundaries.

## Case Study

When you run `curl https://www.youtube.com` from a VPS, the VPS:

1. Resolves `www.youtube.com` via DNS.
2. TCP + TLS to a YouTube edge IP (often a Google **CDN/edge** node near you, not the origin in California).
3. The HTTP request hits an edge/load balancer that routes to a regional serving stack.

Because YouTube runs a CDN, the packet you send doesn't cross the ocean to the origin — it is absorbed by an edge server geographically near you. That is why the same site "feels fast" everywhere: **the architecture has moved the bytes closer to the user.** This is the single biggest lesson of Internet architecture for software architects: **latency is dominated by distance and hops, so you design the network to shorten the path, not to make the origin faster.**

## Explain It Yourself
> Without looking at the note, explain: "What is the layered model of the internet, and why does layering let an app run unchanged over fiber, Wi-Fi, or satellite?" Then explain what BGP does and why a route hijack is dangerous.

## Common Wrong Mental Models
- **Wrong:** "The internet is one big network."
  **Correct:** It's a *network of networks* — many autonomous systems (ASes) connected by BGP, each independently operated. There's no single authority.
- **Wrong:** "Layers are just a way to organize documentation."
  **Correct:** Layering is a real abstraction boundary: each layer provides a service to the one above and hides the details below. It's why swapping physical media doesn't change app code.
- **Wrong:** "BGP is a routing protocol that finds the fastest path."
  **Correct:** BGP exchanges *reachability* (which networks are reachable via which AS), based on policy, not speed. It's about reachability and policy, not shortest path.
- **Wrong:** "The internet has a central controller that can stop attacks."
  **Correct:** It's decentralized; there's no single authority to stop a BGP hijack or take down a network. This is why BGP security matters.

## Scenarios

### Scenario 1: "Traffic to my site suddenly goes to the wrong place"
**Situation:** Users report your site is unreachable or serving wrong content.

**Reasoning:** This could be a **BGP route hijack** — an AS incorrectly announces routes for your IPs, diverting traffic. It can black-hole or misdeliver.

**What you'd do:** Check BGP route announcements (e.g., via a looking glass), contact your upstream/registrar, and use RPKI/ROA to secure your prefixes. This is an internet-level incident, not an app bug.

### Scenario 2: "Why does my app work on both Wi-Fi and cellular without changes?"
**Situation:** The same app runs over different physical media.

**Reasoning:** The layered model hides the data-link/physical layers behind IP. The app only uses TCP/UDP+IP; the stack handles whatever media carries the packets.

**What you'd do:** Nothing — this is the point of layering. It's why you can write one app and run it anywhere.

### Scenario 3: "I need to understand where my traffic goes"
**Situation:** You want to see the path to a host.

**Reasoning:** `traceroute` shows the hops (routers/ASes) your packets traverse.

**What you'd do:** `traceroute example.com` to observe the path and identify where latency or loss appears.

## Progressive Exercises
1. **Beginner:** Use `traceroute` to a host and identify the hops.
2. **Intermediate:** Map each protocol (HTTP, TCP, IP, Ethernet) to its layer.
3. **Advanced:** Explain why a change in physical media (fiber→satellite) doesn't require app changes, using the layered model.
4. **Engineering:** Explain how a BGP route hijack works and what mitigations (RPKI/ROA) exist.

## Reasoning Quiz
<details>
<summary>1. Why does layering let an app run unchanged over different physical media?</summary>
Each layer provides a service to the one above and hides details below. The app uses only TCP/UDP+IP; the stack handles whatever media carries the packets, so lower layers can be swapped freely.
</details>

<details>
<summary>2. What is a BGP route hijack and why can't a central authority stop it?</summary>
An AS incorrectly announces routes for another's IPs, diverting traffic. The internet is decentralized with no single authority, so there's no central controller to stop it — hence RPKI/ROA and vigilance.
</details>

<details>
<summary>3. Why is BGP about reachability/policy, not speed?</summary>
BGP exchanges which networks are reachable via which AS, based on operator policy (peering, cost, agreements) — not shortest path. It determines reachability, not optimal routing.
</details>

<details>
<summary>4. Name the layer of HTTP, TCP, IP, and Ethernet.</summary>
HTTP → application; TCP → transport; IP → network; Ethernet → data link.
</details>

## Quiz

<details>
<summary>1. Why can an application run over a fiber link or a Wi-Fi link without changing any of its code?</summary>

Because the layered model hides the physical and data-link layers behind the IP interface. The app only uses TCP/UDP+IP, and the network stack handles whatever media carries those packets, letting the lower layers be swapped freely.
</details>

<details>
<summary>2. What does BGP do, and what happens if a misconfigured ISP announces the wrong routes?</summary>

BGP is the protocol autonomous systems use to exchange reachability routes. If an ISP incorrectly announces (or hijacks) routes, traffic meant for another network gets diverted to it — a route hijack. It can black-hole traffic or misdeliver it. This is why BGP security matters and why the Internet has no single authority to stop it.
</details>

<details>
<summary>3. Name the layer each of these belongs to: HTTP, TCP, IP, Ethernet.</summary>
HTTP → application; TCP → transport; IP → network; Ethernet → data link.
</details>

---
> [!info] Next
> [[IP Addresses]] · Back to [[Software Architecture Roadmap]]
