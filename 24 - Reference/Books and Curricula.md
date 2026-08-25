---
title: "Books and Curricula"
type: reference
related:
  - "[[References Index]]"
  - "[[Software Architecture Roadmap]]"
tags:
  - reference
  - books
---

# Books and Curricula

> [!abstract] What this covers
> The books worth reading in full, and *when* to read them. Each entry notes the stage of the roadmap it best supports, so you read the right book at the right time rather than all at once.

## Core Books

| Book | Author | URL | Why it's useful | When to read |
|------|--------|-----|-----------------|--------------|
| Designing Data-Intensive Applications | Martin Kleppmann | https://martin.kleppmann.com/ | The definitive treatment of data systems: storage, replication, partitioning, transactions, and consistency. Builds the mental model for every database and distributed-system decision. | Stage 4 (Databases) and again at Stage 8 (Distributed Systems). |
| Software Architecture in Practice | Bass, Clements, Kazman | https://www.sei.cmu.edu/ | The classic on architecture as a discipline: quality attributes, architectural styles, and how to evaluate designs. Grounds the "defend every decision" principle. | Stage 6 (Software Architecture). |
| System Design Interview | Alex Xu | https://www.amazon.com/System-Design-Interview-Insiders-Guide/dp/1736049119 | A practical, interview-oriented walkthrough of designing real systems (chat, feed, search). Great for building design fluency and practicing tradeoff reasoning. | Stage 15 (System Design) and interview prep. |
| Designing Web APIs | Brenda Jin, Saurabh Sahni, Amir Shevat | https://www.oreilly.com/library/view/designing-web-apis/9781492026914/ | A practical guide to designing clean, developer-friendly APIs: resources, versioning, and documentation. Directly supports the API labs. | Stage 5 (API Design). |
| Site Reliability Engineering | Google (Beyer et al.) | https://sre.google/books/ | Google's SRE handbook: error budgets, SLOs, incident response, and operating large systems. The reference for the Observability & Reliability stage. | Stage 14 (Observability & Reliability). |

## How to Read Them

- **Don't read all at once.** Each book maps to a stage; read it when that stage's labs need it.
- **Read for the mental model, not the details.** The goal is the framework for reasoning, not memorization.
- **Re-read at higher stages.** Kleppmann, in particular, rewards a second pass once you have built real systems.

## Related

- [[References Index]] · [[Software Architecture Roadmap]]
