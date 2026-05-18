# Root Layout: `app/[locale]/layout.tsx`

This file is the single integration point for fonts, metadata, the i18n provider, the global context provider, the Toaster, and the Header/Footer chrome.

## Full template

```tsx
import type { Metadata } from 'next';
import { Inter } from 'next/font/google';
import { NextIntlClientProvider, hasLocale } from 'next-intl';
import { getTranslations, setRequestLocale } from 'next-intl/server';
import { notFound } from 'next/navigation';
import { Toaster } from 'react-hot-toast';

import { routing } from '@/i18n/routing';
import { AppProvider } from '@/context/AppProvider';
import { Header, Footer } from '@/components/Layout';

import './globals.css';

const inter = Inter({
  subsets: ['latin', 'cyrillic'],
  variable: '--font-inter',
  display: 'swap',
});

export function generateStaticParams() {
  return routing.locales.map((locale) => ({ locale }));
}

export async function generateMetadata({
  params,
}: {
  params: Promise<{ locale: string }>;
}): Promise<Metadata> {
  const { locale } = await params;
  const t = await getTranslations({ locale, namespace: 'Metadata' });

  return {
    title: {
      default: t('title'),
      template: `%s | ${t('title')}`,
    },
    description: t('description'),
  };
}

export default async function LocaleLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ locale: string }>;
}) {
  const { locale } = await params;

  if (!hasLocale(routing.locales, locale)) {
    notFound();
  }

  // Enables static rendering
  setRequestLocale(locale);

  return (
    <html lang={locale} className={inter.variable}>
      <body className="font-sans antialiased min-h-screen flex flex-col">
        <NextIntlClientProvider>
          <AppProvider>
            <Header />
            <main className="flex-1">{children}</main>
            <Footer />
            <Toaster
              position="top-right"
              toastOptions={{
                duration: 4000,
                className: 'text-sm',
              }}
            />
          </AppProvider>
        </NextIntlClientProvider>
      </body>
    </html>
  );
}
```

## Notes

### Fonts

`next/font/google` is imported at the top of the file. The font is exposed as a CSS variable (`--font-inter`) and applied to the `<html>` `className`. Tailwind picks it up via `font-sans` in `tailwind.config.ts`:

```ts
// tailwind.config.ts
theme: {
  extend: {
    fontFamily: {
      sans: ['var(--font-inter)', 'system-ui', 'sans-serif'],
    },
  },
}
```

Swap `Inter` for whatever the user wants — `Roboto`, `Poppins`, `Noto Sans Armenian` for Armenian support, etc. Make sure `subsets` covers all the scripts in use (`'cyrillic'` for Russian; for Armenian you may need a font that ships an Armenian subset, e.g. `Noto Sans Armenian`).

For multiple fonts (e.g. a display font + body font), declare each separately:

```tsx
import { Inter, Noto_Sans_Armenian } from 'next/font/google';

const inter = Inter({ subsets: ['latin', 'cyrillic'], variable: '--font-inter' });
const armenian = Noto_Sans_Armenian({ subsets: ['armenian'], variable: '--font-armenian' });

// then on <html>: className={`${inter.variable} ${armenian.variable}`}
```

### Metadata

`generateMetadata` is preferred over a static `metadata` export so titles/descriptions can be translated per locale. Add a `"Metadata"` namespace to each `messages/*.json` file:

```json
{
  "Metadata": {
    "title": "My App",
    "description": "A modern Next.js application"
  }
}
```

Individual pages should also export their own `metadata` or `generateMetadata` for page-specific titles.

### Toaster

`<Toaster />` is mounted once at the root layout. Anywhere in the app, import `toast` from `react-hot-toast`:

```tsx
import toast from 'react-hot-toast';
toast.success('Saved');
```

### setRequestLocale

The call to `setRequestLocale(locale)` enables static rendering for the locale-prefixed routes. If it's missing, next-intl falls back to dynamic rendering and you lose SSG benefits. Also call it inside any leaf page that opts into static rendering.
