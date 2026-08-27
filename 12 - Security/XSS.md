---
title: "XSS"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[HTTP]]"
related:
  - "[[CSRF]]"
  - "[[Sessions]]"
  - "[[OWASP Top Ten]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - xss
  - web
---

# XSS (Cross-Site Scripting)

> [!abstract] One-line summary
> XSS lets an attacker inject and execute **JavaScript in your origin** — stealing sessions, tokens, and data — by feeding untrusted input into a page that is rendered without escaping; the cure is output encoding, a strong Content-Security-Policy, and never inserting untrusted HTML.

## Definition

**Cross-Site Scripting (XSS)** is an injection vulnerability where an attacker gets their own **JavaScript to run in the victim's browser, in the application's origin/trust context**. Because it runs with the victim's privileges (same cookies, same origin), it can read the victim's session cookie, make authenticated requests on their behalf, steal tokens, or deface the page. There are three flavors:

- **Stored (persistent)** — attacker saves malicious script on the server (e.g., a chat message, comment, profile field); every viewer runs it.
- **Reflected** — attacker crafts a URL containing the script; the server reflects it in the response; victim must click the link.
- **DOM-based** — the script is injected and executed entirely client-side by JavaScript manipulating the DOM (no server involvement).

## Why It Exists

Web apps render user-provided data into HTML all the time: a username, a chat message, a search query echoed back. Browsers interpret certain characters (`<`, `>`, `&`, `"`, `'`) as markup. The pain before proper escaping: **any place a user's input is inserted into a page without encoding becomes a place an attacker can run code in your users' sessions.** Because the code runs in *your* origin, it bypasses the same-origin protection that would otherwise stop cross-site access — the attacker effectively becomes the logged-in victim.

This is especially severe for a chat app: one stored XSS in a message means *every* viewer of that message runs attacker code with *their* session — a worm-like compromise of the whole user base.

## Mental Model

A page is like a **script that the browser reads as instructions, not text**. If you let a user drop in a sentence that happens to contain HTML, the browser reads the *markup* part as instructions — "run this code" — not as the words they typed. XSS is **confusing data for code**: the attacker's input is treated as executable instructions instead of inert text. The defense is to make sure the browser always treats user input as **data (text), never code** — by encoding it — and to give the browser a policy (CSP) that refuses to run inline/unknown scripts even if one sneaks in.

## How It Works

### Stored XSS (the dangerous one for chat)

```mermaid
sequenceDiagram
    participant Attacker
    participant App
    participant Victim
    Attacker->>App: POST /messages { body: "<script>fetch('/api/session')...</script>" }
    App->>App: stores message raw (no escaping) in DB
    Victim->>App: GET /channel (renders messages)
    App-->>Victim: page includes the raw <script>...
    Victim->>Victim: executes attacker's JS with victim's session
    Victim->>Attacker: exfiltrates session cookie / token / data
```

The attacker's script runs **in the victim's origin** — it can call `document.cookie`, read the app's own API, and send the victim's session to the attacker. Because it's stored, it hits every viewer.

### DOM-based XSS

```javascript
// vulnerable: taking untrusted input and injecting it as HTML
const params = new URLSearchParams(window.location.search);
const name = params.get("name");                    // attacker controls this
document.getElementById("greeting").innerHTML = "Hello " + name;
// if name = "<img src=x onerror=alert(document.cookie)>" → XSS runs client-side
```

### The attack primitives

An attacker's payload runs `document.cookie` (session theft — see [[Sessions]]), calls the app's API as the victim (CSRF-like, but with full access), or steals JWTs from storage/localStorage.

## Code Example

Safe rendering — **always escape on output** (the exact encoder must match the context: HTML, attribute, JS, URL, CSS):

```javascript
// SAFE: use textContent, not innerHTML — no markup is interpreted
function renderGreeting(name) {
  const el = document.getElementById("greeting");
  el.textContent = "Hello " + name;   // name's "<script>" shows as literal text
}

// SAFE: use a framework that auto-escapes (React/Vue text interpolation)
// React:  {name}   → React escapes by default; never use dangerouslySetInnerHTML with untrusted data
```

```python
# Python side: a template engine auto-escapes by default (e.g., Jinja2 {{ }})
# render_template("hello.html", name=user_supplied_name)
# {{ name }} is escaped → <script> becomes &lt;script&gt; → shown as text
```

## Architecture Example

```mermaid
flowchart LR
    Input[User input] --> Validate[Validate / allowlist]
    Validate --> Store[(Store as data)]
    Store --> Render[Render with output encoding per context]
    Render --> Browser[Browser]
    Browser --> CSP[Content-Security-Policy: no unsafe-inline / no unknown scripts]
```

The two independent defenses: **encode on output** (input is always data) **and CSP** (even if a script sneaks in, the browser refuses to run it).

## Tradeoffs

