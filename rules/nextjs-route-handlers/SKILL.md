---
name: nextjs-route-handlers
description: >-
  Next.js App Router route handlers: route.ts colocation with route.test.ts, kebab-case path segments,
  explicit Promise return types on GET/POST/etc. (Promise<NextResponse> or Promise<Response>).
  Use when editing or adding **/route.ts or **/route.tsx.
---

# Next.js App Router route handlers

## When to use

Apply to files named `route.ts` or `route.tsx` under the App Router (typically `app/**/route.{ts,tsx}`). General **TypeScript/JavaScript** style (e.g. **`let`**, **`type`/`interface`**, semicolons) follows **`rules/typescript-common-conventions/SKILL.md`** alongside this file.

## Naming and colocation

- Keep **`route.ts`** (or `route.tsx`) **beside** **`route.test.ts`** in the same directory (same pattern as other modules—see **`rules/core-file-and-filesystem-structure/SKILL.md`**).
- Prefer **kebab-case** for static path segments you own under `app/` (e.g. `app/api/speeds/archive/route.ts`); use Next’s **`[param]`** syntax for dynamic segments.

## Return types

- Every exported HTTP handler (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`) must have an explicit **return type**.
- When returning `NextResponse` (e.g. `NextResponse.json(...)`), use `Promise<NextResponse>`.
- When returning the Web `Response` API only, use `Promise<Response>`.
- If branches return different shapes, use a return type that covers all branches (often still `Promise<NextResponse>` when everything goes through `NextResponse`).

```ts
import { type NextRequest, NextResponse } from 'next/server'

export async function GET(): Promise<NextResponse> {
  return NextResponse.json({ ok: true })
}

export async function POST(request: NextRequest): Promise<NextResponse> {
  return NextResponse.json({ received: true }, { status: 201 })
}
```

## Installing with the Vercel skills CLI

From this repository root:

```bash
npx skills add . --skill nextjs-route-handlers -a cursor -y
```

List all skills in this repo:

```bash
npx skills add . --list
```
