---
title: "TCP"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Internet Architecture]]"
  - "[[IP Addresses]]"
related:
  - "[[UDP]]"
  - "[[HTTP]]"
  - "[[TLS]]"
  - "[[WebSockets]]"
  - "[[Load Balancer]]"
tags:
  - concept
  - networking
  - protocol
---

# TCP

## Definition
The **Transmission Control Protocol (TCP)** is a **connection-oriented, reliable, byte-stream** transport protocol. It runs on top of IP and adds ordering, retransmission, error detection, flow control, and congestion control, so that the application above it sees an ordered, error-free stream of bytes — as if a dedicated pipe existed between the two hosts.

## Why It Exists

IP alone gives you **best-effort, unordered, unreliable** datagrams: packets can be dropped, duplicated, reordered, or corrupted. Almost every useful application (web, email, file transfer, DB connections) needs a reliable, ordered byte stream. Reimplementing reliability in every application would be a disaster of duplicated logic and incompatible semantics. TCP solves this **once**, at the transport layer, for everyone.

It answers four hard questions:
1. **How do two hosts agree to talk?** → the **3-way handshake**.
2. **How do we know data arrived, in order?** → **sequence numbers + ACKs**.
3. **What if packets are lost?** → **retransmission**.
4. **How fast may we send without destroying the network?** → **flow control + congestion control**.

## Mental Model

TCP is like a **registered, tracked delivery service** for an ordered book being mailed page by page:

- You number every page (**sequence number**).
- The receiver sends back a note: "I have all pages up to #340" (**cumulative ACK**).
- If no note for page #342 arrives in time, the sender **resends** it (**retransmission**).
- The receiver's mailbox is a limited size (**receive window**); the sender can't pour in more than the box holds (**flow control**).
- If the courier roads get jammed, you slow down to avoid making it worse (**congestion control**).

The key insight: TCP provides a **logical byte stream** — the app writes/reads bytes; TCP chops them into **segments**, numbers them, delivers them in order, and guarantees delivery or reports failure.

## How It Works

### 1. The 3-way handshake (connection establishment)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (seq = x)
    S-->>C: SYN-ACK (seq = y, ack = x+1)
    C->>S: ACK (ack = y+1)
    Note over C,S: Connection established
```

- **SYN:** client picks an initial sequence number `x` and asks to open.
- **SYN-ACK:** server picks its own `y` and acknowledges client's `x+1`.
- **ACK:** client acknowledges `y+1`. Both sides now know the other's starting sequence numbers — this is what lets each side detect loss and order segments.

This round-trip (1 RTT) is pure overhead; that's why protocols like HTTP keep connections alive or use TLS 1.3's 0-RTT to avoid re-paying it per request.

### 2. Sequence numbers, segments, and ACKs

- The application byte stream is divided into **segments**, each carrying its first byte's **sequence number**.
- The receiver **acks cumulatively**: an ACK of `n` means "all bytes before `n` received." This collapses many acks into one.
- **ACK spoofing/acknowledgment** lets the sender know how far along the stream is; the sender keeps an **unacknowledged window** of in-flight data.

### 3. Reliability: retransmission + fast retransmit

- Sender starts a **retransmission timer** for a segment. If the timer expires before the ACK, it **resends**.
- **Fast retransmit:** if the receiver sees three duplicate ACKs for the same sequence number, it's a strong hint a segment was lost, so the sender retransmits **immediately without waiting for the timer** — this avoids a full RTT of stall.

```mermaid
sequenceDiagram
    participant C
    participant S
    C->>S: segment #100
    C->>S: segment #110
    C->>S: segment #120 (LOST)
    S-->>C: ACK 130
    S-->>C: dup ACK 130
    S-->>C: dup ACK 130
    C->>S: resend #120 (fast retransmit)
    S-->>C: ACK 130
```

### 4. Flow control (receive window)

- The receiver tells the sender its **receive window** size (how many bytes it can buffer right now).
- The sender must not have more in-flight bytes than the advertised window. This protects a slow receiver from being flooded by a fast sender.
- Window size changes with receiver buffer state; it's in every ACK.

### 5. Congestion control (slow start, AIMD, cwnd)

- Beyond the receiver's capacity, TCP must protect the **network itself** from congestion. It maintains its own **congestion window (`cwnd`)**.
- **Slow start:** `cwnd` starts tiny and **doubles each RTT** until it hits `ssthresh` (slow start threshold).
- **Congestion avoidance:** then it grows **linearly** (additive increase).
- On packet loss, TCP interprets it as congestion and **multiplicatively decreases** `cwnd` (halves it). This "additive increase, multiplicative decrease" (AIMD) is what stabilizes a shared network.
- **Fast recovery** avoids collapsing to slow-start on a single lost segment when a duplicate-ACK triggers fast retransmit.

```mermaid
flowchart LR
    A[cwnd = 1] -->|double each RTT| B[slow start]
    B -->|hit ssthresh| C[additive increase]
    C -->|loss event| D[multiplicative decrease]
    D --> C
