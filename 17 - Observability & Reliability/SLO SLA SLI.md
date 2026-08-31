---
title: "SLO SLA SLI"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Metrics]]"
  - "[[Observability]]"
  - "[[Alerts]]"
related:
  - "[[Metrics]]"
  - "[[Observability]]"
  - "[[Alerts]]"
  - "[[Incident Management]]"
  - "[[Graceful Degradation]]"
tags:
  - concept
  - sre
  - slo
  - reliability
  - critical
---

# SLO SLA SLI

## Definition
The reliability triple is the difference between "hope" and "engineering":

- **SLI — Service Level Indicator**: a **measurement** of a system behavior (e.g. the fraction of message posts with latency < 400ms, or the availability of the API). *The number you can actually measure.*
- **SLO — Service Level Objective**: the **target** you commit to for that SLI over a window (e.g. 99.5% of posts < 400ms over 30 days). *The number you aim to hit.*
- **SLA — Service Level Agreement**: a **contract with consequences** (typically financial penalties or credits) binding you to deliver the SLO to a customer. *The number you legally owe.*

The relationship: you **measure** an SLI, you **target** it with an SLO, and you **contract** it with an SLA. Critically: **your SLO is usually stricter than your SLA** — you leave an error budget so you can fail within your contract and still satisfy customers. Without SLIs/SLOs, "reliable" is a vague hope; with them it's a governed, error-budgeted decision.

## Why It Exists
"Make it reliable" is meaningless without a definition of "reliable enough." If you aim for 100% uptime you'll over-build (or fake it with counting tricks). An SLO:
- **Defines "good"** with a number, so everyone (engineers, product, ops, customers) agrees what reliability means.
- **Creates an error budget** — a quantified allowance for failure. If you still have budget, you can ship features and take risks; if you've burned it, you freeze new work and stabilize. This turns reliability from an opinion into a **trade-off you make deliberately**.
- **Ties alerts and decisions to it** — alert on error-budget burn, not on noisy thresholds.

It's the central mechanism of **site reliability engineering** and the thing that makes the rest of this stage meaningful.

## Mental Model
Think of a **bank account of allowed failure**:

- **SLI** = your actual spending: "over the last 30 days, 99.4% of posts were < 400ms." The number you measure.
- **SLO** = your budget cap: "target 99.5%."
- **Error budget** = the allowance you may spend: 100% − 99.5% = 0.5% of requests can be slow/failing before you've overrun. The bank balance.
- **Burn rate** = how fast you're spending that budget. If you burn it all in a day, you've had a bad day.
- **SLA** = the contract that says if you overspend (fail the committed number), you owe the customer money/credits.

The rule: **the SLO decides whether a failure matters, and the error budget decides whether you can afford to ship risk** — not an arbitrary uptime goal.

```mermaid
flowchart LR
    M[Measure] --> SLI["SLI: measured behavior"]
    SLI --> Target["Target"]
    Target --> SLO["SLO: 99.5% < 400ms / 30d"]
    SLO --> EB["Error budget: 0.5%"]
    EB --> Decision["Ship features vs stabilize"]
    SLO -. customers .-> SLA["SLA: contractual + penalties"]
```

## SLI: the measurement
A good SLI is **meaningful to users** and **measurable precisely**. Two classic families:
- **Availability** = (good requests / total requests) over a window. Define *good*: "got a correct response without error."
- **Latency** = the fraction of requests that were fast enough (e.g. < 400ms), usually at a high percentile (p99). 

Use **RED** (see [[Metrics]]) to build SLIs: **rate × errors → availability**; **duration → latency**. Be careful: an availability SLI that counts 404s as "bad" or that hides a 1000x error spike behind a long window is a misleading SLI.

## SLO: the target
Pick the SLI and the target and window. Example SLO: *"99.5% of message POST requests return in < 400ms, measured over 30 rolling days."*

- **Target** should reflect what users actually need and what you can sustain — not 99.999% for a chat app that doesn't need five nines.
- **Window** (7d / 30d) decides how you treat spikes — a short window catches recent problems, a long window smooths rare ones.

## SLA: the contract
An SLA is **legally/commercially binding**: failure = **credits, refunds, penalties**. It's usually looser than the SLO. If your SLO is 99.9% you might offer an SLA of 99.9% with credits, but run internal SLO of 99.95% so you rarely trip the SLA. **Never sell an SLA you don't internally track** — and set internal SLO strictly tighter than the external SLA.

