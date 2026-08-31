---
title: "Threat Modeling"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[Backend Architecture]]"
related:
  - "[[Security Fundamentals]]"
  - "[[OWASP Top Ten]]"
  - "[[SSRF]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - threat-modeling
---

# Threat Modeling

> [!abstract] One-line summary
> Threat modeling is the structured practice of enumerating what could go wrong, who could do it, how likely it is, and what you will do about it — done *before* attackers find it for you.

## Definition

Threat modeling is a systematic process to **identify, enumerate, and prioritize threats** to a system, and to drive decisions about mitigations. It turns "be paranoid" into a repeatable method: you draw the system's data flows, define trust boundaries, apply a model like **STRIDE** to each interaction, assess **threat vs risk**, and pick mitigations for the threats worth addressing.

- **Threat** — a *potential* cause of harm: "an attacker can read other users' DMs."
- **Risk** — the combination of **likelihood × impact** of a threat actually materializing. Not all threats are worth mitigating.

## Why It Exists

Without threat modeling, security is a random checklist: you might add a firewall while an authenticated user can delete every message, or encrypt at rest while the plaintext is exfiltrated via an open API. The pain before: **teams discovered vulnerabilities in production, after the data was gone.** Threat modeling forces you to think about *your* specific system's data flows and adversaries before building, so you spend limited security budget where it actually reduces risk — not on fashionable but useless controls.

It also produces a **living artifact**: a written map of trust boundaries and risks that future engineers (and auditors) can reason about.

## Mental Model

Picture a **floor plan of your castle before you build it**. You draw the rooms (components), the corridors (data flows), and mark the **trust boundaries** — the thick walls where data moves from less-trusted to more-trusted space (e.g., the internet into your app, the app into the DB). Then you walk each corridor as a would-be attacker: *if I stood in the public lobby, what could I reach through each door?* STRIDE is your list of attack *types* to check at every door, and risk = "how valuable is that room × how easy is the door to force."

## How It Works

