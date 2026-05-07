# API Layer Rules

> All examples use generic `Resource`, `resources`, etc.
> Swap entity names for your own domain.

---

## `api-single-client`

**Why it matters:** Multiple Axios instances mean multiple HTTP connections, conflicting configurations, and inconsistent behaviour (auth headers, response unwrapping, error notifications). There must be exactly one client, created once, imported everywhere.

❌ **Bad — creating a second Axios instance inside a feature:**

```typescript
// src/features/resources/api/get-resources.ts
import axios from 'axios';

// ❌ Duplicates the client — different instance, no shared interceptors
const localApi = axios.create({ baseURL: '/api' });

export const getResources = () => localApi.get('/resources');
```

✅ **Good — import the single pre-configured client:**

```typescript
// src/lib/api-client.ts  ← THE one client file
import Axios, { InternalAxiosRequestConfig } from 'axios';
import { useNotifications } from '@/components/ui/notifications';
import { env } from '@/config/env';
import { paths } from '@/config/paths';

function authRequestInterceptor(config: InternalAxiosRequestConfig) {
  if (config.headers) {
    config.headers.Accept = 'application/json';
  }
  config.withCredentials = true;
  return config;
}

export const api = Axios.create({
  baseURL: env.API_URL,
});

api.interceptors.request.use(authRequestInterceptor);
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    const message = error.response?.data?.message || error.message;
    useNotifications.getState().addNotification({
      type: 'error',
      title: 'Error',
      message,
    });
    if (error.response?.status === 401) {
      window.location.href = paths.auth.login.getHref(window.location.pathname);
    }
    return Promise.reject(error);
  },
);
```

```typescript
// src/features/resources/api/get-resources.ts
import { api } from '@/lib/api-client';  // ✅ the one instance
```

---

## `api-interceptors`

**Why it matters:** Handling auth headers, response unwrapping, and error notifications in a single place means no feature needs to duplicate this logic. Every API call benefits automatically.

**Three responsibilities of the interceptors:**

1. **Request interceptor** — Attaches `Accept: application/json` and `withCredentials: true` for cookie-based auth.
2. **Response interceptor (success)** — Returns `response.data` directly so consumers receive the payload, not the Axios wrapper.
3. **Response interceptor (error)** — Shows an error notification toast and redirects to login on 401.

```typescript
// All three in src/lib/api-client.ts
api.interceptors.request.use(authRequestInterceptor);

api.interceptors.response.use(
  (response) => response.data,        // unwrap — consumers get data, not AxiosResponse
  (error) => {
    const message = error.response?.data?.message || error.message;
    useNotifications.getState().addNotification({ type: 'error', title: 'Error', message });
    if (error.response?.status === 401) {
      window.location.href = paths.auth.login.getHref(window.location.pathname);
    }
    return Promise.reject(error);     // re-throw so React Query tracks error state
  },
);
```

**Rules:**
- `withCredentials: true` — always set for HttpOnly cookie auth.
- Response is unwrapped — fetcher functions receive data directly, not `AxiosResponse<T>`.
- Errors are re-thrown — React Query can track them in `isError` / `error` state.
- 401 auto-redirects — no feature needs to handle session expiration manually.

---

## `api-query-pattern`

**Why it matters:** A consistent three-part structure (fetcher + queryOptions factory + custom hook) makes query hooks composable, testable, and reusable for prefetching and cache invalidation without duplication.

❌ **Bad — mixing fetching and React Query logic together:**

```typescript
// Everything in one place makes testing and reuse harder
export const useResources = (page = 1) => {
  return useQuery({
    queryKey: ['resources', page],
    queryFn: () => api.get('/resources', { params: { page } }),
  });
};
```

✅ **Good — three separate parts:**

