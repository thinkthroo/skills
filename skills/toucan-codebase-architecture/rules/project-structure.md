# Project Structure Rules

> All examples use generic `Resource`, `feature-name`, etc.
> Swap entity names for your own domain.

---

## `struct-directory-layout`

**Why it matters:** A predictable top-level layout means every developer knows immediately where any piece of code lives. Mixing concerns (e.g. putting business logic in `components/`, or API hooks in `app/`) creates a tangled codebase that is hard to navigate and test.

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
│   ├── provider.tsx   # Global providers (QueryClient, ErrorBoundary, AuthLoader)
│   └── router.tsx     # Route definitions with lazy() splits
│
├── assets/            # Global static files (images, fonts, SVGs)
├── components/        # Shared components used across multiple features
│   └── ui/            # UI primitives (button, dialog, form, spinner, notifications)
├── config/            # Global configuration (env vars, path definitions)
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
├── hooks/             # Shared custom React hooks
├── lib/               # Pre-configured library wrappers
│   ├── api-client.ts  # Single Axios instance
│   ├── auth.tsx       # Auth config + ProtectedRoute
│   ├── authorization.tsx
│   └── react-query.ts
├── stores/            # Global Zustand stores
├── testing/           # Test utilities, mocks, MSW handlers, data generators
├── types/             # Shared TypeScript type definitions
└── utils/             # Shared utility functions
    └── cn.ts
```

**Rules:**
- Never create a new top-level directory that duplicates an existing concern.
- `lib/` holds pre-configured singleton instances; `utils/` holds pure functions.
- New features always add files inside `src/features/`, not new top-level directories.

---

## `struct-data-flow`

**Why it matters:** A strict unidirectional import flow means each layer has one job. Importing in the wrong direction (e.g. shared utilities importing from a feature) creates circular dependencies and makes the codebase untestable.

❌ **Bad — shared utility imports from a feature:**

```typescript
// src/utils/format.ts
// ❌ shared utils should never know about features
import { Resource } from '@/features/resources/types/resource';

export function formatResource(r: Resource) { ... }
```

✅ **Good — data flows in one direction only:**

```
shared (components, hooks, lib, types, utils)
         ↓   (shared can be consumed by features)
    features/<name>
         ↓   (features can be consumed by app routes)
       app (routes, providers, router)
```

```typescript
// src/features/resources/components/resource-card.tsx
// ✅ feature imports from shared — correct direction
import { Button } from '@/components/ui/button';
import { cn } from '@/utils/cn';
```

```typescript
// src/app/routes/app/resources/resources.tsx
// ✅ app route imports from feature — correct direction
import { ResourcesList } from '@/features/resources/components/resources-list';
```

---

## `struct-feature-modules`

**Why it matters:** Self-contained feature modules make it possible to understand, test, and remove a feature without reading the rest of the codebase. Each feature owns its API hooks, components, stores, and types.

❌ **Bad — concern split across global directories:**

```
src/
├── components/
│   ├── ResourceCard.tsx      ← used only for resources feature
│   └── ResourceForm.tsx      ← used only for resources feature
├── hooks/
│   └── useResources.ts       ← wraps resource API
└── types/
    └── resource.ts           ← resource-specific type
```

✅ **Good — everything for a feature lives inside it:**

```
src/features/resources/
├── api/
│   ├── get-resources.ts      # useResources hook + queryOptions
│   ├── get-resource.ts       # useResource hook
│   ├── create-resource.ts    # useCreateResource mutation
│   ├── update-resource.ts    # useUpdateResource mutation
│   └── delete-resource.ts    # useDeleteResource mutation
├── components/
│   ├── resource-card.tsx
│   ├── resource-form.tsx
│   └── resources-list.tsx
├── hooks/
│   └── use-resource-filter.ts
├── stores/
│   └── resource-store.ts
├── types/
│   └── index.ts
└── utils/
    └── format-resource.ts
```

**Rules:**
- Only include subdirectories a feature actually uses — don't create empty `hooks/` or `stores/`.
- Never create a barrel `index.ts` at the feature root — import directly from the source file.

---

## `struct-no-cross-feature`

**Why it matters:** Cross-feature imports create hidden coupling. Removing or changing feature A breaks feature B in unpredictable ways.

❌ **Bad — feature imports from another feature:**

```typescript
// src/features/comments/components/comment-list.tsx
// ❌ comments depends on discussions — they are now coupled
import { useDiscussion } from '@/features/discussions/api/get-discussion';
```

✅ **Good — compose at the app route level:**

```typescript
// src/app/routes/app/discussions/discussion.tsx
// ✅ The app route is the only place that combines features
import { DiscussionView } from '@/features/discussions/components/discussion-view';
import { CommentsList } from '@/features/comments/components/comments-list';

export default function DiscussionPage() {
  const { discussionId } = useParams();
  return (
    <>
      <DiscussionView discussionId={discussionId} />
      <CommentsList discussionId={discussionId} />
    </>
  );
}
```

ESLint enforcement:
```js
'import/no-restricted-paths': ['error', {
  zones: [
    { target: './src/features/auth',        from: './src/features', except: ['./auth'] },
    { target: './src/features/comments',    from: './src/features', except: ['./comments'] },
    { target: './src/features/discussions', from: './src/features', except: ['./discussions'] },
    { target: './src/features',             from: './src/app' },
    {
      target: ['./src/components', './src/hooks', './src/lib', './src/types', './src/utils'],
      from:   ['./src/features', './src/app'],
    },
  ],
}]
```

---

## `struct-file-placement`

**Why it matters:** Consistent file placement removes decision fatigue and speeds up navigation. The same type of file is always in the same location.

| What you're creating | Where it goes |
|---|---|
| A new feature | `src/features/<feature-name>/` |
| A component used by **one** feature | `src/features/<feature>/components/` |
| A component used by **2+ features** | `src/components/` |
| A UI primitive (button, input, dialog) | `src/components/ui/` |
| An API hook for a feature | `src/features/<feature>/api/` |
| A pre-configured library instance | `src/lib/` |
| A global store (notifications, theme) | `src/stores/` or `src/components/ui/<component>/` |
| A feature-specific Zustand store | `src/features/<feature>/stores/` |
| A shared TypeScript type | `src/types/` |
| A shared utility function | `src/utils/` |
| A shared custom hook | `src/hooks/` |
| A route/page component | `src/app/routes/` |
| Test utilities & mocks | `src/testing/` |
| Environment variable access | `src/config/env.ts` |
| Path definitions | `src/config/paths.ts` |
