# Security Rules

> All examples demonstrate auth patterns for a React SPA with HttpOnly cookie-based auth.

---

## `sec-token-storage`

**Why it matters:** Storing JWTs in `localStorage` or `sessionStorage` makes them accessible to any JavaScript on the page, including injected scripts. HttpOnly cookies are inaccessible to JavaScript entirely, eliminating XSS-based token theft.

❌ **Bad — token in localStorage:**

```typescript
// ❌ Any XSS payload can read this
localStorage.setItem('token', response.token);

// ❌ Manually attaching token from storage
api.defaults.headers.Authorization = `Bearer ${localStorage.getItem('token')}`;
```

✅ **Good — HttpOnly cookie set by the server:**

```typescript
// src/lib/api-client.ts
// ✅ withCredentials sends and receives HttpOnly cookies automatically
export const api = Axios.create({
  baseURL: env.API_URL,
});

api.interceptors.request.use((config) => {
  config.withCredentials = true;  // ✅ cookie included on every request
  return config;
});
```

**Token storage comparison:**

| Method | XSS risk | Recommendation |
|--------|----------|----------------|
| App state only | Low (lost on refresh) | ❌ Not practical |
| `localStorage` | High | ❌ Never use |
| `sessionStorage` | High | ❌ Never use |
| HttpOnly cookie | None (inaccessible to JS) | ✅ Always use |

---

## `sec-auth-config`

**Why it matters:** Using `react-query-auth` integrates auth state directly with React Query's cache, so authentication status is consistent, loading states are handled automatically, and no additional state management is needed.

❌ **Bad — manual auth state with useState:**

```typescript
// ❌ Manual auth state is error-prone; loading/error states must be managed manually
const [user, setUser] = useState(null);
const [loading, setLoading] = useState(true);

useEffect(() => {
  api.get('/auth/me')
    .then(res => setUser(res.data))
    .finally(() => setLoading(false));
}, []);
```

✅ **Good — `react-query-auth` configuration:**

```typescript
// src/lib/auth.tsx
import { configureAuth } from 'react-query-auth';
import { Navigate, useLocation } from 'react-router';
import { z } from 'zod';
import { api } from './api-client';
import { paths } from '@/config/paths';
import { AuthResponse, User } from '@/types/api';

const getUser = async (): Promise<User> => {
  const response = await api.get('/auth/me');
  return response.data;
};

const logout = (): Promise<void> => api.post('/auth/logout');

export const loginInputSchema = z.object({
  email:    z.string().min(1, 'Required').email('Invalid email'),
  password: z.string().min(5, 'Required'),
});
export type LoginInput = z.infer<typeof loginInputSchema>;

const loginWithEmailAndPassword = (data: LoginInput): Promise<AuthResponse> =>
  api.post('/auth/login', data);

export const registerInputSchema = z.object({
  email:     z.string().min(1, 'Required'),
  firstName: z.string().min(1, 'Required'),
  lastName:  z.string().min(1, 'Required'),
  password:  z.string().min(5, 'Required'),
});
export type RegisterInput = z.infer<typeof registerInputSchema>;

const registerWithEmailAndPassword = (data: RegisterInput): Promise<AuthResponse> =>
  api.post('/auth/register', data);

export const { useUser, useLogin, useLogout, useRegister, AuthLoader } = configureAuth({
  userFn:     getUser,
  loginFn:    async (data: LoginInput) => {
    const response = await loginWithEmailAndPassword(data);
    return response.user;
  },
  registerFn: async (data: RegisterInput) => {
    const response = await registerWithEmailAndPassword(data);
    return response.user;
  },
  logoutFn: logout,
});
```

**Exported auth utilities:**
- `useUser()` — Current authenticated user (or null if unauthenticated).
- `useLogin()` — Login mutation hook.
- `useLogout()` — Logout mutation hook.
- `useRegister()` — Registration mutation hook.
- `AuthLoader` — Renders children only after user fetch completes.

---

## `sec-protected-routes`

**Why it matters:** Route protection must be enforced in one place. Scattering auth checks across components means it's easy to miss one and accidentally expose a protected page.

❌ **Bad — auth check inside each page component:**

```tsx
// ❌ Must remember to add this to every page — easy to forget
export default function DashboardPage() {
  const user = useUser();
  if (!user.data) return <Navigate to="/auth/login" />;
  return <Dashboard />;
}
```

✅ **Good — single `ProtectedRoute` wrapper applied at the router level:**

