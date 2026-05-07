# Error Handling Rules

> All examples use Axios + React Query + React Error Boundary.

---

## `err-central-interceptor`

**Why it matters:** Handling API errors in one interceptor means every network failure surfaces a notification automatically. Without central handling, each feature must duplicate error notification logic or silently swallow errors.

❌ **Bad — error handling scattered across features:**

```typescript
// ❌ Every caller must handle the notification manually
const { data } = await api.get('/resources').catch((error) => {
  toast.error(error.message); // duplicated in every feature
  throw error;
});
```

✅ **Good — central Axios response interceptor:**

```typescript
// src/lib/api-client.ts
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    const message = error.response?.data?.message || error.message;

    // Global notification — all API errors trigger this automatically
    useNotifications.getState().addNotification({
      type: 'error',
      title: 'Error',
      message,
    });

    // Automatic session expiration handling
    if (error.response?.status === 401) {
      window.location.href = paths.auth.login.getHref(window.location.pathname);
    }

    return Promise.reject(error); // re-throw so React Query tracks error state
  },
);
```

Custom per-mutation error handling (in addition to the global notification):

```tsx
// ✅ Add specific handling on top of the global behaviour
const createResource = useCreateResource({
  mutationConfig: {
    onError: (error) => {
      // Specific action for this mutation's failure
      console.error('Failed to create resource:', error);
    },
  },
});
```

---

## `err-error-boundaries`

**Why it matters:** A single top-level error boundary means one rendering error takes down the whole app. Multiple boundaries at different levels contain the blast radius — a broken sidebar doesn't break the main content.

❌ **Bad — single error boundary for the entire app:**

```tsx
// ❌ Any rendering error anywhere destroys the full page
<ErrorBoundary FallbackComponent={MainErrorFallback}>
  <EntireApp />
</ErrorBoundary>
```

✅ **Good — three levels of error boundaries:**

**Level 1 — App-level (catches catastrophic errors):**

```tsx
// src/app/provider.tsx
import { ErrorBoundary } from 'react-error-boundary';
import { MainErrorFallback } from '@/components/errors/main';

export const AppProvider = ({ children }: { children: React.ReactNode }) => (
  <ErrorBoundary FallbackComponent={MainErrorFallback}>
    {/* rest of providers */}
    {children}
  </ErrorBoundary>
);
```

```tsx
// src/components/errors/main.tsx
export const MainErrorFallback = ({ error, resetErrorBoundary }: FallbackProps) => (
  <div role="alert">
    <h2>Something went wrong</h2>
    <p>{error.message}</p>
    <button onClick={resetErrorBoundary}>Try again</button>
  </div>
);
```

**Level 2 — Route-level (keeps navigation working):**

```tsx
// src/app/router.tsx
{
  path: paths.app.root.path,
  element: <ProtectedRoute><AppRoot /></ProtectedRoute>,
  ErrorBoundary: AppRootErrorBoundary,  // ← route-level boundary
  children: [
    {
      path: paths.app.discussions.path,
      lazy: () => import('./routes/app/discussions/discussions'),
    },
  ],
}
```

**Level 3 — Component-level (isolates individual sections):**

```tsx
// ✅ An error in DiscussionView doesn't break the rest of the page
<ErrorBoundary fallback={<p>Failed to load discussion</p>}>
  <DiscussionView />
</ErrorBoundary>
```

**Error boundary strategy:**
1. **App-level** — Catches catastrophic errors; shows full-page error state.
2. **Route-level** — Catches route-specific errors; keeps navigation working.
3. **Component-level** — Catches feature-specific errors; keeps the rest of the page intact.

---

## `err-query-errors`

**Why it matters:** React Query's built-in `isError` and `error` states let components display inline error messages without duplicating try/catch logic. Combined with the global API interceptor, most errors are both notified to the user and available in the component.

❌ **Bad — try/catch inside a component:**

```tsx
// ❌ Manual loading/error state management; duplicates React Query's job
const [data, setData] = useState(null);
const [error, setError] = useState(null);

useEffect(() => {
  api.get('/resources').then(setData).catch(setError);
}, []);
```

✅ **Good — React Query error state in the component:**

```tsx
// ✅ Query error state
const { data, isLoading, isError, error } = useResources({ page });

if (isError) {
  return <div>Error loading resources: {error.message}</div>;
}
```

```tsx
// ✅ Mutation error state
const mutation = useCreateResource({
  mutationConfig: {
    onSuccess: () => addNotification({ type: 'success', title: 'Created!' }),
    onError: (error) => {
      // Global notification already shown by interceptor.
      // Add specific handling here if needed.
    },
  },
});

// Inline error display in the form
{mutation.isError && (
  <p className="text-red-500">Failed to create: {mutation.error.message}</p>
)}
```

---

## `err-sentry`

**Why it matters:** Client-side errors are often never reported unless you explicitly instrument them. Sentry captures them automatically, attaches user context, and maps minified stack traces back to source code via source maps.

❌ **Bad — log-only error handling:**

```tsx
// ❌ Error is logged to the console but never reaches your team
catch (error) {
  console.error('Something went wrong', error);
}
```

✅ **Good — Sentry integration:**

```typescript
// Initialize early in the app entry point
import * as Sentry from '@sentry/react';
import { env } from '@/config/env';

Sentry.init({
  dsn: env.SENTRY_DSN,
  environment: import.meta.env.MODE,
  integrations: [new Sentry.BrowserTracing()],
  tracesSampleRate: 1.0,
});
```

```tsx
// Use Sentry's error boundary wrapper for automatic capture
import * as Sentry from '@sentry/react';

<Sentry.ErrorBoundary fallback={<MainErrorFallback />}>
  <App />
</Sentry.ErrorBoundary>
```

**Rules:**
- Upload source maps to Sentry so stack traces reference original TypeScript.
- Use `Sentry.captureException(error)` in manual catch blocks.
- Set `environment` from `import.meta.env.MODE` so dev and production are distinguished.
- Monitor Sentry after each deployment for new errors.