## Error budget
> **Error budget = 100% − SLO%.** It's the amount of "bad" you permit.

- If 99.5% is the SLO, 0.5% is the budget (e.g. over 30 days of 10M requests, 50k can be bad).
- **Spend it deliberately**: while budget remains, teams can **deploy features and take risks** (budget = permission to ship).
- **Exhaust it**: you **freeze risky changes, roll back, prioritize stability** — the budget is a forcing function, not a report.

## Burn rate
**Burn rate** = how fast you're consuming the error budget, expressed as multiples of the allowed rate. E.g. if your budget allows 0.5% bad over 30 days, a burn rate of **1** = exactly 0.5% sustained; **10** = 10× that = you'd exhaust the month's budget in 3 days.

| Burn rate | Meaning | When it hurts |
|-----------|---------|---------------|
| ~0 | Fine, budget safe | — |
| 1 | Sustained at the allowed level | You're spending at the limit |
| 10+ | Bad day; budget gone in days | Page NOW |

Alert on **burn rate**, not on noise: e.g. page if burn rate stays > 10 for a few minutes (fast burn), or > 1 for a few hours (slow bleed) — balancing immediacy against false alarms.

## How to pick SLOs (the process)
1. **Identify user journeys** (post a message, read history, deliver real-time).
2. **Pick one or two SLIs per journey** that reflect user-perceived value (latency + availability, maybe throughput).
3. **Set a target you can defend** — look at current p99, your ability to act, and what users tolerate.
4. **Define the window** and start measuring.
5. **Set the internal SLO tighter than any external SLA.**
6. **Track the error budget and burn rate** on a dashboard; alert on burn, not on flapping noise.
7. **Review and tune** — an SLO you never meet is a demand you can't honor; one you never miss is probably too loose to matter.

## Example
The chat app declares: `"99.5% of POST /messages respond within 400ms, measured over 30 rolling days."` SLI = fraction of posts < 400ms. Error budget = 0.5% (over ~5M posts/month, ~25k slow posts allowed). A day with 2% slow posts burns 4 days' budget — the burn-rate alert fires and the team pauses feature deploys, shifts to fixing the DB latency that's driving the tail.

## Code Example
A dashboard/alert expressed as error-budget burn in PromQL:

```promql
# Fraction of requests slower than 400ms (bad fraction)
sum(rate(chat_request_duration_seconds_bucket{le="0.4"}[5m]))
/
sum(rate(chat_requests_total[5m]))

# Compare to SLO (1 - target) and burn rate over a window
sum(rate(chat_requests_total{status_class="5xx"}[1h]))
/
(sum(rate(chat_requests_total[1h])) * 0.005)
```
The top is the measured SLI; a rule alerts when burn over a window exceeds the threshold (e.g. budget consumed in < some days).

## Architecture Example
```mermaid
flowchart TB
    Metrics[Metrics - RED] --> SLI[SLI: latency / availability]
    SLI --> EB[Error budget board in Grafana]
    SLI --> Burn[Burn-rate alert rules]
    Burn --> Page[Page on-call on fast burn]
    EB --> Gating[Feature gates / freeze decision]
    SLO[SLO target] --> EB
    SLA[SLA contract] -. looser .-> Gating
```
Metrics feed SLI; the SLO defines the budget; burn drives alerts and feature gating; the SLA is the external contract the internal SLO protects.

## Tradeoffs
| Decision | Stricter SLO (e.g. 99.99%) | Looser (99%) |
|-----------|-----------|-----------|
| User-visible reliability | Higher | Lower |
| Engineering cost | High (redundancy, chaos) | Lower |
| Error budget | Tiny — rare to deploy | Larger — more shipping |
| Alert sensitivity | High (few slow requests trip it) | Low |
| Realism | Often unattainable | Sustainable |

The sweet spot: **as tight as users need and you can sustain, never tighter than your measurement or your SLA needs** — a pointless 99.99% that forces massive overengineering.

## Common Mistakes
- **SLI that's not user-meaningful** — measuring only the *best* endpoint or counting health-check probes instead of real user requests.
- **SLO set to a myth** (99.999%) with no measurement behind it — you'll burn huge engineering chasing a number you never justified.
- **No error budget or burn alerting** — you have a target but no decision mechanism.
- **The SLA looser than SLO** or absent — you promise reliability you don't manage.
- **Alerting on the error rate directly, not burn** — noisy thresholds vs a budget signal.
- **Not revisiting** — an SLO you can't hit (or never miss) needs tuning.

