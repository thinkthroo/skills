# API Layer Rules

> All examples use a **Todo app** (`TodoItem`, `createTodo`, `store/todo/`, etc.).

---

## `api-single-client`

**Why it matters:** Multiple tRPC client instances mean multiple HTTP connections, conflicting configurations, and inconsistent behaviour (auth headers, transformers, batching). There must be exactly one client, created once, imported everywhere.

❌ **Bad — creating a new tRPC client inside a service:**

```typescript
// service/todo/client.ts
import { createTRPCClient, httpBatchLink } from '@trpc/client'
import type { AppRouter } from '@/server/routers'

// ❌ Duplicates the client — different instance, no shared config
const client = createTRPCClient<AppRouter>({
  links: [httpBatchLink({ url: '/api/trpc' })],
})
```

✅ **Good — import the single pre-configured client:**

```typescript
// lib/trpc/client/lambda.ts  ← THE one client file
import { createTRPCClient, httpBatchLink } from '@trpc/client'
import { createTRPCReact } from '@trpc/react-query'
import superjson from 'superjson'
import type { AppRouter } from '@/server/routers/lambda'

const link = httpBatchLink({
  url: `/api/trpc/lambda`,
  transformer: superjson,
  maxURLLength: 2083,
})

// Vanilla client — used in services and Zustand stores
export const lambdaClient = createTRPCClient<AppRouter>({ links: [link] })

// React-Query client — used in React components with hooks
export const lambdaQuery = createTRPCReact<AppRouter>()
```

```typescript
// service/todo/client.ts
import { lambdaClient } from '@/lib/trpc/client/lambda'  // ✅ the one instance
```

---

## `api-router-per-entity`

**Why it matters:** One router file per entity keeps each router focused and independently testable. A monolithic router file grows without bound and makes merges painful.

❌ **Bad — all procedures in one router:**

```typescript
// server/routers/lambda/index.ts
export const appRouter = router({
  getTodos:        ...,
  createTodo:      ...,
  deleteTodo:      ...,
  getUsers:        ...,    // ❌ unrelated entity mixed in
  createUser:      ...,
})
```

✅ **Good — one file per entity, composed in the root:**

```typescript
// server/routers/lambda/todo.ts
import { z } from 'zod'
import { authedProcedure, router } from '@/lib/trpc/lambda'
import { TodoService } from '@/server/service/todo'

const todoProcedure = authedProcedure.use(async (opts) => {
  return opts.next({
    ctx: { todoService: new TodoService(opts.ctx.db, opts.ctx.userId) },
  })
})

export const todoRouter = router({
  getAll: todoProcedure.query(({ ctx }) => ctx.todoService.getAll()),

  getById: todoProcedure
    .input(z.object({ id: z.string().uuid() }))
    .query(({ ctx, input }) => ctx.todoService.getById(input.id)),

  create: todoProcedure
    .input(z.object({ title: z.string().min(1).max(200) }))
    .mutation(({ ctx, input }) => ctx.todoService.create(input)),

  delete: todoProcedure
    .input(z.object({ id: z.string().uuid() }))
    .mutation(({ ctx, input }) => ctx.todoService.delete(input.id)),
})
```

```typescript
// server/routers/lambda/index.ts
import { router } from '@/lib/trpc/lambda'
import { todoRouter } from './todo'
import { userRouter } from './user'

export const appRouter = router({
  todo: todoRouter,   // ✅ each entity is namespaced
  user: userRouter,
})

export type AppRouter = typeof appRouter
```

---

## `api-service-abstraction`

**Why it matters:** Stores and components should not call `lambdaClient` directly. A client service class provides a typed, mappable layer between the raw tRPC response and the shape the store expects. It also makes the call site mockable in tests.

❌ **Bad — Zustand action calls `lambdaClient` directly:**

```typescript
// store/todo/slices/todo/action.ts
import { lambdaClient } from '@/lib/trpc/client/lambda'

fetchTodos: async () => {
  // ❌ store reaches through to tRPC — no mapping layer, no encapsulation
  const data = await lambdaClient.todo.getAll.query()
  set({ todos: data })
},
```

