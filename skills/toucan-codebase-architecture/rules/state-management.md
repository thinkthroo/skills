# State Management Rules

> All examples use generic `Resource`, `Notification`, etc.
> Swap entity names for your own domain.

---

## `state-categories`

**Why it matters:** Using the wrong tool for a category of state causes bugs and bloat. Putting server data in Zustand means double-caching and stale data. Using `useState` for global UI state causes prop drilling. Each category has one right tool.

| Category | What it is | Tool |
|----------|-----------|------|
| Component State | Local UI state for a single component | `useState`, `useReducer` |
| Application State | Global UI state (modals, notifications, theme) | Zustand |
| Server Cache State | Data fetched from the server | React Query (`@tanstack/react-query`) |
| Form State | Form inputs, validation, submission | React Hook Form + Zod |
| URL State | State encoded in the URL (params, query strings) | React Router |

**Decision tree:**

```
Is it data from the server?
  → YES → React Query (Server Cache State)
  → NO ↓

Is it form input data?
  → YES → React Hook Form + Zod (Form State)
  → NO ↓

Should it survive a page refresh or be shareable via URL?
  → YES → React Router URL params / search params (URL State)
  → NO ↓

Is it needed by multiple unrelated components?
  → YES → Zustand store (Application State)
  → NO ↓

Keep it local → useState or useReducer (Component State)
```

---

## `state-component-state`

**Why it matters:** Default to local state. Elevating state to a global store when it's only used by one component creates unnecessary coupling and increases the number of re-renders.

❌ **Bad — putting local toggle state in a global store:**

```typescript
// ❌ Global store for a single component's open/close state
export const useDialogStore = create(() => ({ isOpen: false, toggle: () => ... }));
```

✅ **Good — keep it local:**

```tsx
// ✅ Simple independent state
const [isOpen, setIsOpen] = useState(false);

// ✅ Complex related state with multiple sub-values — use reducer
type State = { count: number; error: string | null; isLoading: boolean };
type Action = { type: 'increment' } | { type: 'setError'; payload: string } | { type: 'reset' };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment':  return { ...state, count: state.count + 1 };
    case 'setError':   return { ...state, error: action.payload };
    case 'reset':      return { count: 0, error: null, isLoading: false };
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0, error: null, isLoading: false });
```

**Rules:**
- Default to `useState` for simple, independent values.
- Use `useReducer` when a single action should update multiple pieces of state.
- Always start local — lift state only when another component needs it.
- Pass down via props before considering context or global stores.

---

## `state-global-ui`

**Why it matters:** Zustand stores provide global UI state (notifications, modals, theme) without prop drilling and without the re-render cost of React Context. Each store should own one concern only.

❌ **Bad — one giant store for everything:**

```typescript
// ❌ A change to notifications re-renders components that only care about theme
export const useAppStore = create(() => ({
  notifications: [],
  theme: 'light',
  sidebarOpen: false,
  addNotification: ...,
  setTheme: ...,
  toggleSidebar: ...,
}));
```

✅ **Good — one focused store per concern:**

```typescript
// src/components/ui/notifications/notifications-store.ts
import { nanoid } from 'nanoid';
import { create } from 'zustand';

export type Notification = {
  id: string;
  type: 'info' | 'warning' | 'success' | 'error';
  title: string;
  message?: string;
};

type NotificationsStore = {
  notifications: Notification[];
  addNotification:    (notification: Omit<Notification, 'id'>) => void;
  dismissNotification:(id: string) => void;
};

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

**Rules:**
- One Zustand store per concern (notifications, theme, sidebar, etc.).
- Stores can be read outside React via `useStore.getState()` — useful in API interceptors.
- Global UI stores live in `src/stores/` or colocated with the component (e.g. `components/ui/notifications/`).
- Feature-specific stores live in `src/features/<feature>/stores/`.
- **Never put server data in Zustand** — React Query handles that.

---

## `state-server-cache`

**Why it matters:** React Query manages all the complexity of server data: caching, background refetching, deduplication, and stale-while-revalidate. Duplicating this in Zustand means stale data, race conditions, and double the code.

❌ **Bad — fetched data stored in a Zustand store:**

```typescript
// ❌ Manual cache, no background updates, no deduplication
export const useResourceStore = create((set) => ({
  resources: [],
  fetchResources: async () => {
    const data = await api.get('/resources');
    set({ resources: data });
  },
}));
```

✅ **Good — React Query as the only server cache:**

```typescript
// ✅ Query — reading server data
const { data, isLoading, error } = useResources({ page: 1 });

