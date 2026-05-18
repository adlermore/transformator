# Validation: react-hook-form + yup

All form validation goes through **react-hook-form** with the **yup** resolver. Schemas live in `validation/`.

## Setup

The packages were installed in step 2:

```bash
npm install react-hook-form yup @hookform/resolvers
```

## Schema convention

Each schema lives in its own file under `validation/` and exports both the schema and an inferred type.

### `validation/loginSchema.ts`

```ts
import * as yup from 'yup';

export const loginSchema = yup.object({
  email: yup
    .string()
    .email('Invalid email')
    .required('Email is required'),
  password: yup
    .string()
    .min(8, 'At least 8 characters')
    .required('Password is required'),
});

export type LoginFormValues = yup.InferType<typeof loginSchema>;
```

### `validation/registerSchema.ts`

```ts
import * as yup from 'yup';

export const registerSchema = yup.object({
  name: yup.string().required('Name is required'),
  email: yup.string().email('Invalid email').required('Email is required'),
  password: yup.string().min(8, 'At least 8 characters').required('Password is required'),
  confirmPassword: yup
    .string()
    .oneOf([yup.ref('password')], 'Passwords must match')
    .required('Confirm your password'),
});

export type RegisterFormValues = yup.InferType<typeof registerSchema>;
```

### `validation/index.ts` (optional barrel)

```ts
export * from './loginSchema';
export * from './registerSchema';
```

## Translated error messages

Hardcoding English strings in the schema is fine for simple cases. For translated errors, pass the `t` function in or move error messages to message keys:

```ts
import * as yup from 'yup';
import { useTranslations } from 'next-intl';

export function useLoginSchema() {
  const t = useTranslations('Validation');
  return yup.object({
    email: yup.string().email(t('email')).required(t('required')),
    password: yup.string().min(8, t('minLength', { count: 8 })).required(t('required')),
  });
}
```

Then call `useLoginSchema()` inside the component and pass the result to `yupResolver`.

## Using the schema with react-hook-form

```tsx
'use client';

import { useForm } from 'react-hook-form';
import { yupResolver } from '@hookform/resolvers/yup';
import toast from 'react-hot-toast';

import { loginSchema, type LoginFormValues } from '@/validation/loginSchema';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';

export function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormValues>({
    resolver: yupResolver(loginSchema),
    defaultValues: { email: '', password: '' },
  });

  const onSubmit = async (data: LoginFormValues) => {
    try {
      // call a server action or fetchRequest here
      toast.success('Logged in');
    } catch {
      toast.error('Login failed');
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <Label htmlFor="email">Email</Label>
        <Input id="email" type="email" {...register('email')} />
        {errors.email && <p className="text-sm text-red-600">{errors.email.message}</p>}
      </div>

      <div>
        <Label htmlFor="password">Password</Label>
        <Input id="password" type="password" {...register('password')} />
        {errors.password && (
          <p className="text-sm text-red-600">{errors.password.message}</p>
        )}
      </div>

      <Button type="submit" disabled={isSubmitting}>
        Sign in
      </Button>
    </form>
  );
}
```

## With shadcn's `<Form />` primitives

For a more consistent look, shadcn's `form.tsx` wraps react-hook-form. Install it (`npx shadcn@latest add form`) and use:

```tsx
<Form {...form}>
  <form onSubmit={form.handleSubmit(onSubmit)}>
    <FormField
      control={form.control}
      name="email"
      render={({ field }) => (
        <FormItem>
          <FormLabel>Email</FormLabel>
          <FormControl><Input {...field} /></FormControl>
          <FormMessage />
        </FormItem>
      )}
    />
    {/* ... */}
  </form>
</Form>
```

`FormMessage` automatically pulls validation errors from react-hook-form — no manual `errors.email && ...` checks.

## Server-side validation

For server actions that mutate data, validate again on the server:

```ts
'use server';
import { loginSchema } from '@/validation/loginSchema';

export async function loginAction(data: unknown) {
  const parsed = await loginSchema.validate(data, { abortEarly: false });
  // …
}
```

Client validation is for UX; server validation is for safety. Both should be present.
