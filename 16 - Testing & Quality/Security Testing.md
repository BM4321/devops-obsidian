---
title: "Security Testing"
type: concept
stage: "13 - Testing & Quality"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security]]"
  - "[[Testing Strategy]]"
  - "[[CI-CD]]"
related:
  - "[[Security]]"
  - "[[Testing Strategy]]"
  - "[[OWASP Top Ten]]"
  - "[[Threat Modeling]]"
  - "[[CI-CD]]"
  - "[[Testing & Quality]]"
tags:
  - concept
  - testing
  - security-testing
  - sast
  - dast
  - ci-cd
---

# Security Testing

> [!abstract] One-line summary
> Security testing makes finding known vulnerabilities **automated and continuous** — **SAST** (static analysis) and **dependency/vulnerability scans** run in **CI** on every change, **DAST** probes the running app, and **penetration testing** (human + tooling) finds the logic gaps the scanners can't — turning security from an audit into a pipeline gate.

## Definition

**Security testing** is the practice of finding and fixing security weaknesses as a **repeatable, continuous process** rather than an occasional audit. It layers:

- **SAST (Static Application Security Testing)** — analyzes *source code* without running it (Semgrep, CodeQL, Bandit) to find flaws: injection, unsafe crypto, secrets in code, dangerous patterns.
- **Dependency/vulnerability scanning** — checks your libraries for known CVEs (`npm audit`, `pip-audit`, `snyk`, `OSV-Scanner`).
- **DAST (Dynamic Application Security Testing)** — runs against the *running* app like an attacker (OWASP ZAP) probing for live issues: XSS, SSRF, misconfig.
- **Secrets scanning** — catches credentials committed to the repo (gitleaks, detect-secrets).
- **Penetration testing** — human + tooling attempt to *break* the system as an adversary would, finding logic/design flaws that automated tools can't.

The key architectural decision: **how much runs in CI** (SAST, dep-scan, secrets on every PR — fast, cheap, blocking) versus **periodically** (DAST, manual pentest — slower, deeper). It links to [[Security]] as the *verification* half: [[Threat Modeling]] says *what could go wrong*; security testing *checks it's not true*.

## Why It Exists

Bugs that aren't found by correctness tests (see [[Testing Strategy]]) can be **security** bugs, and they're different: a correctness bug breaks a feature; a security bug can be *actively exploited*. Vulnerabilities don't wait for you to run the code — known CVEs in your dependencies are public, and attackers scan for them. And mistakes like committed secrets or an un-SASTed injection are perfectly deterministic and repeatable. Security testing exists to:

1. **Catch known, detectable classes** cheaply and automatically — the majority of exploitable bugs are known patterns.
2. **Intercept vulnerabilities before they reach production**, where they're public and weaponizable.
3. **Make security a feedback loop**, not a one-time checkpoint that decays as code moves.

## Mental Model

Think of security testing as a **layered checkpoint system** at the gates into production:

- **SAST + secrets + dependency scan** = the **airport metal detector** at *every* commit — cheap, fast, catches the known/expected (bad patterns, committed keys, known CVEs). Misses logic and context.
- **DAST** = the *security officer* walking the terminal periodically, probing the running system for real-world behaviors an attacker would use.
- **Penetration testing** = the **adversary game** — someone deliberately tries to break in, finding the things detectors can't (business-logic flaws, chained weaknesses, an auth bypass).

The whole point of CI integration: **the most common flaws are the cheapest to find**, so you find them *before* deploy, automatically, on every PR — not in a quarterly report after the leak.

## How It Works

### 1. SAST in CI (static, no runtime)
Scan source on every PR. It reasons over the code (data-flow of untrusted input into a dangerous sink) to flag injection, weak crypto, hardcoded secrets. Fast enough to block merges.

### 2. Dependency & secret scanning in CI
- `pip-audit` / `npm audit` — diff your lockfile against the CVE database; fail on known-vulnerable versions.
- `gitleaks` / `detect-secrets` — flag any commit that leaks a token/key.

### 3. DAST periodically (dynamic, runtime)
Run a web scanner (OWASP ZAP) against the *running* app (staging) to probe for live XSS, SSRF, header misconfig. Slower → weekly/nightly or pre-release, not per-commit.

