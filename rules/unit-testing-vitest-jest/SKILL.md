---
name: unit-testing-vitest-jest
description: >-
  Conventions for Vitest and Jest test files—mock bindings named with a Mock suffix, default
  mockResolvedValue/mockImplementation on the same line as vi.mocked, mock*Once in Arrange for
  deviations, tsconfig globals, automock vs factory, Arrange & Act, bare beforeEach for a single
  vi/jest call vs block body for multiple, spacing, it.each. Plain vi.mocked(Component) for component
  stubs without prop/child assertions; mock assertions: toHaveBeenCalledTimes, nth only for args,
  not.toHaveBeenCalled when never invoked; blank lines between assert groups in // Assert.
  React Testing Library: screen, roles, jest-dom, find*/waitFor, user-event, query* only for absence.
  Colocated *.test.* next to source; file naming aligns with core-file-and-filesystem-structure.
  Use when writing or editing *.test.ts, *.test.tsx, *.spec.ts, route tests, or test style.
---

# Unit testing (Vitest / Jest)

## Tooling: global test APIs (no imports for `vi`, `describe`, `it`, …)

Keep **runtime** and **TypeScript** aligned so test files do not need `import { describe, it, expect, vi, beforeEach } from 'vitest'` (or Jest equivalents).

### Vitest

1. **Runtime** — in `vitest.config.ts` (or `vitest` section of Vite config), enable globals:

   ```ts
   export default defineConfig({
     test: {
       globals: true,
       // ...
     },
   })
   ```

2. **TypeScript** — in `tsconfig.json` (or a dedicated config that your test run / IDE uses for `*.test.*`), add Vitest’s global types to `compilerOptions.types`:

   ```json
   {
     "compilerOptions": {
       "types": ["vitest/globals"]
     }
   }
   ```

   If you already list other ambient types (e.g. `"node"`), **merge** them: `"types": ["vitest/globals", "node"]`. When `types` is set, only listed packages are included; do not drop entries your app needs.

3. **Optional scoping** — if you do not want `describe` / `it` in the type scope of **non-test** source files, use a separate `tsconfig` that extends the base config, sets `"types": ["vitest/globals"]`, and narrow `include` to test files; point Vitest / the IDE at that config for tests. Many teams accept globals in the root `tsconfig` for simplicity.

### Jest

1. **Runtime** — Jest injects `describe`, `it`, `expect`, `jest`, etc. by default. For ESM setups, follow your Jest version’s docs if globals are disabled.

2. **TypeScript** — install `@types/jest` (and usually `@types/node` for `require` / `process` in configs). In `tsconfig.json`:

   ```json
   {
     "compilerOptions": {
       "types": ["jest", "node"]
     }
   }
   ```

   Adjust the list to match other ambient types the project uses.

Do **not** add redundant imports of `vi` / `describe` / `it` / `expect` / `beforeEach` / `afterEach` / `beforeAll` / `afterAll` in each file when globals are configured as above.

## Test file placement and naming

- **Colocate** tests with the module they cover: **`some-module.test.ts`** or **`some-module.test.tsx`** next to **`some-module.ts`** / **`some-module.tsx`** (same directory), including **`route.test.ts`** next to **`route.ts`** under `app/**`.
- Prefer the **`*.test.*`** suffix for new tests in this repo. **`*.spec.*`** is acceptable where the tree already uses it—**match neighbors** when adding files in the same folder.
- General repo naming (**kebab-case**, import aliases) lives in **`rules/core-file-and-filesystem-structure/SKILL.md`**; **inside** the test file, the **import-first** and **`vi.mock`** ordering below still wins.

### Jest: when globals seem missing at runtime

If tests fail with `describe is not defined` (or similar), check Jest config: `injectGlobals` must not be `false` unless you import from `@jest/globals` everywhere. Prefer default injected globals + `@types/jest` in `tsconfig` as above.

## File layout: imports first

