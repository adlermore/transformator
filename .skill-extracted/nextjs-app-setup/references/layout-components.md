# Layout Components: `components/Layout/`

Hand-written chrome components used by the root layout. Each file is a starting point — wire it to the project's design.

## `components/Layout/Header.tsx`

```tsx
'use client';

import { useTranslations } from 'next-intl';
import { Link } from '@/i18n/navigation';
import { LocaleSwitcher } from './LocaleSwitcher'; // optional separate file

export function Header() {
  const t = useTranslations('Header');

  return (
    <header className="border-b">
      <div className="container mx-auto flex h-14 items-center justify-between px-4">
        <Link href="/" className="font-semibold">
          {t('home')}
        </Link>

        <nav className="flex items-center gap-4">
          <Link href="/about" className="text-sm">
            {t('about')}
          </Link>
          <LocaleSwitcher />
        </nav>
      </div>
    </header>
  );
}
```

## `components/Layout/Footer.tsx`

```tsx
import { getTranslations } from 'next-intl/server';

export async function Footer() {
  const t = await getTranslations('Footer');
  const year = new Date().getFullYear();

  return (
    <footer className="border-t">
      <div className="container mx-auto px-4 py-6 text-sm text-muted-foreground">
        © {year} — {t('rights')}
      </div>
    </footer>
  );
}
```

This is an async server component — fine because it's awaited inside the server `LocaleLayout`. If you need interactivity, convert it to `'use client'` and use `useTranslations` instead.

## `components/Layout/PageLoader.tsx`

```tsx
'use client';

export function PageLoader() {
  return (
    <div
      role="status"
      aria-live="polite"
      className="fixed inset-0 z-50 flex items-center justify-center bg-background/70 backdrop-blur-sm"
    >
      <div className="h-10 w-10 animate-spin rounded-full border-2 border-foreground/20 border-t-foreground" />
      <span className="sr-only">Loading…</span>
    </div>
  );
}
```

Pair it with `useApp()` (see `references/context-provider.md`) to toggle the loader from anywhere.

## `components/Layout/LocaleSwitcher.tsx` (optional, separate file)

See `references/i18n-setup.md` for the implementation. Splitting it out keeps `Header.tsx` clean.

## `components/Layout/index.ts` (barrel)

```ts
export { Header } from './Header';
export { Footer } from './Footer';
export { PageLoader } from './PageLoader';
```

Import as:

```tsx
import { Header, Footer, PageLoader } from '@/components/Layout';
```

The user requested this barrel pattern — keep it.

## Notes

- These files use shadcn's color tokens (`bg-background`, `text-muted-foreground`, `border`). Those tokens are wired up automatically when you run `shadcn init` and pick a base color theme.
- `Link` is imported from `@/i18n/navigation`, not `next/link`. This is what makes locale-prefixed routes work — `<Link href="/about">` resolves to `/en/about` or `/am/about` based on the current locale.
- Don't force `'use client'` on components that don't need it. `Footer` here is server-rendered. Only mark interactive pieces (the locale switcher, the loader) as client.
