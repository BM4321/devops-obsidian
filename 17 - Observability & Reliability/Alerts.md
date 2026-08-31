---
title: "Alerts"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Metrics]]"
  - "[[SLO SLA SLI]]"
  - "[[Incident Management]]"
related:
  - "[[Metrics]]"
  - "[[SLO SLA SLI]]"
  - "[[Incident Management]]"
  - "[[Observability]]"
tags:
  - concept
  - alerts
  - oncall
  - sre
---

# Alerts

## Definition
**Alerting** is the mechanism that turns telemetry into **human or automated action** — deciding *when* someone gets paged at 3am, *who*, and *with what severity and routing*. An alert is not a notification you send when something looks odd; it's a **deliberate signal that a human decision/action is required now**. Alert design is the discipline of making that signal precise enough to act on, rare enough not to burn out on-call engineers, and routed to the right team. The failure mode is **alert fatigue** — so many noisy, false, or unactionable alerts that real ones get ignored.

## Why It Exists
Monitoring and dashboards are passive — someone must be looking. You cannot watch every metric 24/7, and waiting for a user to report an outage is failing your SLO. Alerts exist so the system **fails loud** and the right engineer is **automatically reached** at the moment action can prevent or limit harm. But every page interrupts a human, so alerting must be engineered: **an alert that doesn't demand a decision or action isn't an alert — it's noise that trains the team to ignore the real ones.**

## Mental Model
Think of a **fire alarm vs a smoke detector chirp**:

- A **good alert** is like the fire alarm: rare, unambiguous, and the correct action (evacuate / page now) is obvious. When it sounds, you drop everything.
- A **bad alert** is the chirp that goes off for a low battery or dust every hour: after a while everyone tunes it out — and the day there's an actual fire, they hesitate.
- The **on-call engineer** is the person whose sleep is spent deciding "is this real, is this mine, do I act now?"

The rules: **alert on symptoms users can perceive and on error-budget burn, not on every odd metric; every alert must be actionable; when in doubt, ticket rather than page.**

## How It Works
```mermaid
flowchart LR
    Metrics[Metrics / SLI] --> Rules[Alert rules]
    Rules -->|fires| AM[Alertmanager]
    AM -->|group & dedupe & route| Router[Routing: severity + team + channels]
    Router -->|severity pager| Page[Page on-call now]
    Router -->|severity ticket| Ticket[File a ticket / chat]
    Router -->|automation| Auto[Auto-remediation]
    Page --> Runbook[Link to runbook / postmortem]
```

### Severity: page vs ticket
| Severity | Meaning | Channel | Action |
|----------|---------|---------|--------|
| **Pager (page now)** | User-visible impact or SLO/error budget actively burning NOW | SMS/phone/push | Interrupt the on-call, investigate |
| **Ticket** | Something needs attention but not immediately | ITSM / chat | Fix during normal hours |
| **Info** | Telemetry, not actionable alone | Dashboard | Nobody paged |

**When to page**: a user-facing degradation or a **burning error budget** (via [[SLO SLA SLI]] burn rate). Everything else — sustained-but-not-urgent, a metric off its baseline, a failed job — is a **ticket**, not a page.

