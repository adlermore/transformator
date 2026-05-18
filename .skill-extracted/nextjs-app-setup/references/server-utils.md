# Server Utils: `fetchRequest`, `constants`

The `fetchRequest` helper is the user's canonical pattern for talking to a backend API from server components and server actions. Do not re-invent its shape — match it exactly.

## `utils/constants.ts`

```ts
export const API_URL = process.env.NEXT_PUBLIC_API_URL ?? '';
```

If the API base URL should be server-only (not exposed to the browser), use `process.env.API_URL` instead and ask the user which they prefer. `NEXT_PUBLIC_*` is fine for most APIs since the URL is going to leak via the network tab anyway, and it lets client code share the same constant.

Other static config (page sizes, public app name, etc.) goes here too:

```ts
export const API_URL = process.env.NEXT_PUBLIC_API_URL ?? '';
export const APP_NAME = 'My App';
export const DEFAULT_PAGE_SIZE = 20;
```

## `lib/fetchRequest.ts`

Place this at `lib/fetchRequest.ts`. Use the file **verbatim** — the user pasted it as a spec, not a sketch.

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

## What this file does, line by line

- **`'use server';`** — every export in this file becomes a server action callable from client components. It also prevents any of this code from being bundled into the client.
- **`getServerSessionCached()`** — reads the NextAuth session once per request (memoized with React `cache`).
- **`isFormData`** — when sending `FormData` (e.g. file uploads), the browser sets `Content-Type` automatically with the right boundary. Setting it manually breaks the request, so the helper skips that header for FormData bodies.
- **Header merge order** — `...options.headers` comes last so callers can override anything (including `Authorization` for unauthenticated public endpoints).
- **Response parsing** — `response.text()` first, then `JSON.parse`, so non-JSON responses (HTML error pages, plain text) don't crash with a parse error and instead come back as `{ message: <text> }`.
- **`redirect('/api/logout')`** — on session expiry the helper kicks the user to the logout route, which clears cookies and bounces to `/login`. The thrown `NEXT_REDIRECT` propagates naturally to Next.js.
- **Failure shape** — non-2xx responses (other than 401/419) return `{ success: false, status, message, errors, logout: false }`. Callers branch on `result.success === false` to decide whether to show validation errors or a generic toast.

## Calling it

### From a server component

```tsx
import { fetchRequest } from '@/lib/fetchRequest';
import type { User } from '@/types';

export default async function ProfilePage() {
  const data = await fetchRequest('/users/me');

  if (data?.success === false) {
    return <p>Failed to load profile.</p>;
  }

  const user = data as User;
  return <pre>{JSON.stringify(user, null, 2)}</pre>;
}
```

### From a server action

```ts
'use server';
import { fetchRequest } from '@/lib/fetchRequest';

export async function createPost(formData: FormData) {
  return fetchRequest('/posts', {
    method: 'POST',
    body: formData,
  });
}
```

Notice `body: formData` — `isFormData` handles the headers automatically.

### From a client component

A client component cannot import `fetchRequest` directly because it's `'use server'`. Wrap it in a thin server action and call the action from the client:

```ts
// lib/actions/getUser.ts
'use server';
import { fetchRequest } from '../fetchRequest';

export async function getUser() {
  return fetchRequest('/users/me');
}
```

```tsx
// components/Profile.tsx
'use client';
import { getUser } from '@/lib/actions/getUser';

// inside an effect or event handler:
const data = await getUser();
```

## Return-type typing

Because `fetchRequest` can return either the parsed body or an error envelope, callers usually want to narrow with a type guard:

```ts
// types/index.ts
export type ApiError = {
  success: false;
  status: number;
  message?: string;
  errors?: Record<string, string[]>;
  logout: false;
};

export function isApiError(value: unknown): value is ApiError {
  return (
    typeof value === 'object' &&
    value !== null &&
    'success' in value &&
    (value as { success: unknown }).success === false
  );
}
```

Then in components:

```ts
const result = await fetchRequest('/posts');
if (isApiError(result)) {
  toast.error(result.message ?? 'Something went wrong');
  return;
}
// result is now the success shape
```

## Why `'use server'` on this file is correct

The user wrote `'use server'` at the top. That means:

1. The file is server-only — safe to read `process.env`, talk to internal-only URLs, read the NextAuth session.
2. Every exported function is a server action and can be invoked from the client over a generated RPC layer.

If `fetchRequest` is only ever called from server components or other server actions (never directly from a client component), `'use server'` is functionally equivalent to `import 'server-only'`. Keep the directive the user wrote — switching it would change call-site ergonomics.
