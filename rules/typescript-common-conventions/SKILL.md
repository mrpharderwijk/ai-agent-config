---
name: typescript-common-conventions
description: >-
  TS/JS language: prefer const (no let), function for pure exports, no semicolons, type over interface,
  avoid switch, braced conditionals, naming, explicit types, no any, safe assertions, generics.
  Primary scope: *.ts and non-component TypeScript in *.tsx; component/hooks/effects → react-common-conventions.
  Paths and import tiers → core-file-and-filesystem-structure.
---

# TypeScript and JavaScript conventions

## When to use

- **Primary scope:** all **`.ts`** files, and **language-level** TypeScript/JavaScript in **`.tsx`** (e.g. **`const`/`let`**, semicolons, **`type`/`interface`**, **`switch`**, generics, assertions, **`function` vs arrow** for top-level utilities, naming for **non-component** symbols).
- **`rules/react-common-conventions/SKILL.md`** owns **React UI concerns**: JSX, **props**/`children`, **hooks**, **Effects**, **`memo` / `useMemo` / `useCallback`**, colocation, rerenders, Next **default exports** for `page`/`layout`/etc., and **`if`** branch **layout** in render paths (guards, early returns) where it is tied to component structure.
- **`rules/core-file-and-filesystem-structure/SKILL.md`** owns **paths**, **module section order**, **import tiers** (external → `@/` → relative, with value vs `import type` per tier), **cycles**, and **concern split** at the file level (test files defer to **`rules/unit-testing-vitest-jest/SKILL.md`**).

---

## Language: do not use `let`

- Prefer **`const`** everywhere. If a value must be reassigned, **restructure** (smaller scopes, early returns, a reducer, or a new `const` in a nested block) instead of widening mutability with **`let`**.

---

## Syntax and style

### Functions

- Prefer **`function name() { … }`** for **top-level** and **exported** **pure** functions and utilities (clear hoisting, readable stack traces). **Arrow functions** are fine for **short callbacks**, **`map`/`filter`**, or when a library expects an inline function.
- Inside React components, follow **`rules/react-common-conventions/SKILL.md`** (named `function` for handlers and local helpers; arrows for inline JSX).

### Semicolons

- **Omit semicolons**; rely on **ASI** and the project formatter. Do not mix styles within a file.

### `type` vs `interface`

- Prefer **`type`** for **object shapes**, **unions**, **intersections**, **mapped types**, and **most** domain models.
- Use **`interface`** when you need **declaration merging** (e.g. augmenting a library module) or when extending a **third-party `interface`** is the only ergonomic path.

### Control flow: avoid `switch`

- Prefer **`if` / early returns** or a **`Record` / `Map`** lookup for dispatch instead of **`switch`**, unless a `switch` is clearly the least surprising option (e.g. narrow exhaustiveness patterns already used in the file).

### Conditionals

- **Always use curly braces** on **`if` / `else` / `while` / `for`** bodies (no `if (x) return y` on one line). Same rule for **`.tsx`**; layout of multiple **`if`** branches is spelled out in **`rules/react-common-conventions/SKILL.md`**.

---

## Naming

| Kind | Convention | Examples |
|------|------------|----------|
| Variables, functions, properties, methods | **camelCase** | `speedLimit`, `fetchReadings` |
| Types, type aliases | **PascalCase** | `SpeedReading`, `ApiError` |
| **Enums** (when you use `enum`) | **PascalCase** enum name; members **match existing file style** (often PascalCase for string enums) | `enum TrafficLane { … }` |
| Module-level constants meant as fixed literals | **UPPER_SNAKE_CASE** | `MAX_RETRIES`, `DEFAULT_TTL_MS` |
| React components | **PascalCase** | `DataPanel` (see react-common) |

Prefer **`const` object + `as const`** + union of keys when you need a **closed set of string values** without `enum` runtime semantics—still use **PascalCase** for the **type** name derived from it.

---

## Type safety

- **Prefer explicit types** on **public** and **exported** APIs (parameters, return types, props). Let **local** inference help when it stays obvious.
- **Avoid `any`**; use **`unknown`** and **narrow**, or **generics**, or **`satisfies`** when you need flexibility without erasing safety.
- Use **type assertions** (`as`) **only** after **validation**, **narrowing**, or a **guard** you control—not to silence errors.
- Use **generics** for **reusable** utilities (`function first<T>(items: T[]): T | undefined`) instead of copying nearly identical signatures.

---

## File organization and constraints

- **Module order** and **import tiers** (external → `@/` → relative, with **value** imports then **`import type`** per tier) live in **`rules/core-file-and-filesystem-structure/SKILL.md`**.
- **Do not** introduce **circular imports** or **mix unrelated concerns** in one module—see the **Separation of concerns** and **circular dependencies** sections in that same skill.

---

## Installing with the Vercel skills CLI

From this repository root:

```bash
npx skills add . --skill typescript-common-conventions -a cursor -y
```

List all skills in this repo:

```bash
npx skills add . --list
```
