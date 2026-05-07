# Performance Rules

> All examples use React + Vite + React Query with route-level code splitting.

---

## `perf-code-splitting`

**Why it matters:** Bundling all routes into a single JavaScript file means users downloading every feature on the first load, even features they never visit. Route-level splitting sends only the code needed for the current page.

❌ **Bad — all routes imported eagerly:**

```tsx
// ❌ Every page's code is included in the initial bundle
import DashboardPage from './routes/app/dashboard';
import DiscussionsPage from './routes/app/discussions/discussions';
import DiscussionPage from './routes/app/discussions/discussion';

const router = createBrowserRouter([
  { path: '/app/dashboard', element: <DashboardPage /> },
  { path: '/app/discussions', element: <DiscussionsPage /> },
]);
```

✅ **Good — route-level lazy imports:**

```tsx
// src/app/router.tsx
export const createAppRouter = (queryClient: QueryClient) =>
  createBrowserRouter([
    {
      path: paths.home.path,
      lazy: () => import('./routes/landing').then(convert(queryClient)),
    },
    {
      path: paths.app.root.path,
      element: <ProtectedRoute><AppRoot /></ProtectedRoute>,
      ErrorBoundary: AppRootErrorBoundary,
      children: [
        {
          path: paths.app.dashboard.path,
          lazy: () => import('./routes/app/dashboard').then(convert(queryClient)),
        },
        {
          path: paths.app.discussions.path,
          lazy: () => import('./routes/app/discussions/discussions').then(convert(queryClient)),
        },
      ],
    },
  ]);
```

For heavy non-route components (modals, charts):

```tsx
const HeavyChart = React.lazy(() => import('@/components/chart'));

function Dashboard() {
  return (
    <React.Suspense fallback={<Spinner />}>
      <HeavyChart />
    </React.Suspense>
  );
}
```

**Rules:**
- Split at **route boundaries** — each page is a separate chunk.
- Don't over-split — too many tiny chunks increase HTTP requests.
- Eagerly load critical routes (landing, auth) bundled with the main chunk.
- Lazy-load all feature routes (dashboard, settings, etc.).

---

## `perf-state-optimizations`

**Why it matters:** Careless state organisation is the most common cause of unnecessary React re-renders. State that changes frequently should be isolated so unrelated components don't re-render.

**1. Split state instead of grouping unrelated values:**

❌ **Bad:**
```tsx
// ❌ One state causes re-render for all four values
const [state, setState] = useState({ name: '', email: '', isOpen: false, count: 0 });
```

✅ **Good:**
```tsx
// ✅ Each state re-renders only what needs it
const [name,    setName]    = useState('');
const [email,   setEmail]   = useState('');
const [isOpen,  setIsOpen]  = useState(false);
const [count,   setCount]   = useState(0);
```

**2. Keep state close to where it's used:**

❌ **Bad:**
```tsx
function Parent() {
  const [search, setSearch] = useState('');
  return (
    <>
      <SearchInput value={search} onChange={setSearch} />
      <ExpensiveList /> {/* ❌ re-renders when search changes */}
    </>
  );
}
```

✅ **Good:**
```tsx
function SearchInput() {
  const [search, setSearch] = useState(''); // ✅ local to SearchInput
  return <input value={search} onChange={(e) => setSearch(e.target.value)} />;
}

function Parent() {
  return (
    <>
      <SearchInput />
      <ExpensiveList /> {/* ✅ never re-renders for search changes */}
    </>
  );
}
```

**3. Lazy state initialisation:**

```tsx
// ❌ BAD — expensive function runs on every render
const [state, setState] = useState(myExpensiveFn());

// ✅ GOOD — expensive function runs only once
const [state, setState] = useState(() => myExpensiveFn());
```

---

## `perf-children-optimization`

**Why it matters:** When a parent component re-renders, it re-renders all children defined inline. Passing a stable component via `children` prop creates an isolated VDOM subtree that doesn't re-render with the parent.