## When To Use
- **Any user-facing service** — this is how "reliability" becomes decidable, tradeable, and alertable.
- **Multi-team / product gate** — error budget decides when you can ship features vs stabilize.
- **When you have an external contract** — you must know if you're meeting it.
- **Guiding architecture** — SLOs tell you how much redundancy/chaos-engineering to invest in.

## When NOT To Use It
- **A tiny internal script** — an SLO is overkill where no user contract exists.
- **Before you have reliable measurement** — an SLO built on a broken SLI is fiction; instrument first.
- **When you'll ignore the error budget anyway** — a target you don't govern is a number, not an SLO.

## Related Concepts
- [[Metrics]] — provide the SLI measurements.
- [[Observability]] — how you actually measure behavior.
- [[Alerts]] — error-budget burn drives on-call pages.
- [[Incident Management]] — what you run when the budget burns.
- [[Graceful Degradation]] — keeping SLIs within budget under failure.

## Case Study
The chat app had an uptime target of "99.99%" and a penalty-bearing SLA, but no measurement. The SRE team rewrote it: measured the **SLI** `fraction of POST /messages under 400ms`, set an **SLO** of 99.5% over 30 days, and kept the SLA at 99.9%. The error budget (0.5%) became the **gate**: teams could ship features while budget remained, and froze deploys + prioritized the DB tail-latency fix once the budget burned. A **burn-rate** alert paged on fast consumption instead of noisy per-request alarms. The lesson: **the SLO turned reliability from a wish (99.99% of the time we hope) into an enforced, tradeable, measured decision** — and the stricter internal SLO absorbed the SLA's margin.

## Explain It Yourself
> Without looking at the note, explain: "What are SLI, SLO, and SLA, and how do they relate?" Then explain what an error budget is and why it lets you ship features.

## Common Wrong Mental Models
- **Wrong:** "An SLO is the same as an SLA."
  **Correct:** An SLI is the measured behavior; an SLO is the target you commit to; an SLA is the contractual commitment to a customer (with penalties). The SLO is typically **stricter** than the SLA so you rarely breach the contract. They form a chain: measurement → target → obligation.
- **Wrong:** "100% uptime is the goal."
  **Correct:** 100% uptime is impossible/unaffordable. The error budget (100% − SLO%) is the *quantified risk you're willing to take*.
- **Wrong:** "An SLO is just a number on a dashboard."
  **Correct:** It's a **decision gate** — while budget remains you can ship; when exhausted you freeze features and stabilize. It turns reliability from a wish into an enforced, tradeable, measured decision.
- **Wrong:** "A stricter SLO is always better."
  **Correct:** A stricter SLO means a smaller error budget and more deploy freezes. Set it to absorb the SLA's margin, not to be arbitrarily strict.

## Scenarios

### Scenario 1: "An uptime target with no measurement"
**Situation:** '99.99% uptime' but nothing measured.

**Reasoning:** A wish, not a decision.

**What you'd do:** Define an SLI (e.g., fraction of POST /messages under 400ms), set an SLO (99.5% over 30 days), and keep the SLA at 99.9%. See the Case Study above.

### Scenario 2: "The error budget is burning"
**Situation:** The budget is being consumed fast.

**Reasoning:** The SLO is at risk.

**What you'd do:** Freeze deploys and prioritize the fix; use a burn-rate alert. See the Case Study above.

### Scenario 3: "I need to decide whether to ship"
**Situation:** A deploy vs reliability tradeoff.

**Reasoning:** The error budget is the quantified risk you're willing to take.

**What you'd do:** Ship while budget remains; freeze when exhausted — no debate needed.

## Progressive Exercises
1. **Beginner:** Explain SLI vs SLO vs SLA.
2. **Intermediate:** Define an SLI and SLO for a chat endpoint.
3. **Advanced:** Set up an error-budget dashboard and a burn-rate alert.
4. **Engineering:** Design the SLO strategy for a chat app: SLI, SLO, SLA, error budget, and deploy gating.