✅ **Good — action calls the singleton client service:**

```typescript
// service/todo/client.ts
import { lambdaClient } from '@/lib/trpc/client/lambda'
import type { TodoItem } from '@/store/todo/initialState'

class TodoClientService {
  getAll = async (): Promise<TodoItem[]> => {
    const result = await lambdaClient.todo.getAll.query()
    return result.map((t) => ({
      id: t.id,
      title: t.title,
      completed: t.completed,
      dueAt: t.dueAt ?? undefined,   // map nullable → undefined
    }))
  }

  create = async (title: string): Promise<TodoItem> => {
    const result = await lambdaClient.todo.create.mutate({ title })
    return { id: result.id, title: result.title, completed: false }
  }

  delete = async (id: string): Promise<void> => {
    await lambdaClient.todo.delete.mutate({ id })
  }
}

// ✅ Export singleton — stores always import this
export const todoClientService = new TodoClientService()
```

```typescript
// service/todo/index.ts
export * from './client'
```

```typescript
// store/todo/slices/todo/action.ts
import { todoClientService } from '@/service/todo'

fetchTodos: async () => {
  const todos = await todoClientService.getAll()  // ✅ clean, typed, mappable
  set({ todos })
},
```

---

## `api-typed-input`

**Why it matters:** Unvalidated inputs are the root cause of injection attacks, unexpected `null` crashes, and data inconsistencies. Zod validates and narrows types at the API boundary before any business logic runs.

❌ **Bad — no input validation:**

```typescript
// server/routers/lambda/todo.ts
create: authedProcedure
  // ❌ no .input() — title could be undefined, empty, or 10 MB of data
  .mutation(async ({ ctx }) => {
    const title = (ctx.req as any).body.title
    return ctx.todoService.create(title)
  }),
```

✅ **Good — Zod schema on every procedure input:**

```typescript
// server/routers/lambda/todo.ts
import { z } from 'zod'

create: todoProcedure
  .input(
    z.object({
      title: z.string().min(1, 'Title is required').max(200, 'Title too long'),
      dueAt: z.string().datetime().optional(),
    })
  )
  .mutation(({ ctx, input }) => ctx.todoService.create(input)),  // input is fully typed

update: todoProcedure
  .input(
    z.object({
      id:        z.string().uuid(),
      title:     z.string().min(1).max(200).optional(),
      completed: z.boolean().optional(),
    })
  )
  .mutation(({ ctx, input }) => ctx.todoService.update(input)),
```

---

## `api-authed-procedure`

**Why it matters:** Using `publicProcedure` for a user-data endpoint means any unauthenticated request can read or mutate another user's data. `authedProcedure` enforces auth at the procedure level, independent of middleware.

❌ **Bad — user data exposed via `publicProcedure`:**

```typescript
// server/routers/lambda/todo.ts
getAll: publicProcedure   // ❌ no authentication — anyone can call this
  .query(({ ctx }) => ctx.db.select().from(todos)),
```

✅ **Good — all user-data procedures use `authedProcedure`:**

```typescript
// lib/trpc/lambda/index.ts
export const authedProcedure = baseProcedure.use(async (opts) => {
  const { ctx } = opts
  if (!ctx.userId) {
    throw new TRPCError({ code: 'UNAUTHORIZED' })
  }
  return opts.next({ ctx: { userId: ctx.userId } })   // userId is non-null downstream
})
```

```typescript
// server/routers/lambda/todo.ts
getAll: authedProcedure          // ✅ request is rejected if no session
  .query(({ ctx }) =>
    ctx.db.select().from(todos).where(eq(todos.userId, ctx.userId))
  ),

// publicProcedure is reserved for genuinely public endpoints (e.g. health check)
health: publicProcedure.query(() => ({ ok: true })),
```

**Rules:**
- Never read `userId` from `input` or URL params — always from `ctx.userId` which `authedProcedure` has verified.
- Every new entity router must compose its own procedure on top of `authedProcedure`.
- A procedure that skips auth must have an explicit code comment explaining why it is public.
