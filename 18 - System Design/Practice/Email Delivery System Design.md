---
title: "Email Delivery System Design"
type: practice
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
  - "[[Message Queues]]"
  - "[[Retries and Timeouts]]"
related:
  - "[[System Design Practice Index]]"
  - "[[Message Queues]]"
  - "[[Retries and Timeouts]]"
  - "[[Idempotency]]"
tags:
  - practice
  - system-design
  - email
---

# Email Delivery System Design — Exercise

> [!exercise] Exercise
> Design an **email delivery service** (like a lightweight SendGrid): other services submit emails, and your system reliably sends them to recipients through a sending provider (or directly via SMTP). Must handle **transactional** emails (must not be lost — password reset) and **bulk/marketing** (best-effort, big volume). Target **100M emails/day**, with bursts of **10M in a minute** during a campaign. Bounce/feedback handling required.

## Scenario

A high-volume, high-reliability, asynchrony-heavy system. The crux: **delivery to a remote, slow, unreliable, rate-limited external system (SMTP), with retries, feedback loops, and reputation management**. Unlike a DB, "sending" is not idempotent-safe by default and costs sender reputation.

## Requirements (confirm)

- **Functional:** accept an email request, enqueue, deliver to provider/SMTP, handle bounces/complaints (feedback loop), retry with backoff, prioritize transactional over bulk.
- **Scale:** 100M emails/day, burst 10M/min, bursts up to ~160k/sec.
- **NFRs:** transactional = reliable (never silently drop, never deliver duplicates of *critical* ones, but dup is tolerable for bulk); sender **reputation** management (don't get blacklisted); bounded retries with exponential backoff; dead-letter for poison.

> [!hint] Hint
> The bottleneck is the **external delivery step**: SMTP providers rate-limit, throttle, bounce, and fail nondeterministically. Your system's job is to absorb that unreliability with **queues, bounded retries, per-provider rate limiting, and a dead-letter**. It is *not* to do the sending synchronously. Model it as: **API → durable queue → worker → provider → feedback loop.**

## Expected reasoning

You should: separate transactional (high priority, reliable) from bulk (low priority, best-effort) into **separate queues/priorities** so a 10M campaign can't starve password resets; design **durable-at-ingestion** (email request written to a durable log/store before any send attempt) so a crash never loses an accepted email; workers pull, send via provider, **retry with exponential backoff + jitter** on transient failures (bounce/hard-fail → stop; soft-fail → retry); **dead-letter** after N retries; capture **bounce/complaint** feedback to update per-recipient status (so you stop sending to bad addresses and protect reputation); **dedupe** transactional emails (idempotency key) but allow the retry-dup for bulk.

## Evaluation criteria

- [ ] Separated transactional vs. bulk priority.
- [ ] Made ingestion **durable** (queue before send, so nothing lost on crash).
- [ ] Designed retries with backoff and **dead-letter**.
- [ ] Handled the **bounce/complaint feedback loop** (reputation).
- [ ] Estimated volume and the burst queue load.
- [ ] Covered a failure (provider down, queue growth) and its degradation.

## Reference solution

> [!note] Reference — attempt it yourself first
>
> **Clarify:** transactional must be reliable, bulk best-effort; external SMTP is the unreliable, rate-limited, high-latency dependency; reputation matters.
>
> **Estimate:**
>
> | Metric | Value |
> |--------|-------|
> | Emails/day | 100M |
> | Burst | 10M/min ≈ ~160k/s peak |
> | Retry amplification | ×2–3 (soft bounces) |
> | Provider throughput | provider-defined per second — a real cap |
>
> **Bottleneck:** the **external provider** is a rate-limited, flaky dependency — everything else must buffer/retry around it without blowing up its limits.
>
> **Design:**
> - **Durable ingestion:** accept email → append to a durable log/queue (Kafka-style or a durable DB-backed queue) *before* any send. Nothing is lost on crash.
> - **Priority queues:** transactional and bulk in **separate** partitions/queues; workers **always drain the transactional tier first** so a 10M campaign can't starve a password reset.
> - **Workers:** pull, send via provider/SMTP, mark result. Transient failures (soft bounce, 4xx, timeout) → **retry with exponential backoff + jitter**; permanent (hard bounce, 5xx, invalid address) → **dead-letter / log** and stop retrying.
> - **Feedback loop:** read **bounce/complaint** reports → update per-recipient status and **suppress** future sends to invalid/blocked addresses → this protects **sender reputation** (the real currency).
> - **Dedupe:** an `email_id`/idempotency key on ingestion so a retry of the *accept* doesn't create a duplicate; the *send* itself is at-least-once (fine for bulk).
>
> ```mermaid
> flowchart TB
>     SRC[Email requests] --> LOG[(Durable log)]
>     LOG -->|transactional| TQ[(Transactional queue)]
>     LOG -->|bulk| BQ[(Bulk queue)]
>     TQ --> W[Workers]
>     BQ --> W
>     W -->|send / retry backoff| SMTP[(Provider / SMTP)]
>     SMTP -->|bounce/complaint| FB[Feedback]
>     FB --> SUPPRESS[(Reputation / suppression store)]
>     SUPPRESS --> W
>     W -. N failures .-> DL[(Dead-letter)]
> ```

<details>
<summary>Why durable-at-ingestion (one-liner)</summary>
Email is a fire-and-forget external op you can't be sure succeeded; if you only enqueue-in-memory and crash, you lose a password reset. Writing the request durably *before* any attempt means a crash only re-queues, never loses — reliability at the cost of one durable append.
</details>

## Quiz

<details>
<summary>1. Why do you need BOTH a durable log at ingestion AND exponential-backoff retries at delivery?</summary>
The durable log makes the email **impossible to lose** (crash-safe, nothing lost). Retries-with-backoff make the email **eventually delivered** despite the provider's transient failures. They solve different problems: the log is durability of the request; retries are robustness of the *delivery attempt*. Neither alone gives "reliable": the log without retries fails on provider flake, retries without the log lose the email on your own crash.
</details>

<details>
<summary>2. Why does the bounce/complaint feedback loop matter more than raw send volume?</summary>
Sender **reputation** is a scarce resource — providers blacklist senders whose addresses bounce or get complaints, which *silently kills* delivery for everything (even legitimate mail). A feedback loop that detects invalid addresses and complaints and **suppresses** future sends keeps reputation high so the *legitimate* email actually lands. It's the difference between "we sent it" and "it arrived."
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A single provider throttles you hard during a campaign burst, and you have **two** providers you could route through, but a recipient must receive each email **exactly once** across both. Design **provider routing** (how you pick provider per email, e.g., by recipient domain so a domain's bounces don't poison everyone) and **duplicate protection** so that splitting across providers and retrying across them can't double-send. Name the tradeoff between **throughput** (using both providers) and **ordering** (deterministic routing).

<details>
<summary>Reference reasoning</summary>
Route **by recipient domain / provider affinity** — all mail for `outlook.com` goes to the configured provider for that domain, so (a) you can rate-limit per provider independently, and (b) a bounce/spam issue on one provider affects only the domains on it. For **exactly-once across providers**: the email is assigned an immutable **message_id** and a chosen provider at enqueue; a **delivery-state store** records `(message_id → provider, status)`; workers consult it and **never re-send to a different provider** for the same id — a retry goes back to the *same* provider with the *same* message_id, which the provider (SMTP/SES) can dedupe. The trade-off: routing by domain **reduces** you to using one provider per domain (less aggregate burst throughput than sending everything everywhere), but it's what lets you dedupe reliably and isolate reputation. If you need more peak, you split *by message*, not domain — but then you must hold the exactly-once key more strictly (a global idempotency store), which is the price.
</details>

## Further Reading
[[Message Queues]] · [[Retries and Timeouts]] · [[Idempotency]] · [[Exactly-Once Delivery]]

---
> [!info] Next
> [[System Design Practice Index]] · Back to [[Software Architecture Roadmap]]
