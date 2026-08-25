---
title: "Case Study — Stripe"
type: case-study
status: learning
related:
  - "[[Case Studies Index]]"
  - "[[Idempotency]]"
  - "[[ACID]]"
  - "[[Transactions]]"
  - "[[Event-Driven Architecture]]"
  - "[[Message Queues]]"
  - "[[Exactly-Once Delivery]]"
tags:
  - case-study
  - payments
  - financial
  - idempotency
  - consistency
---

# Case Study — Stripe

> [!warning] Method
> Every claim is labeled **Known** / **Inferred** / **Simplified**. This is a teachable model, not a blueprint of Stripe's internals.

**Primary pattern it teaches:** **idempotency and financial consistency at scale.** Stripe is the definitive case study for "how do you process payments over an unreliable network where a retry must never double-charge, and where every penny must be accounted for?" It's the reference for [[Idempotency]], [[ACID]], and [[Exactly-Once Delivery]].

## Known Facts
- **Idempotency keys** are a documented, first-class Stripe API feature: clients send a key so retries of the same request don't double-charge — this is the canonical public example of idempotency.
- Payments move through an **event-based model**: Stripe emits `event` objects (charge.succeeded, etc.) that webhooks deliver — documented.
- Uses a **strongly consistent core** for balances/money (documented "money is never lost" stance) with **eventual consistency** for derived/analytics data — documented philosophy.
- Runs a large **microservices** ecosystem.
- **Webhooks with retries + signatures** for reliable delivery to clients — documented.

## Inferred Architecture
> [!note] Inference
> Reconstruction from public engineering talks and the documented API/behavior.

- A **payment/ledger core** that is the single source of truth for money, kept **strongly consistent** (ACID), with every financial mutation **idempotent**.
- **Event sourcing / outbox pattern**: financial state changes emit events that drive balances, notifications, reporting, and webhooks — events are the durable record of what happened.
- **Retry + dedup at multiple layers**: network retries, webhook retries, and client retries are all deduplicated via ids/idempotency keys.
- A **double-entry ledger** under the hood for every charge/refund/transfer so money balances reconcile.

## Educational Simplification
> [!note] Simplification
> Model Stripe as: **a strongly consistent payment core holds balances in a double-entry ledger. Every client request carries an idempotency key; the core records the key so a retry returns the original result instead of applying twice. Financial changes emit events (outbox) that asynchronously drive webhooks, reporting, and analytics. Reads you can tolerate stale (reports) are eventual; money is never eventual.** The real system has enormous depth, but idempotent-write + ledger + event-outbox is the transferable idea.

## Problem
Build a payments platform that:
- **never double-charges**, even when networks retry;
- **never loses money or mis-records a balance**;
- lets merchants reliably **know the final state** of every payment;
- scales to **millions of concurrent transactions**;
- integrates with **unreliable external banks** (the real world is eventually consistent and failure-prone).

## Requirements
| Requirement | Constraint |
|-------------|------------|
| **Correctness** | Never double-charge; money reconciles |
| **Idempotency** | Retries safe at every layer |
| **Consistency** | Strong for balances; eventual for derived |
| **Scale** | Millions of transactions |
| **Reliability** | Webhooks/events not lost |
| **Security** | PCI compliance; secrets |

## Architecture
```mermaid
flowchart LR
    C[Client] -->|request + idempotency key| API[API / Gateway]
    API -->|dedup by key| Core[Payment Core]
    Core --> Ledger[(Double-Entry Ledger - strong consistency)]
    Core --> Out[(Outbox / Event Store)]
    Out --> Events[Event Stream]
    Events --> Webhook[Webhooks]
    Events --> Report[Reporting / Analytics]
    Events --> Balance[Balance / Balances Service]
    Core -->|retry + reconcile| Bank[Bank / Network]
    Bank --> Core
```
*Simplified.* The client sends an idempotency key; the payment core dedups retries, applies money to a double-entry ledger (strongly consistent), and emits durable events that asynchronously drive webhooks, reporting, and balances.

## Data
- **Double-entry ledger:** every financial movement posts to at least two accounts (debit/credit) so the books always reconcile — the bedrock of correctness (see [[ACID]] and [[Transactions]]).
- **Idempotency keys stored per request**: the core records the key and the result, so retries return the same outcome.
- **Outbox/event store** as the durable record of financial changes — the source for everything downstream (see [[Event-Driven Architecture]]).
- **Derived/analytics data** (dashboards, reporting) is **eventually consistent** — safe because it's not the source of truth.

## Communication
- **Client → API with idempotency keys:** the key is the contract that makes the unreliable network safe (see [[Idempotency]]).
- **Core → event stream (outbox pattern):** financial state changes become durable events; a transaction's commit and its event emission are atomic.
- **Events → webhooks/analytics:** asynchronous fan-out; webhooks retry with **event IDs** so consumers dedup (see [[Exactly-Once Delivery]]).
- **Core ↔ bank/network:** external calls are **unreliable and eventually consistent**; the core retries, reconciles, and idempotently applies results.

## Scaling
- **Idempotency keys enable safe retries and horizontal scaling:** any API instance can accept a request; the key dedups across instances.
- **Event-driven decoupling** lets webhooks/analytics scale independently of the payment core.
- **Partition the event stream** so consumers scale; order per entity (charge, customer) is preserved via partitioning (see [[Sharding]] and [[Ordering]]).
- **Strongly consistent ledger is the bottleneck:** it's kept small and fast; only money lives there, everything else is eventually consistent.

## Reliability
- **Idempotency = reliability under retries:** network, webhook, and client retries all dedup via ids/keys.
- **Outbox guarantees no lost events:** financial commit and event emission are atomic, so downstream never misses a state change.
- **Webhook retries with event IDs + signatures** ensure delivery and integrity.
- **Reconciliation with banks:** the system detects and corrects mismatches with external networks.
- **Strong-consistency core for money** means balances never diverge.

## Security
- **PCI DSS compliance** for card data — the reason data is minimized and tokenized.
- **Tokenization:** card numbers are replaced with tokens; raw PANs are minimized.
- **Webhook signatures** verify event authenticity to consumers.
- **Secrets management** for API keys (see [[Secrets Management]]).
- **Fraud/risk detection** on transactions.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Correctness | Excellent | idempotent + ledger |
| Consistency | Strong for money, eventual for derived | deliberate |
| Throughput | Good | idempotency enables scale |
| Complexity | High | ledger, outbox, events |
| Latency | Tradeoff | strong consistency costs some speed |
| External dependency | High | unreliable banks |

## Lessons
- **Idempotency is the foundational fix for unreliable networks:** make every mutation keyed so retries are safe — see [[Idempotency]]. It's the single most transferable idea from this case study.
- **Double-entry bookkeeping is the discipline that keeps money reconcilable** — applies to any system that must account for resources.
- **Separate the source of truth (strongly consistent ledger) from derived data (eventually consistent).** Ask "what can afford to be stale?" and keep only that eventual.
- **Use the outbox pattern to atomically commit state + emit events** — it guarantees no lost events and enables reliable webhooks/analytics (see [[Event-Driven Architecture]]).
- **Explicitly model external dependencies as unreliable and eventually consistent**, and design reconciliation around that assumption.

---
> [!info] Related
> [[Case Studies Index]] · [[Uber Case Study]] · [[GitHub Case Study]] · [[WhatsApp Case Study]]
