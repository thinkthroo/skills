# Toucan — Codebase Architecture (Full Reference)

All rules compiled in priority order. Examples use a **React SPA** with
React Query, Zustand, React Hook Form, and Vite throughout.

---

# 1. Project Structure (CRITICAL)

---

## `struct-directory-layout`

**Why it matters:** A predictable top-level layout means every developer knows immediately where any piece of code lives. Mixing concerns creates a tangled codebase that is hard to navigate and test.

**Top-level `src/` directory map:**

```
src/
├── app/               # Application shell — routes, providers, router config
│   ├── routes/        # Page components organised by path structure
│   │   ├── landing.tsx
│   │   ├── not-found.tsx
│   │   ├── auth/
│   │   │   ├── login.tsx
│   │   │   └── register.tsx
│   │   └── app/
│   │       ├── root.tsx
│   │       ├── dashboard.tsx
│   │       └── resources/
│   │           ├── resources.tsx
│   │           └── resource.tsx
│   ├── provider.tsx
│   └── router.tsx
│
├── assets/
├── components/        # Shared components used across multiple features
│   └── ui/            # UI primitives (button, dialog, form, spinner, notifications)
├── config/
│   ├── env.ts
│   └── paths.ts
├── features/          # Feature modules — the core of the application
│   └── <feature>/
│       ├── api/
│       ├── components/
│       ├── hooks/
│       ├── stores/
│       ├── types/
│       └── utils/
├── hooks/
├── lib/
│   ├── api-client.ts
│   ├── auth.tsx
│   ├── authorization.tsx
│   └── react-query.ts
├── stores/
├── testing/
├── types/
└── utils/
    └── cn.ts
```

---

## `struct-data-flow`

**Why it matters:** Unidirectional imports prevent circular dependencies and untestable code.

```
shared (components, hooks, lib, types, utils)
         ↓
    features/<name>
         ↓
       app (routes, providers, router)
```

Never import from a higher layer into a lower one. Features never import from `app/`.

---

## `struct-feature-modules`

**Why it matters:** Each feature owns its API hooks, components, stores, and types. Removing a feature doesn't break anything else.

```
src/features/resources/
├── api/
│   ├── get-resources.ts
│   ├── get-resource.ts
│   ├── create-resource.ts
│   ├── update-resource.ts
│   └── delete-resource.ts
├── components/
├── hooks/
├── stores/
├── types/
└── utils/
```

Rules: only include subdirectories the feature uses; never create a barrel `index.ts`.

---

## `struct-no-cross-feature`

**Why it matters:** Cross-feature imports create coupling. Compose features at the app route level instead.

```typescript
// src/app/routes/app/discussions/discussion.tsx  ← compose here
import { DiscussionView } from '@/features/discussions/components/discussion-view';
import { CommentsList }   from '@/features/comments/components/comments-list';
```

---

## `struct-file-placement`

| What you're creating | Where it goes |
|---|---|
| A new feature | `src/features/<feature-name>/` |
| Component used by one feature | `src/features/<feature>/components/` |
| Component used by 2+ features | `src/components/` |
| UI primitive | `src/components/ui/` |
| API hook | `src/features/<feature>/api/` |
| Pre-configured library instance | `src/lib/` |
| Global store | `src/stores/` |
| Feature-specific store | `src/features/<feature>/stores/` |
| Shared type | `src/types/` |
| Shared utility | `src/utils/` |
| Shared hook | `src/hooks/` |
| Route/page | `src/app/routes/` |
| Test utilities & mocks | `src/testing/` |
| Env vars | `src/config/env.ts` |

---

# 2. API Layer (CRITICAL)

---

## `api-single-client`

**Why it matters:** One Axios instance with shared interceptors. Never create a second instance.

