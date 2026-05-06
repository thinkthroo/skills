# Project Structure Rules

> All examples use a **Todo app** (`TodoItem`, `createTodo`, `store/todo/`, etc.).

---

## `struct-directory-layout`

**Why it matters:** A predictable top-level layout means every developer knows immediately where any piece of code lives. Mixing concerns (e.g. putting business logic in `components/`, or DB queries in `app/`) creates a tangled codebase that is hard to navigate and test.

**Top-level directory map:**

```
my-app/
├── app/                    # Next.js App Router — routes and API handlers
│   ├── (auth)/             # Public auth pages (login, signup)
│   ├── (backend)/          # Server-only: API routes, tRPC handlers
│   │   └── api/
│   │       └── trpc/       # tRPC HTTP handler
│   └── (platform)/         # Authenticated UI pages
│       └── todos/          # Todo feature pages
│           ├── page.tsx
│           └── [id]/
│               └── page.tsx
│
├── components/             # Shared UI components (used by 2+ pages)
├── database/               # Drizzle ORM — schemas, models, migrations
│   ├── schemas/todo.ts
│   ├── models/todo.ts
│   └── migrations/
├── hooks/                  # Shared custom React hooks
├── lib/                    # Third-party integrations and utilities
│   └── trpc/
├── server/                 # tRPC routers and server-side services
│   ├── routers/lambda/todo.ts
│   └── service/todo.ts
├── service/                # Client-side service layer (called by stores)
│   └── todo/
├── store/                  # Zustand global state stores
│   └── todo/
├── types/                  # Shared TypeScript types
└── utils/                  # Utility functions (env, supabase helpers)
    └── env.ts
```

**Rules:**
- Never create a new top-level directory that duplicates an existing concern.
- `server/` is server-only — never import from it in client components.
- `service/` (client services) is browser-safe — it wraps tRPC client calls.
- New features always add files inside existing directories, not new top-level ones.

---

## `struct-data-flow`

**Why it matters:** A strict unidirectional data flow means each layer has one job. Bypassing a layer (e.g. a component calling the DB directly) breaks encapsulation, makes testing impossible, and creates security holes.

❌ **Bad — component reaches directly into the database layer:**

```tsx
// app/(platform)/todos/page.tsx
import { db } from '@/database/core'
import { todos } from '@/database/schemas/todo'

export default async function TodosPage() {
  // ❌ Page directly queries the database — skips auth, business logic, RLS
  const allTodos = await db.select().from(todos)
  return <ul>{allTodos.map(t => <li key={t.id}>{t.title}</li>)}</ul>
}
```

✅ **Good — data flows through every layer:**

```
TodosPage (UI)
  → useTodos() hook
    → useTodoStore (Zustand)
      → todoClientService.getAll()
        → lambdaClient.todo.getAll.query()       ← tRPC client
          → server/routers/lambda/todo.ts        ← tRPC router
            → server/service/todo.ts             ← business logic
              → database/models/todo.ts          ← Drizzle query
                → PostgreSQL
```

```tsx
// app/(platform)/todos/page.tsx
"use client"
import { useTodos } from '@/hooks/useTodos'

export default function TodosPage() {
  const { todos, isLoading } = useTodos()   // ✅ consumes the hook
  return <ul>{todos.map(t => <li key={t.id}>{t.title}</li>)}</ul>
}
```

---

## `struct-feature-colocation`

**Why it matters:** Co-locating files with their consumer removes the cognitive load of hunting across the tree. A component used by exactly one page should live next to that page. Only promote to `components/` when a second page needs it.

❌ **Bad — single-use component placed in shared `components/`:**

```
components/
  TodoDetailCard.tsx   ← only ever used by /todos/[id]/page.tsx
```

✅ **Good — co-locate with the page that owns it:**

```
app/(platform)/todos/[id]/
  page.tsx
  TodoDetailCard.tsx   ← lives next to its only consumer
```

When a second page needs `TodoDetailCard`, move it:

```
components/
  TodoDetailCard.tsx   ← now shared; used by [id]/page.tsx and dashboard/page.tsx
```

---

## `struct-naming-conventions`

**Why it matters:** Consistent names let developers predict file locations without searching.

| Artifact | Convention | Example |
|---|---|---|
| React components | PascalCase | `TodoListPage.tsx`, `AddTodoModal.tsx` |
| Exported component name | Must match filename | `export function AddTodoModal` |
| Custom hooks | camelCase with `use` prefix | `useTodos.ts`, `useTodoMutations.ts` |
| Utility functions | camelCase | `formatDueDate.ts`, `buildTodoFilters.ts` |
| TypeScript types/interfaces | PascalCase | `TodoItem`, `CreateTodoInput` |
| True constants | UPPER_SNAKE_CASE | `MAX_TODO_TITLE_LENGTH = 200` |
| Config objects / maps | camelCase | `todoStatusLabels` |
| Database schemas | camelCase filename per entity | `database/schemas/todo.ts` |
| Database models | camelCase filename per entity | `database/models/todo.ts` |
| tRPC routers | camelCase filename per entity | `server/routers/lambda/todo.ts` |
| Store directories | camelCase entity name | `store/todo/` |

---

## `struct-env-imports`

**Why it matters:** Reading `process.env` directly throughout the codebase means a missing variable causes a silent `undefined` that surfaces as a confusing runtime error deep in the call stack. A single validated entry point fails loudly at startup.

❌ **Bad — reading `process.env` directly in application code:**

```typescript
// service/todo/client.ts
const API_URL = process.env.NEXT_PUBLIC_API_URL   // ❌ undefined if not set — silent failure
```

✅ **Good — all env vars exported from a validated `utils/env.ts`:**

```typescript
// utils/env.ts
const requiredVars = {
  NEXT_PUBLIC_SUPABASE_URL: process.env.NEXT_PUBLIC_SUPABASE_URL,
  NEXT_PUBLIC_SUPABASE_ANON_KEY: process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
  SUPABASE_SERVICE_ROLE_KEY: process.env.SUPABASE_SERVICE_ROLE_KEY,
} as const

// Validate at module load time — crashes immediately if a var is missing
for (const [key, value] of Object.entries(requiredVars)) {
  if (!value) throw new Error(`Missing required environment variable: ${key}`)
}

export const env = requiredVars as Required<typeof requiredVars>
```

```typescript
// service/todo/client.ts
import { env } from '@/utils/env'

const API_URL = env.NEXT_PUBLIC_SUPABASE_URL   // ✅ guaranteed to be a string
```
