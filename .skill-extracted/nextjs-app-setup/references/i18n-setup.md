# i18n Setup (next-intl, App Router)

Wires up [next-intl](https://next-intl.dev) for the App Router with locales **am**, **en**, **ru**.

## 1. `i18n/routing.ts`

```ts
import { defineRouting } from 'next-intl/routing';

export const routing = defineRouting({
  locales: ['am', 'en', 'ru'],
  defaultLocale: 'en',
  localePrefix: 'always', // URLs always include /am, /en, /ru — change to 'as-needed' to hide the default
});

export type Locale = (typeof routing.locales)[number];
```

Confirm the default locale with the user — Armenian (`am`) may be appropriate for an Armenia-targeted product.

## 2. `i18n/request.ts`

```ts
import { getRequestConfig } from 'next-intl/server';
import { hasLocale } from 'next-intl';
import { routing } from './routing';

export default getRequestConfig(async ({ requestLocale }) => {
  const requested = await requestLocale;
  const locale = hasLocale(routing.locales, requested)
    ? requested
    : routing.defaultLocale;

  return {
    locale,
    messages: (await import(`../messages/${locale}.json`)).default,
  };
});
```

## 3. `i18n/navigation.ts` (typed Link, useRouter, redirect)

```ts
import { createNavigation } from 'next-intl/navigation';
import { routing } from './routing';

export const { Link, redirect, usePathname, useRouter, getPathname } =
  createNavigation(routing);
```

Always import `Link` and `useRouter` from `@/i18n/navigation` instead of `next/link` / `next/navigation` in user-facing code. They are locale-aware drop-in replacements.

## 4. `middleware.ts` (at the repo root)

```ts
import createMiddleware from 'next-intl/middleware';
import { routing } from './i18n/routing';

export default createMiddleware(routing);

export const config = {
  // Match all pathnames except for
  // - … if they start with `/api`, `/trpc`, `/_next` or `/_vercel`
  // - … the ones containing a dot (e.g. `favicon.ico`)
  matcher: '/((?!api|trpc|_next|_vercel|.*\\..*).*)',
};
```

## 5. `next.config.ts`

```ts
import type { NextConfig } from 'next';
import createNextIntlPlugin from 'next-intl/plugin';

const withNextIntl = createNextIntlPlugin('./i18n/request.ts');

const nextConfig: NextConfig = {
  // your config here
};

export default withNextIntl(nextConfig);
```

## 6. Folder restructure

Move pages under `app/[locale]/`. The route group is required for next-intl to inject the locale.

```
app/
  [locale]/
    layout.tsx
    page.tsx
```

The `[locale]` `layout.tsx` is responsible for calling `setRequestLocale` and rendering `<NextIntlClientProvider>`. See `references/root-layout.md` for the full file.

## 7. Message files

`messages/en.json`:

```json
{
  "Home": {
    "title": "Welcome",
    "subtitle": "Get started by editing app/[locale]/page.tsx"
  },
  "Header": {
    "home": "Home",
    "about": "About"
  }
}
```

`messages/am.json`:

```json
{
  "Home": {
    "title": "Բարի գալուստ",
    "subtitle": "Սկսելու համար խմբագրեք app/[locale]/page.tsx"
  },
  "Header": {
    "home": "Գլխավոր",
    "about": "Մեր մասին"
  }
}
```

`messages/ru.json`:

```json
{
  "Home": {
    "title": "Добро пожаловать",
    "subtitle": "Чтобы начать, отредактируйте app/[locale]/page.tsx"
  },
  "Header": {
    "home": "Главная",
    "about": "О нас"
  }
}
```

Translations are starter stubs — the user fills the real content.

## 8. Using translations

**Server component:**

```tsx
import { getTranslations } from 'next-intl/server';

export default async function Page() {
  const t = await getTranslations('Home');
  return <h1>{t('title')}</h1>;
}
```

**Client component:**

```tsx
'use client';
import { useTranslations } from 'next-intl';

export function Hello() {
  const t = useTranslations('Home');
  return <h1>{t('title')}</h1>;
}
```

## 9. Locale switcher

A small client component for `Header.tsx`:

```tsx
'use client';
import { useLocale } from 'next-intl';
import { usePathname, useRouter } from '@/i18n/navigation';
import { routing } from '@/i18n/routing';

export function LocaleSwitcher() {
  const locale = useLocale();
  const router = useRouter();
  const pathname = usePathname();

  return (
    <select
      value={locale}
      onChange={(e) => router.replace(pathname, { locale: e.target.value as 'am' | 'en' | 'ru' })}
      className="bg-transparent text-sm"
    >
      {routing.locales.map((l) => (
        <option key={l} value={l}>
          {l.toUpperCase()}
        </option>
      ))}
    </select>
  );
}
```

For a styled version, swap the native `<select>` for shadcn's `Select` primitive.