- The file **must** begin with **only** `import` statements (including `import type` if needed).
- Do not place `vi.mock` or `describe` above the import block.

### Fixtures and helpers **before** `vi.mock` (when needed)

If default mock behavior needs shared data, you may place **pure** helpers and **module-level constants** after imports and **before** the first `vi.mock`:

1. One blank line after imports.
2. Optional: small factories (e.g. `mockReading`) and `const defaultReadings = [...]`, `const defaultLimits = new Map(...)`, etc., that **only** depend on those helpers—not on mocked modules.
3. One blank line, then the `vi.mock` / `vi.mocked` section.

Use this order when shared fixture constants are referenced from **Arrange** inside tests (e.g. data passed to `mockResolvedValueOnce`). If a test file has no shared fixtures, skip straight from imports to `vi.mock`.

### After the mock block

- Any extra helpers used only by `describe` bodies but **not** needed for default mocks may stay **after** all `vi.mock` / `vi.mocked` lines and **before** the first `describe`, with a blank line separating them from the last mock line.

## `it` blocks: Arrange / Act / Assert

Inside every `it` (and each case of `it.each`), use these comments exactly:

- `// Arrange` — setup, inputs, and **deviation** mocks only: `mockResolvedValueOnce`, `mockRejectedValueOnce`, `mockImplementationOnce`, etc., when a test needs a return value or behavior **different from** the module-level default (see **Mock naming** and **Default vs per-test behavior**).
- `// Act` — invoke the unit under test (single logical action when possible).
- `// Assert` — `expect(...)` calls.

Use **`// Arrange & Act`** when the only arrange work is **deviation** `mock*Once` calls (or there is no arrange because defaults apply) and the next step is immediately invoking the subject (e.g. `await GET()`). Keep **`// Assert`** on its own block after the call.

Separate sections with a single blank line when it improves readability.

## Spacing

- One empty line **between** import block and the next block (fixtures or first `vi.mock`).
- When both fixtures and mocks exist: one empty line **between** the fixture block and the first `vi.mock`.
- One empty line **between** each distinct `vi.mock` group / mock binding block.
- One empty line **between** the **last** mock binding line and the opening `describe(` (separate mocks from the suite).
- One empty line **between** `beforeEach` / `afterEach` and the first `it` in the same `describe`.
- One empty line **between** adjacent `it` blocks.

## Mock naming

- Name the binding **`importedNameMock`** (suffix **`Mock`**), mirroring the **imported** symbol: `getLiveSpeedReadings` → `getLiveSpeedReadingsMock`, `attachSpeedLimits` → `attachSpeedLimitsMock`.
- **Do not** use a **`mock`** prefix on the identifier (e.g. avoid `mockGetLiveSpeedReadings`).

## Mocking: order and style

1. Import the real named exports that will be mocked (same paths the implementation uses).
2. Blank line, then optional **fixtures** (see above) if defaults need them, then blank line.
3. For each mocked module, in dependency order if it matters:

   ```ts
   vi.mock('@/features/some-module/some-module')
   const someNamedExportMock = vi.mocked(someNamedExport).mockResolvedValue(defaultValue)
   ```

4. Separate **different** mocked modules with an empty line between the `vi.mock` + `vi.mocked` pair and the next.

### Default vs per-test behavior

- **Default** return value or implementation for the whole file (or the usual “happy path”) is set **on the same line** as `vi.mocked`, chained immediately:

  ```ts
  const getLiveSpeedReadingsMock = vi.mocked(getLiveSpeedReadings).mockResolvedValue(defaultReadings)
  const attachSpeedLimitsMock = vi.mocked(attachSpeedLimits).mockImplementation((r) => r)
  ```

  Use `mockResolvedValue`, `mockRejectedValue`, `mockImplementation`, or `mockReturnValue` as appropriate for the real API.

- When a **specific `it`** needs a **different** resolved value, rejection, or one-off implementation for the **next** call (or next *n* calls), set that **only** in that test’s **`// Arrange`** (or **`// Arrange & Act`**) using **`mockResolvedValueOnce`**, **`mockRejectedValueOnce`**, **`mockImplementationOnce`**, etc. Do **not** re-state the default in every test if the default already matches.