- **Advantage:** preventing XSS is cheap and high-value; CSP is a strong second layer; encoding is automatic in modern frameworks.
- **Disadvantage:** escaping is **context-sensitive** (one encoder doesn't fit all), CSP can break legitimate inline scripts/analytics, and it requires care on every rendering path — easy to miss one.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Encoding + headers; framework defaults. |
| Complexity | Low-Medium | Must match encoder to context. |
| Performance | Low impact | Encoding is cheap. |
| Scalability | High | Stateless. |
| Reliability | Medium | CSP may need tuning to avoid breaking features. |
| Security | High | Core defense. |
| Operational burden | Low-Medium | Maintain CSP, audit unsafe sinks. |
| Dev experience | Medium | Frameworks help; raw DOM is where mistakes live. |

## Common Mistakes

- Using **`innerHTML`** (or `dangerouslySetInnerHTML`/`v-html`) with any untrusted data.
- Escaping **for the wrong context** — e.g., HTML-encoding when the value is inserted into a JS string or attribute, where different escaping is needed.
- **No CSP**, or a CSP with `unsafe-inline` / `'unsafe-eval'` that defeats its purpose.
- Rendering **stored user content as raw HTML** ("we sanitize with a filter") — sanitizers are hard to keep correct; prefer treating it as data.
- Only defending **server-rendered** output while forgetting client-side `innerHTML`/`eval` sinks (DOM XSS).
- Forgetting that **URLs and attributes** (`javascript:`) also need encoding/validation.

## When To Use

- **Always** apply output encoding and a CSP on any web app that renders user or any untrusted input.
- Use a framework's **automatic escaping** as the default, and only break out of it with extreme caution.

## When NOT To Use

- Don't use a **CSP as the only defense** — it's a backstop; still encode on output.
- Don't rely on **client-side-only validation** (attacker bypasses the browser) — validate/encode server-side too.

## Related Concepts

- [[CSRF]]
- [[Sessions]]
- [[OWASP Top Ten]]
- [[Security]]

## Case Study

**Samy (2005 MySpace worm)** — the classic stored XSS. Samy Kamkar posted a profile that contained a self-propagating XSS payload. Anyone who viewed Samy's profile executed the script, which added "samy is my hero" to their profile *and* copied the payload to their own profile, so it spread to everyone who viewed *their* profiles. It hit over 1 million users in a day. The root cause: MySpace filtered some tags/attributes but not others, and the escaping was incomplete — a reminder that **filtering/sanitizing untrusted HTML is fragile**; treating user content as data + strong CSP is the robust defense. For a chat app, the same vector means one malicious message could spread through every channel.

## Quiz

<details>
<summary>1. What is the difference between stored, reflected, and DOM-based XSS?</summary>

Stored: attacker saves the script on the server, every viewer runs it. Reflected: attacker crafts a URL with the script, server reflects it, victim must click it. DOM-based: injection/execution happens entirely client-side via DOM manipulation, no server involvement.
</details>

<details>
<summary>2. Why is XSS so damaging that it effectively "becomes" the victim?</summary>

Because the injected script runs in the victim's origin with the victim's cookies/session/privileges, so it can steal the session cookie, read JWTs, and make authenticated requests as the victim — bypassing same-origin protection.
</details>

<details>
<summary>3. What is the primary defense, and why must the encoder match the context?</summary>

Output encoding (escape on every insertion), treating input as data. The encoder must match the context because HTML, attributes, JS strings, URLs, and CSS each need different escaping — one encoder doesn't protect all contexts.
</details>

<details>
<summary>4. What is CSP and why is it a "second line of defense"?</summary>

Content-Security-Policy is an HTTP header telling the browser what scripts it may run. It stops unknown/inline/attacker scripts even if encoding is missed — a backstop behind output encoding.
</details>

<details>
<summary>5. Why is client-side validation alone insufficient for XSS defense?</summary>

Attackers control their own requests and bypass the browser's client-side validation entirely. Validation/encoding must be enforced server-side and on output, where the data is actually rendered.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> Your chat app supports **rich-text messages** — users can write bold, italic, links, and even embedded images. Product insists on rich rendering. But any `innerHTML` on message content is an XSS sink. Design a safe rich-text approach. Choose and justify between: (a) allowing users to write and render raw HTML, (b) a sanitizer library, (c) a restricted markup language (Markdown) rendered by the client with a strict allowlist, and (d) storing structured data (JSON) and rendering via a whitelist of elements. Also add the CSP you'd set and explain how it protects even if a payload slips through.
>
> <details><summary>Reference approach</summary>
> Choose (d) store **structured data / a restricted markup** and render via a **strict allowlist**, with CSP as a backstop. Do NOT let users author raw HTML that's then sanitized (sanitizers are fragile and can be bypassed — the MySpace lesson). Design: messages store structured content (e.g., Markdown or a JSON AST) with an explicit allowlist of elements (bold, italic, links, images) and *no* inline handlers, event attributes, `javascript:` URLs, or `target=_blank` without `rel=noopener`. Render client-side with a library that maps only allowed nodes to DOM elements (`createElement`/`textContent`), never `innerHTML` with user strings. Validate/normalize server-side too. CSP: `default-src 'self'; script-src 'self'; img-src 'self' https:; object-src 'none'` — no `unsafe-inline`, so even if an attacker's script reaches the page, the browser refuses to execute it. Combined: allowlist rendering (data, not code) + CSP (no inline script execution) = defense in depth against XSS in rich text.
> </details>

---
> [!info] Next
> [[CSRF]] · Back to [[Software Architecture Roadmap]]