### Routing & grouping
- **Route by team/dependency** — the alert goes to the team that owns the failing component (chat-API, chat-real-time, platform).
- **Group and dedupe** — dozens of alerts from one incident collapse into **one** notification (a single outage shouldn't page 40 times).
- **Silence/acknowledge** — once acknowledged, stop re-paging unless severity escalates.

## Designing a good alert
| Property | Good alert | Bad alert |
|----------|-----------|-----------|
| Actionable | "Do X; here's the runbook" | Just a number |
| Rare enough to notice | Fires a handful of times/wk | Fires 100s/day (ignored) |
| Specific | Names service, user impact, SLO | Generic "something failed" |
| Tied to SLO | Error-budget burn | Arbitrary fixed threshold |
| Measurable outcome | Alert → action → resolved | No next step |

## Common causes of alert fatigue
- **Alerting on the metric, not the action** — every CPU blip pages; most blips are benign.
- **Static thresholds, no burn/trend** — a fixed 95% alert that fires on noise.
- **Too many individual alerts** for one incident (no dedupe/grouping).
- **No severity distinction** — everything pages.
- **Alerting on something you never act on** — dead/alarm clocks.
- **No post-incident cleanup** — the noisy alerts that caused this incident are never retired.

## Example
The chat app's message-delivery SLO is 99.5% < 400ms. Instead of an alert "p95 latency > 200ms," the team alerts on **burn rate**: if the error budget is being consumed 10× faster than allowed for 5 minutes, **page** the real-time on-call with a link to the runbook and the failing dashboard. A single 2-minute Redis blip that doesn't touch the SLO fires *nothing* (ticket at most) — because it isn't a user-visible failure worth waking someone.

## Code Example
A Prometheus alert rule keyed to error-budget **burn rate**, not raw latency:

```yaml
groups:
  - name: chat-alerts
    rules:
      - alert: HighErrorBudgetBurn
        expr: |
          sum(rate(chat_requests_total{status_class="5xx"}[1h]))
          /
          (sum(rate(chat_requests_total[1h])) * 0.005)   # budget allowance
          > 10
        for: 5m
        labels:
          severity: page
          team: chat-api
        annotations:
          summary: "Error budget burning 10x faster than allowed"
          runbook: "https://runbooks.example/chat-error-budget"
```
The alert fires only when the **budget** is being consumed dangerously fast — a deliberate, rare, actionable signal — not on every transient error.

## Architecture Example
```mermaid
flowchart TB
    Prom[Prometheus] --> Rules[Alert rules]
    Rules --> AM[Alertmanager]
    AM -->|page - budget burn / P1| Pager[On-call pagers]
    AM -->|ticket - sustained / P2| ITSM[Ticket queue]
    AM -->|info| Dash[Dashboard]
    Pager --> Runbook[Runbook + postmortem link]
    ITSM --> Normal[Normal-hours handling]
```

## Tradeoffs
| Decision | Page aggressively | Page conservatively |
|----------|--------------------|----------------------|
| Catch problems | Faster | Slower |
| On-call burnout | High (fatigue) | Low |
| False alarms | More | Fewer |
| Risk of missed real | Lower | Higher |
| Trust in alerts | Erodes | Retained |

The balance: **page only what requires action now (user-visible or budget-burning), ticket the rest** — this is the entire art of alert design.

## Common Mistakes
- **Every odd metric is an alert** → fatigue and ignored pages.
- **Static fixed thresholds** instead of error-budget burn.
- **No severity/routing** → wrong people woken or nobody.
- **No dedupe/grouping** → one incident, 40 pages.
- **No actionability** → "CPU high" with no runbook, so nobody acts.
- **Never retiring** bad alerts → permanent noise.
- **Alerting on things you can't change** (external, known) → learned helplessness.

## When To Use
- **Any production SLO-bound service** — to detect user-visible degradation and budget burn immediately.
- **On-call rotation** — to route pages to the right owner 24/7.
- **Automated remediation** — to trigger auto-restart/rollback on a confirmed failure.

## When NOT To Use
- **For things that don't need immediate action** → that's a ticket/dashboard, not a page.
- **As a general-purpose notification system** (every deploy, every job) → that's noise, not alerting.
- **Where the "action" is just observe** → a metric dashboard already observes.

## Related Concepts
- [[Metrics]] — the input to most alert rules.
- [[SLO SLA SLI]] — alert on **error-budget burn**, not raw thresholds.
- [[Incident Management]] — what a page should trigger: the response process.
- [[Observability]] — alerts are the action endpoint of observability.

## Case Study
The chat app's on-call was miserable: every instance CPU peak and DB query-length blip paged someone, and on-call ignored Slack for days. The team redesigned around **burn rate** and **severity**:
- **Page only when** error-budget burn crosses a fast-burn threshold, or a core user path is 100% failing.
- **Ticket** for sustained-but-not-urgent latency, disk, or a single failed job.
- **Grouped + deduped** per incident so an outage produced one page, not a storm.
- Added **runbooks** and retired the noisy static-threshold alerts.

Pager volume dropped 90%, and when a page *did* fire, engineers took it seriously — the real outage was handled calmly because alert fatigue had been eliminated. The lesson: **an alert must be a rare, actionable, SLO-coupled decision — not a notification every time a number wiggles.**

## Explain It Yourself
> Without looking at the note, explain: "What's the difference between a page and a ticket, and when do you use each?" Then explain why alerts should be based on error-budget burn rather than a raw metric threshold.

## Common Wrong Mental Models
- **Wrong:** "Every anomaly should page someone."
  **Correct:** Alerting everything depletes on-call attention (alert fatigue). A page must be a rare, actionable, SLO-coupled decision — not a notification every time a number wiggles.
- **Wrong:** "A raw metric threshold is a good alert."
  **Correct:** A raw threshold (e.g., p95 > 200ms) fires on transient, non-user-visible blips, creating fatigue and ignoring what matters (the user experience). Error-budget burn reflects whether the SLO is at risk.
- **Wrong:** "Pages and tickets are interchangeable."
  **Correct:** A page interrupts a human immediately (user-visible degradation, burning budget). A ticket goes to a queue and is handled in normal hours (disk warnings, single failed jobs). Ticket the rest so pages stay meaningful.
- **Wrong:** "More alerts = more reliable."
  **Correct:** Fewer, meaningful alerts are more reliable — engineers take them seriously and respond calmly.

## Scenarios

### Scenario 1: "Pager volume is overwhelming"
**Situation:** Engineers are paged constantly and ignore alerts.

**Reasoning:** Alert fatigue — everything pages.

**What you'd do:** Page only on user-visible degradation or burning error budget; ticket the rest. See the Case Study above.

### Scenario 2: "A transient blip pages someone at 3am"
**Situation:** A raw threshold fires on a non-user-visible blip.

**Reasoning:** The alert isn't SLO-coupled.

**What you'd do:** Alert on error-budget burn, not raw thresholds, so transients that don't threaten the budget don't page.

### Scenario 3: "A real outage is handled calmly"
**Situation:** A genuine page fires.

**Reasoning:** Alert fatigue was eliminated, so the page is taken seriously.

**What you'd do:** Keep pages rare and meaningful so real outages get calm, focused attention.

## Progressive Exercises
1. **Beginner:** Explain page vs ticket.
2. **Intermediate:** Convert a raw-threshold alert to an error-budget-burn alert.
3. **Advanced:** Set up a burn-rate alert that pages only when the SLO is at risk.
4. **Engineering:** Design the alerting strategy for a chat app: page on budget burn, ticket the rest.

## Reasoning Quiz
<details>
<summary>1. What's the difference between a page and a ticket, and when do you use each?</summary>
A page (P1/pager) interrupts a human immediately — use it only for a user-visible degradation or a burning error budget that demands action now. A ticket goes to a queue/chat and is handled in normal hours — use it for sustained-but-not-urgent issues, disk warnings, single failed jobs. Alerting everything pages depletes on-call attention; ticket the rest so pages stay meaningful.
</details>

<details>
<summary>2. Why should alerts be based on error-budget burn rather than a raw metric threshold?</summary>
A raw threshold (e.g. p95 > 200ms) fires on transient, non-user-visible blips that don't warrant waking someone — it creates fatigue and ignores the thing that matters (the user experience). Error-budget burn measures whether you're consuming the allowed failure allowance faster than planned; it directly reflects whether the SLO is at risk. So you page on budget burn (real user impact), and ignore any transient that doesn't threaten the budget.
</details>

<details>
<summary>3. Why is 'more alerts = more reliable' wrong?</summary>
Alert fatigue makes engineers ignore pages. Fewer, meaningful, SLO-coupled alerts are more reliable — they're taken seriously and handled calmly.
</details>

<details>
<summary>4. What makes an alert 'actionable'?</summary>
It's rare, tied to the SLO/error budget, and demands a specific action — not a notification every time a number wiggles.
</details>

## Quiz
<details>
<summary>1. What's the difference between a page and a ticket, and when do you use each?</summary>
A page (P1/pager) interrupts a human immediately — use it only for a user-visible degradation or a burning error budget that demands action now. A ticket goes to a queue/chat and is handled in normal hours — use it for sustained-but-not-urgent issues, disk warnings, single failed jobs. Alerting everything pages depletes on-call attention; ticket the rest so pages stay meaningful.
</details>

<details>
<summary>2. Why should alerts be based on error-budget burn rather than a raw metric threshold?</summary>
A raw threshold (e.g. p95 > 200ms) fires on transient, non-user-visible blips that don't warrant waking someone — it creates fatigue and ignores the thing that matters (the user experience). Error-budget burn measures whether you're consuming the **allowed failure allowance** faster than planned; it directly reflects whether the **SLO** is at risk. So you page on budget burn (real user impact), and ignore any transient that doesn't threaten the budget. This ties alerts to what your customers actually experience.
</details>

<details>
<summary>3. What is alert fatigue and how do you prevent it?</summary>
Alert fatigue is when so many alerts (especially false or unactionable ones) fire that people begin ignoring them — and then miss the one real outage. Prevent it by: page rarely (only action-requiring, SLO-burn events), ticket the rest, dedupe/group so one incident is one page, route by severity/team, make alerts actionable with runbooks, and retire noisy alerts. The goal: a page is a rare, trustworthy, decision signal — not a recurring chirp.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your on-call is drowning: 200+ alerts a day, most from static thresholds, and engineers admit they check Slack "sometimes." Somewhere in there is a real outage to the 99.5% SLO. Describe a full alert redesign: how you'd choose what to page vs ticket, how you'd dedupe/route, and how you'd reduce to a handful of pages/day — while guaranteeing the real degradation still pages someone.

<details>
<summary>Reference approach</summary>
A senior, systematic answer:
1. **Stop alerting on raw static thresholds.** Replace with **error-budget burn** rules (page when the SLO is being burned at 10x for ~5m, or fast-fail 100% of a user path), plus a handful of true **page** events: service 100% down, SLO error-budget burn, data loss. Everything else becomes a **ticket** or dashboard.
2. **Define severity tiers** (page / ticket / info) and **route by team ownership** so the right group gets it; a chat-API alert shouldn't page the infra team.
3. **Group + dedupe** behind Alertmanager: an incident produces *one* page with a link, not a storm; acknowledge stops repeats.
4. **Make every alert actionable** — runbook link, the failing dashboard, the expected first action. If you can't write an action for it, it's not a page.
5. **Ticket the sustained-but-not-urgent** and **delete the noise**: archive the 200 static alerts, keep the few that drive real decisions, so the page queue is near-empty.
6. **Guarantee the real outage still fires** — because your page rules key on *user-facing SLO burn* and *complete failure* (both of which are irreducible), a genuine outage always pages; you've removed only the churn. The senior point: **alert on decisions (SLO burn, 100% down), not on data; make every page count, and you'll see the real one the moment it appears.**
</details>

---
> [!info] Next
> [[Incident Management]] · Back to [[Software Architecture Roadmap]]