The core method (a common, pragmatic variant of Microsoft's approach):

1. **Decompose.** Draw the system: components, data stores, data flows, trust boundaries.
2. **Enumerate threats per trust boundary using STRIDE:**
   - **S**poofing — pretending to be someone/something else (forging identity).
   - **T**ampering — modifying data in transit or at rest.
   - **R**epudiation — performing an action and denying it (no audit trail).
   - **I**nformation disclosure — leaking data to unauthorized parties.
   - **D**enial of service — making the system unavailable.
   - **E**levation of privilege — gaining more rights than granted.
3. **For each threat, assess risk** = likelihood × impact (e.g., High/Med/Low, or a numeric scale). A threat with low likelihood and low impact is recorded, not fixed.
4. **Choose a mitigation** for each acceptable risk: eliminate, reduce (control), transfer (insurance/WAF), or accept + document.
5. **Validate and iterate** — re-model whenever the architecture changes, and after incidents.

## Example

Trust boundary: **public API → chat backend**. Walk it with STRIDE:

| STRIDE | Threat at this boundary | Risk | Mitigation |
|--------|------------------------|------|------------|
| Spoofing | Attacker forges another user's session | High | Strong session/token auth, rotate leaked keys ([[Sessions]]/[[JWT]]) |
| Tampering | Attacker alters a message in transit | Med | TLS (integrity), digital signatures |
| Repudiation | Admin deletes messages with no trace | Med | Audit logging of sensitive actions |
| Information disclosure | Attacker reads others' DMs via IDOR | High | Authorization checks per object ([[Security Fundamentals]]) |
| Denial of service | Bot floods login | Med | Rate limiting ([[Abuse Prevention]]) |
| Elevation of privilege | Attacker escalates to admin | High | Least privilege, strict role checks |

## Code Example

An authorization check that closes an information-disclosure / elevation risk on a trust boundary — you do not trust the client-supplied ID alone:

```typescript
// GET /channels/:id/messages — an IDOR risk: any logged-in user guessing an ID
app.get("/channels/:id/messages", async (req, res) => {
  const { id } = req.params;
  const user = req.user; // from session/token — server-derived identity

  // Elevation/information-disclosure mitigation: verify membership server-side
  const member = await db.membership.findUnique({ channelId: id, userId: user.id });
  if (!member) {
    return res.status(403).json({ error: "not a member" }); // not 404 — avoid channel enumeration
  }
  const messages = await db.message.findMany({ where: { channelId: id } });
  res.json(messages);
});
```

## Architecture Example

```mermaid
flowchart LR
    Internet[Internet]
    WAF[WAF]
    LB[Load Balancer]
    API[API Backend]
    DB[(Database)]
    KMS[Secret Manager]
    subgraph Trust Boundary A
        Internet --> WAF
    end
    subgraph Trust Boundary B[DMZ / public tier]
        WAF --> LB
    end
    subgraph Trust Boundary C[App tier]
        LB --> API
        API --> KMS
    end
    subgraph Trust Boundary D[Data tier]
        API -->|least-privilege role| DB
    end
```

Each thick line between boundaries is where you apply STRIDE and choose mitigations. A data flow from API → DB crosses the boundary where least privilege and encryption-at-rest matter.

## Tradeoffs

- **Advantage:** focuses effort where risk actually is; produces a reviewable, living document; catches issues at design time when they are cheap.
- **Disadvantage:** costs time up front; is only as good as the model and the team's expertise; risk scoring is subjective; stale if not updated.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | Mostly thinking time + a diagram. |
| Complexity | Medium | Requires decomposing the system clearly. |
| Performance | None | Offline activity. |
| Scalability | High | Scales to any system size (you re-scope to the piece you build). |
| Reliability | Medium | Depends on model freshness. |
| Security | High | Directly reduces real risk. |
| Operational burden | Low | Maintenance of the model document. |
| Dev experience | Medium | Some teams find it tedious if unautomated. |

## Common Mistakes

- Treating threat modeling as a **one-time ceremony** instead of updating it as the system changes.
- Scoring **likelihood × impact** with no data, then fixing everything (or nothing).
- Modeling the "happy path" but ignoring **internal threats** (insiders, compromised service accounts, SSRF paths from your own servers).
- Forgetting **supply chain** and **build pipeline** as attack surface.
- Confusing a **threat** (potential) with a **risk** (likelihood × impact) and over-investing in unlikely, low-impact threats.
- Writing the model *after* the system is built and never acting on it.

## When To Use

- At the **start of a feature/architecture** — cheapest time to find problems.
- Whenever there is a **new trust boundary**: new external integration, new data store, public endpoint, file upload, SSRF-able outbound call.
- Before any security-sensitive change (auth, encryption, payments, admin surfaces).
- As a **review artifact** for audits and incident retrospectives.

## When NOT To Use

- For a tiny internal utility with no external input and no valuable data — full formal modeling is overkill (a short mental pass suffices).
- When you have no design yet and nothing is defined — decompose first.
- In the middle of an active incident — stop the bleeding first; model the lesson afterward.

## Related Concepts

- [[Security Fundamentals]]
- [[OWASP Top Ten]]
- [[SSRF]]
- [[Abuse Prevention]]
- [[Security]]

## Case Study

**The 2013 Target breach** was a textbook threat-modeling failure. Attackers did not hit Target's network — they compromised a **third-party HVAC vendor** and used the vendor's credentials to move into Target's retail network. The trust boundary *between vendor and internal network* was effectively invisible; there was no segmentation (least privilege), no separation between the point-of-sale system and the rest of the network, and no monitoring of the lateral movement. A proper threat model would have drawn a trust boundary around POS systems, marked "compromised third-party vendor" as a realistic threat (spoofing + elevation), and applied network segmentation + strict access control + monitoring at that boundary. Because the model was absent, 40 million card records left the network.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between a threat and a risk, and why does the distinction matter?" Then explain how STRIDE helps you enumerate threats and why trust boundaries are critical.

## Common Wrong Mental Models
- **Wrong:** "A threat and a risk are the same thing."
  **Correct:** A threat is a potential cause of harm; **risk = likelihood × impact** of it materializing. You can't fix every threat — you prioritize by risk and accept/transfer low-risk ones.
- **Wrong:** "Threat modeling is just a checklist at the end."
  **Correct:** It's a structured process (STRIDE, trust boundaries, data flows) done during design, so you find threats before they're expensive to fix.
- **Wrong:** "Trust boundaries are obvious."
  **Correct:** The Target breach showed a third-party vendor crossing an invisible trust boundary. You must explicitly draw boundaries and apply segmentation/access control/monitoring at them.
- **Wrong:** "If it's not in the threat model, it's not a threat."
  **Correct:** A threat model is a snapshot; threats evolve. It's a tool to prioritize, not a guarantee of completeness.

## Scenarios

### Scenario 1: "A third-party vendor compromised the network"
**Situation:** The Target breach — a vendor's credentials moved into the internal network.

**Reasoning:** The trust boundary between vendor and internal network was invisible; no segmentation, no monitoring of lateral movement.

**What you'd do:** Draw a trust boundary around sensitive systems (POS), mark "compromised third-party vendor" as a realistic threat, and apply segmentation + strict access control + monitoring. See the Case Study above.

### Scenario 2: "I can't fix every threat"
**Situation:** Too many theoretical threats to address.

**Reasoning:** You can't fix everything; you prioritize by risk.

**What you'd do:** Use STRIDE to enumerate, then rank by likelihood × impact; accept/transfer low-risk threats. See the Quiz above.

### Scenario 3: "A threat wasn't in the model"
**Situation:** A new attack vector appears.

**Reasoning:** Threat models are snapshots; they evolve.

**What you'd do:** Revisit the model as the system and threat landscape change. It's a living tool, not a one-time deliverable.

## Progressive Exercises
1. **Beginner:** Apply STRIDE to a simple feature (e.g., sending a message) and list one threat per category.
2. **Intermediate:** Draw the trust boundaries and data flows for a chat app; identify where a compromised component could move laterally.
3. **Advanced:** Rank the threats by risk and design mitigations for the top ones.
4. **Engineering:** Produce a threat model for a chat app (auth, messages, presence, federation) with trust boundaries, STRIDE analysis, and prioritized mitigations.

## Reasoning Quiz
<details>
<summary>1. What is the difference between a threat and a risk, and why does the distinction matter?</summary>
A threat is a potential cause of harm; risk = likelihood × impact of it materializing. You can't fix every threat — you prioritize mitigations by risk and accept/transfer low-risk ones.
</details>

<details>
<summary>2. Why are trust boundaries critical in threat modeling?</summary>
They define where trust changes (e.g., between a third-party vendor and your network). The Target breach showed an invisible boundary — without explicit boundaries, segmentation, and monitoring, lateral movement goes undetected.
</details>

<details>
<summary>3. Why is threat modeling a design-time activity, not an end-of-project checklist?</summary>
Because you find threats before they're expensive to fix. Retrofitting security is costly and leaky; modeling during design surfaces threats early.
</details>

<details>
<summary>4. Why is a threat model never 'complete'?</summary>
Threats and the system evolve. A model is a snapshot used to prioritize; it must be revisited as the system and threat landscape change.
</details>

## Quiz

<details>
<summary>1. What is the difference between a threat and a risk, and why does the distinction matter?</summary>

A threat is a potential cause of harm ("someone can read DMs"); risk = likelihood × impact of it materializing. The distinction matters because you cannot fix every theoretical threat — you prioritize mitigations by risk and accept/transfer low-risk threats.
</details>

<details>
<summary>2. Name the six categories of STRIDE and give one example of each in a chat app.</summary>

Spoofing (forged session), Tampering (message altered in transit), Repudiation (admin deletes without trace), Information disclosure (IDOR reads others' DMs), Denial of service (login flood), Elevation of privilege (user escalates to admin).
</details>

<details>
<summary>3. Why should an authorization failure return 403 instead of 404 in the chat-channel example?</summary>

404 reveals whether the resource exists (channel enumeration). Returning 403 for "not a member" avoids confirming a channel's existence to non-members, reducing information disclosure.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app adds a **public "share a link to this message" feature** that renders a short URL and, when fetched, generates a page server-side by fetching a user-provided URL parameter to embed an image preview. Draw the data flow, mark every trust boundary, run STRIDE on it, and identify at least three distinct threats introduced by this single feature. For each, propose a mitigation and a risk rating. What is the most dangerous one?
>
> <details><summary>Reference approach</summary>
> The feature introduces a new trust boundary: *external URL → your server-side fetch*. STRIDE findings: (1) **Information disclosure / SSRF** — the user-provided URL is fetched by your server, so it could reach internal metadata endpoints (169.254.169.254 cloud metadata) or internal services. Highest risk. Mitigate with strict allowlist of URL schemes/hosts, blocking private/internal IP ranges and redirects (see [[SSRF]]). (2) **Spoofing/phishing** — attacker embeds a URL that looks like your domain to trick users; use a neutral preview, never render raw HTML, and CSP. (3) **Denial of service** — attacker makes your server fetch a huge or slow URL; timeout, size limits, and rate limiting. The SSRF is the most dangerous because it can read your cloud metadata / internal network.
> </details>

---
> [!info] Next
> [[OAuth 2.0]] · Back to [[Software Architecture Roadmap]]
