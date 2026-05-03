---
name: core-file-and-filesystem-structure
description: >-
  Kebab-case paths, colocated *.test.* files, import tiers (external / @ / relative) with value imports
  then import type per tier, module section order, separation of concerns, file size, and circular deps.
  Use when adding files, renaming, splitting modules, or reviewing structure across the repo.
---

# File structure and naming

## When to use

Apply when creating or moving **files and directories**, choosing **import paths**, or splitting **overgrown modules**. Use **`rules/typescript-common-conventions/SKILL.md`** for **TS/JS syntax and type style** in those modules; use **`rules/react-common-conventions/SKILL.md`** for React-only API patterns (props, exports, rerenders); use **`rules/unit-testing-vitest-jest/SKILL.md`** for **test file internals** (mocks, `describe` order) that override generic layout rules.

---

## Directory and file naming

- Use **kebab-case** for **directory and file** names (e.g. `some-component/some-component.tsx`, `get-live-speed-readings.ts`).
- Prefer a **folder per main UI unit** when the unit has colocated styles, tests, or children: `some-component/some-component.tsx` next to `some-component/some-component.test.tsx` (and optional subfolders for child components—see react-common **colocation**).

---

## Test files

- Place **unit tests** at the **same level** as the module they cover.
- Name tests with the **`*.test.ts`** or **`*.test.tsx`** suffix (e.g. `some-component.test.tsx`, `some-helper.test.ts`).
- **`route.test.ts`** beside **`route.ts`** under `app/**`.
- **Inside** test files, ordering and mock rules take precedence—see **`rules/unit-testing-vitest-jest/SKILL.md`** (imports first, then fixtures/mocks as documented there).

---

## Named exports

- Prefer **named exports** for **components**, **hooks**, **providers**, **utils**, and **constants** at module boundaries.
- **Exceptions** (default export required or conventional) are covered in **`rules/react-common-conventions/SKILL.md`** (e.g. Next.js `page.tsx` / `layout.tsx`).

---

## Order inside a source module

For non-test **`.ts` / `.tsx`** modules, use this **top-to-bottom** order unless a more specific skill overrides it:

1. **Imports** — grouped per **Imports** below (value imports, then `import type`, within each tier).
2. **Types** — shared types, **props types**, small type-only helpers used by the public API.
3. **Primary export** — the main `export function` / `export const` the file is for.
4. **Subcomponents** — non-exported or lesser exports used only by the primary piece (when kept in the same file briefly).
5. **Helpers** — local functions used by the **primary export**, **subcomponents**, or **static** block.
6. **Static content** — constants, frozen maps, static config objects that do not depend on runtime initialization side effects.

Keep **props types** next to other **types** above the component they describe (see react-common **Props**).

- **Top-level `const` order:** if a binding is read **during module initialization** (not lazily inside a function), declare it **above** any `const` that references it so you never hit the temporal dead zone.

---

## Imports

- **Three tiers**, top to bottom, with a **blank line between tiers**: **external** packages → **`@/`** aliases → **relative** paths.
- **Inside each tier**, use two sub-blocks: **value** `import`s first, one **blank line**, then **`import type` only** from that same tier (types from `react`, `next/…`, `@/…`, or `./…` respectively). Do not mix value and `import type` in the same sub-block.
- Prefer **`@/`** over deep **`../`** chains when the path is clearer; if you reach **three or more** `../` hops, consider **`@/`** or moving the file.
- Prefer **absolute** (`@/`) imports for anything outside the immediate folder when the alias already maps cleanly.

---

## Separation of concerns and boundaries

- **Do not mix** unrelated concerns in one file when a boundary is clear: e.g. **pure domain** logic vs **React markup** vs **I/O** (fetch, DB, cookies). Move logic to **`features/**` helpers**, **server actions**, or small modules the UI imports.
- **Avoid oversized files**; split on **stable boundaries** (hooks, parsers, presentational children). React component size guidance lives in **`rules/react-common-conventions/SKILL.md`**.
- **Prevent circular dependencies**: if `A` imports `B` and `B` needs something from `A`’s area, extract the shared piece to a **third module** both import, or **invert** the dependency (types-only import, callbacks passed in).

---

## Next.js App Router

- Under **`app/`**, follow Next’s **required filenames** (`page.tsx`, `layout.tsx`, `route.ts`, `loading.tsx`, `error.tsx`, …). Directory **segments** for static routes should stay **kebab-case** where you control the name; **dynamic** segments use **`[param]`** / **`[...slug]`** as in Next docs.
- **`rules/nextjs-route-handlers/SKILL.md`** covers **`route.ts`** handler **return types** and naming next to tests.

---

## Installing with the Vercel skills CLI

From this repository root:

```bash
npx skills add . --skill core-file-and-filesystem-structure -a cursor -y
```

List all skills in this repo:

```bash
npx skills add . --list
```