### Prefer automock (`vi.mock` without a factory)

- Use **`vi.mock('@/path/to/module')` with no second argument** whenever Vitest can replace every export with a `vi.fn()`-compatible mock, then **`vi.mocked(import).defaultBehavior(...)`** on the same line as above.
- **Do not** use `vi.mock('path', () => ({ foo: vi.fn() }))` unless automock is insufficient (e.g. partial stub like `prisma.harvestRun.findFirst` only).

### Mocked function components (no props / children to assert)

When you mock a **named function component** and the tests **do not** use **`toHaveBeenNthCalledWith`** (or similar) to assert **props**, **children**, or other **call arguments**, keep the stub as **plain automock**—only **`vi.mock('…')`** and a **`vi.mocked`** binding, **with no** **`mockImplementation`**, **`mockReturnValue`**, or other chain **on that binding line**:

```ts
vi.mock('@/components/section/panel')
const PanelMock = vi.mocked(Panel)
```

The automocked component is a **`vi.fn()`**; it is enough for **`toHaveBeenCalledTimes`**, **`not.toHaveBeenCalled`**, and for isolating the **parent**. When stubs render no meaningful subtree, assert the parent shell via **`const { container } = render(…)`** and **`container.firstElementChild`** (or similar) for **`className`** / structure on **`Page`**-style roots—avoid **`querySelector`** into mocked children for markup you did not stub.

- If a test **must** render **specific JSX** from the stub (e.g. **`screen.getByRole`** on markup only present when the mock returns a real element), add **`PanelMock.mockImplementation(() => …)`** (or **`mockReturnValue`**) on **separate lines below** the binding, or in **`beforeEach`**, so the **canonical binding** stays the two-line **`vi.mock` + `vi.mocked`** form above. That is for **DOM needs**, not for **prop** assertions—**`toHaveBeenNthCalledWith`** rules stay as in **Assertions on mock calls**.

### Factory mocks (only when needed)

When you **must** use `vi.mock('path', () => ({ ... }))`, keep the same spacing: one `vi.mock` block, blank line, then `const findFirstMock = vi.mocked(prisma.harvestRun.findFirst).mockResolvedValue(...)` (or equivalent) with defaults chained on the same line when possible.

### Resetting / clearing between tests

- With **module-level default** implementations, **`beforeEach(vi.clearAllMocks)`** is typical: clears call history while **keeping** the chained `mockResolvedValue` / `mockImplementation` defaults.
- **`vi.resetAllMocks()`** removes implementations (including your same-line defaults). If you use it, you must **re-apply** defaults after reset (e.g. a small `applyDefaultMocks()`), which duplicates the same-line pattern—prefer **`clearAllMocks`** unless you intentionally need a full reset.

Additional rules:

- **Return value** (sync): defaults on the `vi.mocked` line; in Arrange, use **`mockReturnValueOnce`** only when deviating from that default for the next call.
- **Async**: defaults with **`mockResolvedValue`** on the `vi.mocked` line; deviations with **`mockResolvedValueOnce`** / **`mockRejectedValueOnce`** in Arrange.
- **Custom implementation**: default **`mockImplementation`** on the `vi.mocked` line when stable across tests; use **`mockImplementationOnce`** in Arrange for one-off behavior.

## Assertions on mock calls

### Call counts

- For **`n > 0`**, use **`expect(mock).toHaveBeenCalledTimes(n)`** with an explicit **`n`**. Do **not** use **`toHaveBeenCalled()`** without a count.
- When the test’s intent is **“this mock must never run”**, prefer **`expect(mock).not.toHaveBeenCalled()`** over **`expect(mock).toHaveBeenCalledTimes(0)`**—the matcher reads closer to the requirement.

### `toHaveBeenNthCalledWith` (only when asserting arguments)