```

Modern TCP variants (CUBIC, BBR) replace naive loss-based control with better models (BBR uses bandwidth/delay estimates), but the mechanisms are the same ideas.

### 6. Teardown

```mermaid
sequenceDiagram
    participant C
    participant S
    C->>S: FIN
    S-->>C: ACK
    S-->>C: FIN
    C->>S: ACK
```

A graceful close uses **FIN/ACK** in both directions; a **RST** is an abort (e.g., app gone).

## Example

Loading a page: the browser opens a TCP connection to the server's port 443, does a TLS handshake over it, sends HTTP, receives the response, and — with keep-alive — reuses that same TCP connection for subsequent requests instead of paying the 1-RTT handshake each time.

## Code Example

```bash
# See the handshake and headers
curl -v https://example.com

# Watch live TCP state transitions / connections
# (macOS/Linux)
netstat -an | grep 443
lsof -i :443

# tcpdump the handshake SYN/SYN-ACK/ACK
sudo tcpdump -i any -nn 'tcp[tcpflags] & (tcp-syn) != 0' -c 5
```

```python
import socket
# Establish a TCP connection to a web server
s = socket.create_connection(("example.com", 80), timeout=5)
s.send(b"GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
data = s.recv(4096)
print(data[:200])
s.close()
```

## Architecture Example

TCP underpins HTTP, HTTPS, and WebSockets; load balancers (L4) terminate/balance on TCP while L7 ones parse up to HTTP:

```mermaid
flowchart LR
    C[Client] -->|TCP| LB[L4 load balancer]
    LB -->|TCP session 1| W1[Web server A]
    LB -->|TCP session 2| W2[Web server B]
```

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Reliability | Excellent | Ordered, delivered, or error reported |
| Order | Guaranteed | Sequence numbers + reassembly |
| Overhead | Higher | Handshake, headers, acks |
| Latency | Higher | 1+ RTT to open; head-of-line blocking |
| Real-time fit | Poor | No timestamps for audio/video, no multicast |
| Congestion safety | Good | Protects network itself |

## Common Mistakes

- **Assuming TCP delivers instantly** — it waits/orders; real-time apps feel latency.
- **Not understanding head-of-line blocking** — one lost segment stalls the whole stream in front of it (HTTP/2, WebSocket pain).
- **Thinking UDP is "faster than TCP" as a blanket** — TCP is more bytes and one RTT to open, but offers reliability.
- **Retrying on TCP** — TCP already retries; app-level retry must be idempotent.
- **Ignoring keep-alive** — reopening connections per request is wasteful.

## When To Use

- Any request/response or streaming where correctness matters (HTTP/HTTPS, DB, email, file transfer, WebSocket).
- When you need ordered, reliable delivery.

## When NOT To Use

- Real-time media (voice/video) where a fresh frame matters more than a retransmitted one — use **UDP**/WebRTC.
- Low-latency DNS uses UDP (a single query is one packet).
- When packets are stateless and each loss is independent (UDP).

## Related Concepts

- [[UDP]] — the best-effort alternative.
- [[HTTP]] / [[HTTPS]] — reliable transport foundation.
- [[TLS]] — encrypts the TCP byte stream.
- [[WebSockets]] — full-duplex over a single TCP connection.
- [[Load Balancer]] — L4 works at the TCP layer.

## Case Study

YouTube and Netflix stream video over HTTP (TCP). To smooth over head-of-line blocking and restart, they chunk the stream and rely on TCP's reliability; for live/low-latency they may switch to QUIC (UDP-based) which is why HTTP/3 runs over **QUIC over UDP** instead of TCP. The architecture decision — TCP (correct, ordered) vs UDP (fast, unordered) vs QUIC (fast AND reliable with TLS built in) — is central to modern system design. Understanding TCP's slow start and congestion window is exactly what explains "the first request is slow, then it's fast" (caches warm, cwnd grows).

## Quiz

<details>
<summary>1. What is the purpose of the three-way handshake?</summary>
To synchronize initial sequence numbers both directions so each side can detect loss/duplication/ordering, and to confirm both hosts are alive and willing. It costs one round-trip.
</details>

<details>
<summary>2. How does TCP decide when to slow down when the network is congested?</summary>
Congestion control: loss triggers multiplicative decrease of the congestion window (AIMD), while slow start doubles cwnd per RTT until ssthresh, then grows linearly. It slows to avoid worsening congestion.
</details>

<details>
<summary>3. What's the difference between flow control and congestion control?</summary>
Flow control protects a slow receiver from a fast sender (receive window). Congestion control protects the network from overloading (congestion window). Both cap how much data a sender may have in flight.
</details>

---
> [!info] Next
> [[UDP]] · Back to [[Software Architecture Roadmap]]
