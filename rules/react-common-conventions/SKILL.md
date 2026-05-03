---
name: react-common-conventions
description: >-
  React (TSX): const-only and other language-level TS/JS → typescript-common-conventions; RORO, control flow,
  function vs arrow, component size, module layout and import tiers (see core-file-and-filesystem-structure),
  props/return types, named exports, minimizing rerenders, and when to avoid useEffect per react.dev.
  Use when creating or editing **/*.tsx components, providers, layouts, hooks, helpers, or effects.
---

# React common conventions

## When to use

Apply whenever you add or change React code in `.tsx` / `.ts` files: function components, Next.js `app/` layouts and pages, client components, **providers**, **custom hooks**, and **helpers** that live next to UI. For **`const`/`let`**, **`type` vs `interface`**, **`switch`**, **semicolons**, and other **language-level** rules in any **`.ts` / `.tsx`**, align with **`rules/typescript-common-conventions/SKILL.md`** (this skill focuses on **React UI** behavior and patterns).

---

## Language and control flow

### Do not use `let`

- Prefer **`const`** everywhere; avoid **`let`**—same rule for all TypeScript in this repo; full wording in **`rules/typescript-common-conventions/SKILL.md`** (**Language: do not use `let`**).

### `if` statements: braces and layout

- **Always use curly braces** for the body of every `if` (and related guards). Do **not** use one-line forms such as `if (cond) return x` or `if (cond) doSomething()`.
- **Avoid `else` and `else if` chains** when the branches are independent outcomes. Prefer **separate `if` statements**, early returns, or guard clauses so each condition stands alone and reads top-to-bottom.
- Prefer **`if` / `Record` / `Map`** over **`switch`** for new branches in components and hooks unless a `switch` already matches the surrounding file—see **`rules/typescript-common-conventions/SKILL.md`**.

```tsx
// Disprefer
if (isLoading) {
  return <Spinner />
} else if (error) {
  return <Error />
} else {
  return <Content />
}

// Prefer (still use braces on every `if`)
if (isLoading) {
  return <Spinner />
}
if (error) {
  return <Error />
}
return <Content />
```

---

## Function declarations vs arrow functions

Inside **components**, **providers**, **custom hooks**, and **helpers** in the same module:

- Prefer **`function name() { … }`** for any **named** local function: event handlers, utilities, nested render helpers, and small extracted functions.
- **Arrow functions** remain acceptable for **inline** expressions passed to JSX or array methods when a separate `function` would add noise without improving readability (e.g. `items.map((item) => …)`).

Top-level **components**, **hooks**, and **providers** should stay **`export function …`** (see [Named exports vs default exports](#named-exports-vs-default-exports)).

---

## RORO (Receive an Object, Return an Object)

Use a **single object parameter** (destructured) instead of long positional argument lists, and return a **plain object** when a function or hook exposes **multiple** named results.

| Context | RORO shape |
|---------|------------|
| **Components / providers** | Props are already one object; keep **one props type** and destructure in the signature. Avoid turning props into many positional parameters. |
| **Custom hooks** | Prefer `return { data, error, refetch }` over returning many loose values or opaque tuples, when the hook’s API is richer than a single value. |
| **Helpers** | `(options: { … })` and return `{ … }` (or a typed object) when there are several inputs or outputs. |

If a hook truly returns one value or a minimal tuple that matches platform convention, RORO is not mandatory—**clarity wins**.

---

## Component size and file layout

- When a **component file** grows **beyond roughly 100 lines**, pause and check whether sections (markup regions, repeated blocks, or self-contained UI) can move into **child components**.
- **Colocation rule:** each extracted child gets its **own file** inside a **subdirectory of the parent** that uses it (e.g. `parent/parent.tsx` uses `parent/data-section/data-section.tsx`). Name the folder after the child component; keep the public API of that folder obvious (typically one main export).

---

## Module layout and imports

- Follow **kebab-case naming**, **import tiers** (see **`rules/core-file-and-filesystem-structure/SKILL.md`**: external → `@/` → relative, **value imports then `import type` per tier**), and **section order** (imports → types → primary export → subcomponents → helpers → static) for `.ts` / `.tsx` source modules.
- **Props** and other **types** belong in the **types** block **above** the main component (see [Props](#props)).
- **Test files** (`*.test.ts`, `*.test.tsx`) sit **next to** the implementation but use the stricter **import / mock / `describe`** rules in **`rules/unit-testing-vitest-jest/SKILL.md`**.

---

## Minimizing rerenders

React re-renders when **state**, **context**, or **props** (from above) change; by default, a parent re-render still runs **child** render functions unless React can prove work can be skipped. **Minimize unnecessary rerenders** by fixing structure and data flow first; add **`memo` / `useMemo` / `useCallback`** only when profiling shows a real cost.

Official references: [`memo`](https://react.dev/reference/react/memo), [`useMemo`](https://react.dev/reference/react/useMemo), [`useCallback`](https://react.dev/reference/react/useCallback), [React Compiler](https://react.dev/learn/react-compiler).

### Principles (prefer these before blanket memoization)

These come from the React docs’ guidance on when `memo` is unnecessary in practice:

1. **Colocate state** — Keep state as **local** as possible; do not lift it higher than needed (forms, hover, transient UI should not live at the root “just in case”).
2. **`children` as JSX** — When a component **wraps** others, pass **markup as `children`**. If the wrapper updates **its own** state, React can reuse the **already-created** child elements instead of re-rendering those subtrees for unrelated parent updates ([passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)).
3. **Pure render logic** — If re-rendering causes wrong UI or flicker, treat it as a **bug**; fix purity and data flow rather than papering over with `memo`.
4. **Avoid Effect-driven render loops** — Chains of Effects that `setState` are a common cause of repeated renders; follow [You might not need an Effect](#you-might-not-need-an-effect) and [removing Effect dependencies](https://react.dev/learn/removing-effect-dependencies).
5. **Context** — `memo` does **not** skip re-renders when **context** the component reads changes. Prefer **narrow contexts**, **split providers**, or an outer component that reads context and passes **primitive / stable props** into a **`memo`**’d child ([`memo` + context](https://react.dev/reference/react/memo#updating-a-memoized-component-using-a-context)).
6. **Split heavy subtrees** — Smaller components isolate work; combine with the [component size](#component-size-and-file-layout) rule so expensive UI does not sit in the same boundary as chatty state.

### When to add `memo`, `useMemo`, or `useCallback`

- Treat **`memo`**, **`useMemo`**, and **`useCallback`** as **performance optimizations**, not guarantees of fewer renders ([`memo` caveats](https://react.dev/reference/react/memo)).
- Add them when a component **re-renders often with the same props** and that work is **measurably expensive** (Profiler, production build). If there is **no perceptible lag**, skip `memo`.
- **`memo` is useless** if props are **always new references** (inline `{}`, `[]`, or functions created on every parent render). Prefer **simpler props** (primitives, fewer fields), **values defined outside** the component, or **`useMemo` / `useCallback`** only where needed to stabilize references for a memoized child ([minimizing prop changes](https://react.dev/reference/react/memo#minimizing-props-changes)).
- Use **`useMemo`** for **slow pure** derivations that would otherwise run every render—not as a default for every expression ([`useMemo`](https://react.dev/reference/react/useMemo)).
- Use **`useCallback`** when you pass a function into a **`memo`**’d child (or similar) and referential equality matters ([skipping re-renders with `useCallback`](https://react.dev/reference/react/useCallback#skipping-re-rendering-of-components)).
- **React Compiler:** when enabled, it applies optimizations similar to **`memo`** and granular memoization automatically—**manual `memo` / `useCallback` / `useMemo` is often redundant**; follow compiler docs for your toolchain ([React Compiler](https://react.dev/learn/react-compiler)).

### Profiling

- If an interaction still feels slow, use the **React DevTools Profiler** (or browser Performance) to find **which components** benefit most from skipping work, then optimize **those** hotspots.

---

## You might not need an Effect

Official reference: [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect).

### Mental model

- **`useEffect` is an escape hatch** for synchronizing React with **something outside React** (browser APIs, non-React widgets, network, third-party stores). It runs *after* render and commit.
- If nothing external is involved—only props/state/derived UI—**you usually should not use an Effect** to mirror or “fix up” state. That adds extra render passes, harder-to-follow data flow, and bugs (stale UI, double requests, notifications on mount/refresh).

### Two frequent mistakes (skip the Effect)

1. **Transforming data for rendering** — Do not `useState` + `useEffect` to copy or filter props/state into another state variable. **Derive during render** (`const fullName = first + ' ' + last`). If something can be computed from props/state, [avoid redundant state](https://react.dev/learn/choosing-the-state-structure#avoid-redundant-state).
2. **User-driven work** — Do not put “because the user clicked / submitted / toggled” logic in an Effect. **Use the event handler** (or a small function called from handlers). Effects run because the component was *shown*, not because a specific button was pressed—you often lose which interaction happened and get wrong behavior (e.g. toasts on every reload).

### When an Effect *is* appropriate

- **Synchronize** with an external system (analytics when a surface is displayed, subscribing to a widget, keeping results aligned with `query` + `page` from many sources—not only typing).
- **Fetching** tied to props/query while the component is visible can stay in an Effect, but you must handle **stale responses** (cleanup / ignore flag / `AbortController`). Prefer your framework’s data APIs (e.g. Next.js patterns, React Router loaders, TanStack Query) when they fit—they usually beat ad-hoc Effects for caching and cancellation.

### Patterns from the doc (prefer these over Effects)

| Situation | Prefer |
|-----------|--------|
| Value is a function of props/state | Compute in render; no new state |
| Slow **pure** derivation | `useMemo` with correct deps (or React Compiler when enabled) |
| Reset **all** subtree state when e.g. `userId` changes | **`key={userId}`** on the inner component so React remounts a fresh instance |
| Reset/adjust state when props change | First try **derive** (e.g. store `selectedId`, derive `selection` from `items`). Avoid Effect chains. If you must adjust, the doc’s render-time “previous props” pattern is an option; **lifting state** is often clearer |
| Same logic for several buttons | **Extract a function**; call from each handler—not an Effect watching flags |
| POST on submit vs “on mount” analytics | **Submit → handler**; “shown once” analytics can stay in Effect with `[]` and [Strict Mode–aware patterns](https://react.dev/learn/synchronizing-with-effects#sending-analytics) |
| Several Effects that only `setState` to trigger each other | **Compute in render** + **update multiple related pieces in the event handler** (one coherent transition; watch [state as a snapshot](https://react.dev/learn/state-as-a-snapshot)) |
| Run once per **app** load | Module scope / root entry, or a guarded `didInit`—not “fire and forget” `[]` Effects that break when remounted or double-invoked in dev |
| Parent must mirror child state | **`onChange` in the same handler as `setState`** (batching), or **controlled component** (props + callbacks)—not `useEffect(() => onChange(isOn), [isOn])` |
| Child fetches then lifts data to parent via Effect | **Fetch in parent (or shared hook); pass data down**—data flows down; lifting via child Effects obscures the source of truth |
| Subscribe to external mutable source | Prefer **`useSyncExternalStore`** over manual `useEffect` + `addEventListener` + mirror state |

### Quick decision question

> If this code runs **because the user did a specific interaction**, keep it in an **event handler**.  
> If it runs **because the component appeared / must stay in sync with something outside React**, an **Effect** (or framework fetch) may be right.

---

## Props

- Define a separate props **type** **above** the component (e.g. `type RootLayoutProps`, `type DataPanelContentProps`). Prefer **`type`** over **`interface`** for props and component-local shapes unless you need declaration merging—see **`rules/typescript-common-conventions/SKILL.md`**. Do not inline the props object on the function.
- If the component accepts **`children`**, type props with `PropsWithChildren` from `react`:

```tsx
import { type ReactElement, PropsWithChildren } from 'react'

type PanelProps = PropsWithChildren<{
  title: string
}>

export function Panel({ title, children }: PanelProps): ReactElement {
  return (
    <section>
      <h2>{title}</h2>
      {children}
    </section>
  )
}
```

- For **only** `children` and no other props, use `PropsWithChildren<{}>` (or `PropsWithChildren<Record<string, never>>` if you want to forbid extra props at the type level).

## No props

- If the component takes no props, you do **not** need an empty props type; give an explicit **return type** only (e.g. `function MainHeader(): ReactElement`).

## Return types

- Components, **providers**, and client **hooks** that return JSX: annotate the function with an explicit return type (`ReactElement`, `ReactElement | null`, etc.).
- **Helpers** (non-components) in the same module: explicit return types on functions (`string`, `Promise<…>`, library types such as `DivIcon`, etc.).

## Named exports vs default exports

**Default: prefer named exports** (`export function`, `export const`, `export type`) for components, hooks, providers, and utilities. Named exports make refactors safer, keep import names consistent with the source, and scale better across the codebase.

### When a default export is still required or conventional

Use a **default export only when something outside your control demands it**; everything else in that file should still be **named** where possible.

| Situation | What to do |
|-----------|------------|
| **Next.js App Router** special files (`app/**/page.tsx`, `app/**/layout.tsx`, `loading.tsx`, `not-found.tsx`, `error.tsx`, default `template.tsx`, etc.) | The framework expects a **default export** for the page/layout component (or the file’s contract). Keep that single default; add **`export const metadata`**, **`export const dynamic`**, helpers, and subcomponents as **named** exports in the same file when applicable. |
| **Other framework or tool contracts** (e.g. a bundler entry, plugin API, or doc that mandates `export default`) | Provide the minimal default the API needs; export the rest **by name**. |
| **Lazy `import()`** where a bundler must resolve a default | Prefer **`import('./mod').then((m) => m.NamedComponent)`** or re-export a named symbol as default in a tiny adapter file if you cannot avoid a default boundary. |

Do **not** use default exports for ordinary shared UI “just because”—only where the convention or tooling leaves no good alternative.

### Typing (same for named or default components)

Whether the component is **named** or **default-exported**, apply the same rules: props type above the function, `PropsWithChildren` when `children` is present, explicit return type.

## Installing with the Vercel skills CLI

From this repository root:

```bash
npx skills add . --skill react-common-conventions -a cursor -y
```

List skills defined in this repo:

```bash
npx skills add . --list
```
