---
title: "SQL Injection"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[SQL]]"
related:
  - "[[OWASP Top Ten]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - sql-injection
  - database
---

# SQL Injection

> [!abstract] One-line summary
> SQL injection is executing attacker-controlled text as part of a database query by string-concatenating untrusted input into SQL; the fix is **parameterized queries** (and ORMs that use them), with validation and least-privilege as defense in depth.

## Definition

**SQL injection (SQLi)** is an injection vulnerability where an attacker crafts input that, when concatenated into a SQL statement, **alters the query's structure** — changing the WHERE clause, appending statements, or union-ing additional data. It can leak the entire database, modify/delete rows, or (on privileged accounts) take over the server. It is one of the oldest and most damaging web attacks (the A03 *Injection* category in the [[OWASP Top Ten]]).

The root cause: **confusing data with code**. User input (data) is placed into the SQL text (code), and the database interprets any SQL metacharacters in it as part of the query.

## Why It Exists

Applications commonly build queries by string concatenation:

```
"SELECT * FROM users WHERE username = '" + userInput + "'"
```

The pain before parameterized queries: developers wrote SQL as text and appended user values directly, so any input containing `'`, `--`, `UNION`, `OR 1=1`, or `;` became part of the query. Attackers found they could:
- Bypass login (`' OR '1'='1`).
- Dump all rows (`' UNION SELECT ...`).
- Delete data (`'; DROP TABLE ...--`).
- Enumerate the schema (error messages reveal column names).

The result: countless massive data breaches from a single un-parameterized query. The defense—**separating the SQL structure from the data**—was standardized so that input can never become code.

## Mental Model

SQLi is the **"little Bobby Tables" problem** — a kid named `Robert'); DROP TABLE Students;--` whose name, inserted into a query, deletes the whole table. The core confusion: **the string that looks like a name is being read as SQL commands**. Parameterization fixes this by telling the database: "this value is a *parameter (data)*, never a command." It's the difference between reading a sentence aloud and *executing* it as instructions — you mark which parts are data to be quoted, not instructions to run.

## How It Works

```mermaid
sequenceDiagram
    participant Attacker
    participant App
    participant DB
    Attacker->>App: POST /login username: ' OR '1'='1
    App->>App: builds "SELECT * FROM users WHERE username='' OR '1'='1'"
    App->>DB: executes (attacker-controlled structure)
    DB-->>App: returns all users → attacker "logged in" as first user
```

### Why parameterized queries fix it

```sql
-- VULNERABLE: input is concatenated into SQL text
SELECT * FROM users WHERE username = '${username}' AND password = '${password}'

-- SAFE: input is a bound parameter — structure is fixed, value is data
SELECT * FROM users WHERE username = ? AND password = ?
-- bind: username = "anything' OR '1'='1", password = "..."
```

With the `?` placeholder, the database treats the bound value as **opaque data**. Even if it contains `' OR '1'='1`, the database compares it *as a literal username string* — it cannot alter the query structure.

## Code Example

```python
# VULNERABLE — never do this
def login_vulnerable(username, password):
    sql = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"
    return db.execute(sql).fetchall()

# SAFE — parameterized query
def login_safe(username, password):
    sql = "SELECT * FROM users WHERE username = ? AND password_hash = ?"
    row = db.execute(sql, (username, password_hash)).fetchone()
    return row
```

```typescript
// SAFE — parameterized via a driver (never string-interpolate values into SQL)
import { sql } from "@databases/pg";
const rows = await db.query(
  sql`SELECT * FROM messages WHERE channel_id = ${channelId} AND id < ${cursor} LIMIT ${limit}`
);
```

### Why ORMs help

ORMs (Prisma, SQLAlchemy, Django ORM) build queries through a **typed, parameterized API** instead of raw string SQL, so values are bound by default. They don't *guarantee* safety — you can still call `.raw()`/`query()` with concatenation — but they make the safe path the easy path.

## Architecture Example

```mermaid
flowchart LR
    Input[Untrusted input] --> Validate[Validate type/length/allowlist]
    Validate --> ORM[ORM / parameterized query]
    ORM --> DB[(DB: least-privilege role<br/>no DROP, no admin)]
    Validate --> LOG[Audit / errors not leaked]
```

Defense in depth: parameterization (primary), server-side validation (secondary), and a **least-privilege DB role** that can't `DROP TABLE` even if an injection slipped through (tertiary). Never leak raw DB errors to the client (schema enumeration).

## Tradeoffs