Use **`toHaveBeenNthCalledWith`** **only when** you need to assert **specific props, payload, or other call arguments** (e.g. a child received **`{ userId: '1' }`**, a fetch helper was called with a particular URL object, a handler received **`event`**-shaped data).

- **Do not** add **`toHaveBeenNthCalledWith`** for **props-less** or **argument-agnostic** checks—e.g. a mocked layout shell **`<MainHeader />`** with no props where you only care that it **mounted once**. In those cases **`toHaveBeenCalledTimes(1)`** is enough.
- When you **do** use **`toHaveBeenNthCalledWith`**, place it **immediately after** the **`toHaveBeenCalledTimes`** for that mock (no blank line between those two lines). Put a blank line **before** the next **different** assertion group.
- For **multiple calls**, assert **`toHaveBeenCalledTimes(k)`** once, then **`toHaveBeenNthCalledWith(1, …)`** through **`toHaveBeenNthCalledWith(k, …)`** as needed.
- Arguments must match **what the callee actually receives**. Pass **`undefined`** in a slot only when the real call uses **`undefined`** there. If you are unsure (e.g. React internals), inspect **`mock.calls[0]`** once and align expectations.

```ts
expect(componentWithPropsMock).toHaveBeenCalledTimes(1)
expect(componentWithPropsMock).toHaveBeenNthCalledWith(
  1,
  {
    /* first-argument object for call 1 */
  },
  undefined,
)

expect(otherMock).toHaveBeenCalledTimes(2)
expect(otherMock).toHaveBeenNthCalledWith(
  1,
  {
    /* first call */
  },
  undefined,
)
expect(otherMock).toHaveBeenNthCalledWith(
  2,
  {
    /* second call */
  },
  undefined,
)
```

### Blank lines inside `// Assert`

When **`// Assert`** contains **several expectations that check different facts** (different mocks, or mock vs DOM, or unrelated DOM checks), put **one empty line between groups**. Keep **no** blank line between **`toHaveBeenCalledTimes`** and the **`toHaveBeenNthCalledWith`** lines that belong to the **same** mock when you use **both**.

## React Testing Library (component / DOM tests)

