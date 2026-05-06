# Canopy — Codebase Architecture (Full Reference)

All 35 rules compiled in priority order. Examples use a **Todo app** throughout.

---

# 1. Project Structure (CRITICAL)

---

## `struct-directory-layout`

**Why it matters:** A predictable top-level layout means every developer knows immediately where any piece of code lives. Mixing concerns (e.g. putting business logic in `components/`, or DB queries in `app/`) creates a tangled codebase that is hard to navigate and test.

**Top-level directory map:**

```
my-app/
├── app/                    # Next.js App Router — routes and API handlers
│   ├── (auth)/             # Public auth pages
│   ├── (backend)/          # Server-only: API routes, tRPC handlers
│   │   └── api/trpc/
│   └── (platform)/         # Authenticated UI pages
│       └── todos/
├── components/             # Shared UI components (used by 2+ pages)
├── database/               # Drizzle ORM — schemas, models, migrations
├── hooks/                  # Shared custom React hooks
├── lib/                    # Third-party integrations and utilities
├── server/                 # tRPC routers and server-side services
├── service/                # Client-side service layer (called by stores)
├── store/                  # Zustand global state stores
├── types/                  # Shared TypeScript types
└── utils/                  # Utility functions (env, supabase helpers)
```

Rules: never create a new top-level directory that duplicates an existing concern. `server/` is server-only. `service/` is browser-safe.

---

## `struct-data-flow`

**Why it matters:** A strict unidirectional data flow means each layer has one job. Bypassing a layer breaks encapsulation and creates security holes.

```
UI Component
  → Zustand Store Action
    → Client Service (service/todo/)
      → tRPC client (lib/trpc/client/lambda.ts)
        → tRPC Router (server/routers/lambda/todo.ts)
          → Server Service (server/service/todo.ts)
            → Database Model (database/models/todo.ts)
              → PostgreSQL
```

Never skip a layer — components do not call client services directly, and client services do not touch the database.

---

## `struct-feature-colocation`

**Why it matters:** Co-locating files with their consumer removes the cognitive load of hunting across the tree.

- Component used by **one page** → co-locate next to that page file.
- Component used by **two or more pages** → promote to `components/`.

```
app/(platform)/todos/[id]/
  page.tsx
  TodoDetailPanel.tsx   ← single-use, lives here
```

When a second page needs it → move to `components/TodoDetailPanel.tsx`.

---

## `struct-naming-conventions`

**Why it matters:** Consistent names let developers predict file locations without searching.

| Artifact | Convention | Example |
|---|---|---|
| React components | PascalCase | `TodoCard.tsx`, `AddTodoModal.tsx` |
| Custom hooks | camelCase `use` prefix | `useTodos.ts` |
| Utility functions | camelCase | `formatDueDate.ts` |
| TypeScript types | PascalCase | `TodoItem`, `CreateTodoInput` |
| True constants | UPPER_SNAKE_CASE | `MAX_TODO_TITLE_LENGTH` |
| Database schemas/models | camelCase per entity | `database/schemas/todo.ts` |
| Store directories | camelCase entity | `store/todo/` |

---

## `struct-env-imports`

**Why it matters:** Reading `process.env` directly causes silent `undefined` failures. A validated entry point fails loudly at startup.

```typescript
// utils/env.ts
const requiredVars = {
  NEXT_PUBLIC_SUPABASE_URL: process.env.NEXT_PUBLIC_SUPABASE_URL,
  SUPABASE_SERVICE_ROLE_KEY: process.env.SUPABASE_SERVICE_ROLE_KEY,
} as const

for (const [key, value] of Object.entries(requiredVars)) {
  if (!value) throw new Error(`Missing required environment variable: ${key}`)
}

export const env = requiredVars as Required<typeof requiredVars>
```

Always import from `utils/env.ts` — never use `process.env` in application code.

---

# 2. API Layer (CRITICAL)

---

## `api-single-client`

**Why it matters:** Multiple tRPC client instances mean conflicting configurations and inconsistent behaviour. One client, created once, imported everywhere.

