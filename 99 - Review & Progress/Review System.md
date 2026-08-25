---
title: "Review System"
type: index
stage: "all"
tags:
  - index
  - review
---

# Review & Progress System

> [!abstract] Purpose
> A structured system for reviewing what you've learned, tracking weak areas, and reflecting on projects. Spaced repetition of review + deliberate practice is what turns knowledge into capability.

## How to Use This System
1. **Initial assessment** — before starting, take stock of where you are (see below).
2. **Weekly review** — every week, use the [[Weekly Review Template]].
3. **Monthly review** — every month, use the [[Monthly Review Template]].
4. **After each project** — do a [[Project Retrospective]].
5. **Architecture reviews** — run the [[Architecture Review Checklist]] on each design.
6. Track weak areas continuously in the [[Weak Area Tracker]].

## Initial Assessment
Before starting Stage 1, honestly answer:
- Can I write and test a small program? 
- Can I use Git, Linux, and the command line confidently?
- Can I explain what happens when I load a webpage?
- Can I design a database schema and API?

Score each 1–5. Anything below 3 means spend extra time in that stage's labs.

## The Review Loop
```mermaid
flowchart LR
    Study[Study concept] --> Practice[Do the lab]
    Practice --> Build[Do the project]
    Build --> Review[Weekly review]
    Review --> Weak[Update weak areas]
    Weak --> Study
```

## Stage Review Checklist (do at end of each stage)
- [ ] Completed all stage notes
- [ ] Completed the stage quiz with understanding
- [ ] Completed the lab + verification
- [ ] Completed the project + assessment
- [ ] Update [[Software Architecture Roadmap]] progress
- [ ] Log weak areas in [[Weak Area Tracker]]

---
> [!info] See also
> [[Weak Area Tracker]] · [[Weekly Review Template]] · [[Monthly Review Template]] · [[Home]]