When exercising UI with **`@testing-library/react`** (and DOM Testing Library), follow [Which query should I use?](https://testing-library.com/docs/guide-which-query) and the guidance in Kent C. Dodds’ [Common mistakes with React Testing Library](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library) (summarized below). For persistent `act` warnings, fix the underlying async/update issue—see [Fix the “not wrapped in act(…)” warning](https://kentcdodds.com/blog/fix-the-not-wrapped-in-act-warning)—rather than silencing with extra `act` wrappers.

### Tooling (recommended)

- Add **[eslint-plugin-testing-library](https://github.com/testing-library/eslint-plugin-testing-library)** and **[eslint-plugin-jest-dom](https://github.com/testing-library/eslint-plugin-jest-dom)** to catch many anti-patterns at lint time.
- Install **[`@testing-library/jest-dom`](https://github.com/testing-library/jest-dom)** and extend Vitest’s `expect` (e.g. `setupTests` / `vitest.config` `setupFiles`) so matchers like **`toBeDisabled`**, **`toBeVisible`**, **`toHaveAccessibleName`**, etc. produce clearer failures than low-level property checks (e.g. avoid `expect(button.disabled).toBe(true)` when `expect(button).toBeDisabled()` exists).

### `render` and cleanup

- **Do not** name the return value of `render` `wrapper` (Enzyme-era). Destructure what you need (e.g. `rerender`) or call the result `view`.
- **Do not** import or call **`cleanup`** in `afterEach`—Testing Library runs automatic cleanup for supported runners ([docs](https://testing-library.com/docs/react-testing-library/api#cleanup)).

### Prefer `screen`

- Call **`render(<App />)`**, then query with **`screen.getByRole`**, **`screen.findByRole`**, etc. You avoid stale destructuring from `render` as queries change, and you get better autocomplete on `screen.`.
- Exception: custom `container` / `baseElement`—avoid unless you truly need them (rare).

### Queries: roles, text, and test ids

- Prefer **`getByRole` / `findByRole` / `queryByRole`** with the **`name`** option (accessible name). Implicit roles (e.g. native `<button>`) work without extra `role` attributes; **`getByRole('button', { name: /hello world/i })`** matches text split across children better than a single `getByText` in many cases. If a role query fails, the error lists **available roles**—use that output when debugging.
- Prefer **visible text / labels** (default locale for i18n) over **`getByTestId`** everywhere—content changes are often changes you *want* tests to surface. Use test ids only when roles/text are not practical.
- **Do not** reach into **`container.querySelector('.class')`** for assertions—you lose accessibility-aligned confidence and tests become brittle.
- **Do not** add redundant or incorrect **`role` / `aria-*`** on semantic HTML (e.g. `<button role="button">`); use native semantics first. Add ARIA only when building non-native widgets; follow [WAI-ARIA practices](https://www.w3.org/WAI/ARIA/apg/). For inputs, set a proper **`type`** so roles/names resolve correctly.

### `query*` vs `get*` / `find*`

- Use **`query*`** **only** to assert **absence** (`expect(screen.queryByRole('alert')).not.toBeInTheDocument()`). For presence, use **`get*`** or **`find*`** so a missing element throws a **helpful DOM dump** instead of `null` with a weak message.

### Async: `find*` and `waitFor`

- Prefer **`await screen.findByRole(...)`** (and other `find*`) over **`waitFor(() => screen.getBy*...)`**—equivalent waiting, simpler call site, better errors.
- Inside **`waitFor`**, assert **one specific condition** per callback (e.g. `await waitFor(() => expect(fetchMock).toHaveBeenCalledWith('foo'))`); avoid an **empty** `waitFor(() => {})` before loose expects—that races the event loop and breaks on refactors.
- Prefer **one primary `expect`** inside the `waitFor` callback so failures fail fast; put follow-up assertions **after** `waitFor` when they do not need to wait together.
- **Never** put **side effects** (`fireEvent`, `userEvent`, mutations) **inside** `waitFor`—the callback may run many times; perform the action **outside**, then `waitFor` only on assertions. Snapshots: wait for a stable assertion first, then snapshot **outside** `waitFor`.

### `user-event` vs `fireEvent`

- Prefer **`@testing-library/user-event`** for interactions that should mirror real input (e.g. **`userEvent.type`** vs a single `fireEvent.change`); `user-event` is built on `fireEvent` but fires a fuller sequence of events. Use `fireEvent` when `user-event` does not fit.

### `act`

- **Do not** wrap `render` or `fireEvent` in **`act(...)`** manually—those paths are already wrapped. Extra `act` is noise; warnings usually mean the component has **async state updates** you should await with **`find*`** / **`waitFor`** or fix in production code.

### Assertions on elements

- Prefer **explicit** `expect(screen.getByRole('alert', { name: /error/i })).toBeInTheDocument()` (or other jest-dom matchers) so readers see an intentional existence check; bare `get*` throws on failure but reads like a side-effect-only line.

## `describe` and lifecycle

- With **same-line default** mocks, prefer **`beforeEach(vi.clearAllMocks)`** at the file’s outer `describe` so call assertions start clean while defaults stay in place.

- **Do not** use a nested `describe` `beforeEach` as the **only** place that defines defaults—defaults belong on the **`vi.mocked(...).mock…`** line; nested `beforeEach` is only for suite-specific **extra** setup if needed.

- If you use **`vi.resetAllMocks()`**, re-apply default `mockResolvedValue` / `mockImplementation` after each reset (or avoid `resetAllMocks` and use `clearAllMocks`—see **Resetting / clearing** above).

### `beforeEach` / `afterEach` hook bodies (Vitest and Jest)

Use the **smallest** hook form that matches how much runs each time:

1. **Exactly one setup call** that is a **zero-argument** `vi` or `jest` API (or otherwise safe to pass straight to the runner as the hook callback)—pass the function **by reference**. Do **not** wrap it in `() => { … }`.

   Vitest:

   ```ts
   beforeEach(vi.clearAllMocks)
   beforeEach(vi.useFakeTimers)
   ```

   Jest (same idea):

   ```ts
   beforeEach(jest.clearAllMocks)
   ```

2. **Two or more statements** in the same hook (multiple `vi` / `jest` calls, other setup, or locals between calls)—use a **block** arrow function:

   ```ts
   beforeEach(() => {
     vi.useFakeTimers()
     vi.setSystemTime(new Date('2026-01-01T00:00:00.000Z'))
   })

   afterEach(() => {
     vi.useRealTimers()
     vi.clearAllMocks()
   })
   ```

3. **Single step that needs arguments or a closure** (e.g. `vi.setSystemTime(fixedDate)` where `fixedDate` is not the hook’s argument)—you cannot use the bare-reference form; use a **one-statement** block (or a one-line arrow with a block if you prefer consistency with multi-step hooks):

   ```ts
   beforeEach(() => {
     vi.setSystemTime(fixedDate)
   })
   ```

   Prefer the bare-reference form in (1) whenever you would otherwise write only `vi.methodName()` with **no** arguments inside a wrapper.

The same rules apply to **`afterEach`**, **`beforeAll`**, and **`afterAll`** when those hooks only forward a single zero-arg `vi` / `jest` helper.

## `it.each` for similar cases

When multiple `it` blocks differ only by inputs or expected values (same Arrange/Act shape), **use `it.each`** for clarity, less duplication, and faster runs.

---

## Using this skill with the Vercel `skills` CLI

This repo keeps the skill under `rules/<skill-name>/SKILL.md` (not only `skills/`, which the CLI also discovers). Install into agent skill folders from the project root:

```bash
npx skills add ./rules/unit-testing-vitest-jest
```

Use `-a cursor` (or other agents) and `-y` as needed. See [vercel-labs/skills](https://github.com/vercel-labs/skills) for `add`, `list`, and `update`.

---

## Reference template

```ts
import { getLiveSpeedReadings } from '@/features/speed-map/server/actions/get-live-speed-readings'
import { otherFn } from '@/features/some-feature/some-module'
import { anotherFn } from '@/features/other-module/other-module'
// other imports for this test file

const defaultPayload = { id: '1' }

vi.mock('@/features/some-feature/some-module')
const otherFnMock = vi.mocked(otherFn).mockResolvedValue(defaultPayload)

vi.mock('@/features/other-module/other-module')
const anotherFnMock = vi.mocked(anotherFn).mockImplementation(() => {
  /* default behavior */
})

describe('subject under test', () => {
  beforeEach(vi.clearAllMocks)

  it('uses defaults', async () => {
    // Arrange & Act
    await runSubjectUnderTest()

    // Assert
    expect(otherFnMock).toHaveBeenCalledTimes(1)
    expect(otherFnMock).toHaveBeenNthCalledWith(
      1,
      {
        // expected props for the first call
      },
      undefined,
    )

    expect(anotherFnMock).toHaveBeenCalledTimes(1)
    expect(anotherFnMock).toHaveBeenNthCalledWith(
      1,
      {
        // expected props for the first call
      },
      undefined,
    )
  })

  it('deviates for one call', async () => {
    // Arrange & Act
    otherFnMock.mockResolvedValueOnce({ id: '2' })
    await runSubjectUnderTest()

    // Assert
    expect(anotherFnMock).toHaveBeenCalledTimes(1)

    expect(anotherFnMock).toHaveBeenNthCalledWith(
      1,
      {
        // expected props for the first call
      },
      undefined,
    )
  })
})
```

Adjust `toHaveBeenNthCalledWith` arity to match the real function; the template illustrates the **pattern** (nth call + explicit payload), not a mandate for a second `undefined` when unused.