// ✅ Mutation — writing server data
const createResource = useCreateResource({
  mutationConfig: {
    onSuccess: () => {
      addNotification({ type: 'success', title: 'Resource created' });
    },
  },
});
```

**Cache invalidation strategy:**
- **Create** → `invalidateQueries` on the list query.
- **Update** → `refetchQueries` on the single item + `invalidateQueries` on the list.
- **Delete** → `invalidateQueries` on the list query.

---

## `state-form-state`

**Why it matters:** React Hook Form keeps form state uncontrolled (refs, not state), which avoids re-renders on every keystroke. Zod schemas are shared between the API layer and form validation, preventing duplication.

❌ **Bad — controlled inputs with useState:**

```tsx
// ❌ Re-renders on every character typed; no schema sharing with the API layer
const [title, setTitle] = useState('');
const [body,  setBody]  = useState('');

const handleSubmit = () => {
  if (!title) return alert('Title required');
  createResource({ title, body });
};
```

✅ **Good — React Hook Form + Zod:**

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
// Re-use the schema defined in the API file
import { createResourceInputSchema, CreateResourceInput } from '../api/create-resource';

function CreateResourceForm({ onSuccess }: { onSuccess: () => void }) {
  const form = useForm<CreateResourceInput>({
    resolver: zodResolver(createResourceInputSchema),
  });

  const createResource = useCreateResource({
    mutationConfig: { onSuccess },
  });

  return (
    <form onSubmit={form.handleSubmit((data) => createResource.mutate({ data }))}>
      <input {...form.register('title')} />
      {form.formState.errors.title && (
        <span>{form.formState.errors.title.message}</span>
      )}
      <textarea {...form.register('body')} />
      <button type="submit" disabled={form.formState.isSubmitting}>
        Create
      </button>
    </form>
  );
}
```

**Rules:**
- React Hook Form for form state management.
- Zod schema defined in the API file; imported by the form component.
- Use the shared `<Form>` abstraction from `src/components/ui/form/form.tsx` when available.
- Prefer **uncontrolled** inputs (register pattern) over controlled inputs.

---

## `state-url-state`

**Why it matters:** State that lives in the URL is automatically shareable, bookmarkable, and survives page refresh. Moving it to component state means users lose it on refresh and can't share links.

❌ **Bad — pagination and filters in component state:**

```tsx
// ❌ Page resets to 1 when the user refreshes; can't share filtered views
const [page, setPage] = useState(1);
const [filter, setFilter] = useState('active');
```

✅ **Good — URL search params:**

```tsx
import { useSearchParams } from 'react-router';

const [searchParams, setSearchParams] = useSearchParams();

const page   = Number(searchParams.get('page')   || '1');
const filter = searchParams.get('filter') || 'all';

const goToPage = (newPage: number) =>
  setSearchParams({ page: String(newPage), filter });
```

```tsx
// ✅ URL params for resource identifiers
import { useParams } from 'react-router';

const { resourceId } = useParams();
```

**Rules:**
- URL params (`/resources/:id`) for resource identifiers.
- Search params (`?page=2&sort=newest`) for filters, pagination, and sorting.
- URL state is the source of truth for anything bookmarkable.
- Only React Router manages URL state — no additional libraries needed.