```typescript
// src/features/resources/api/get-resources.ts
import { queryOptions, useQuery } from '@tanstack/react-query';
import { api } from '@/lib/api-client';
import { QueryConfig } from '@/lib/react-query';
import { Resource, Meta } from '@/types/api';

// 1. Fetcher function — pure async, no React Query logic
export const getResources = (page = 1): Promise<{ data: Resource[]; meta: Meta }> => {
  return api.get('/resources', { params: { page } });
};

// 2. Query options factory — exported for prefetching and cache invalidation
export const getResourcesQueryOptions = ({ page }: { page?: number } = {}) => {
  return queryOptions({
    queryKey: page ? ['resources', { page }] : ['resources'],
    queryFn: () => getResources(page),
  });
};

// 3. Custom hook — composes queryOptions + allows consumer customisation
type UseResourcesOptions = {
  page?: number;
  queryConfig?: QueryConfig<typeof getResourcesQueryOptions>;
};

export const useResources = ({ queryConfig, page }: UseResourcesOptions = {}) => {
  return useQuery({
    ...getResourcesQueryOptions({ page }),
    ...queryConfig,
  });
};
```

File naming convention:
```
src/features/<feature>/api/
├── get-<resources>.ts       # List query (plural noun)
├── get-<resource>.ts        # Single item query (singular noun)
├── create-<resource>.ts     # Create mutation
├── update-<resource>.ts     # Update mutation
└── delete-<resource>.ts     # Delete mutation
```

---

## `api-mutation-pattern`

**Why it matters:** A consistent three-part mutation structure (Zod schema + mutation function + custom hook with cache invalidation) means validation is shared between the form and the API, and cache stays in sync after every write.

❌ **Bad — validation and cache logic scattered across files:**

```typescript
// ❌ No Zod schema, manual cache invalidation in the component
const handleSubmit = async (data) => {
  await api.post('/resources', data);
  queryClient.invalidateQueries(['resources']); // ← in the component, not colocated
};
```

✅ **Good — three-part structure:**

```typescript
// src/features/resources/api/create-resource.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { z } from 'zod';
import { api } from '@/lib/api-client';
import { MutationConfig } from '@/lib/react-query';
import { Resource } from '@/types/api';
import { getResourcesQueryOptions } from './get-resources';

// 1. Zod schema — shared with the form component
export const createResourceInputSchema = z.object({
  title: z.string().min(1, 'Required'),
  body:  z.string().min(1, 'Required'),
});

export type CreateResourceInput = z.infer<typeof createResourceInputSchema>;

// 2. Mutation function — pure async, no React Query logic
export const createResource = ({ data }: { data: CreateResourceInput }): Promise<Resource> => {
  return api.post('/resources', data);
};

// 3. Custom hook — cache invalidation + consumer callbacks
type UseCreateResourceOptions = {
  mutationConfig?: MutationConfig<typeof createResource>;
};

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

**Cache invalidation strategy:**
- **Create** → `invalidateQueries` on the list query key.
- **Update** → `refetchQueries` on the single item + `invalidateQueries` on the list.
- **Delete** → `invalidateQueries` on the list query key.

---

## `api-prefetching`

**Why it matters:** Loading data before the user navigates to a page eliminates the loading spinner they would otherwise see. Prefetching on hover is cheap — most users hover before clicking.

❌ **Bad — data loads only after navigation:**

```tsx
// User clicks → route renders → loading spinner → data appears (slow)
<Link to={`/resources/${resource.id}`}>{resource.title}</Link>
```

✅ **Good — prefetch on hover:**

```tsx
import { useQueryClient } from '@tanstack/react-query';
import { getResourceQueryOptions } from '../api/get-resource';

function ResourcesList() {
  const queryClient = useQueryClient();

  return resources.map((resource) => (
    <Link
      key={resource.id}
      to={`/resources/${resource.id}`}
      onMouseEnter={() => {
        queryClient.prefetchQuery(getResourceQueryOptions(resource.id));
      }}
    >
      {resource.title}
    </Link>
  ));
}
```

For route-level prefetching (data starts loading before the component renders):

```typescript
// In the route module — exported as clientLoader
export const clientLoader = (queryClient: QueryClient) => async () => {
  const query = getResourcesQueryOptions();
  return queryClient.getQueryData(query.queryKey) ?? (await queryClient.fetchQuery(query));
};
```