```typescript
// lib/trpc/client/lambda.ts
import { createTRPCClient, httpBatchLink } from '@trpc/client'
import superjson from 'superjson'
import type { AppRouter } from '@/server/routers/lambda'

const link = httpBatchLink({ url: `/api/trpc/lambda`, transformer: superjson })

export const lambdaClient = createTRPCClient<AppRouter>({ links: [link] })
export const lambdaQuery  = createTRPCReact<AppRouter>()
```

Never create a second `createTRPCClient` call anywhere else in the codebase.

---

## `api-router-per-entity`

**Why it matters:** One router file per entity keeps each router focused and independently testable.

```typescript
// server/routers/lambda/todo.ts
export const todoRouter = router({
  getAll:  todoProcedure.query(({ ctx }) => ctx.todoService.getAll()),
  create:  todoProcedure.input(createTodoSchema).mutation(({ ctx, input }) => ctx.todoService.create(input)),
  delete:  todoProcedure.input(z.object({ id: z.string().uuid() })).mutation(({ ctx, input }) => ctx.todoService.delete(input.id)),
})

// server/routers/lambda/index.ts
export const appRouter = router({
  todo: todoRouter,
  user: userRouter,
})
```

---

## `api-service-abstraction`

**Why it matters:** A client service class provides a typed mapping layer between tRPC responses and store shapes, and makes call sites mockable in tests.

```typescript
// service/todo/client.ts
class TodoClientService {
  getAll = async (): Promise<TodoItem[]> => {
    const result = await lambdaClient.todo.getAll.query()
    return result.map((t) => ({ id: t.id, title: t.title, completed: t.completed }))
  }
  create = async (title: string) => lambdaClient.todo.create.mutate({ title })
  delete = async (id: string)    => lambdaClient.todo.delete.mutate({ id })
}

export const todoClientService = new TodoClientService()
```

Store actions import `todoClientService` — never `lambdaClient` directly.

---

## `api-typed-input`

**Why it matters:** Unvalidated inputs enable injection attacks and unexpected crashes. Zod validates at the boundary before any business logic runs.

```typescript
create: todoProcedure
  .input(z.object({
    title: z.string().min(1, 'Title required').max(200, 'Max 200 chars'),
    dueAt: z.string().datetime().optional(),
  }))
  .mutation(({ ctx, input }) => ctx.todoService.create(input)),
```

Every procedure that accepts data must have a `.input(z.object({...}))` call.

---

## `api-authed-procedure`

**Why it matters:** `publicProcedure` on a user-data endpoint means any unauthenticated caller can read or mutate another user's data.

```typescript
export const authedProcedure = baseProcedure.use(async (opts) => {
  if (!opts.ctx.userId) throw new TRPCError({ code: 'UNAUTHORIZED' })
  return opts.next({ ctx: { userId: opts.ctx.userId } })
})

// Every user-data router uses authedProcedure, never publicProcedure
getAll: authedProcedure.query(({ ctx }) =>
  ctx.db.select().from(todos).where(eq(todos.userId, ctx.userId))
)
```

Never read `userId` from `input` — always from `ctx.userId`.

---

# 3. Security (HIGH)

---

## `sec-auth-middleware`

**Why it matters:** Per-page auth checks are easy to forget on new pages. Middleware covers every route by default.

```typescript
// middleware.ts
export async function middleware(request: NextRequest) {
  return await updateSession(request)
}
```

```typescript
// utils/supabase/middleware.ts
const { data: { user } } = await supabase.auth.getUser()
if (!user && !request.nextUrl.pathname.startsWith('/login')) {
  return NextResponse.redirect(new URL('/login', request.url))
}
```

To make a route public: add a `startsWith` exclusion — never remove `getUser()`.

---

## `sec-authed-procedure`

**Why it matters:** A `userId` from the request body can be forged. The `ctx.userId` has been cryptographically verified.

```typescript
// ❌ userId from input — forgeable
delete: publicProcedure.input(z.object({ id: z.string(), userId: z.string() }))

// ✅ userId from ctx — verified by session
delete: authedProcedure.input(z.object({ id: z.string().uuid() }))
  .mutation(({ ctx, input }) =>
    ctx.db.delete(todos).where(
      and(eq(todos.id, input.id), eq(todos.userId, ctx.userId))
    )
  )
```

---

## `sec-no-token-state`

**Why it matters:** Tokens in Zustand get serialized into DevTools and error reports. Auth tokens belong in `HttpOnly` cookies managed by the auth library.

