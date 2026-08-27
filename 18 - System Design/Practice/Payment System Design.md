---
title: "Payment System Design"
type: practice
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Idempotency]]"
  - "[[Exactly-Once Delivery]]"
related:
  - "[[System Design Practice Index]]"
  - "[[Idempotency]]"
  - "[[Exactly-Once Delivery]]"
  - "[[Transactions]]"
  - "[[High Availability Design]]"
tags:
  - practice
  - system-design
  - payments
  - money
---

# Payment System Design — Exercise

> [!exercise] Exercise
> Design a **payment service**: users charge a card (via a payment provider like Stripe) or pay from a wallet; money moves between accounts; you must reconcile balances. Target **10M users, 100k payments/day**, peaks at **2,000 payments/sec**. **Money must never be lost or double-spent** — correctness is absolute, not "best effort."

## Scenario

The correctness-critical system. The core themes: **idempotency** (a retried request must not double-charge), **exactly-once intent** (at-least-once delivery + idempotent effects), **the ledger** (double-entry bookkeeping so money is always provably conserved), and **durability + HA** (a payment accepted must never vanish). Providers are external and flaky — they can fail after debiting, forcing reconciliation.

## Requirements (confirm)

- **Functional:** charge, refund, transfer between accounts (wallet), reconcile with provider, report balance.
- **Scale:** 100k users, 100k payments/day, 2,000/s peak.
- **NFRs:** **durability** (an accepted charge never lost), **correctness** (no double-charge, no lost credit), **idempotency** (retries are safe), **availability** (failover must not cause double-spend), auditability.

> [!hint] Hint
> This is the one design where you may NOT trade correctness for convenience. The classic beginner move is "charge then update balance" as two steps — that's a partial-failure bug (charge succeeds, balance not updated, or worse, retry double-charges). You need: **idempotency keys** so retries are no-ops; a **durable write-ahead (payment intent) recorded BEFORE** calling the provider; and a **double-entry ledger** so the books always balance. Re-read [[Idempotency]] and [[Exactly-Once Delivery]] first.

## Expected reasoning

You should: record a **payment intent** durably (and idempotently) *before* any external charge; call the provider; on success, commit **double-entry ledger entries** (debit one account, credit another) in a **single transaction** so they can't half-apply; use **idempotency keys** so a retried charge returns the original result instead of charging twice; handle **provider ambiguity** (timeout — did it succeed?) via a reconcile/query flow rather than guessing; keep an **audit/event log**; design **balance consistency** (no negative, no double-spend) using transactional constraints. Scale the *ledger* as the source of truth; per-account balance can be a maintained counter but must be consistent with the ledger.

## Evaluation criteria

- [ ] Recorded an idempotent **payment intent** before the external call.
- [ ] Used **double-entry ledger** entries committed atomically (a single transaction).
- [ ] Handled provider **timeout ambiguity** (query/reconcile, not blind retry).
- [ ] Explained how **idempotency keys** prevent double-charge on retries.
- [ ] Estimated ops and storage; justified the durable/consistent store.
- [ ] Described a failure (provider debits but returns timeout) and how you reconcile to exactly-once intent.

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** correctness (no loss, no double-spend) is absolute; provider is external and ambiguous; 2,000/s peak is the volume.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Payments/day | 100k |
> | Peak | 2,000/s |
> | Ledger rows | ~2 per payment (debit+credit) + intent row |
> | Store | a strongly-consistent, durable SQL DB (Postgres) |
>
> **Bottleneck:** **correctness under concurrency** — the risk is not throughput but *partial/duplicate writes* to money. This shapes everything.
>
> **Design:**
> - **Idempotent intent:** `POST /charge` with an **idempotency key** (client-supplied). Record the `payment_intent` row **first, durably, in an UNPROCESSED state** with a **unique constraint on the key**. Any retry with the same key finds the existing row → returns the same result, **never creates a second charge**.
> - **Call provider** (Stripe/PSP) with the key. Provider may timeout after debiting — **unknown outcome**.
> - **Double-entry ledger:** on confirmed success, write `ledger` entries (**debit wallet A / credit wallet B**) in a **single ACID transaction**, linking them. The ledger *always* balances by construction — a sum over all entries is provably zero.
> - **Provider ambiguity (timeout):** do **NOT** blindly retry the charge. Mark the intent as *uncertain* and **query/reconcile** the provider (or a scheduled reconciliation) to learn the true outcome. Only then commit or reverse. This is how you get *exactly-once intent* from an ambiguous external system.
> - **Balance = maintained counter, but validated:** per-account balance is a fast counter for reads, but it's **updated in the same transaction as the ledger** and constrained (no negative) so it can never diverge from the ledger.
> - **Failure:** the durable intent row means a crash after provider-success but before commit is recovered by reconciliation; nothing is silently lost or double-charged.

