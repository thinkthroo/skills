# Error Handling Rules

> All examples use a **Todo app** (`TodoItem`, `createTodo`, `store/todo/`, etc.).

---

## `err-catch-and-capture`

**Why it matters:** A silent `catch` block means production errors are invisible. Attaching `tags.hook` and `tags.action` to every `captureException` call makes errors filterable and actionable in Sentry — without them, every error looks the same in the dashboard.

❌ **Bad — error swallowed, no context captured:**

```typescript
// store/todo/slices/todo/action.ts
createTodo: async (title) => {
  try {
    const todo = await todoClientService.create(title)
    set((s) => ({ todos: [...s.todos, todo] }), false, 'createTodo')
  } catch (error) {
    // ❌ silently swallowed — no trace in Sentry, no user feedback
    console.log(error)
  }
},
```

✅ **Good — every catch block captures the exception with filterable context:**

```typescript
// store/todo/slices/todo/action.ts
import * as Sentry from '@sentry/nextjs'

createTodo: async (title) => {
  try {
    const todo = await todoClientService.create(title)
    set((s) => ({ todos: [...s.todos, todo] }), false, 'createTodo')
  } catch (error: any) {
    Sentry.captureException(error, {
      tags: {
        hook: 'useTodoMutations',   // which module failed
        action: 'create',           // which action failed
      },
      contexts: {
        todo: { title },            // domain data for debugging
      },
    })
    console.error('[useTodoMutations] Create error:', error)
    throw error   // re-throw so the caller (component) can react
  }
},
```

---

## `err-user-toast`

**Why it matters:** A logged error that the user never sees creates a broken experience — the UI appears frozen or incorrect with no explanation. Every user-triggered action that fails must produce visible, specific feedback.

❌ **Bad — error logged but user sees nothing:**

```typescript
// hooks/useTodoMutations.ts
const handleDelete = async (id: string) => {
  try {
    await todoClientService.delete(id)
  } catch (error) {
    console.error(error)  // ❌ developer sees it, user does not
  }
}
```

✅ **Good — toast on failure, toast on success:**

```typescript
// hooks/useTodoMutations.ts
import { toast } from 'sonner'
import * as Sentry from '@sentry/nextjs'

const handleDelete = async (id: string) => {
  try {
    await deleteTodo(id)                    // store action
    toast.success('Todo deleted')           // ✅ user sees success
  } catch (error: any) {
    Sentry.captureException(error, {
      tags: { hook: 'useTodoMutations', action: 'delete' },
    })
    toast.error(error?.message || 'Failed to delete todo')  // ✅ user sees failure
    // Do NOT re-throw here — we've given user feedback; re-throw only if the caller handles it
  }
}
```

**Rules:**
- Always provide a fallback string (`|| 'Failed to …'`) — never show a raw `error.message` as the sole copy.
- Use specific messages: `'Failed to delete todo'` not `'Something went wrong'`.
- Do not call `toast.error` and `throw error` at the same level — pick one owner of the feedback.

---

## `err-boundaries`

**Why it matters:** A render-time error in a data-fetching page crashes the entire page and shows a blank screen. Route-level error boundaries catch and recover from these crashes without affecting the rest of the app, and give users a "Try again" path.

❌ **Bad — no error boundary; a render crash shows a blank page:**

```
app/(platform)/todos/
  page.tsx              ← no error.tsx — crash = blank screen
```

✅ **Good — `error.tsx` next to every data-fetching page:**

```tsx
// app/(platform)/todos/error.tsx
"use client"
import { useEffect } from 'react'
import * as Sentry from '@sentry/nextjs'
import { Button } from '@my-org/ui/components/button'

export default function TodosError({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  useEffect(() => {
    Sentry.captureException(error)   // ✅ captured automatically
  }, [error])

  return (
    <div className="flex flex-col items-center gap-4 p-8">
      <p className="text-sm text-muted-foreground">Failed to load todos.</p>
      <Button onClick={reset}>Try again</Button>
    </div>
  )
}
```

**Structure:**
```
app/(platform)/todos/
  page.tsx
  error.tsx     ← route-level boundary for this segment

app/(platform)/todos/[id]/
  page.tsx
  error.tsx     ← separate boundary for the detail page
```

