# Project Structure

Full directory tree for a fresh project created with this skill. Annotations explain what each file/folder is for.

```
<project-root>/
├── app/
│   ├── [locale]/                    # i18n route group — all user-facing pages live here
│   │   ├── layout.tsx               # root layout: fonts, metadata, providers, Toaster, Header/Footer
│   │   ├── page.tsx                 # home page
│   │   ├── loading.tsx              # optional route-level loading UI (can use PageLoader)
│   │   └── (auth)/                  # auth route group, if next-auth is installed
│   │       ├── login/page.tsx
│   │       └── register/page.tsx
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts   # NextAuth handler (only if auth)
│   │   └── logout/route.ts               # invoked by fetchRequest on 401/419 (only if auth)
│   ├── globals.css                  # Tailwind directives + global styles
│   └── favicon.ico
│
├── components/
│   ├── ui/                          # shadcn output — do not rename
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── select.tsx
│   │   ├── tooltip.tsx
│   │   ├── label.tsx
│   │   ├── form.tsx
│   │   ├── dialog.tsx
│   │   └── dropdown-menu.tsx
│   └── Layout/                      # app-specific layout chrome
│       ├── Header.tsx
│       ├── Footer.tsx
│       ├── PageLoader.tsx
│       └── index.ts                 # barrel: export { Header, Footer, PageLoader }
│
├── context/
│   └── AppProvider.tsx              # client-side global state context + useApp() hook
│
├── i18n/
│   ├── routing.ts                   # defineRouting({ locales: ['am','en','ru'], defaultLocale })
│   └── request.ts                   # getRequestConfig for the server
│
├── lib/
│   ├── fetchRequest.ts              # 'use server' — token-aware fetch helper
│   ├── getServerSessionCached.ts    # cache()-wrapped getServerSession (only if auth)
│   ├── authOptions.ts               # NextAuth options (only if auth)
│   └── utils.ts                     # shadcn's cn() helper (added by `shadcn init`)
│
├── messages/
│   ├── am.json                      # Armenian translations
│   ├── en.json                      # English translations
│   └── ru.json                      # Russian translations
│
├── types/
│   ├── index.ts                     # shared app types
│   └── next-auth.d.ts               # session/user augmentation (only if auth)
│
├── utils/
│   └── constants.ts                 # API_URL and other static config
│
├── validation/
│   ├── index.ts                     # re-exports of all schemas (optional convenience)
│   ├── loginSchema.ts               # example
│   └── registerSchema.ts            # example
│
├── public/
│   └── (static assets)
│
├── middleware.ts                    # next-intl middleware for locale routing
├── next.config.ts                   # wired with createNextIntlPlugin
├── tailwind.config.ts
├── tsconfig.json                    # paths: "@/*" → "./*"  (no src)
├── components.json                  # shadcn config — aliases point at root, not src
├── .env.local                       # NEXTAUTH_SECRET, NEXTAUTH_URL, NEXT_PUBLIC_API_URL
└── package.json
```

## Notes

- **No `src/` directory.** The user explicitly does not use it. All aliases in `tsconfig.json` and `components.json` resolve from the repo root (`@/components`, `@/lib`, `@/types`, etc.).
- **`components/ui/` is shadcn-owned.** Treat those files as generated — re-run `npx shadcn add ...` to update them rather than hand-editing for upgrades.
- **`components/Layout/` is hand-written.** Capitalized name is intentional — it distinguishes the app's layout chrome from shadcn's primitives.
- **`messages/*.json`** keys should be grouped by feature (e.g. `"Home": { "title": "..." }`, `"Auth": { "login": "..." }`) so `useTranslations('Home')` works cleanly.
- **`validation/index.ts`** is optional — re-export schemas only if the user prefers `import { loginSchema } from '@/validation'` over per-file imports.