```typescript
// ❌ token in store
set({ accessToken: session.access_token })

// ✅ fetch on-demand when needed
export async function getSupabaseAccessToken(): Promise<string> {
  const { data: { session } } = await createClient().auth.getSession()
  return session!.access_token
}
```

---

## `sec-input-validation`

**Why it matters:** Client-supplied data must be treated as untrusted at the API boundary.

```typescript
// ❌ no validation
create: authedProcedure.mutation(async ({ ctx }) => {
  const title = (ctx.req as any).body.title
})

// ✅ Zod at the boundary
create: authedProcedure
  .input(z.object({ title: z.string().min(1).max(200) }))
  .mutation(({ ctx, input }) => ctx.todoService.create(input))
```

---

## `sec-database-rls`

**Why it matters:** A single query bug can expose all rows. RLS enforces access at the database level regardless of application code.

```sql
ALTER TABLE todos ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their own todos"   ON todos FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "Users can insert their own todos" ON todos FOR INSERT WITH CHECK (auth.uid() = user_id);
CREATE POLICY "Users can update their own todos" ON todos FOR UPDATE USING (auth.uid() = user_id);
CREATE POLICY "Users can delete their own todos" ON todos FOR DELETE USING (auth.uid() = user_id);
```

Every new user-owned table needs RLS enabled and all four CRUD policies.

---

## `sec-service-role-server-only`

**Why it matters:** The service-role client bypasses RLS. If it reaches the browser bundle, any user can impersonate any other.

```typescript
// utils/supabase/service-role.ts — server-only file
export function createServiceRoleClient() {
  return createClient(env.NEXT_PUBLIC_SUPABASE_URL, env.SUPABASE_SERVICE_ROLE_KEY, {
    auth: { autoRefreshToken: false, persistSession: false },
  })
}
```

Only import from `server/service/`, tRPC routers, or `app/(backend)/` API routes. Never from client components.

---

# 4. State Management (MEDIUM-HIGH)

---

## `state-store-per-entity`

**Why it matters:** One Zustand store per entity keeps each store small and independently replaceable. A monolithic store couples unrelated concerns.

```
store/todo/
├── index.ts        ← exports hook + state types
├── initialState.ts ← interface + zero-value defaults
├── selectors.ts    ← typed selector functions
├── store.ts        ← createStore composing slices + devtools
└── slices/todo/action.ts
```

---

## `state-initial-shape`

**Why it matters:** An explicit interface makes the store self-documenting and prevents `any` creep.

```typescript
// store/todo/initialState.ts
export interface TodoItem {
  id: string
  title: string
  completed: boolean
  dueAt?: string
}

export interface TodoStoreState {
  todos: TodoItem[]
  activeTodoId: string | undefined
  isLoading: boolean
  isTodosFirstFetchFinished: boolean
}

export const initialState: TodoStoreState = {
  todos: [],
  activeTodoId: undefined,
  isLoading: false,
  isTodosFirstFetchFinished: false,
}
```

Use `undefined` (not `null`) for optional values.

---

## `state-selectors`

**Why it matters:** Inline selectors are recreated on every render. Centralised selectors are stable, reusable, and testable.

```typescript
// store/todo/selectors.ts
export const todoSelectors = {
  todos:          (s: TodoStoreState) => s.todos,
  isLoading:      (s: TodoStoreState) => s.isLoading,
  completedTodos: (s: TodoStoreState) => s.todos.filter((t) => t.completed),
  activeTodo:     (s: TodoStoreState) => s.todos.find((t) => t.id === s.activeTodoId),
}
```

Always import selectors from `selectors.ts` — never write `(s) => s.todos.filter(...)` inline in a component.

---

## `state-actions-call-services`

**Why it matters:** Actions are the single place allowed to call client services. Scatter service calls elsewhere and loading state becomes impossible to coordinate.

```typescript
// store/todo/slices/todo/action.ts
createTodo: async (title) => {
  const newTodo = await todoClientService.create(title)   // ✅ only actions call services
  set((s) => ({ todos: [...s.todos, newTodo] }), false, 'createTodo')
},
```

Components call store actions, not client services directly.

---

## `state-devtools-naming`

