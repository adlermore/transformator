# Context Provider: `context/AppProvider.tsx`

A client-side React context for app-wide state — things like a global page loader flag, modal open/close coordination, cached user profile hints, or feature flags. Keep it small; this is not a Redux replacement.

## Full template

```tsx
'use client';

import {
  createContext,
  useContext,
  useState,
  useMemo,
  type ReactNode,
  type Dispatch,
  type SetStateAction,
} from 'react';

type AppContextValue = {
  isPageLoading: boolean;
  setIsPageLoading: Dispatch<SetStateAction<boolean>>;
  // Add more shared state here as needed.
};

const AppContext = createContext<AppContextValue | undefined>(undefined);

export function AppProvider({ children }: { children: ReactNode }) {
  const [isPageLoading, setIsPageLoading] = useState(false);

  const value = useMemo<AppContextValue>(
    () => ({
      isPageLoading,
      setIsPageLoading,
    }),
    [isPageLoading]
  );

  return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
}

export function useApp() {
  const ctx = useContext(AppContext);
  if (!ctx) {
    throw new Error('useApp must be used inside <AppProvider>');
  }
  return ctx;
}
```

## Usage

```tsx
'use client';
import { useApp } from '@/context/AppProvider';

export function SomeButton() {
  const { setIsPageLoading } = useApp();

  return (
    <button onClick={async () => {
      setIsPageLoading(true);
      try {
        await doWork();
      } finally {
        setIsPageLoading(false);
      }
    }}>
      Do work
    </button>
  );
}
```

To render the loader, the `<Header />` or root layout can conditionally render `<PageLoader />` when `isPageLoading` is `true`:

```tsx
'use client';
import { useApp } from '@/context/AppProvider';
import { PageLoader } from '@/components/Layout';

export function PageLoaderBridge() {
  const { isPageLoading } = useApp();
  return isPageLoading ? <PageLoader /> : null;
}
```

Drop `<PageLoaderBridge />` inside `<AppProvider>` in `app/[locale]/layout.tsx`.

## Splitting state if it grows

If the single provider starts holding too much, split it into purpose-specific providers (`AuthProvider`, `UIProvider`, etc.) and compose them. Don't let one giant context become a re-render bottleneck.

```tsx
<AppProvider>
  <UIProvider>
    {children}
  </UIProvider>
</AppProvider>
```

## Types

Export the context value type from `types/index.ts` if other modules need to type props that accept a piece of the context:

```ts
// types/index.ts
export type { AppContextValue } from '@/context/AppProvider';
```

(You may need to `export type` the type from `AppProvider.tsx` first.)
