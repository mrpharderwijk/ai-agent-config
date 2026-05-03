---
name: core-error-handling
description: >-
  Control flow for errors (guards, happy path last, shallow nesting), async/rejection handling, effect cleanup,
  boundary validation, user-safe messages, logging without secrets, and optional typed/custom errors. Use when
  implementing or reviewing error paths in app code, API routes, hooks, and server actions.
---

# Error handling and validation

## When to use

Apply when adding or changing **error paths**, **validation**, **async** code, or **side effects** (listeners, timers, subscriptions) in this repository. For **React** control-flow style (braces on `if`, avoiding `else` chains), align with **`rules/react-common-conventions/SKILL.md`**; this skill focuses on **errors**, **async**, and **data boundaries**.

If another skill could apply to the same change (e.g. **language** vs **error** wording), use **precedence** in **`rules/core-principles/SKILL.md`**—this skill is **row 6**; **row 4** (`typescript-common-conventions`) wins for pure language style, **row 3** (`react-common-conventions`) for component-level flow tied to UI.

---

## Control flow and readability

- Handle **edge cases and failures first** with **guard clauses** and **early returns** so invalid or exceptional states exit quickly.
- Keep the **happy path last** and visually unindented when practical—readers see “what went wrong” first, then the nominal flow.
- **Avoid deep nesting**; prefer **`if` + return** over long `else` / `else if` ladders (see react-common-conventions for the preferred `if` layout).
- Surface **meaningful, user-facing** messages where a human must act or understand what happened; use **stable codes** or **machine-readable** fields in APIs when clients need to branch (without leaking internals).

---

## Typed and custom errors

- Prefer **consistent** error shapes: small **custom `Error` subclasses**, **tagged union** results, or **factory functions** that return the same fields (`code`, `message`, optional `cause`)—match patterns already in the repo before inventing a new scheme.
- Preserve **`cause`** when rethrowing or wrapping so operators can trace failures without exposing that chain to end users.

---

## Async and effects

- **Always** handle **promise rejections**: `try` / `catch` around `await`, `.catch` on floating promises, or let the caller document that it must handle rejection—never leave a rejection **unhandled** on purpose.
- In **`useEffect`** (and similar): return a **cleanup** function for **subscriptions**, **listeners**, **timers**, and **abort** signals so unmount or dependency changes do not leak work or stale updates.
- For **abortable** fetches, tie **`AbortController`** to effect cleanup or user navigation where the codebase already does so.

---

## Validation and untrusted data

- **Validate inputs** at **module boundaries**: HTTP handlers, server actions, public helpers, and parsing of **external** JSON, query params, and DB rows—assume **invalid or hostile** input until validated.
- Do **not** trust **external** sources (request bodies, headers, third-party APIs, env-adjacent config) without **validation**, **normalization**, and **sanitization** appropriate to the sink (DB, HTML, shell, redirects).

---

## Logging, swallowing, and exposure

- Do **not swallow** errors **silently**; at minimum **log** or **propagate** with context the project’s logging/monitoring pattern supports.
- When logging, **omit secrets** (tokens, passwords, PII); log **identifiers** and **safe metadata** only—see `rules/core-principles/SKILL.md` for credential boundaries.
- Do **not** return **internal stack traces** or raw driver/framework messages to **end users** or **public API** clients; map to a **generic** client message and keep detail in **server-side** logs or observability.

---

## Installing with the Vercel skills CLI

From this repository root:

```bash
npx skills add . --skill core-error-handling -a cursor -y
```

List all skills in this repo:

```bash
npx skills add . --list
```