**Why it matters:** Without action names, every mutation shows as `anonymous` in Redux DevTools.

```typescript
// ✅ Always: set(state, false, 'actionName')
set({ isLoading: true },    false, 'fetchTodos/start')
set({ todos, isLoading: false }, false, 'fetchTodos/success')
set({ isLoading: false },   false, 'fetchTodos/error')
set((s) => ({ todos: [...s.todos, newTodo] }), false, 'createTodo')
```

Convention: use `'<action>/start'`, `'<action>/success'`, `'<action>/error'` for async actions.

---

# 5. Component Structure (MEDIUM)

---

## `comp-server-first`

**Why it matters:** Every unnecessary `"use client"` adds to bundle size and participates in re-render cycles.

Add `"use client"` only when the component uses: `useState`/`useReducer`, `useEffect`, event handlers, browser APIs, or client-only context.

```tsx
// ✅ Server component — no directive needed
export function TodoStats({ total, completed }: { total: number; completed: number }) {
  return <p>{completed} of {total} complete</p>
}

// ✅ Client component — justified by useState + onChange
"use client"
export function AddTodoForm({ onCreate }: { onCreate: (title: string) => void }) {
  const [title, setTitle] = useState('')
  return <input value={title} onChange={(e) => setTitle(e.target.value)} />
}
```

---

## `comp-ui-library`

**Why it matters:** Installing shadcn/ui per-app creates duplicated, unsynchronised component versions.

```typescript
// ✅ Import from the shared internal package
import { Button }   from '@my-org/ui/components/button'
import { Dialog }   from '@my-org/ui/components/dialog'
import { Input }    from '@my-org/ui/components/input'
```

Add new primitives to `packages/ui/src/components/` — never run `npx shadcn-ui add` inside an individual app.

---

## `comp-feature-colocation`

**Why it matters:** A component used by one page belongs next to that page.

- 1 consumer → co-locate next to its page file.
- 2+ consumers → promote to `components/`.

---

## `comp-modal-pattern`

**Why it matters:** Modals that own their open state cannot be controlled by a parent.

```tsx
type Props = {
  open: boolean
  onOpenChange: (open: boolean) => void
  todoId: string
  onConfirm: () => Promise<void>
}

export function DeleteTodoModal({ open, onOpenChange, onConfirm }: Props) {
  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent>
        <DialogTitle>Delete todo?</DialogTitle>
        <div className="flex gap-2 justify-end">
          <Button variant="outline" onClick={() => onOpenChange(false)}>Cancel</Button>
          <Button variant="destructive" onClick={onConfirm}>Delete</Button>
        </div>
      </DialogContent>
    </Dialog>
  )
}
```

---

## `comp-typed-props`

**Why it matters:** Implicit `any` defeats TypeScript's protection.

```tsx
// ✅ Inline type
export function TodoCard({
  title, completed, onDelete,
}: {
  title: string
  completed: boolean
  onDelete: () => void
}) { ... }

// ✅ Named type (for complex or shared props)
type TodoCardProps = { todo: TodoItem; onDelete: (id: string) => void }
export function TodoCard({ todo, onDelete }: TodoCardProps) { ... }
```

---

# 6. Error Handling (MEDIUM)

---

## `err-catch-and-capture`

**Why it matters:** Silent catch blocks make production errors invisible.

```typescript
try {
  const todo = await todoClientService.create(title)
  set((s) => ({ todos: [...s.todos, todo] }), false, 'createTodo')
} catch (error: any) {
  Sentry.captureException(error, {
    tags: { hook: 'useTodoMutations', action: 'create' },
    contexts: { todo: { title } },
  })
  console.error('[useTodoMutations] Create error:', error)
  throw error
}
```

Always attach `tags.hook` and `tags.action` to make errors filterable in Sentry.

---

## `err-user-toast`

**Why it matters:** A logged error the user never sees creates a broken, unexplained experience.

```typescript
try {
  await deleteTodo(id)
  toast.success('Todo deleted')
} catch (error: any) {
  Sentry.captureException(error, { tags: { hook: 'useTodos', action: 'delete' } })
  toast.error(error?.message || 'Failed to delete todo')  // always a fallback string
}
```

---

## `err-boundaries`

**Why it matters:** A render crash without a boundary shows a blank page with no recovery path.