```tsx
// src/lib/auth.tsx
export const ProtectedRoute = ({ children }: { children: React.ReactNode }) => {
  const user = useUser();
  const location = useLocation();

  if (!user.data) {
    return (
      <Navigate
        to={paths.auth.login.getHref(location.pathname)}
        replace
      />
    );
  }

  return children;
};
```

```tsx
// src/app/router.tsx
{
  path: paths.app.root.path,
  element: (
    <ProtectedRoute>
      <AppRoot />
    </ProtectedRoute>
  ),
  children: [
    { path: paths.app.dashboard.path, lazy: () => import('./routes/app/dashboard') },
    // All children are automatically protected
  ],
}
```

Wrap the app with `AuthLoader` in the provider so the user fetch completes before routes render:

```tsx
// src/app/provider.tsx
<AuthLoader renderLoading={() => <Spinner />}>
  {children}
</AuthLoader>
```

---

## `sec-rbac`

**Why it matters:** Role-based access control (RBAC) centralises permission logic. Without it, role checks are copied across many components and diverge over time.

❌ **Bad — role check inline in every component:**

```tsx
// ❌ Duplicated everywhere; easy to miss or get wrong
if (user.role !== 'ADMIN') return null;
return <DeleteUserButton />;
```

✅ **Good — centralised `useAuthorization` hook + `Authorization` component:**

```tsx
// src/lib/authorization.tsx
import React from 'react';
import { useUser } from './auth';

export enum ROLES {
  ADMIN = 'ADMIN',
  USER  = 'USER',
}

type RoleTypes = keyof typeof ROLES;

export const useAuthorization = () => {
  const user = useUser();

  if (!user.data) throw new Error('User does not exist!');

  const checkAccess = React.useCallback(
    ({ allowedRoles }: { allowedRoles: RoleTypes[] }) => {
      if (allowedRoles.length > 0) return allowedRoles.includes(user.data!.role);
      return true;
    },
    [user.data],
  );

  return { checkAccess, role: user.data.role };
};

type AuthorizationProps = {
  forbiddenFallback?: React.ReactNode;
  children: React.ReactNode;
} & (
  | { allowedRoles: RoleTypes[]; policyCheck?: never }
  | { allowedRoles?: never; policyCheck: boolean }
);

export const Authorization = ({
  policyCheck, allowedRoles, forbiddenFallback = null, children,
}: AuthorizationProps) => {
  const { checkAccess } = useAuthorization();

  const canAccess = allowedRoles
    ? checkAccess({ allowedRoles })
    : policyCheck ?? false;

  return <>{canAccess ? children : forbiddenFallback}</>;
};
```

```tsx
// Only admins see the delete button
<Authorization allowedRoles={['ADMIN']}>
  <DeleteUserButton />
</Authorization>
```

---

## `sec-pbac`

**Why it matters:** Role checks alone cannot handle resource-level permissions (e.g. only the author of a comment can delete it). Policy-based access control encodes these rules as named functions, keeping them testable and in one place.

❌ **Bad — inline resource ownership check:**

```tsx
// ❌ Logic scattered across components; inconsistent if changed in one place but not another
{user.id === comment.author?.id || user.role === 'ADMIN' ? (
  <DeleteCommentButton />
) : null}
```

✅ **Good — named policy functions:**

```tsx
// src/lib/authorization.tsx
export const POLICIES = {
  'comment:delete': (user: User, comment: Comment) => {
    if (user.role === 'ADMIN') return true;
    if (user.role === 'USER' && comment.author?.id === user.id) return true;
    return false;
  },
};
```

```tsx
// Usage — consistent everywhere
<Authorization policyCheck={POLICIES['comment:delete'](user, comment)}>
  <DeleteCommentButton />
</Authorization>
```

---

## `sec-xss-prevention`

**Why it matters:** React escapes JSX text by default, but `dangerouslySetInnerHTML` bypasses this. Any user-generated content rendered as raw HTML must be sanitized or it becomes an XSS vector.

❌ **Bad — rendering unsanitized HTML:**

```tsx
// ❌ Arbitrary HTML from a user or API directly in the DOM
<div dangerouslySetInnerHTML={{ __html: markdownContent }} />
```

✅ **Good — sanitize before rendering:**

```tsx
import DOMPurify from 'dompurify';

export const MdPreview = ({ content }: { content: string }) => {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: DOMPurify.sanitize(content),
      }}
    />
  );
};
```

**Rules:**
- Never use `dangerouslySetInnerHTML` without wrapping in `DOMPurify.sanitize()`.
- Validate and sanitize all user inputs on the **server** as well — never trust client-side validation alone.
- See [OWASP Top 10 Client-Side Security Risks](https://owasp.org/www-project-top-10-client-side-security-risks/) for reference.