- **Advantage:** parameterization is nearly free, eliminates the entire class, and works with any database; ORMs make it the default.
- **Disadvantage:** raw query builders still allow footguns; some dynamic constructs (dynamic table/column names) can't be parameterized and need allowlisting; legacy string-SQL codebases need migration.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Just use placeholders. |
| Complexity | Low | Same query, bound params. |
| Performance | High | Parameters can be prepared/cached. |
| Scalability | High | No impact. |
| Reliability | High | Deterministic structure. |
| Security | High | Eliminates the class. |
| Operational burden | Low | ORM/driver handles it. |
| Dev experience | High | Easy to do correctly. |

## Common Mistakes

- **String-concatenating/f-formatting user input into SQL** — the root cause.
- Using **raw query methods** (`.raw()`, `.query("...")`) with interpolation when a safe API exists.
- Believing **escaping quotes** is enough — escaping is fragile and incomplete; use parameters.
- Relying on **client-side validation** (attacker bypasses the browser).
- Using a **DB superuser / admin** account for the app — no least privilege, so an injection is catastrophic.
- **Leaking raw database errors** to the client (reveals schema/columns for further attacks).
- Forgetting injection into **ORDER BY, LIMIT, table/column names** — not all are parameterizable; allowlist those.

## When To Use

- **Always** for any query that includes any runtime value, from user input or otherwise — parameterize everything.

## When NOT To Use

- Never concatenate user input into SQL, ever.
- Don't use `SELECT`-heavy stored procedures with dynamic SQL from concatenation as a substitute for parameters.

## Related Concepts

- [[OWASP Top Ten]]
- [[Security Fundamentals]]
- [[Security]]

## Case Study

**The 2017 Equifax breach** began partly from a vulnerability in a component (A06) but the *scale* of the damage was amplified by poor defense in depth. The classic textbook case is **2008 "little Bobby Tables"**-style hacks, but the modern lesson is **2015 British telecom / "SQLi still #1"**: teams keep getting breached through one un-parameterized query. The pattern is universal: a single search box or login field with string-SQL that lets an attacker `UNION SELECT` the password hashes or dump customer records. The reliable, repeatable fix — parameterized queries in an ORM, plus a least-privilege DB role and no leaked errors — turns a would-be total compromise into a non-event.

## Quiz

<details>
<summary>1. What is the root cause of SQL injection?</summary>

Confusing data with code: untrusted input is concatenated into SQL text, so the database interprets metacharacters in the input as part of the query structure.
</details>

<details>
<summary>2. Why does a parameterized query prevent SQLi even when the input contains SQL metacharacters?</summary>

The `?` placeholder fixes the SQL structure; the bound value is treated as opaque data, not executable text. So `' OR '1'='1` is compared as a literal string and cannot change the query.
</details>

<details>
<summary>3. Give an example input that breaks a string-concatenated login query, and why it works.</summary>

`' OR '1'='1` — inserted into `WHERE username='...'` it becomes `WHERE username='' OR '1'='1'`, always true, returning rows and letting the attacker authenticate as the first user.
</details>

<details>
<summary>4. Why do ORMs help, and do they guarantee safety?</summary>

ORMs build queries through a typed, parameterized API, making the safe path the default. But they don't guarantee safety — calling raw/query methods with string interpolation re-opens the hole.
</details>

<details>
<summary>5. What are two defense-in-depth layers beyond parameterization?</summary>

Server-side input validation/allowlisting (reject obviously malformed data) and a least-privilege database role (so even a successful injection can't DROP TABLE or access admin), plus not leaking raw DB errors to the client.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app exposes a search API: `GET /search?term=...&sort_by=...&order=asc`. The `term` is properly parameterized. But `sort_by` is a **column name** and `order` is `asc|desc` — these are appended directly into an `ORDER BY` clause, which **cannot be parameterized** (placeholders don't work for identifiers/directions). An attacker sends `sort_by=id; DROP TABLE messages;--`. Design the safe handling of `sort_by` and `order`, and generalize: how do you safely allow *any* dynamic identifier (column name, table name) in SQL?
>
> <details><summary>Reference approach</summary>
> Dynamic identifiers/directions must be **allowlisted**, never concatenated directly from user input. Approach: maintain an explicit mapping of permitted sort columns to known-good column names, e.g. `{createdAt: "created_at", sender: "sender_username", size: "len(body)"}`; if the requested key isn't in the allowlist, **reject (or fall back to default)**, never echo it into SQL. For `order`, map to exactly `ASC`/`DESC` via an allowlist (`"asc" -> ASC`, `"desc" -> DESC`), rejecting anything else. This is the general rule: values → parameters; **identifiers (columns, tables) → allowlist**. Never pass user text directly into any identifier position; treat an unknown key as an error/default. Optionally also run the final query through a static linter in CI that flags string-concatenated identifiers.
> </details>

---
> [!info] Next
> [[SSRF]] · Back to [[Software Architecture Roadmap]]