```typescript
// src/lib/api-client.ts
import Axios, { InternalAxiosRequestConfig } from 'axios';
import { useNotifications } from '@/components/ui/notifications';
import { env }   from '@/config/env';
import { paths } from '@/config/paths';

function authRequestInterceptor(config: InternalAxiosRequestConfig) {
  if (config.headers) config.headers.Accept = 'application/json';
  config.withCredentials = true;
  return config;
}

export const api = Axios.create({ baseURL: env.API_URL });

api.interceptors.request.use(authRequestInterceptor);
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    const message = error.response?.data?.message || error.message;
    useNotifications.getState().addNotification({ type: 'error', title: 'Error', message });
    if (error.response?.status === 401) {
      window.location.href = paths.auth.login.getHref(window.location.pathname);
    }
    return Promise.reject(error);
  },
);
```

---

## `api-interceptors`

Three responsibilities: (1) attach auth headers, (2) unwrap `response.data`, (3) show error notifications and redirect on 401. All re-thrown so React Query tracks error state.

---

## `api-query-pattern`

Three-part structure — fetcher + queryOptions factory + custom hook:

```typescript
// src/features/resources/api/get-resources.ts
export const getResources = (page = 1): Promise<{ data: Resource[]; meta: Meta }> =>
  api.get('/resources', { params: { page } });

export const getResourcesQueryOptions = ({ page }: { page?: number } = {}) =>
  queryOptions({
    queryKey: page ? ['resources', { page }] : ['resources'],
    queryFn:  () => getResources(page),
  });

export const useResources = ({ queryConfig, page }: UseResourcesOptions = {}) =>
  useQuery({ ...getResourcesQueryOptions({ page }), ...queryConfig });
```

---

## `api-mutation-pattern`

Three-part structure — Zod schema + mutation function + cache-invalidating hook:

```typescript
export const createResourceInputSchema = z.object({
  title: z.string().min(1, 'Required'),
  body:  z.string().min(1, 'Required'),
});

export const createResource = ({ data }: { data: CreateResourceInput }): Promise<Resource> =>
  api.post('/resources', data);

export const useCreateResource = ({ mutationConfig }: UseCreateResourceOptions = {}) => {
  const queryClient = useQueryClient();
  const { onSuccess, ...restConfig } = mutationConfig || {};
  return useMutation({
    onSuccess: (...args) => {
      queryClient.invalidateQueries({ queryKey: getResourcesQueryOptions().queryKey });
      onSuccess?.(...args);
    },
    ...restConfig,
    mutationFn: createResource,
  });
};
```

---

## `api-prefetching`

Prefetch on hover so data is ready before the user clicks:

```tsx
<Link
  to={`/resources/${resource.id}`}
  onMouseEnter={() => queryClient.prefetchQuery(getResourceQueryOptions(resource.id))}
>
  {resource.title}
</Link>
```

---

# 3. Security (HIGH)

---

## `sec-token-storage`

Store JWTs in HttpOnly cookies. Never `localStorage` or `sessionStorage`.

```typescript
// Always set withCredentials so cookies are sent automatically
api.interceptors.request.use((config) => {
  config.withCredentials = true;
  return config;
});
```

---

## `sec-auth-config`

Use `react-query-auth` to integrate auth state with React Query:

```typescript
// src/lib/auth.tsx
export const { useUser, useLogin, useLogout, useRegister, AuthLoader } = configureAuth({
  userFn:     () => api.get('/auth/me').then(r => r.data),
  loginFn:    async (data: LoginInput) => {
    const response = await api.post('/auth/login', data);
    return response.user;
  },
  registerFn: async (data: RegisterInput) => {
    const response = await api.post('/auth/register', data);
    return response.user;
  },
  logoutFn: () => api.post('/auth/logout'),
});
```

---

## `sec-protected-routes`

One `ProtectedRoute` component applied at the router level:

```tsx
export const ProtectedRoute = ({ children }: { children: React.ReactNode }) => {
  const user = useUser();
  const location = useLocation();
  if (!user.data) return <Navigate to={paths.auth.login.getHref(location.pathname)} replace />;
  return children;
};
```

---

## `sec-rbac`

Centralised role checking via `useAuthorization` and `Authorization` component:

```tsx
<Authorization allowedRoles={['ADMIN']}>
  <DeleteUserButton />
</Authorization>
```

---

## `sec-pbac`

Named policy functions for resource-level access:

```typescript
export const POLICIES = {
  'comment:delete': (user: User, comment: Comment) =>
    user.role === 'ADMIN' || comment.author?.id === user.id,
};
```

