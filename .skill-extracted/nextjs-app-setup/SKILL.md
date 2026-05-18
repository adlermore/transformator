---
name: nextjs-app-setup
description: Scaffold a new Next.js (App Router) project with a specific, opinionated stack — TypeScript, Tailwind CSS, shadcn/ui, next-intl (am/en/ru), NextAuth, react-hook-form + yup, react-hot-toast, next/font/google, and a server-side fetchRequest utility. Use this whenever the user asks to start, bootstrap, scaffold, initialize, or set up a new Next.js project, especially when they mention i18n/internationalization, Armenian/Russian/English support, shadcn components, NextAuth login, or a "standard" / "my usual" Next.js setup. Use it even if the user only mentions a subset of these (e.g. "make me a Next.js app with shadcn and i18n") — the skill applies the full opinionated stack unless they explicitly say otherwise.
---

# Next.js App Setup

This skill scaffolds a Next.js 15+ App Router project with a specific, opinionated stack. It is not a generic "Next.js helper" — it captures one team's preferred conventions and the user expects every detail to match.

## The stack (do not deviate without asking)

- **Next.js** latest, **App Router**, **TypeScript**, **Tailwind CSS**, **ESLint**
- **No `src/` folder** — code lives at the repo root (`app/`, `components/`, `lib/`, etc.)
- **shadcn/ui** for UI primitives (button, input, select, tooltip, …)
- **next-intl** for i18n on the App Router, default locales **am, en, ru** (am = Armenian, en = English, ru = Russian)
- **next-auth** (v4) — install only if the project actually needs auth pages
- **next/font/google** for fonts via the `next/font/google` import
- **react-hot-toast** with a `<Toaster />` mounted in the root layout
- The Next.js **`metadata`** API for SEO (no manual `<head>` tags)
- **react-hook-form** + **yup** + `@hookform/resolvers/yup` for forms
- A **`validation/`** folder at the repo root for yup schemas
- A **`types/`** folder at the repo root for shared TypeScript types
- A **`components/Layout/`** folder holding `Header`, `Footer`, `PageLoader`, and an `index.ts` barrel
- A **Context Provider** for app-wide client state, wired into the root layout
- A server-only **`fetchRequest`** helper that reads the NextAuth session, attaches the bearer token, and redirects to `/api/logout` on 401/419

## When to ask vs. when to just do it

Some of this is non-negotiable for this user, some depends on the project. Before scaffolding, confirm:

1. **Project name / directory?**
2. **Does this project need auth?** If yes, install next-auth and create the auth pages and the `getServerSessionCached` helper. If no, skip the auth files (but you may still create `fetchRequest` if the user expects to call an API later — confirm).
3. **API base URL?** Needed for `utils/constants.ts` (`API_URL`). If unknown, use a placeholder like `process.env.NEXT_PUBLIC_API_URL` and leave the `.env` example for the user.
4. **Different locales than am/en/ru?** Default to am/en/ru if not specified.

Don't over-ask. If the user gave a one-line "set up my Next.js app", default everything and proceed.

## Workflow

Walk through these steps in order. Each step has a dedicated reference file with the exact code — read it before writing files.

### Step 1 — Run the Next.js installer

```bash
npx create-next-app@latest <project-name> \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --no-src-dir \
  --import-alias "@/*"
```

The `--no-src-dir` flag is important — this stack uses the repo root, not `src/`.

If the user already has the project initialized, skip this and go to step 2.

### Step 2 — Install the supporting dependencies

```bash
npm install next-intl react-hot-toast react-hook-form yup @hookform/resolvers
# Only if the project needs auth:
npm install next-auth
```

### Step 3 — Initialize shadcn/ui

```bash
npx shadcn@latest init
```

Accept TypeScript, the project's Tailwind config, and the default base color (Slate is a fine default — confirm with the user if they care). Then add the components used everywhere:

```bash
npx shadcn@latest add button input select tooltip label form dialog dropdown-menu sonner
```

Add more as the project requires. Shadcn components land in `components/ui/` — leave that path alone; it's what `components.json` expects.

### Step 4 — Lay out the folders

Create the following structure. See `references/project-structure.md` for the full annotated tree.

```
app/
  [locale]/
    layout.tsx
    page.tsx
  api/
components/
  ui/                  ← shadcn output
  Layout/
    Header.tsx
    Footer.tsx
    PageLoader.tsx
    index.ts
context/
  AppProvider.tsx
i18n/
  request.ts
  routing.ts
lib/
  fetchRequest.ts
  getServerSessionCached.ts
messages/
  am.json
  en.json
  ru.json
types/
  index.ts
utils/
  constants.ts
validation/
  index.ts
middleware.ts
```

### Step 5 — Configure i18n (next-intl, App Router)

Read `references/i18n-setup.md`. This covers:

- `i18n/routing.ts` with locales `['am', 'en', 'ru']` and default `'en'` (or `'am'` if the user prefers — confirm if it matters)
- `i18n/request.ts` for the server-side locale resolver
- `middleware.ts` for locale routing
- `next.config.ts` plugin wiring (`createNextIntlPlugin`)
- The `[locale]` route group and `messages/{am,en,ru}.json` starter files
- How to use `useTranslations` (client) and `getTranslations` (server)

