---
title: "Command Line"
type: concept
stage: "1 - Engineering Foundations"
difficulty: beginner
status: learning
prerequisites: []
related:
  - "[[Linux Basics]]"
tags:
  - concept
---

# Command Line

## Definition
A text interface to the operating system where you issue commands, compose them with pipes, and script automation. The shell (bash/zsh) is the engineer's primary control surface.

## Why It Exists
The GUI is a front door; the shell is the workshop. Scripting, remote servers (SSH), and automation all require composing text commands. Everything in DevOps depends on it.

## Mental Model
The shell reads a line, expands it, runs a program, connects its stdout to the next command's stdin via `|` — a pipeline. `stdin/stdout/stderr` are the three streams.

## How It Works
- Navigation: `ls`, `cd`, `pwd`, `find`.
- Inspection: `grep`, `cat`, `head/tail`, `less`, `wc`.
- Composition: pipes `|`, redirection `>`, `>>`, `2>`.
- Permissions: `chmod`, `chown`.
- Process control: `ps`, `kill`, `fg/bg`.

## Example
```bash
# Count log errors grouped by type, top offenders
grep "ERROR" /var/log/app.log \
  | awk '{print $NF}' \
  | sort \
  | uniq -c \
  | sort -rn \
  | head -10
```

## Common Mistakes
- Piping as an alternative to understanding tools.
- Running destructive commands without reviewing them (`rm -rf`).
- Not quoting paths with spaces.
- Ignoring exit codes and stderr.

## When To Use
Foundational. Every later stage and every lab uses it.

## Related Concepts
[[Linux Basics]] · [[Git]] · [[Debugging]]

## Quiz
<details>
<summary>What does `cmd1 | cmd2` do?</summary>
It connects the standard output of cmd1 to the standard input of cmd2, so cmd2 consumes cmd1's output as a data stream.
</details>

---
> [!info] Review
> Practice in [[LAB — Set Up the Toolchain]].

---
> [!info] Next
> [[Debugging]] · Back to [[Software Architecture Roadmap]]
