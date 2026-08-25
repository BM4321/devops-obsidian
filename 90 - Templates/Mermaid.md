---
title: "Mermaid"
type: reference
stage: "all"
status: learning
related:
  - "[[Architecture Diagrams]]"
tags:
  - reference
  - tool
---

# Mermaid Diagrams in Obsidian

## Definition
A Markdown-native diagramming syntax that Obsidian renders natively (code blocks with ` ```mermaid `). Used throughout this vault for architecture, sequence, ER, and state diagrams.

## Why It Exists
Diagrams explain architecture better than prose and render *inside* Obsidian with no plugin, keeping knowledge and its illustration in one place. See [[Architecture Diagrams]] for *when* to use each type.

## How It Works
```mermaid
flowchart LR
    A[Client] --> B[Server]
    B --> C[(Database)]
```
- **flowchart:** components/data flow.
- **sequenceDiagram:** time-ordered interactions.
- **erDiagram:** entities and relationships.
- **stateDiagram-v2:** states and transitions.

## Common Mistakes
- Over-complex diagrams that obscure the structure.
- Using the wrong diagram type (see [[Architecture Diagrams]]).
- Diagrams that drift out of sync with the real design.

## Quiz
<details>
<summary>Which Mermaid type shows the call order in a "send message" request?</summary>
A sequenceDiagram — it models time-ordered messages between participants.
</details>