```mermaid
flowchart TB
    C[Client] -->|idempotency key| API[Payment API]
    API --> INT[(payment_intent, UNIQUE key)]
    API -->|charge with key| PSP[Provider]
    PSP -->|success| Txn[Transaction: ledger debit + credit + balance]
    Txn --> LEDGER[(Double-entry ledger)]
    PSP -->|timeout/unknown| REC[Reconcile / query]
    REC --> Txn
    API -->|retry, same key| INT
```

<details>
<summary>Why idempotency key BEFORE the provider (one-liner)</summary>
A retried payment request would otherwise create a second charge; recording the **intent with a unique idempotency key first** means every retry collapses to the same row and returns the same result — turning at-least-once retries into *exactly-once-intent* without needing a magic "exactly-once" transport.
</details>

## Quiz

<details>
<summary>1. Your provider times out after debiting the card, but you don't know. Why is "just retry the charge" dangerous, and what do you do instead?</summary>
Retrying could **double-charge** the card (the first attempt may have succeeded on the provider's side — you just didn't hear back). Instead you **do not replay**; you treat the intent as *uncertain*, then **query/reconcile** with the provider to learn the true outcome, and commit the ledger accordingly. This turns an ambiguous failure into a determinate, exactly-once outcome.
</details>

<details>
<summary>2. Why is a double-entry ledger strictly safer than just "update both balances"?</summary>
Updating two balances in two separate writes can **partially apply** (debit done, credit lost, or vice versa) and the books silently go out of balance. Double-entry writes **both entries in one ACID transaction**, so they either both commit or neither does, and the total is always provably zero. It converts "money correctness" from a hope into an invariant you can verify by summing the ledger.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A refund must be idempotent, but a refund *on an already-refunded* payment, or a partial refund, must not be silently lost or duplicated. And you need **auditability**: you must later prove every movement of money. Design (1) the refund path's idempotency and its interaction with the original payment's ledger, (2) how you make the ledger **append-only and auditable** (a proof a reviewer can check), and (3) the one concurrency hazard of "read balance, then write" that would let money be double-spent and how you close it.

<details>
<summary>Reference reasoning</summary>
(1) Refunds are idempotent on their **own** key and link to the payment: a refund intent is recorded, then a **ledger reversal** (credit the payer / debit the payee) written in one transaction against the original payment id. Refund-over-refund is blocked because the payment's **refunded amount cannot exceed the charged amount** (a check enforced in the ledger transaction). A retry with the same refund key returns the same result; a retry with a *different* key that would over-refund is **rejected**, not lost. (2) Make the ledger **append-only** (no in-place UPDATE/DELETE) — each entry is immutable, time-ordered, id-referenced; an auditor can walk the log and re-sum balances; the total of all entries must be zero, which is a verifiable invariant. (3) The double-spend hazard is **read-then-write without a lock/constraint**: two concurrent payments each read "balance=100," each write −100, result = 100 not 0. Guard by doing the check-and-decrement **in the same transaction with a row lock or a check constraint** (e.g., `balance >= amount` enforced by the DB on the write), so concurrent reads can't both pass. This is a classic lost-update/serializability fix, not an app-level coincidence.
</details>

## Further Reading
[[Idempotency]] · [[Exactly-Once Delivery]] · [[Transactions]] · [[High Availability Design]] · [[Consistency Models]]

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