### 4. Penetration test periodically (human)
Schedule real pentests (or use them for high-risk changes) to find logic flaws: broken access control, IDOR (using someone else's object ID), chained attacks.

### 5. Route findings
The pipeline makes the *phase* of the fix line up: CI gates block merge; DAST/pentest findings feed the backlog (see [[Threat Modeling]] for prioritization).

## Example

A chat app's CI:
- **Every PR:** `semgrep` SAST + `pip-audit`/`npm audit` + `gitleaks` secrets — any finding **blocks the merge**.
- **Nightly / pre-release:** OWASP ZAP DAST against staging.
- **On major changes:** a manual pentest focused on the new authz / file-upload / realtime surface.

## Code Example

```bash
# CI step — SAST + deps + secrets, block merge on findings
semgrep --config p/security-audit .          # SAST
pip-audit -r requirements.txt                # dependency CVEs (Python)
npm audit --audit-level=high                 # dependency CVEs (Node)
gitleaks detect --redact                      # committed secrets
```

```yaml
# .github/workflows/security.yml — continuous security testing in CI
name: security
on: [pull_request]
jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install semgrep
      - run: semgrep --config p/security --error            # fail on findings
  deps:
    steps:
      - run: pip-audit -r requirements.txt                  # fail on CVE
  secrets:
    steps:
      - run: gitleaks detect --redact --fail-on-unfound     # fail on leak
```

```typescript
// a "dangerous" sink a SAST rule flags — no real fix here, just the pattern
const html = `<div>${userProvidedName}</div>`;  // XSS risk SAST would flag
```

## Architecture Example

```mermaid
flowchart LR
    subgraph CI[Every commit / PR]
        SAST[SAST + secrets + dependency scan]
    end
    subgraph Periodic[Periodic]
        DAST[OWASP ZAP against running app]
        PENTEST[Human penetration test]
    end
    SAST -->|fail| BLOCK[Block merge]
    SAST -->|pass| MERGE[deploy]
    MERGE --> DAILY
    DAILY -->|findings| TRIAGE[Triage via threat model]
    PENTEST --> TRIAGE
```

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low–Medium | SAST/deps cheap; pentests costly. |
| Feedback | High | CVE/secrets/SAST found at the PR, before merge. |
| Reliability | Medium | Scanners miss logic flaws; false positives possible. |
| Coverage | Known classes + running-app probes + human logic | The three layers cover different things. |
| Complexity | Low–Medium | Wiring CI; triaging findings. |
| Operational burden | Medium | Triage queue, tuning rules, periodic pentests. |

**Advantages:** catches most real, known vulnerabilities *automatically before* they ship; dependency/secret detection is high-ROI; turns security into a continuous CI practice, not an audit. **Disadvantages:** false positives/negatives — SAST/DAST can't reason about business logic, so real flaws (authz/IDOR/whole-app abuse) need manual pentests; tooling needs triage to avoid alert fatigue; a scan finding nothing ≠ secure.

## Common Mistakes

- **Running SAST/DAST only occasionally** — a leak caught at release is a bug caught years too late; run the cheap layers on every PR.
- **No dependency scan** — you write secure code but the library has a public CVE; scanners catch it for free.
- **Committing secrets** with no `gitleaks` gate — the leak is then permanent history in git.
- **Only automated, no pentest** — the logic flaws (broken access control, IDOR) are exactly what scanners miss.
- **Ignoring findings / no triage** — a backlog that's ignored is as good as no scan (and worse, false confidence).
- **Relying on security review at the end** — the whole point is catching it in CI, where the fix is cheap.

## When To Use

- **Always** in CI for the cheap, high-ROI layers: SAST, dependency scan, secrets — every PR.
- **Periodically** (nightly/pre-release) for DAST, and **for high-risk changes or before launch** for pentests.
- Whenever you change the **security boundary** (authn/authz, upload, crypto) or add a dependency.

## When NOT To Use

- **Only at the end** of a project (release) — that's a bug you could've caught in every PR.
- As a **substitute for [[Security]] design** ([[Threat Modeling]], authz design) — testing finds *flaws*; it doesn't *design* safe. You need both; pentests assume the architecture is designed with least-privilege etc.
- **Without any CI/triage**, then just a pile of reports.

## Related Concepts

- [[Security]]
- [[OWASP Top Ten]]
- [[Threat Modeling]]
- [[Testing Strategy]]

## Case Study

**The dependency that was a known CVE.** A chat app's CI had unit+integration+E2E but **no security scanning**. A core dependency (a logging lib) had a public CVE that allowed remote code execution (RCE) under a certain header. Weeks after the advisory was published, attackers began scanning for apps using the vulnerable version. When the team finally added `pip-audit`/`npm audit` in CI, the **first PR immediately flagged** the vulnerable version — the fix was one line of `requirements.txt`. The team had been running with a publicly-exploitable CVE that no correctness test could catch. Lesson: **dependency scanning is the cheapest, highest-ROI security test** — a vulnerability is public knowledge, and it's deterministic to detect. Putting SAST + deps + secrets in CI turned a would-be incident into a trivial PR fix.

## Quiz

<details>
<summary>1. What is the difference between SAST and DAST?</summary>
SAST scans static source code without running it (Semgrep/CodeQL/Bandit — injection, crypto, secrets, at the PR). DAST probes the *running* application like an attacker (OWASP ZAP) for XSS/SSRF/misconfig.
</details>

<details>
<summary>2. Which security tests belong in CI on every commit, and why?</summary>
The cheap, fast, high-signal ones: SAST, dependency/CVE scans, and secret (gitleaks) detection — they're fast enough to block merges and catch known, exploitable things before they reach production.
</details>

<details>
<summary>3. Why can't SAST/DAST catch everything, and what covers the gap?</summary>
They can't reason about business logic — broken access control, IDOR, authz bypass. Human **penetration testing** (and thorough threat-modeled test scenarios) find those logic flaws the tools miss.
</details>

<details>
<summary>4. How do you avoid security-test fatigue / false positives?</summary>
Triage findings through the [[Threat Modeling]] priority, tune rules, distinguish real from noise, and fix the highest-impact first. A scan you ignore is as useful as none.
</details>

<details>
<summary>5. Why is scanning dependencies a separate, crucial test?</summary>
Your own code may be secure, but a dependency with a public CVE is a known, exploitable weakness in your app. The scanner (pip-audit/npm audit) matches your lockfile against the CVE database to flag and fix it in CI.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app ships green via unit/integration/API/E2E, but has **no automated security testing**. A recent internal review found: a committed AWS secret in git history, a dependency with a known RCE CVE in the lockfile, and a potential broken-access-control (IDOR) — any logged-in user can read any user's private messages by guessing IDs.
> - Wire the **cheap CI layers** (SAST, dependency scan, secrets gate) into CI with clear gates — show the config and how you'd triage findings.
> - Explain why SAST/DAST *cannot* catch the IDOR, and how you'd test it specifically (a test that uses user B's token to fetch user A's resource).
> - Describe a **pentest** scope for the high-value surface and how it ties back to [[Threat Modeling]]/[[Security]].
>
> <details><summary>Reference approach</summary>
> CI: add a `security` job — `pip-audit`/`npm audit` (fail on CVE), `gitleaks` (fail on committed secret, and scrub the git history), and Semgrep/CodeQL SAST (fail on findings). These run on every PR and block merge — catching the RCE and secrets continuously. The IDOR is a **logic/authorization** flaw scanners can't reason about: write a **functional test** (API test) asserting `GET /users/{alice}/messages` with *bob*'s token returns `403`, and add a DB-level check that reads only Alice's rows — that's an authorization test, not a security scan. For the pentest: scope the authn/authz surface, file upload, realtime WS, and privilege escalation; run on a major change; feed each finding into the threat model to prioritize by likelihood×impact and add it to the CI test backlog. The design layer ([[Threat Modeling]]/[[Security]]) sets up *why* the boundary exists; the pentest and the authz test verify it holds.
</details>

---
> [!info] Next
> [[Observability]] · Back to [[Software Architecture Roadmap]]
