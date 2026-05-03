# Repository rules (skills)

This directory holds **agent skills**: self-contained convention docs (`SKILL.md`) that Cursor (and the Vercel skills CLI) can attach to sessions. They describe how to work in this repo—not generic tutorials.

## Installing for Cursor

From the repository root:

```bash
npx skills add . --skill <skill-name> -a cursor -y
```

List skills defined here:

```bash
npx skills add . --list
```

Skill folder names map to `<skill-name>` (e.g. `core-principles`, `react-common-conventions`).

## Precedence when skills overlap

Several skills can apply to the same file (e.g. a `.tsx` route handler with tests). **Do not guess**: use the ordered ladder in **`core-principles/SKILL.md` → [Precedence when skills overlap](core-principles/SKILL.md#precedence-when-skills-overlap)**.

Summary (first matching row wins for its scope):

1. **unit-testing-vitest-jest** — test files and their internal layout.
2. **nextjs-route-handlers** — `app/**/route.ts` (+ return types).
3. **react-common-conventions** — React UI, hooks, effects, Next special defaults.
4. **typescript-common-conventions** — language-level TS/JS in `.ts` / `.tsx` (const-only, `type`/`interface`, semicolons, `switch`, generics, etc.).
5. **core-file-and-filesystem-structure** — paths, kebab-case, module section order, **import tiers** (external → `@/` → relative; value imports then `import type` per tier).
6. **core-error-handling** — errors, validation at boundaries, async cleanup, safe logging vs client exposure.
7. **core-principles** — baseline when nothing else applies.

## Skill index

| Skill | Role |
|--------|------|
| [core-principles](core-principles/SKILL.md) | Stack expectations, safety boundaries, hallucination prevention, **precedence ladder**. |
| [core-file-and-filesystem-structure](core-file-and-filesystem-structure/SKILL.md) | Kebab-case, colocated `*.test.*`, import **tiers**, module order, separation of concerns, cycles. |
| [typescript-common-conventions](typescript-common-conventions/SKILL.md) | `const`/`let`, semicolons, `type`/`interface`, avoid `switch`, braces, naming, type safety; primary scope `.ts` + non-component TS in `.tsx`. |
| [react-common-conventions](react-common-conventions/SKILL.md) | Components, hooks, RORO, Effects guidance (react.dev), memoization discipline, Next default exports where required. |
| [nextjs-route-handlers](nextjs-route-handlers/SKILL.md) | `route.ts` return types, naming, colocation with `route.test.ts`. |
| [core-error-handling](core-error-handling/SKILL.md) | Guards, async/rejections, effect cleanup, boundary validation, errors vs users vs logs. |
| [unit-testing-vitest-jest](unit-testing-vitest-jest/SKILL.md) | Vitest/Jest mocks, Arrange–Act–Assert, RTL patterns, spacing—**overrides** generic module order inside tests. |

## Sanity check (how the set holds together)

- **Single vocabulary:** **Import tiers** (not “grouping”) is the term used in **core-file** and in **typescript-common** when deferring path/import layout to **core-file**—one idea, one label.
- **Single source for `let`:** **typescript-common-conventions** defines **const-only** / no `let`; **react-common** points there in YAML and in the **Do not use `let`** section so the full rule is not duplicated.
- **Error skill and precedence:** **core-error-handling** links to **core-principles** precedence and notes rows **3**, **4**, and **6** so implementers know **react** / **typescript** win for language and UI flow vs error-policy details when those layers differ.
- **Cross-links** between skills are consistent: **nextjs-route-handlers** defers general TS style to **typescript-common**; tests defer layout to **unit-testing**; **react-common** defers import tiers to **core-file**.

Remaining judgment calls (not bugs): strict **no `let`**, **avoid `switch`**, and **always braced `if`** are team choices—documented and consistent.

## Industry alignment (how this compares in practice)

This rule set lines up well with common **professional web** practice, without claiming every line matches every company’s style guide.

**Strong alignment**

- **Boundary validation** and **no trust of external input** (**core-error-handling**) — same family as **OWASP** API hygiene.
- **Safe client errors** (no raw stack traces to users; structured codes) — typical **BFF / public API** practice.
- **React “You might not need an Effect”** and **measure before memo** (**react-common**) — matches current **react.dev** guidance.
- **Explicit types on public surfaces** (handlers, exports, components) — matches **strict TypeScript** teams.
- **Colocated tests**, **RTL-style** queries and **Arrange / Act / Assert** (**unit-testing**, **core-file**) — matches **Testing Library** and **xUnit** structure.
- **Separation of concerns**, **no circular deps**, **named exports** with framework exceptions — matches **modular monolith** and **Next.js** norms.

**Opinionated vs “average” open source**

- **const-only** (no `let`) and **avoid `switch`** are stricter than default ESLint-only repos; still defensible and internally consistent.
- **Import tiers** (value vs `import type` per tier) is more prescriptive than many codebases; it matches teams that use **automated formatters + import sort** deliberately.
- **Unit-testing** skill is **detailed** (mock line shape, spacing)—closer to **mature in-house** standards than a minimal README.

**Out of scope by design**

- Full **DDD**, **CQRS**, **observability vendor** standards, **OpenAPI** lifecycle—intentionally not covered; the skills target this **Next + React + TS** codebase.

Together, the skills form a **layered governance** model: baseline → language → structure → domain (React/Next/errors/tests), with an explicit **precedence** rule—this is how the set **holds up** for AI-assisted and human contributors who read `rules/README.md` first.