```tsx
<Authorization policyCheck={POLICIES['comment:delete'](user, comment)}>
  <DeleteCommentButton />
</Authorization>
```

---

## `sec-xss-prevention`

Always sanitize user-generated HTML with DOMPurify:

```tsx
import DOMPurify from 'dompurify';

export const MdPreview = ({ content }: { content: string }) => (
  <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(content) }} />
);
```

---

# 4. State Management (MEDIUM-HIGH)

---

## `state-categories`

| Category | Tool |
|----------|------|
| Component State | `useState`, `useReducer` |
| Application State | Zustand |
| Server Cache State | React Query |
| Form State | React Hook Form + Zod |
| URL State | React Router |

---

## `state-component-state`

Default to `useState`. Use `useReducer` when one action updates multiple sub-values. Lift state only when another component needs it.

---

## `state-global-ui`

One focused Zustand store per concern:

```typescript
// src/components/ui/notifications/notifications-store.ts
export const useNotifications = create<NotificationsStore>((set) => ({
  notifications: [],
  addNotification: (notification) =>
    set((state) => ({
      notifications: [...state.notifications, { id: nanoid(), ...notification }],
    })),
  dismissNotification: (id) =>
    set((state) => ({
      notifications: state.notifications.filter((n) => n.id !== id),
    })),
}));
```

---

## `state-server-cache`

React Query is the only cache for server data. Never store API data in Zustand.

```typescript
const { data, isLoading, error } = useResources({ page: 1 });
```

---

## `state-form-state`

React Hook Form + Zod schema shared with the API file:

```tsx
const form = useForm<CreateResourceInput>({
  resolver: zodResolver(createResourceInputSchema),
});
```

---

## `state-url-state`

URL params for identifiers; search params for filters and pagination:

```tsx
const { resourceId } = useParams();
const [searchParams, setSearchParams] = useSearchParams();
const page = Number(searchParams.get('page') || '1');
```

---

# 5. Component Structure (MEDIUM)

---

## `comp-shared-vs-feature`

- One feature uses it → `src/features/<f>/components/`
- Two or more features use it → `src/components/`

---

## `comp-no-nested-render`

Never write render functions inside a component. Extract as a separate named component.

---

## `comp-composition-pattern`

Pass components as props instead of proliferating props for customisation:

```tsx
<ConfirmationDialog
  title="Delete?"
  triggerButton={<Button variant="destructive">Delete</Button>}
  confirmButton={<Button variant="destructive" onClick={handleDelete}>Yes, delete</Button>}
/>
```

---

## `comp-tailwind-cn`

```typescript
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Always use `cn()` for conditional classes. Accept a `className` prop on every component.

---

## `comp-shadcn-pattern`

Components live in `src/components/ui/` as owned source code (not npm packages). Built on Radix UI + Tailwind CSS. Component names PascalCase; files kebab-case; props type `<Name>Props`; `forwardRef` + `displayName` for ref-forwarding components.

---

## `comp-form-pattern`

```tsx
<Form schema={createResourceInputSchema} onSubmit={handleSubmit}>
  {({ register, formState }) => (
    <>
      <Input label="Title" error={formState.errors.title} registration={register('title')} />
      <Button type="submit" disabled={formState.isSubmitting}>Create</Button>
    </>
  )}
