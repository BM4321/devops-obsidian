---
title: "Performance Review Checklist"
type: checklist
status: reference
related:
  - "[[Checklists Index]]"
tags:
  - checklist
---

# Performance Review Checklist

> [!tip] When to use
> When performance is a concern or before a launch. See [[Performance Testing]] and [[Load Testing]].

## Measure First
- [ ] Baselines established (p50/p95/p99 latency, throughput)
- [ ] Profiling done before optimizing
- [ ] The actual bottleneck is identified — see [[System Design Approach]]

## Backend
- [ ] Slow queries identified and indexed — see [[Query Optimization]]
- [ ] N+1 queries eliminated
- [ ] Caching applied where reads dominate — see [[Caching]]
- [ ] CPU/memory/IO usage understood

## Data
- [ ] Transactions scoped tightly
- [ ] Indexes match query patterns
- [ ] No unbounded queries (pagination) — see [[Pagination]]

## Real-time
- [ ] WebSocket connection limits understood — see [[Scaling WebSocket Servers]]
- [ ] Fan-out efficiency checked

## Validate
- [ ] Improvements proven by measurement (not intuition)
- [ ] No regression in correctness

---
> [!info] Related
> [[Performance Testing]] · [[Load Testing]] · [[Query Optimization]] · [[Checklists Index]]