**Rules:**
- Place error boundaries close to where errors occur — do not rely solely on the global `app/global-error.tsx`.
- Always call `reset()` from the "Try again" button — it re-renders the segment without a full page reload.
- `error.tsx` must be a client component (`"use client"`) — Next.js requires this.

---

## `err-structured-logging`

**Why it matters:** `console.log` in production creates noise with no structure, no searchability, and no correlation to requests. Structured logging with Sentry breadcrumbs (client) and Pino (server) creates a searchable, filterable audit trail that connects logs to the exceptions they precede.

❌ **Bad — unstructured console logs:**

```typescript
// hooks/useTodoMutations.ts
console.log('creating todo', title)   // ❌ no structure, no correlation
const result = await todoClientService.create(title)
console.log('todo created', result)   // ❌ invisible in production Sentry
```

✅ **Good — Sentry breadcrumbs + logger on the client:**

```typescript
// hooks/useTodoMutations.ts
import * as Sentry from '@sentry/nextjs'

// Before the operation
Sentry.addBreadcrumb({
  category: 'todo',
  message: 'Creating todo',
  level: 'info',
  data: { title },
})
Sentry.logger.info(
  Sentry.logger.fmt`Creating todo: ${title}`,
  { title, timestamp: new Date().toISOString() }
)

try {
  const result = await todoClientService.create(title)
  Sentry.logger.info(
    Sentry.logger.fmt`Todo created: ${result.id}`,
    { todo_id: result.id, timestamp: new Date().toISOString() }
  )
} catch (error: any) {
  Sentry.logger.error(
    Sentry.logger.fmt`Failed to create todo: ${error?.message}`,
    { error_message: error?.message, timestamp: new Date().toISOString() }
  )
}
```

✅ **Good — Pino on the server (tRPC routers and server services):**

```typescript
// server/service/todo.ts
import { pino } from '@/lib/logger'

async create(input: { title: string }) {
  pino.info({ userId: this.userId, title: input.title }, 'Creating todo')
  try {
    const result = await this.db.insert(todos).values({ ... }).returning()
    pino.info({ userId: this.userId, todoId: result[0].id }, 'Todo created')
    return result[0]
  } catch (err) {
    pino.error({ err, userId: this.userId }, 'Failed to create todo')
    throw err
  }
}
```

**Rules:**
- Use `Sentry.logger` on the **client**; use `pino` on the **server** — never `console.log` in production paths.
- Use `Sentry.logger.fmt` template tag for interpolated strings.
- Always include a `timestamp` in Sentry logger calls for correlation.

---

## `err-no-swallow`

**Why it matters:** An empty `catch` block or a `catch` that only `console.log`s is the single most common cause of "ghost" bugs — bugs reported by users that produce zero traces in monitoring. Every error must either be captured to Sentry or re-thrown to a caller that will capture it.

❌ **Bad — error swallowed with no capture or re-throw:**

```typescript
try {
  await deleteTodo(id)
} catch {
  // ❌ error disappears — no Sentry event, no user toast, no log
}
```

```typescript
try {
  await deleteTodo(id)
} catch (error) {
  console.log('error', error)  // ❌ only visible in local dev — gone in production
}
```

✅ **Good — capture and/or re-throw; never swallow:**

```typescript
// Option A: capture + user toast (leaf-level handler)
try {
  await deleteTodo(id)
} catch (error: any) {
  Sentry.captureException(error, { tags: { hook: 'useTodos', action: 'delete' } })
  toast.error(error?.message || 'Failed to delete todo')
}

// Option B: capture + re-throw (middleware layer)
try {
  await deleteTodo(id)
} catch (error: any) {
  Sentry.captureException(error, { tags: { hook: 'useTodos', action: 'delete' } })
  console.error('[useTodos] Delete error:', error)
  throw error   // caller is responsible for user feedback
}
```

**The contract:**
- If you catch and **do not re-throw**: you own the Sentry capture and the user toast.
- If you catch and **re-throw**: you own the Sentry capture and console log; the caller owns the user toast.
- Never catch without doing at least one of: `Sentry.captureException`, `throw error`.