### Step 6 — Root layout: fonts, Toaster, metadata, provider

Read `references/root-layout.md`. The `app/[locale]/layout.tsx` should:

- Load fonts via `next/font/google` and apply them via `className`
- Export `metadata` (and ideally `generateMetadata` for per-locale titles)
- Render `<NextIntlClientProvider>` around children
- Render the `<AppProvider>` context wrapper around children
- Render `<Header />` and `<Footer />` from `components/Layout`
- Mount `<Toaster />` from `react-hot-toast` once at the layout level

### Step 7 — Context provider for client state

Read `references/context-provider.md` for the `AppProvider` template — a `'use client'` component that wraps `children` and exposes shared state (loading flags, user data hints, modal state, etc.) via a typed `useContext` hook.

### Step 8 — Layout components

Read `references/layout-components.md` for starters:

- `components/Layout/Header.tsx` — navigation + locale switcher
- `components/Layout/Footer.tsx`
- `components/Layout/PageLoader.tsx` — full-page spinner used during route transitions / initial data load
- `components/Layout/index.ts` — barrel exporting all three

### Step 9 — Validation (react-hook-form + yup)

Read `references/validation.md`. Conventions:

- All yup schemas live under `validation/` (e.g. `validation/loginSchema.ts`)
- Schemas export both the schema and an inferred TS type (`yup.InferType<typeof schema>`)
- Forms use `useForm({ resolver: yupResolver(schema) })`
- Use shadcn's `form` primitives + `react-hook-form` together

### Step 10 — Auth (optional — only if the user said yes)

Read `references/auth-setup.md`. Sets up:

- `app/api/auth/[...nextauth]/route.ts` with NextAuth (Credentials provider as default; ask the user about providers)
- `lib/getServerSessionCached.ts` — `cache()`-wrapped server session helper
- Type augmentation in `types/next-auth.d.ts` for `accessToken` on the session
- `app/api/logout/route.ts` — referenced by `fetchRequest` on 401/419

If the user said no to auth, skip this step entirely. But note: `fetchRequest` (step 11) depends on `getServerSessionCached`. If you skip auth, you also need to either skip `fetchRequest` or write a simplified version without the session call — confirm with the user.

### Step 11 — Server-side fetchRequest

Read `references/server-utils.md`. This is the canonical version of `fetchRequest` the user wants — do not improvise the shape:

```ts
'use server';

import { getServerSessionCached } from './getServerSessionCached';
import { API_URL } from '@/utils/constants';
import { redirect } from 'next/navigation';

export const fetchRequest = async (
  endpoint: string,
  options: RequestInit = {}
) => {
  const session = await getServerSessionCached();
  const token = session?.accessToken;

  const isFormData = options.body instanceof FormData;

  const response = await fetch(API_URL + endpoint, {
    method: options.method || 'GET',
    ...options,
    headers: {
      Accept: 'application/json',
      ...(!isFormData && { 'Content-Type': 'application/json' }),
      ...(token && { Authorization: `Bearer ${token}` }),
      ...options.headers,
    },
  });

  const text = await response.text();

  let parsed;
  try {
    parsed = text ? JSON.parse(text) : {};
  } catch {
    parsed = { message: text };
  }

  if (!response.ok) {
    if (response.status === 401 || response.status === 419) {
      redirect('/api/logout');
    }

    return {
      success: false,
      status: response.status,
      message: parsed.message,
      errors: parsed.errors,
      logout: false,
    };
  }

  return parsed;
};
```

Place it at `lib/fetchRequest.ts`. `utils/constants.ts` should export `API_URL = process.env.NEXT_PUBLIC_API_URL ?? ''` (or the server-only `API_URL` variant — confirm with the user).

### Step 12 — Wire `metadata` and final pass

- Export `metadata: Metadata` (or `generateMetadata`) from `app/[locale]/layout.tsx` and from each top-level page.
- Confirm `npm run dev` boots, `npm run build` succeeds, no TypeScript errors, ESLint passes.
- Remind the user to fill `.env.local` with `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `NEXT_PUBLIC_API_URL`, and any provider credentials.

## Style notes

- Prefer `'use server'` for server-only utilities (like `fetchRequest`) and `'use client'` for interactive components and context providers.
- Don't add a `src/` directory back in. The user explicitly does not want it.
- Don't reach for a different i18n library — the choice is **next-intl**, App Router style.
- Don't replace `react-hot-toast` with `sonner` unless the user asks. (Shadcn now ships sonner by default — you can still install it for other reasons, but the main `Toaster` should be react-hot-toast.)
- Keep type-only imports (`import type`) where appropriate so the build stays clean.

## Reference files

- `references/project-structure.md` — full annotated directory tree
- `references/i18n-setup.md` — next-intl wiring (routing, request, middleware, messages)
- `references/root-layout.md` — `app/[locale]/layout.tsx` with fonts, metadata, Toaster, providers
- `references/context-provider.md` — `AppProvider` template + `useApp` hook
- `references/layout-components.md` — Header, Footer, PageLoader, barrel
- `references/validation.md` — yup schemas, `yupResolver`, shadcn form integration
- `references/auth-setup.md` — NextAuth, `getServerSessionCached`, type augmentation, logout route
- `references/server-utils.md` — `fetchRequest`, `constants.ts`, usage examples
