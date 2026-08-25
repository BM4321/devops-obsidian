---
title: "Scalability Review Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Scalability Review Checklist

> [!tip] When to use
> When planning for growth or after hitting a bottleneck. See [[Progressive Architecture]] and [[System Design Approach]].

## Current Bottleneck
- [ ] The single bottleneck is named and measured
- [ ] Whether it's CPU, memory, IO, DB, or connections is known

## Horizontal Scaling Readiness
- [ ] App servers are stateless (or state moved to shared store) — see [[Scaling WebSocket Servers]]
- [ ] Load balancer in place — see [[Load Balancer]]
- [ ] WebSocket fan-out works across servers (Redis pub/sub) — see [[Pub-Sub]]

## Data Scaling
- [ ] Read replicas considered — see [[Replication]]
- [ ] Write bottleneck understood (sharding?) — see [[Sharding]]
- [ ] Caching absorbs read load — see [[Caching]]

## Capacity
- [ ] Capacity estimated — see [[Capacity Estimation]]
- [ ] Autoscaling rules defined (if applicable) — see [[Autoscaling]]

## Correctness Under Scale
- [ ] Idempotency for retries under load — see [[Idempotency]]
- [ ] Backpressure handled — see [[Backpressure]]
- [ ] No thundering herd / cache stampede — see [[Caching]]

## When Not to Scale (yet)
- [ ] Is the complexity justified? — see [[When Complexity Is Justified]]

---
> [!info] Related
> [[Scalability]] · [[Autoscaling]] · [[Checklists Index]]
