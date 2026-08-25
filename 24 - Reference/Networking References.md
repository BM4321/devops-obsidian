---
title: "Networking References"
type: reference
related:
  - "[[HTTP]]"
  - "[[TCP]]"
  - "[[TLS]]"
  - "[[DNS]]"
  - "[[WebSockets]]"
tags:
  - reference
  - networking
---

# Networking References

> [!abstract] What this covers
> The authoritative specifications for the protocols that carry the web. When a concept note or a debugging session needs the *exact* semantics of a header, a status code, a handshake, or a DNS record, this is where to look.

## Core Protocol Specifications

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| HTTP Semantics (RFC 9110) | https://datatracker.ietf.org/doc/html/rfc9110 | The definitive definition of HTTP semantics: methods, status codes, headers, caching, and message framing. Consult when you need the *why* behind a header or a status code, not just the name. |
| HTTP/1.1 (RFC 9112) | https://datatracker.ietf.org/doc/html/rfc9112 | The wire format of HTTP/1.1 — message syntax, connection handling, and the exact rules a server must follow. Open it when debugging malformed requests or connection reuse. |
| WebSocket (RFC 6455) | https://datatracker.ietf.org/doc/html/rfc6455 | The full WebSocket protocol: the HTTP upgrade handshake, framing, masking, and close handshake. Essential for the real-time chat work in the Matrix and Real-Time stages. |
| TLS 1.3 (RFC 8446) | https://datatracker.ietf.org/doc/html/rfc8446 | The current TLS standard. Explains the handshake, key exchange, and why TLS 1.3 removed old modes. Consult when reasoning about HTTPS, certificate validation, or performance. |
| TCP (RFC 9293) | https://datatracker.ietf.org/doc/html/rfc9293 | The modern consolidated TCP specification (replaces RFC 793). Covers the three-way handshake, congestion control, and reliability. Open it when reasoning about why connections behave the way they do. |
| DNS (RFC 1035) | https://datatracker.ietf.org/doc/html/rfc1035 | The foundational DNS message format and record types. Pair with the newer RFC 8484 (DoH) and RFC 4033 (DNSSEC) when studying modern DNS. |

## Supplementary Standards

| Reference | URL | Why it's useful |
|-----------|-----|-----------------|
| HTTP/2 (RFC 9113) | https://datatracker.ietf.org/doc/html/rfc9113 | Multiplexing, stream priorities, and header compression. Consult when a service needs low-latency multiplexing over a single connection. |
| HTTP/3 (RFC 9114) | https://datatracker.ietf.org/doc/html/rfc9114 | HTTP over QUIC. The future of web transport; useful for understanding modern CDN and mobile performance. |
| DNS over HTTPS (RFC 8484) | https://datatracker.ietf.org/doc/html/rfc8484 | How DNS queries are encrypted over HTTPS. Relevant to privacy and to how browsers resolve names today. |

## When to Consult

- **Debugging a request:** RFC 9110/9112 for exact header and status semantics.
- **Building a real-time feature:** RFC 6455 for the WebSocket handshake and framing.
- **Reasoning about HTTPS:** RFC 8446 for TLS 1.3.
- **Explaining connection behavior:** RFC 9293 for TCP.
- **Setting up or troubleshooting resolution:** RFC 1035 for DNS records.

## Related

- [[HTTP]] · [[TCP]] · [[TLS]] · [[DNS]] · [[WebSockets]] · [[HTTPS]]
