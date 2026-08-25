---
title: "Web & Network Fundamentals"
type: concept
stage: "2 - Web & Network Fundamentals"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Foundations]]"
related:
  - "[[Backend Engineering]]"
  - "[[Security Fundamentals]]"
tags:
  - index
  - stage
---

# Web & Network Fundamentals

> [!abstract] Goal
> Explain what actually happens when you load a web page — end to end — from the keystroke to the rendered bytes, and know which layer handles which job.

**Prerequisite:** [[Foundations]] (STAGE 1)

## Learning Objectives
- Trace the full journey of a single HTTP request: DNS → TCP → TLS → HTTP → reverse proxy → server → response.
- Explain what each network layer does and why the layers exist.
- Compare TCP vs UDP and choose correctly for a given application.
- Explain the TLS handshake and why certificates and cipher suites matter.
- Understand how reverse proxies, load balancers, and CDNs reshape a request's path.
- Explain WebSockets and when they beat plain HTTP polling.

## Notes
- [[Internet Architecture]]
- [[IP Addresses]]
- [[DNS]]
- [[TCP]]
- [[UDP]]
- [[TLS]]
- [[HTTP]]
- [[HTTPS]]
- [[WebSockets]]
- [[Reverse Proxy]]
- [[Load Balancer]]
- [[CDN]]
- [[NAT]]
- [[Firewalls]]

## Lab
> [!exercise] LAB — Trace a Request End to End
> Pick any site you visit daily. Using `curl -v`, `dig`, `traceroute`, and `openssl s_client`, trace:
> 1. The DNS resolution (which resolver, what TTL).
> 2. The TCP 3-way handshake.
> 3. The TLS handshake and certificate chain.
> 4. The HTTP request/response headers.
> 5. Whether the response came from a CDN.
> Write up each hop in a note and identify every networking concept it uses.

## Project
The networking knowledge is applied to [[Project 2 — Authenticated Application]] and [[Project 3 — Production-Style Backend API]] (deployment, HTTPS, reverse proxy, load balancing). The deeper real-time work lives in STAGE 9 via [[WebSockets]].

## Final Assessment
- Start a fresh `curl -v https://example.com` and explain **every** line of output.
- Diagram the path of a request that flows through a CDN + reverse proxy + load balancer to a server.
- Given a workload (video call, chat, banking API), justify your TCP/UDP and protocol choices.

---
> [!info] Next
> [[Backend Engineering]] · Back to [[Software Architecture Roadmap]]