❌ **Bad — child re-renders when counter changes:**

```tsx
const Counter = () => {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>count: {count}</button>
      <PureComponent /> {/* ❌ re-renders unnecessarily with every count change */}
    </div>
  );
};
```

✅ **Good — pass as children to isolate re-renders:**

```tsx
const Counter = ({ children }: { children: React.ReactNode }) => {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>count: {count}</button>
      {children} {/* ✅ children reference is stable; no re-render */}
    </div>
  );
};

// Usage
<Counter>
  <PureComponent />
</Counter>
```

**Rules:**
- Use `children` to pass stable subtrees that shouldn't re-render with the parent.
- Wrap expensive components with `React.memo` only after measuring — don't prematurely optimise.
- Avoid `React.memo` everywhere; profile first.

---

## `perf-image-optimization`

**Why it matters:** Images are often the largest assets on the page. Lazy loading, responsive sizes, and modern formats reduce both page weight and LCP (Largest Contentful Paint).

❌ **Bad — non-optimised images:**

```tsx
// ❌ Always loaded; no responsive sizes; uncompressed format
<img src="/hero.png" alt="Hero" />
```

✅ **Good — lazy, responsive, modern format:**

```tsx
{/* ✅ Lazy load images not visible on initial paint */}
<img loading="lazy" src="/feature.webp" alt="Feature description" />

{/* ✅ Responsive images with srcset */}
<img
  srcSet="/hero-400.webp 400w, /hero-800.webp 800w, /hero-1200.webp 1200w"
  sizes="(max-width: 400px) 400px, (max-width: 800px) 800px, 1200px"
  src="/hero-800.webp"
  alt="Hero"
/>
```

**Rules:**
- Prefer WEBP over PNG/JPEG for smaller file sizes.
- Use `loading="lazy"` for images below the fold.
- Provide `srcset` + `sizes` for responsive images.

---

## `perf-prefetching`

**Why it matters:** Starting data fetches before the user navigates eliminates the loading state they would see after clicking. When a user hovers before clicking, the data is often ready by the time the route renders.

❌ **Bad — data only loads after navigation:**

```tsx
// User clicks → route renders → loading spinner → data (300ms perceived)
<Link to={`/resources/${id}`}>{title}</Link>
```

✅ **Good — prefetch on hover and via route loaders:**

```tsx
// ✅ Prefetch on hover — data ready before click
import { useQueryClient } from '@tanstack/react-query';
import { getResourceQueryOptions } from '../api/get-resource';

function ResourceLink({ resource }: { resource: Resource }) {
  const queryClient = useQueryClient();
  return (
    <Link
      to={`/resources/${resource.id}`}
      onMouseEnter={() => queryClient.prefetchQuery(getResourceQueryOptions(resource.id))}
    >
      {resource.title}
    </Link>
  );
}
```

```tsx
// ✅ Route loader — data fetched in parallel with the JS chunk download
export const clientLoader = (queryClient: QueryClient) => async () => {
  const query = getResourcesQueryOptions();
  return queryClient.getQueryData(query.queryKey) ?? (await queryClient.fetchQuery(query));
};
```

**Web Vitals to monitor:**
- **LCP** (Largest Contentful Paint) — How fast main content loads. Target: < 2.5s.
- **FID** (First Input Delay) — How quickly the app responds to interaction. Target: < 100ms.
- **CLS** (Cumulative Layout Shift) — Visual stability. Target: < 0.1.

Tools: [Lighthouse](https://web.dev/measure/), [PageSpeed Insights](https://pagespeed.web.dev/).

**Anti-patterns to avoid:**
- ❌ Storing all state in one giant global store (triggers full-tree re-renders).
- ❌ Using runtime CSS-in-JS (emotion, styled-components) for performance-critical components.
- ❌ Creating too many code-split chunks (one per component instead of one per route).
- ❌ Not lazy-loading heavy routes and components.
- ❌ Applying `React.memo` everywhere without profiling first.
