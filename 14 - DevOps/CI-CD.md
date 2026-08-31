---
title: "CI-CD"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Git]]"
  - "[[Docker]]"
  - "[[Testing Strategy]]"
related:
  - "[[GitHub Actions]]"
  - "[[Deployment Strategies]]"
  - "[[Docker]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - ci-cd
---

# CI-CD

> [!abstract] One-line summary
> CI/CD automates the path from **commit to production** — Continuous Integration merges and tests code constantly, Continuous Delivery keeps every change releasable, and Continuous Deployment ships every change automatically — making release a routine, reversible event instead of a risky ceremony.

## Definition
**CI/CD** is a set of practices that automate building, testing, and delivering software:

- **Continuous Integration (CI):** developers merge code into a shared branch frequently; every merge triggers an automated build + test. The goal is to catch integration problems early and keep the main branch always green.
- **Continuous Delivery (CD):** every change that passes CI is automatically built, tested, and made **ready to deploy** to production at any time. Deployment to production is a manual, one-click decision.
- **Continuous Deployment (CD):** the same, but the deploy to production is **fully automated** — every change that passes the pipeline ships automatically.

The pipeline is the mechanism: a staged, automated sequence of build → test → package → deploy → verify.

## Why It Exists
Manual release processes are slow, error-prone, and scary:

- **Integration hell:** merging weeks of parallel work causes conflicts and breakage.
- **Late feedback:** bugs are found days or weeks after they're introduced, when the cause is hard to find.
- **Fear of release:** big-bang deploys are risky, so teams release rarely, which makes each release bigger and riskier — a vicious cycle.
- **No reproducibility:** manual steps differ every time.

CI/CD exists to make **integration cheap and release boring**. If every change is tested automatically and every release is small, reversible, and frequent, then failures are small, fast to find, and easy to roll back. It's the engineering backbone of [[DevOps]].

## Mental Model
**A quality-controlled assembly line with a release gate.** Every part (commit) enters the line. At each station (pipeline stage) an automated inspector (test) checks it; if it fails, it's rejected and never reaches the end. Parts that pass all stations are boxed (packaged) and placed on the "ready to ship" shelf (delivery). A human (or automation) decides when to push the shelf to customers (deployment). The line runs continuously, so there's never a big batch of untested parts piling up.

## How It Works

### Pipeline stages
```mermaid
flowchart LR
    A[Commit / PR] --> B[Build]
    B --> C[Unit Tests]
    C --> D[Integration Tests]
    D --> E[Package / Image]
    E --> F[Staging Deploy]
    F --> G[Smoke / E2E Tests]
    G --> H{Release Gate}
    H -->|manual approval| I[Production Deploy]
    H -->|automated| I
    I --> J[Post-deploy verification]
    J -->|fail| K[Rollback]
```

### The core loop
1. **Trigger:** a push, PR, or schedule starts the pipeline.
2. **Build:** compile code, install deps, build the Docker image.
3. **Test:** run unit, integration, and (optionally) E2E tests. **CI is where testing happens** — every commit is tested, not just release candidates.
4. **Package:** produce an immutable artifact (Docker image tagged with the commit SHA).
5. **Deploy to staging:** a production-like environment for final verification.
6. **Release gate:** manual approval (delivery) or automatic (deployment).
7. **Deploy to production:** using a safe [[Deployment Strategies|deployment strategy]].
8. **Verify + rollback:** health checks; roll back if unhealthy.

### Environments
- **Dev:** developer's machine; fastest feedback.
- **CI:** where tests run on every commit.
- **Staging:** mirrors production (same images, config, data shape) for final checks.
- **Production:** what users see. The pipeline promotes the *same artifact* through each environment — never rebuild for prod.

## Example
A typical CI/CD flow for the chat app:

1. Developer opens a PR. CI runs lint + unit tests.
2. On merge to `main`, CI builds the Docker image, tags it `chat-api:<sha>`, pushes to a registry.
3. The pipeline deploys the image to staging and runs integration + smoke tests against real Postgres/Redis.
4. A human approves promotion to production.
5. Production deploys behind Nginx (blue/green); health checks verify.
6. If health checks fail, the pipeline rolls back to the previous image.

