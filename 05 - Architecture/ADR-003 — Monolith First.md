---
title: "ADR-003 — Monolith First"
type: architecture-decision-record
status: accepted
date: 2026-01-01
related:
  - "[[ADR Index]]"
tags:
  - adr
---

# ADR-003 — Modular Monolith Before Microservices

## Context
The chat app is a large domain (auth, messaging, presence, files, notifications) but is being built by a single developer starting out. Distributed systems complexity is a real cost. The curriculum teaches progressive architecture (see [[Progressive Architecture]]). NFRs are ambitious but the *current* scale is small; we must avoid [[Overengineering|overengineering]].

## Decision
Build a **modular monolith**: one deployable service, but with clear internal module boundaries (auth, chat, presence, files) separated by well-defined interfaces — NOT a premature microservices split.

## Alternatives Considered
- **Microservices:** independent deploy/scaling, team ownership. Rejected *now* because: single dev, operational burden (N services × deploys, config, observability), and the "distributed monolith" failure mode. See [[Microservices]].
- **Big ball of mud:** no boundaries at all. Rejected: doesn't scale in *maintainability* even at modest size.

## Reasoning
- The bottleneck at this stage is maintainability and learning, not CPU/scale.
- A monolith with clear module boundaries preserves the option to split later, because the seams are already there (per the "make it reversible" principle).
- Progressive architecture: add distribution when measured need appears.

## Tradeoffs
- **Gained:** simplicity, single deploy, easy local dev, fast iteration, one codebase to reason about.
- **Given up:** independent scaling/deployment of modules, independent teams.
- **Accepted:** the ceiling: cannot scale individual modules independently; will address via [[Replication]]/[[Sharding]] at the database and horizontal API replication at the app layer first.

## Consequences
- Enforce module boundaries via interfaces and folder structure (see [[Clean Architecture]], [[Coupling and Cohesion]]).
- Later, if a module (e.g., presence or message fan-out) becomes a hotspot, extract it into a service — the seams already exist.

## Status
**Accepted** — 2026-01-01. Review when a single module's scaling needs diverge from the rest.

---
> [!info] Related
> [[Modular Monolith]] · [[Progressive Architecture]] · [[ADR Index]]