```tsx
// app/(platform)/todos/error.tsx
"use client"
export default function TodosError({ error, reset }: { error: Error; reset: () => void }) {
  useEffect(() => { Sentry.captureException(error) }, [error])
  return (
    <div className="flex flex-col items-center gap-4 p-8">
      <p className="text-sm text-muted-foreground">Failed to load todos.</p>
      <Button onClick={reset}>Try again</Button>
    </div>
  )
}
```

Add `error.tsx` next to every page that fetches data.

---

## `err-structured-logging`

**Why it matters:** `console.log` in production creates noise with no structure or searchability.

```typescript
// Client — Sentry breadcrumbs + logger
Sentry.addBreadcrumb({ category: 'todo', message: 'Creating todo', level: 'info', data: { title } })
Sentry.logger.info(Sentry.logger.fmt`Creating todo: ${title}`, { timestamp: new Date().toISOString() })

// Server — pino
pino.info({ userId: this.userId, title: input.title }, 'Creating todo')
pino.error({ err, userId: this.userId }, 'Failed to create todo')
```

`Sentry.logger` on the client · `pino` on the server · never `console.log` in production paths.

---

## `err-no-swallow`

**Why it matters:** An empty catch block is the most common cause of invisible production bugs.

```typescript
// The contract:
// - catch + DO NOT re-throw → you own captureException + toast.error
// - catch + re-throw        → you own captureException + console.error; caller owns toast

// ❌ Never
try { ... } catch { /* empty */ }
try { ... } catch (e) { console.log(e) }

// ✅ Always capture or re-throw
try { ... } catch (error: any) {
  Sentry.captureException(error, { tags: { hook: 'useTodos', action: 'delete' } })
  toast.error(error?.message || 'Failed to delete todo')
}
```

---

# 7. Performance (LOW-MEDIUM)

---

## `perf-dynamic-import`

**Why it matters:** Static imports pull the entire dependency graph into the initial bundle.

```tsx
const TodoRichEditor = dynamic(
  () => import('@/components/TodoRichEditor'),
  {
    ssr: false,
    loading: () => <div className="h-64 rounded border animate-pulse bg-muted" />,
  }
)
```

Always provide a `loading` fallback. Set `ssr: false` for browser-API-dependent components.

---

## `perf-memo`

**Why it matters:** Expensive child components re-render by default whenever a parent re-renders.

```tsx
const TodoCard = memo(function TodoCard({ todo, onDelete }: Props) {
  return (
    <div className="rounded border p-3">
      <span>{todo.title}</span>
      <button onClick={() => onDelete(todo.id)}>Delete</button>
    </div>
  )
})
```

Use with `useMemo`/`useCallback` to stabilise prop references.

---

## `perf-use-memo`

**Why it matters:** Expensive array derivations run on every render without memoization.

```tsx
const { completedTodos, pendingTodos } = useMemo(() => ({
  completedTodos: todos.filter((t) => t.completed),
  pendingTodos:   todos.filter((t) => !t.completed),
}), [todos])   // recomputes only when todos changes

const handleDelete = useCallback((id: string) => deleteTodo(id), [deleteTodo])
```

---

## `perf-debounce`

**Why it matters:** API calls on every keystroke create a thundering herd of requests.

```tsx
const SAVE_DEBOUNCE_MS = 800

const debouncedSave = useDebouncedCallback(async (title: string) => {
  await updateTodo({ id: todoId, title })
}, SAVE_DEBOUNCE_MS)

<input onChange={(e) => debouncedSave(e.target.value)} />
```

Use `use-debounce`. Cancel on unmount when the callback mutates server state.

---

## `perf-fine-grained-selectors`

**Why it matters:** Subscribing to the whole store triggers re-renders on any mutation.

```tsx
// ❌ Re-renders on any store change
const store = useTodoStore()

// ✅ Re-renders only when todos changes
const todos = useTodoStore(todoSelectors.todos)

// ✅ Multiple values — useShallow prevents reference inequality re-renders
const { todos, isLoading } = useTodoStore(
  useShallow((s) => ({ todos: s.todos, isLoading: s.isLoading }))
)

// ✅ Actions are stable — no useShallow needed
const createTodo = useTodoStore((s) => s.createTodo)
```
