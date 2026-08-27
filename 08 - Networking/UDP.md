---
title: "UDP"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: beginner
status: learning
prerequisites:
  - "[[Internet Architecture]]"
  - "[[IP Addresses]]"
related:
  - "[[TCP]]"
  - "[[DNS]]"
  - "[[WebSockets]]"
tags:
  - concept
  - networking
  - protocol
---

# UDP

## Definition
The **User Datagram Protocol (UDP)** is a **connectionless, unreliable, unordered** transport protocol. It adds only two things to IP: a **source port** and a **destination port** (plus a length and checksum). No handshake, no retransmission, no ordering, no flow/congestion control — you send a datagram and the network does its best to deliver it, or not.

## Why It Exists

Reliability and ordering are not free, and sometimes they are exactly the wrong thing. For **real-time** workloads — live voice, video, gaming, media — a *retransmitted* packet is worse than a *dropped* packet: if a video frame arrives 200ms late, it's useless. UDP deliberately leaves reliability to the application, so the app can choose to drop, prioritize, or jitter-buffer as it sees fit, and so the protocol's overhead is minimal.

## Mental Model
UDP is a **postcard**: you write it, drop it in the mailbox, and hope it arrives. No signature, no tracking, no guarantee of order, no receipt. Fast and cheap, but if a postcard is lost, neither side knows and you just send another (or give up).

Compared to TCP's "tracked registered parcel with signed receipt," UDP trades guarantees for **low latency and low overhead** — and lets the *application* decide what to do about loss.

## How It Works
A UDP **datagram** is a single self-contained unit:

- **Source port** / **destination port** — for the app to multiplex between processes.
- **Length** — datagram length.
- **Checksum** — optional error detection on the header+payload.
- **Payload** — the data.

No connection state is kept by either host. There is no sequence number, so datagrams can arrive in any order or not at all. Sending is a single API call; there is no concept of "stream," only discrete datagrams.

```mermaid
sequenceDiagram
    participant A
    participant B
    A->>B: datagram (no setup)
    A->>B: datagram (may be dropped/reordered)
    Note over A,B: No handshake, no ACK, no retry
```

Because there's no handshake and no per-packet acking, one datagram can carry a whole request and response (e.g., DNS).

## Example
- **DNS** — a hostname query fits in one datagram; if it's lost, the client just retries after a timeout. No need for TCP's setup.
- **VoIP/WebRTC** — a dropped 20ms audio frame is imperceptible; a retransmitted one is a glitch.
- **Online gaming** — position/input updates must be fresh, not resent-and-late.
- **Video** — dropped frames are skipped, never redelivered.
- **NTP** — time sync timestamps need to be captured at send/recv, and they don't care about retries.

## Code Example

```python
import socket

# UDP client
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.sendto(b"hello", ("127.0.0.1", 9999))   # fire-and-forget
data, addr = s.recvfrom(1024)             # optional response
print(data)
```

```python
# UDP server
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(("0.0.0.0", 9999))
while True:
    data, addr = s.recvfrom(1024)   # each recvfrom returns one datagram
    print("got", data, "from", addr)
```

Bash is less common for UDP, but `nc -u` works:

```bash
# send a UDP datagram
echo "ping" | nc -u 127.0.0.1 9999
# listen on UDP
nc -u -l 9999
```

## Architecture Example
Real-time pipeline:

```mermaid
flowchart LR
    A[Camera/mic] -->|UDP RTP| B[SFU/media server]
    B -->|UDP RTP| C[Viewers]
    B -->|TCP control| D[Signaling]
```

The media plane uses UDP (real-time), the signaling/control plane uses TCP (must be reliable).

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Reliability | None by default | Loss/dup/reorder possible |
| Ordering | None | App must handle if needed |
| Overhead | Minimal | No handshake, small headers |
| Latency | Low | no RTT to open |
| Congestion safety | Weak | no built-in backoff; must add app-level |
| Streaming | Poor | datagrams, not a stream |

## Common Mistakes
- **Using UDP for ordered data** and forgetting to reorder/retry in the app.
- **Ignoring congestion** — a firehose of UDP can saturate a link and starve TCP.
- **Assuming UDP is always faster** — for small reliable messages TCP may be simpler.
- **Not handling loss/reorder** — real-time apps need jitter buffers, timestamps, RTP.

## When To Use
- Real-time media, gaming, voice, video.
- Single-query/single-response (DNS, NTP).
- Fire-and-forget telemetry/logs where loss is tolerable.

## When NOT To Use
- Ordered, reliable data (HTTP, email, DB) — use TCP or a reliable UDP layer like QUIC.
- Anything where a missing packet causes a corrupt result.

## Related Concepts
- [[TCP]] — the reliable alternative.
- [[DNS]] — a classic UDP user.
- [[WebSockets]] — uses TCP; useful contrast for full-duplex streaming.
- [[TLS]] — QUIC (UDP) brings TLS into transport.

## Case Study
- **WebRTC** — the audio/video transport is UDP; it accepts that packets are dropped and hides it with jitter buffers and forward error correction (FEC).
- **QUIC/HTTP3** — Google moved HTTP/3 from TCP to QUIC (which runs over UDP) to eliminate head-of-line blocking and merge handshake+TLS for 0-RTT.
- **DNS** — a one-shot query is a perfect UDP fit; the entire resolver tree + UDP caching is why name lookup is milliseconds.

## Quiz
<details>
<summary>1. Why is UDP preferred for a voice call over TCP?</summary>
A retransmitted/late audio packet is useless and causes a glitch; dropping a tiny fraction of frames is imperceptible. UDP gives low, steady latency without retry stalls.
</details>

<details>
<summary>2. Does UDP guarantee that two datagrams arrive in the same order you sent them?</summary>
No. UDP is unordered — datagrams can arrive in any order or not at all. Ordering must be handled by the application.
</details>

<details>
<summary>3. Name two common protocols that run over UDP and why they fit.</summary>
DNS (single query/response, retry is cheap) and VoIP/WebRTC (real-time, tolerates loss, can't wait for retransmit). NTP also uses UDP because timestamps must be immediate.
</details>

---
> [!info] Next
> [[TLS]] · Back to [[Software Architecture Roadmap]]