## Code Example
A minimal CI/CD pipeline (GitHub Actions) with build, test, and deploy stages:

```yaml
name: CI/CD
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt
      - run: pytest

  build-and-push:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t chat-api:${{ github.sha }} .
      - run: docker push registry.example.com/chat-api:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: ./deploy.sh ${{ github.sha }}
```

## Architecture Example
The chat app's CI/CD topology:

```mermaid
flowchart TB
    Dev[Developer] -->|push / PR| GH[GitHub]
    GH --> CI[CI: build + test]
    CI -->|image| Reg[Container Registry]
    CI -->|deploy| Stage[Staging]
    Stage -->|approve| Prod[Production]
    Prod -->|health check| Obs[Observability]
    Obs -->|fail| Roll[Rollback]
```

## Tradeoffs
- **Setup cost:** building and maintaining pipelines is real work; it's an investment.
- **Speed vs. coverage:** more tests = more confidence but slower feedback; you must balance the pipeline's runtime.
- **Flaky tests:** a flaky test in CI erodes trust and blocks everyone; you must invest in test reliability.
- **Automation risk:** a bug in the pipeline can deploy bad code faster than ever — you need rollback and verification.
- **Environment drift:** staging must truly mirror production or the pipeline gives false confidence.

## Common Mistakes
- **Testing only at release time, not in CI** — defeats the purpose; every commit should be tested.
- **Rebuilding in production** — the artifact tested in CI must be the one deployed; never rebuild for prod.
- **No rollback path** — shipping fast without a tested revert is reckless.
- **Flaky tests ignored** — a red pipeline that's "usually fine" destroys trust.
- **Huge, slow pipelines** — if CI takes an hour, developers stop waiting and start merging broken code.
- **Skipping staging** — deploying straight to prod without a production-like check.
- **Secrets in pipeline config** — credentials committed in workflow files.

## When To Use
- Any software you deploy to production and change over time.
- Teams that want faster, safer releases and early bug detection.
- When you need reproducible builds and a reliable release path.

## When NOT To Use
- A throwaway prototype or local-only script.
- When there's no production deployment yet and no team to maintain the pipeline.
- When the team isn't ready to act on the pipeline's results (fixing red builds).

## Related Concepts
- [[GitHub Actions]] — a concrete CI/CD implementation.
- [[Docker]] — the artifact CI builds and CD deploys.
- [[Deployment Strategies]] — how CD rolls out changes safely.
- [[Testing Strategy]] — what tests run in CI.
- [[DevOps]] — the culture CI/CD operationalizes.

## Case Study
The chat app's CI/CD: every PR runs lint and unit tests in CI. On merge to `main`, CI builds the `chat-api` Docker image tagged with the commit SHA and pushes it to a registry. The pipeline deploys that exact image to staging, runs integration tests against real Postgres and Redis, then a human approves promotion to production. Production deploys via blue/green behind Nginx; health checks verify the new version; on failure the pipeline rolls back to the previous image. Because the same image flows through every environment, the code tested in CI is byte-for-byte the code in production.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between CI, Continuous Delivery, and Continuous Deployment?" Then explain why testing belongs in CI, not just at release time.

## Common Wrong Mental Models
- **Wrong:** "CI and CD are the same thing."
  **Correct:** CI (Continuous Integration) merges code frequently and runs automated build + tests on every commit. Continuous Delivery keeps every passing change releasable (deploy is a manual one-click). Continuous Deployment automates the production deploy too. The difference is the automation at the final release gate.
- **Wrong:** "Testing only happens at release time."
  **Correct:** Testing belongs in CI so every commit is verified, catching integration bugs when they're cheap to fix — not days later at release.
- **Wrong:** "CI/CD is just about automation."
  **Correct:** It's about **reliability and reproducibility** — the same artifact flows through every environment, so what's tested is what's deployed.
- **Wrong:** "A green build means it's safe to deploy."
  **Correct:** CI verifies build + tests; deployment still needs health checks, rollback, and (for CD) a release gate. Green build ≠ production-safe.

## Scenarios

### Scenario 1: "A bug is found in production that CI should have caught"
**Situation:** An integration bug ships.

