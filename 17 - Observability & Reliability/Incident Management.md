---
title: "Incident Management"
type: concept
stage: "14 - Observability & Reliability"
difficulty: advanced
status: learning
prerequisites:
  - "[[Alerts]]"
  - "[[SLO SLA SLI]]"
  - "[[Observability]]"
related:
  - "[[Alerts]]"
  - "[[SLO SLA SLI]]"
  - "[[Graceful Degradation]]"
  - "[[Observability]]"
  - "[[Failure Modes]]"
tags:
  - concept
  - incident
  - oncall
  - reliability
---

# Incident Management

## Definition
**Incident management** is the structured process for responding to a **high-severity, user-visible failure** — the organized way a team detects, triages, mitigates, resolves, and learns from an outage. It's the difference between "everyone panicking and grepping logs" and "one incident commander, one timeline, clear ownership, calm mitigation, and a blameless postmortem that prevents recurrence." The lifecycle is: **detect → triage → mitigate → resolve → learn**. Blamelessness is the keystone: you learn *what in the system let it happen*, not *who messed up*.

## Why It Exists
When things go wrong at 3am, adrenaline and panic make people *worse*. Two problems dominate: **coordination** (who owns what, who's doing what) and **learning** (how do we make sure this never happens again). Incident management exists to (1) give the response a **shape** — clear roles, escalation, and a decision-making hierarchy — so mitigation is fast and focused; and (2) turn every outage into a **systemic lesson** via a **blameless postmortem**, so the same failure doesn't recur. Without it, you get heroics that repeat the same incidents forever.

## Mental Model
Think of a **hospital emergency department**:

- **Detect** = triage nurse sees a critical patient (an alert fires).
- **Triage** = assess severity, call the right specialist, start the clock.
- **Mitigate** = stabilize the patient first — stop the bleeding, restore service — *before* diagnosing the root cause. You don't fix the root cause of a heart attack while the patient is crashing; you stabilize.
- **Resolve** = the patient is stable; now the deep fix, monitoring, and confirmation.
- **Learn** = a case review — not "who was at fault" but "why did the ER *system* let a patient with these symptoms slip, and how do we prevent it."

The rule: **stabilize first, root-cause second; blame the system, never the person.**

## How It Works — the incident lifecycle
```mermaid
flowchart LR
    Detect[Detect - alert fires] --> Triage[Triage - classify severity]
    Triage --> Mitigate[Mitigate - stabilize / contain / rollback]
    Mitigate --> Resolve[Resolve - verify, monitor]
    Resolve --> Learn[Learn - blameless postmortem]
    Learn --> Act[Action items -> prevent recurrence]
    Act -.-> Detect
```

### 1. Detect
An alert fires (see [[Alerts]]), a dashboard degrades, or a user reports it. Assign an **incident severity**.

### 2. Triage
- **Classify severity** (below) and decide if this is an *incident* (needs coordination) vs a normal ticket.
- **Declare** it, appoint the **incident commander** (IC) — the single decision-maker — and open a **timeline**.
- The IC **delegates** roles (communicator, mitigators) rather than doing all the work themselves.

### 3. Mitigate
- **Goal: stabilize first.** Reduce user impact NOW — rollback a bad deploy, scale out, route around a broken dependency, enable a degraded mode (see [[Graceful Degradation]]), fail over.
- Mitigation is **not** the same as root-cause fixing. You may not know *why* yet; you reduce harm and buy time.
- Keep other engineers from making uncoordinated changes; the IC coordinates.

### 4. Resolve
- Service restored to healthy, user impact over. **Verify** with metrics/SLO, keep monitoring to catch a relapse.

### 5. Learn
- Run the **blameless postmortem** (below) within a few days, while memory is fresh.
- Write the timeline, the root cause, the contributing factors, and **action items** with owners.
- Verify action items actually close.

## Severity levels
| Severity | Impact | Example | Response |
|----------|--------|---------|----------|
| SEV-1 | Total/wide user impact, SLO breached, money lost | Chat down for all users | Full incident, IC, immediate page, comms |
| SEV-2 | Significant partial impact, degraded but not fully down | Message send slow for many | Incident, rapid response |
| SEV-3 | Minor / isolated impact | One user's messages delayed | Ticket, normal hours |
| SEV-4 | No user impact; internal issue | Deploy flaky, dashboard gap | Normal work |

Escalate SEV-1/2 appropriately; a single user or low-impact issue is not an incident.

## The blameless postmortem
A **blameless postmortem** is a written review asking **systemic questions**, never "who did this":
- What **happened** (a factual timeline, not blame)?
- What **triggered** the outage and what **contributed** (the multiple small reasons, not one "cause")?
- Why didn't the **process/controls** catch it?
- What **action items** prevent recurrence, and who owns them?

> [!important] Blameless ≠ no accountability
> Blameless means you don't punish *people* for honest mistakes — because the mistake is usually a **process or design** gap the system allowed. It does **not** mean no responsibility. If someone willfully violated a policy, that's a different matter. Blameless postmortems get people to be honest, which is the whole point.

## Example
The chat app's real-time gateway saturates at 3am and messages stop delivering. Detect: a page from the burn-rate alert. Triage: SEV-1, IC appointed, timeline opened, on-call notified. Mitigate: the IC directs a quick **rollback** to the previous gateway version and scales the gateway out — messages flow again in 12 minutes (stabilized) before anyone finds the root cause. Resolve: verify the SLO is recovering. Learn: postmortem finds the real cause — a malformed message payload made a code path O(n²), and the gateway had no per-message timeout. Action items: add the timeout and a payload size limit, owned by the real-time team, with a follow-up date.

## Code Example
A minimal incident tracker to drive the process:

```python
from dataclasses import dataclass, field

@dataclass
class Incident:
    id: str
    severity: str            # SEV-1..4
    status: str              # detected|triage|mitigating|resolved|postmortem
    commander: str
    timeline: list = field(default_factory=list)

    def note(self, t: str, entry: str) -> None:
        self.timeline.append((t, entry))   # e.g. (ts, "rolled back gateway")

    def mitigate(self, note: str):
        self.status = "mitigating"; self.note(dt.now(), note)

    def resolve(self, note: str):
        self.status = "resolved"; self.note(dt.now(), note)
```
A shared, append-only timeline is the backbone of an incident — it preserves the truth a postmortem needs.

## Architecture Example
```mermaid
flowchart TB
    Alert[Alert - SEV-1] --> IC[Incident Commander]
    IC -->|roles| Comms[Communicator - status page / Slack]
    IC -->|roles| Ops[Mitigators - rollback, scale, degraded mode]
    IC -->|roles| Probe[Investigators - correlate logs/traces]
    Comms --> Users[Customers / status page]
    Ops --> Restore[Restore service]
    Timeline[Append-only timeline] --> IC
    Timeline --> PM[Postmortem]
    PM --> Actions[Action items - owned]
```

## Tradeoffs
| Decision | Stabilize-first | Fix-root-cause-first |
|----------|-----------------|----------------------|
| Time to user recovery | Fast | Slow (may burn time investigating) |
| Root cause clarity | Deferred | Immediate |
| Risk during incident | Low (rolling back) | Higher (patching live) |
| When | Always the first move | After stabilization |

The tension: **speed to restore vs depth of fix**. Professional incident response **stabilizes first** (restore service), then investigates — you don't debug live under fire.

## Common Mistakes
- **No incident commander** — everyone improvising, double-checking, fighting.
- **Mitigating without knowing what you're changing** — uncoordinated changes make it worse.
- **Skipping the blameless postmortem** — the same incident recurs.
- **Blame culture** — people hide the truth, so you never learn the real cause.
- **No timeline** — you can't write an accurate postmortem.
- **Not verifying resolution** — declare victory, SLO still broken.
- **Action items without owners/deadlines** — learnings evaporate.

## When To Use
- **SEV-1 / SEV-2 user-visible outages** — anything that breaks the SLO or user experience.
- **Multi-person response** — when coordination matters more than heroics.
- **After the dust settles, always** — the postmortem, for every meaningful incident.

## When NOT To Use
- **Minor, isolated, non-user-facing issues** — that's a ticket, not an incident.
- **A simple single-cause bug you can fix instantly** — overkill to run a full process.
- **As a blame exercise** — it's learning, not punishment.

## Related Concepts
- [[Alerts]] — what triggers the detect phase.
- [[SLO SLA SLI]] — what defines whether an incident matters.
- [[Observability]] — the data you correlate during triage.
- [[Graceful Degradation]] — how to survive incidents that you can't fully prevent.
- [[Failure Modes]] — the classes of failure you're responding to.

## Case Study
After the chat app's gateway outage, the team's first instinct was to blame the engineer who shipped the payload change. Instead they ran a **blameless postmortem**: the timeline showed no single "bad decision" — the code had *no message-size cap*, the payload changed shape silently, and the gateway had *no timeout*. The fix wasn't "fire the engineer" but **system changes**: a payload cap, a per-message timeout, a canary, and an alert on the gateway's error rate. Six months later a similar payload shape hit the canary, tripped the alert, and rolled back *before* users noticed. The lesson: **blaming people hides the real gap in the system; the blameless postmortem found the systemic holes and fixed them so the same failure became a non-event.**

## Explain It Yourself
> Without looking at the note, explain: "What are the phases of the incident lifecycle, and why do you stabilize before finding the root cause?" Then explain what a blameless postmortem is and why blame is counterproductive.

## Common Wrong Mental Models
- **Wrong:** "Find the root cause before stabilizing."
  **Correct:** You **stabilize first** (roll back, isolate, degraded mode) because user impact is the priority and it buys time; then investigate calmly. Investigating under fire risks uncoordinated changes that make things worse.
- **Wrong:** "Blame the engineer who made the change."
  **Correct:** Blame makes people hide the truth, so you never learn the real root cause. A blameless postmortem finds the systemic holes (missing caps, timeouts, canaries) and fixes them so the failure becomes a non-event.
- **Wrong:** "Blameless means no accountability."
  **Correct:** Blameless does not mean no accountability — it means the fix targets the process/system gap, and willful policy violation is still handled separately.
- **Wrong:** "An incident is over when the system is back up."
  **Correct:** The lifecycle ends with **learn** — a postmortem that prevents recurrence. Restore first, then learn why.

## Scenarios

### Scenario 1: "A gateway outage and the instinct to blame"
**Situation:** A payload change caused an outage.

**Reasoning:** No single 'bad decision' — the system had no message-size cap, no timeout, no canary.

**What you'd do:** Run a blameless postmortem and fix the system: payload cap, per-message timeout, canary, and an alert. See the Case Study above.

### Scenario 2: "The system is down — what do I do first?"
**Situation:** User impact is happening.

**Reasoning:** Stabilize first.

**What you'd do:** Roll back, isolate, or enable degraded mode to restore service; then investigate the root cause calmly.

### Scenario 3: "The same failure keeps recurring"
**Situation:** A repeat incident.

**Reasoning:** The postmortem didn't produce system changes.

**What you'd do:** Ensure the postmortem leads to concrete system fixes (caps, timeouts, canaries, alerts) so the failure becomes a non-event.

## Progressive Exercises
1. **Beginner:** Explain the incident lifecycle phases.
2. **Intermediate:** Walk through a scenario: stabilize first, then investigate.
3. **Advanced:** Write a blameless postmortem that produces system changes.
4. **Engineering:** Design the incident response for a chat app: detection, stabilization, postmortem, and prevention.

## Reasoning Quiz
<details>
<summary>1. What are the phases of the incident lifecycle, and why do you stabilize before finding the root cause?</summary>
Detect → triage → mitigate → resolve → learn. You stabilize first (roll back, isolate, enable degraded mode) because user impact is the priority and it buys time; then you investigate and fix the root cause calmly. Investigating under fire risks uncoordinated changes that make things worse. Restore first, then learn why it happened so it doesn't recur.
</details>

<details>
<summary>2. What is a blameless postmortem, and why is blame counterproductive?</summary>
A blameless postmortem reviews an incident by asking what happened, what contributed, and why the system/controls didn't catch it — without blaming individuals. Blame is counterproductive because it makes people hide the truth, so you never learn the real root cause; it also punishes honest mistakes that the system's design allowed. Blameless does not mean no accountability — it means the fix targets the process/system gap, and willful policy violation is still handled separately.
</details>

<details>
<summary>3. Why do you stabilize before investigating?</summary>
User impact is the priority and stabilizing buys time. Investigating under fire risks uncoordinated changes that make things worse. Restore first, then learn why.
</details>

<details>
<summary>4. What makes an incident 'resolved' vs 'learned'?</summary>
Resolved = service restored. Learned = a postmortem produced system changes (caps, timeouts, canaries, alerts) so the failure doesn't recur. The lifecycle ends with learn.
</details>

## Quiz
<details>
<summary>1. What are the phases of the incident lifecycle, and why do you stabilize before finding the root cause?</summary>
Detect → triage → mitigate → resolve → learn. You **stabilize first** (roll back, isolate, enable degraded mode) because user impact is the priority and it buys time; then you investigate and fix the root cause calmly. Investigating under fire risks uncoordinated changes that make things worse. Restore first, then learn why it happened so it doesn't recur.
</details>

<details>
<summary>2. What is a blameless postmortem, and why is blame counterproductive?</summary>
A blameless postmortem reviews an incident by asking what happened, what contributed, and why the system/controls didn't catch it — without blaming individuals. Blame is counterproductive because it makes people hide the truth, so you never learn the real root cause; it also punishes honest mistakes that the system's design allowed. Blameless does not mean no accountability — it means the fix targets the *process/system* gap, and willful policy violation is still handled separately.
</details>

<details>
<summary>3. How do severity levels guide the response, and when is an incident "over"?</summary>
Severity (SEV-1..4) classifies user impact: SEV-1 = total/wide outage, full incident process with an IC and comms; SEV-2 = significant partial; SEV-3 = minor/isolated; SEV-4 = no user impact. It guides how many people, how immediate, and what escalation. An incident isn't "over" at the mitigation - it's only done after you **verify** resolution against indicators, run the postmortem, and close the action items with owners.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You're called as the senior at 2am: your team's SEV-1 war-room has three engineers, but no one is leading, the API and DB teams are each trying independent fixes, and management is loudly asking for status. Outline exactly what you, as incident commander, do in the first 10 minutes — roles, comms, and the mitigation strategy — and how you'd run the postmortem in a way that prevents recurrence without blame.

<details>
<summary>Reference approach</summary>
A senior response, calm and structured:
1. **Declare the incident and take command.** You are the IC. Open an incident channel and a **timeline**. Your job is not to debug — it's to *orchestrate*.
2. **Appoint roles in the first minute**: one **communicator** (posting regular status updates to the channel and external status page), and **investigators/mitigators** you direct. **Stop the two parallel fix attempts** — uncoordinated changes are the biggest danger; have the API team freeze while the DB lead checks the bottleneck.
3. **Pick the safest mitigation**: restore first. If a recent deploy changed the DB query pattern or a new feature increased load, the IC's instinct is **rollback** to the last known-good and/or **fail-soft/scale-out** to relieve pressure — stabilize users before root-cause. Set a time-boxed check.
4. **Comm in the first minutes**: one short status ("IC named, incident declared, users affected, mitigation = rollback, next check in 5m") every few minutes. Never let status be blank.
5. **At resolution**: run the **blameless postmortem** with the full timeline; ask what the system/process allowed, find the action items (owner+deadline), and confirm closure. Never ask "who did this" — ask "why did our controls let this through," because that's what will stop recurrence.
</details>

---
> [!info] Next
> [[Graceful Degradation]] · Back to [[Software Architecture Roadmap]]