</Form>
```

---

# 6. Error Handling (MEDIUM)

---

## `err-central-interceptor`

All API errors: global notification + 401 redirect in the Axios response interceptor. Errors re-thrown so React Query tracks `isError` state.

---

## `err-error-boundaries`

Three levels:
1. **App-level** — full-page error; wraps everything.
2. **Route-level** — `ErrorBoundary` on router entries; keeps navigation intact.
3. **Component-level** — isolates individual sections.

---

## `err-query-errors`

```tsx
const { data, isError, error } = useResources({ page });
if (isError) return <div>Error: {error.message}</div>;
```

---

## `err-sentry`

```typescript
Sentry.init({ dsn: env.SENTRY_DSN, environment: import.meta.env.MODE });
```

Upload source maps; use `Sentry.ErrorBoundary` wrapper; monitor after each deploy.

---

# 7. Performance (LOW-MEDIUM)

---

## `perf-code-splitting`

```tsx
lazy: () => import('./routes/app/dashboard').then(convert(queryClient)),
```

Split at route boundaries. Don't split individual components unless they are very heavy.

---

## `perf-state-optimizations`

Split unrelated state values. Keep state local. Use lazy initialiser `useState(() => fn())`.

---

## `perf-children-optimization`

Pass stable components via `children` to prevent re-renders from the parent's state changes.

---

## `perf-image-optimization`

```tsx
<img loading="lazy" src="/image.webp" srcSet="..." sizes="..." alt="..." />
```

Prefer WEBP; use `loading="lazy"`; provide `srcset` for responsive images.

---

## `perf-prefetching`

Prefetch on hover. Use route loaders to start fetching before the component mounts.

---

# 8. Project Standards (LOW-MEDIUM)

---

## `standards-eslint`

Import restriction rules enforce unidirectional flow and no cross-feature imports. `check-file` plugin enforces kebab-case naming for files and folders.

---

## `standards-prettier`

```json
{ "singleQuote": true, "trailingComma": "all", "printWidth": 80, "tabWidth": 2, "semi": true }
```

Format on save. `eslint-config-prettier` resolves conflicts.

---

## `standards-typescript`

Strict mode always on. No `any`. Zod for runtime validation. Update types before fixing downstream TypeScript errors.

---

## `standards-husky`

```js
// lint-staged.config.mjs
export default {
  '*.{ts,tsx}': ['eslint --fix', 'prettier --write'],
  '*.{json,md}': ['prettier --write'],
};
```

---

## `standards-absolute-imports`

```typescript
import { Button } from '@/components/ui/button';
```

Configured via `tsconfig.json` `paths` + `vite.config.ts` `alias`.

---

# 9. Deployment (LOW)

---

## `deploy-platform`

Vercel or Netlify for zero-config. AWS CloudFront for enterprise/custom infra.

---

## `deploy-env-vars`

```typescript
// src/config/env.ts
export const env = {
  API_URL:    import.meta.env.VITE_API_URL    as string,
  SENTRY_DSN: import.meta.env.VITE_SENTRY_DSN as string,
};
```

Never read `import.meta.env` directly in application code.

---

## `deploy-ci-cd`

Pipeline: install → lint → typecheck → test → build → E2E → deploy.

---

## `deploy-caching`

Static assets (content-hashed by Vite): `Cache-Control: public, max-age=31536000, immutable`.
HTML: `Cache-Control: no-cache`.

---

## `deploy-preview`

Every PR gets a unique deployment URL. E2E tests run against it. Cleaned up on merge.

---

# 10. Testing (LOW)

---

## `test-strategy`

Integration-first. Unit for pure functions and complex components. E2E for critical user journeys only. Mock HTTP with MSW — never mock modules.

---

## `test-unit`

```tsx
test('calls onConfirm when confirmed', async () => {
  const onConfirm = vi.fn();
  render(<ConfirmationDialog ... confirmButton={<button onClick={onConfirm}>Confirm</button>} />);
  await userEvent.click(screen.getByRole('button', { name: /delete/i }));
  await userEvent.click(screen.getByRole('button', { name: /confirm/i }));
  expect(onConfirm).toHaveBeenCalledTimes(1);
});
```

---

## `test-integration`

```tsx
renderApp('/app/resources');
await waitFor(() => expect(screen.getByText(resource.title)).toBeInTheDocument());
```

Every feature route gets an integration test. Uses `renderApp` util and MSW handlers.

---

## `test-e2e`

```typescript
await page.goto('/auth/login');
await page.fill('[name="email"]', 'test@example.com');
await page.click('button[type="submit"]');
await expect(page).toHaveURL('/app/dashboard');
```

---

## `test-msw`

```typescript
http.get('/api/resources', () =>
  HttpResponse.json({ data: db.resource.getAll(), meta: { total: db.resource.count() } }),
),
```

MSW intercepts HTTP requests. Data lives in an in-memory `db` (mswjs/data). Test data generated with `@faker-js/faker`.