**Reasoning:** Testing wasn't in CI, or the pipeline didn't run integration tests against real dependencies.

**What you'd do:** Add unit + integration + smoke tests to CI on every change; only promote artifacts that pass.

### Scenario 2: "The code tested isn't the code deployed"
**Situation:** Prod behaves differently from CI.

**Reasoning:** Different artifacts built in different environments.

**What you'd do:** Build one image tagged with the commit SHA and flow it through every environment — byte-for-byte. See the Case Study above.

### Scenario 3: "A deploy broke production and can't roll back"
**Situation:** A bad deploy with no rollback.

**Reasoning:** No health checks or rollback mechanism.

**What you'd do:** Add health checks, blue/green or canary deploys, and rollback to the previous image. See [[Deployment Strategies]].

## Progressive Exercises
1. **Beginner:** Set up a CI pipeline that runs lint + unit tests on every PR.
2. **Intermediate:** Add integration tests against real Postgres/Redis in CI.
3. **Advanced:** Build a CD pipeline: build image → deploy to staging → health check → promote to prod → rollback on failure.
4. **Engineering:** Design the CI/CD for a chat app: what runs on PR vs merge, artifact flow, environments, and rollback.

## Reasoning Quiz
<details>
<summary>1. What's the difference between CI, Continuous Delivery, and Continuous Deployment?</summary>
CI merges frequently and runs build + tests on every commit. Continuous Delivery keeps every passing change releasable (deploy is a manual one-click). Continuous Deployment automates the production deploy. The difference is automation at the final release gate.
</details>

<details>
<summary>2. Why does testing belong in CI?</summary>
So every commit is verified, not just release candidates. This catches integration bugs the moment they're introduced, when they're cheap to fix, instead of days later.
</details>

<details>
<summary>3. Why should the same artifact flow through every environment?</summary>
So the code tested in CI is byte-for-byte the code deployed to prod. Different artifacts built in different environments cause 'works in CI, breaks in prod'.
</details>

<details>
<summary>4. Why is a green build not enough to deploy?</summary>
CI verifies build + tests; deployment still needs health checks, rollback, and a release gate. Green build ≠ production-safe.
</details>

## Quiz
<details>
<summary>Answer</summary>
CI (Continuous Integration) merges code frequently and runs automated build + tests on every commit to catch integration problems early. Continuous Delivery keeps every passing change releasable, with deployment to production being a manual one-click decision. Continuous Deployment automates the production deploy too — every passing change ships automatically. The difference is the degree of automation at the final release gate.
</details>

<details>
<summary>Answer</summary>
Testing belongs in CI so every commit is verified, not just release candidates. This catches integration bugs the moment they're introduced, when they're cheap to fix, instead of days later. The pipeline should run unit, integration, and smoke tests on every change, and only promote artifacts that pass.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's CI pipeline runs 40 minutes of tests, so developers merge without waiting, and broken code reaches `main` daily. Meanwhile, a flaky integration test fails randomly, and the team has started merging with a red pipeline "because it's usually fine." Design a CI/CD strategy that (1) gives fast feedback on PRs, (2) keeps `main` reliably green, and (3) still catches integration bugs before production. Explain the tradeoffs of your design.

<details>
<summary>Answer</summary>
Split the pipeline into fast and slow tiers: run fast unit tests + lint on every PR (minutes), and run slow integration/E2E tests either in parallel, on merge to `main`, or on a schedule — so developers get quick feedback without waiting 40 minutes. Keep `main` green by making the merge gate the fast tier plus a required integration test on the merge commit, and by quarantining flaky tests: mark them, fix or remove them, and never let a known-flaky test block merges (a red pipeline must be a real signal). Use the same artifact through staging to catch integration bugs before prod. Tradeoffs: fast tier gives less coverage per PR (you rely on the merge-time integration run), and quarantining flaky tests temporarily reduces coverage — but a trustworthy, fast pipeline is worth more than a slow, untrustworthy one.
</details>

## Further Reading
- *Continuous Delivery* (Humble & Farley).
- *Accelerate* (Forsgren, Humble, Kim).
- GitHub Actions / GitLab CI docs.

---
> [!info] Next
> [[GitHub Actions]] · Back to [[Software Architecture Roadmap]]
