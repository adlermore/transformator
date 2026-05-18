# Auth Setup (NextAuth v4)

Only run these steps if the user said yes to authentication. NextAuth v4 is the assumed version — its API matches `getServerSession` and the route-handler pattern used by `getServerSessionCached` and `fetchRequest`.

```bash
npm install next-auth
```

## 1. `lib/authOptions.ts`

Keep the options out of the route file so they can be reused by `getServerSession` and any other code that needs them.

```ts
import type { NextAuthOptions } from 'next-auth';
import CredentialsProvider from 'next-auth/providers/credentials';

import { API_URL } from '@/utils/constants';

export const authOptions: NextAuthOptions = {
  session: { strategy: 'jwt' },
  pages: {
    signIn: '/login',
  },
  providers: [
    CredentialsProvider({
      name: 'Credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        if (!credentials) return null;

        const res = await fetch(`${API_URL}/auth/login`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(credentials),
        });

        if (!res.ok) return null;

        const data = await res.json();
        // Expecting: { user: {...}, accessToken: '...' }
        if (!data?.user || !data?.accessToken) return null;

        return {
          ...data.user,
          accessToken: data.accessToken,
        };
      },
    }),
    // Add OAuth providers here (Google, GitHub, etc.) as needed.
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        // user.accessToken comes from authorize()
        token.accessToken = (user as { accessToken?: string }).accessToken;
      }
      return token;
    },
    async session({ session, token }) {
      session.accessToken = token.accessToken as string | undefined;
      return session;
    },
  },
};
```

The exact provider depends on the project. If the user has a different backend contract, mirror it inside `authorize()`. The important invariant is that the final `session` object has an `accessToken` string — `fetchRequest` reads `session?.accessToken`.

## 2. `app/api/auth/[...nextauth]/route.ts`

```ts
import NextAuth from 'next-auth';
import { authOptions } from '@/lib/authOptions';

const handler = NextAuth(authOptions);

export { handler as GET, handler as POST };
```

## 3. `lib/getServerSessionCached.ts`

Wraps `getServerSession` in React's `cache()` so multiple calls within one request hit the same result.

```ts
import { cache } from 'react';
import { getServerSession } from 'next-auth/next';
import { authOptions } from './authOptions';

export const getServerSessionCached = cache(async () => {
  return getServerSession(authOptions);
});
```

`fetchRequest` imports from `'./getServerSessionCached'` (relative), so this file must live next to `fetchRequest.ts` in `lib/`.

## 4. Type augmentation: `types/next-auth.d.ts`

NextAuth doesn't know about `accessToken` by default. Augment its types so `session.accessToken` is typed correctly across the app.

```ts
import 'next-auth';
import 'next-auth/jwt';

declare module 'next-auth' {
  interface Session {
    accessToken?: string;
    user: {
      id?: string;
      name?: string | null;
      email?: string | null;
      image?: string | null;
    };
  }
}

declare module 'next-auth/jwt' {
  interface JWT {
    accessToken?: string;
  }
}
```

Make sure `tsconfig.json` includes `types/` (the default `"include": ["**/*.ts", "**/*.tsx"]` covers it).

## 5. `app/api/logout/route.ts`

Called by `fetchRequest` when the API responds with 401 or 419. It should clear the NextAuth session and redirect somewhere sensible.

```ts
import { NextResponse } from 'next/server';
import { cookies } from 'next/headers';

export async function GET(request: Request) {
  // Clear NextAuth cookies. Names vary by deployment;
  // `next-auth.session-token` (HTTP) and `__Secure-next-auth.session-token` (HTTPS) are the defaults.
  const cookieStore = await cookies();
  cookieStore.delete('next-auth.session-token');
  cookieStore.delete('__Secure-next-auth.session-token');
  cookieStore.delete('next-auth.csrf-token');
  cookieStore.delete('__Host-next-auth.csrf-token');

  const url = new URL('/login', request.url);
  return NextResponse.redirect(url);
}
```

Alternatively, redirect to NextAuth's built-in `/api/auth/signout` endpoint — but the user's `fetchRequest` is hardcoded to `/api/logout`, so this file needs to exist at that path.

## 6. Environment variables

In `.env.local`:

```
NEXTAUTH_SECRET=<generate with `openssl rand -base64 32`>
NEXTAUTH_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

For production set `NEXTAUTH_URL` to the deployed origin.

## 7. Login / register pages

Create them under `app/[locale]/(auth)/`:

```
app/[locale]/(auth)/
  login/page.tsx
  register/page.tsx
```

Use the form pattern from `references/validation.md` and call `signIn('credentials', { email, password })` on submit.

```tsx
'use client';
import { signIn } from 'next-auth/react';

// inside onSubmit:
const res = await signIn('credentials', {
  email: data.email,
  password: data.password,
  redirect: false,
});
if (res?.error) toast.error('Invalid credentials');
else router.push('/');
```

## 8. Wrapping the app for `useSession`

If you need `useSession()` on the client, wrap children in NextAuth's `<SessionProvider>` — typically inside the root layout, alongside the other providers:

```tsx
'use client';
import { SessionProvider } from 'next-auth/react';

export function AuthProvider({ children }: { children: React.ReactNode }) {
  return <SessionProvider>{children}</SessionProvider>;
}
```

Then in `app/[locale]/layout.tsx`:

```tsx
<AuthProvider>
  <AppProvider>{children}</AppProvider>
</AuthProvider>
```

On the server, prefer `getServerSessionCached()` over `useSession()`. `useSession()` is only needed for components that genuinely need reactive session updates.