## Reasoning Quiz
<details>
<summary>1. What are the SLI / SLO / SLA and how do they relate?</summary>
SLI is the measured behavior (e.g. % of requests < 400ms). SLO is the target you commit to (99.5% over 30 days). SLA is the contractual commitment to a customer, usually with penalties/credits. You measure an SLI, set an SLO target, and contract an SLA; the SLO is typically stricter than the SLA so you rarely breach the contract. They form a chain: measurement → target → obligation.
</details>

<details>
<summary>2. What is an error budget, and why does it let you ship features?</summary>
Error budget = 100% − SLO% = the allowed amount of bad behavior. Because 100% uptime is impossible/unaffordable, the budget is the quantified risk you're willing to take. While budget remains, you're 'allowed' to deploy and take risk; when exhausted, you freeze features and stabilize. It turns the SLO into a decision gate.
</details>

<details>
<summary>3. Why is the SLO typically stricter than the SLA?</summary>
So you rarely breach the contractual SLA. The stricter internal SLO absorbs the SLA's margin, giving you room to react before customers are affected.
</details>

<details>
<summary>4. Why is '100% uptime' not the goal?</summary>
It's impossible/unaffordable. The error budget is the quantified risk you're willing to take — a tradeable decision, not a wish.
</details>

## Quiz
<details>
<summary>1. What are the SLI / SLO / SLA and how do they relate?</summary>
SLI is the measured behavior (e.g. % of requests < 400ms). SLO is the target you commit to (99.5% over 30 days). SLA is the contractual commitment to a customer, usually with penalties/credits. You measure an SLI, set an SLO target, and contract an SLA; the SLO is typically **stricter** than the SLA so you rarely breach the contract. They form a chain: measurement → target → obligation.
</details>

<details>
<summary>2. What is an error budget, and why does it let you ship features?</summary>
Error budget = 100% − SLO% = the allowed amount of bad behavior. Because 100% uptime is impossible/unaffordable, the budget is the *quantified risk you're willing to take*. While budget remains, you're "allowed" to deploy and take risk; when exhausted, you freeze features and stabilize. It turns the SLO into a decision gate: you spend budget on velocity, and stop spending when the account is empty — no debate needed.
</details>

<details>
<summary>3. Why does your internal SLO tend to be stricter than your external SLA?</summary>
The SLA is contractual and carries penalties; you never want a random bad day to breach it. An internal SLO set stricter than the SLA (e.g. internal 99.9% target, SLA guaranteed at 99.5%) means your error budget absorbs the variance, so you meet the SLA even on a degraded day. The difference between SLO and SLA is a **margin (your own error budget)**, which gives you a buffer before you ever owe the customer credits. That margin is what makes contractual reliability attainable without overengineering to hit 100%.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your new CEO wants a 99.99% uptime SLA "because our competitor promises it," but your chat app is a fast-moving product. Defend a more realistic SLO/SLA strategy: how you'd set the SLI, what target you'd defend, how you'd build the error-budget gate, and how you'd explain to the CEO why chasing a mythical five-nines SLA would be the wrong move.

<details>
<summary>Reference approach</summary>
A senior, reality-anchored answer:
1. **SLI that reflects the user's actual experience** — not host uptime, but the user-facing RED: "fraction of message posts served correctly under 400ms." Measure that, not a generic availability number.
2. **Target a real number you can sustain** — for a chat app, 99.5% (or 99.9%) is defensible; 99.99% means ~53 min/year downtime, requiring redundant multi-AZ everything, active/active, failover tests — enormous cost for a product where users tolerate occasional slow message and where the value is feature velocity.
3. **The budget is the decision** — an SLO with an error budget lets you ship during surplus and stabilize during deficit; a "99.99% forever" target burns all budget and blocks every ship — it becomes a doomsday rather than a budget.
4. **Strict internal SLO, looser SLA** — set internal SLO (99.9%) tighter than the contractual SLA (99.9%), so the error budget absorbs a bad day without breaching the contract, and you only pay credits when truly degraded.
5. **Argue cost/benefit**: the last 0.01% of reliability costs exponentially more (the 4th vs 5th nine). 99.99% requires spending disproportionate effort that (the CEO) would see no user benefit from; instead spend the error-budget on shipping features users want. Reliability is engineered to match value, not to outshine a competitor's sticker. The senior point: **an SLO is a business decision and a budget — pick the number your users actually need and your team can sustain, not a number to win a logo contest.**
</details>

---
> [!info] Next
> [[Alerts]] · Back to [[Software Architecture Roadmap]]
