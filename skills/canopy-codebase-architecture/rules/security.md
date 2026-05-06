# Security Rules

> All examples use a **Todo app** (`TodoItem`, `createTodo`, `store/todo/`, etc.).

---

## `sec-auth-middleware`

**Why it matters:** Protecting routes in individual `page.tsx` files is error-prone — it is easy to forget a page, and any future page added without the check is silently public. Centralising protection in `middleware.ts` covers every route by default.

❌ **Bad — auth check inside a page component:**

```tsx
// app/(platform)/todos/page.tsx
import { redirect } from 'next/navigation'
import { createClient } from '@/utils/supabase/server'

export default async function TodosPage() {
  // ❌ Auth checked per-page — easy to forget on a new page
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) redirect('/login')

  return <div>Todos</div>
}
```

✅ **Good — protection in `middleware.ts`, pages are auth-free:**

```typescript
// middleware.ts
import { updateSession } from '@/utils/supabase/middleware'
import type { NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  return await updateSession(request)
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
}
```

```typescript
// utils/supabase/middleware.ts
export async function updateSession(request: NextRequest) {
  const supabase = createServerClient(...)
  const { data: { user } } = await supabase.auth.getUser()

  if (
    !user &&
    !request.nextUrl.pathname.startsWith('/login') &&
    !request.nextUrl.pathname.startsWith('/auth')
  ) {
    const url = request.nextUrl.clone()
    url.pathname = '/login'
    return NextResponse.redirect(url)
  }

  return response
}
```

```tsx
// app/(platform)/todos/page.tsx  ← no auth check needed
export default function TodosPage() {
  return <div>Todos</div>   // ✅ middleware already verified the session
}
```

**Rules:**
- To make a path publicly accessible, add a `startsWith` exclusion in `utils/supabase/middleware.ts` — never remove the `getUser()` call.
- `supabase.auth.getUser()` must remain in middleware — it is what keeps the session cookie refreshed.

---

## `sec-authed-procedure`

**Why it matters:** The `userId` from `ctx` has been cryptographically verified by the session cookie. A `userId` from the request body or URL could be forged by any caller.

❌ **Bad — trusting `userId` from the request body:**

```typescript
// server/routers/lambda/todo.ts
delete: publicProcedure
  .input(z.object({ id: z.string(), userId: z.string() }))  // ❌ caller supplies userId
  .mutation(({ ctx, input }) =>
    ctx.db.delete(todos).where(
      and(eq(todos.id, input.id), eq(todos.userId, input.userId))  // ❌ forgeable
    )
  ),
```

✅ **Good — `userId` comes only from authenticated context:**

```typescript
// server/routers/lambda/todo.ts
delete: authedProcedure                          // ✅ session verified by middleware
  .input(z.object({ id: z.string().uuid() }))   // ✅ no userId in input
  .mutation(({ ctx, input }) =>
    ctx.db.delete(todos).where(
      and(eq(todos.id, input.id), eq(todos.userId, ctx.userId))  // ✅ from ctx
    )
  ),
```

---

## `sec-no-token-state`

**Why it matters:** Tokens in `localStorage` are readable by any JavaScript on the page (XSS). Tokens in Zustand/React state get serialized into Redux DevTools, error reports, and logs, leaking credentials. Auth tokens belong exclusively in `HttpOnly` cookies managed by the auth library.

❌ **Bad — storing the access token in Zustand:**

```typescript
// store/auth/initialState.ts
export interface AuthStoreState {
  accessToken: string | undefined   // ❌ token in client-side state
  userId: string | undefined
}
```

```typescript
// store/auth/slices/auth/action.ts
signIn: async () => {
  const session = await supabase.auth.getSession()
  set({ accessToken: session.data.session?.access_token })  // ❌ token in store
},
```

✅ **Good — read the token on-demand from the session when the server needs it; never store it:**

```typescript
// utils/supabase/getAccessToken.ts
import { createClient } from '@/utils/supabase/client'

export async function getSupabaseAccessToken(): Promise<string> {
  const supabase = createClient()
  const { data: { session } } = await supabase.auth.getSession()
  if (!session?.access_token) throw new Error('No active session')
  return session.access_token
}
```

```typescript
// store/todo/slices/todo/action.ts
syncWithServer: async () => {
  // ✅ fetch the token only when needed, never store it
  const token = await getSupabaseAccessToken()
  await todoClientService.sync(token)
},
```

---

## `sec-input-validation`

**Why it matters:** Client-supplied data must be treated as untrusted at the API boundary. Skipping validation enables injection attacks, unexpected nulls crashing the server, and corrupt data written to the database.

❌ **Bad — data passed straight through to the DB:**

```typescript
// server/service/todo.ts
async create(input: any) {   // ❌ `any` — no validation
  return this.db.insert(todos).values({
    title: input.title,      // ❌ could be undefined, too long, or malicious
    userId: this.userId,
  })
}
```

✅ **Good — Zod validates at the router boundary before the service is called:**

```typescript
// server/routers/lambda/todo.ts
create: todoProcedure
  .input(
    z.object({
      title: z.string().min(1, 'Title required').max(200, 'Max 200 chars'),
      dueAt: z.string().datetime().optional(),
    })
  )
  // By the time we reach the mutation, input is guaranteed to match the schema
  .mutation(({ ctx, input }) => ctx.todoService.create(input)),
```

```typescript
// server/service/todo.ts
async create(input: { title: string; dueAt?: string }) {  // ✅ typed, already validated
  return this.db.insert(todos).values({
    id: crypto.randomUUID(),
    title: input.title,
    userId: this.userId,
    dueAt: input.dueAt ? new Date(input.dueAt) : null,
  })
}
```

---

## `sec-database-rls`

**Why it matters:** Application-level filtering (e.g. `WHERE user_id = ctx.userId`) is a best-effort guard. A single bug in the query logic can expose all rows in the table. Row Level Security (RLS) enforces access control at the database level, regardless of the query that reaches it.

❌ **Bad — relying solely on a `WHERE` clause:**

```typescript
// database/models/todo.ts
export async function getAllTodos(db: DB, userId: string) {
  // ❌ If this WHERE clause is accidentally removed, all users' todos are exposed
  return db.select().from(todos).where(eq(todos.userId, userId))
}
```

✅ **Good — RLS as the authoritative enforcement layer + application filter as defence-in-depth:**

```sql
-- supabase-rls-policies.sql

ALTER TABLE todos ENABLE ROW LEVEL SECURITY;

-- SELECT: each user sees only their own rows (RLS enforces this even without the WHERE)
CREATE POLICY "Users can view their own todos"
  ON todos FOR SELECT
  USING (auth.uid() = user_id);

-- INSERT: users can only insert rows they own
CREATE POLICY "Users can insert their own todos"
  ON todos FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- UPDATE
CREATE POLICY "Users can update their own todos"
  ON todos FOR UPDATE
  USING (auth.uid() = user_id);

-- DELETE
CREATE POLICY "Users can delete their own todos"
  ON todos FOR DELETE
  USING (auth.uid() = user_id);
```

**Rules:**
- Every new table that holds user data must have RLS enabled and all four CRUD policies defined.
- RLS policies live in a single `supabase-rls-policies.sql` file tracked in version control.
- Never rely on application filtering as the sole line of defence.

---

## `sec-service-role-server-only`

**Why it matters:** The service-role (admin) Supabase client bypasses RLS entirely. If it reaches the browser bundle, any user can impersonate any other user.

❌ **Bad — service-role client used in a client component:**

```typescript
// components/TodoAdmin.tsx
"use client"
import { createServiceRoleClient } from '@/utils/supabase/service-role'

export function TodoAdmin() {
  // ❌ service role key in browser bundle — bypasses all RLS
  const db = createServiceRoleClient()
}
```

✅ **Good — service-role client only in `server/`, tRPC routers, or `app/(backend)/` API routes:**

```typescript
// utils/supabase/service-role.ts
import { createClient } from '@supabase/supabase-js'
import { env } from '@/utils/env'

// Server-only — this file must never be imported from client components.
export function createServiceRoleClient() {
  return createClient(
    env.NEXT_PUBLIC_SUPABASE_URL,
    env.SUPABASE_SERVICE_ROLE_KEY,   // no NEXT_PUBLIC_ prefix — never sent to client
    { auth: { autoRefreshToken: false, persistSession: false } }
  )
}
```

```typescript
// server/service/todo.ts  ← server-only — safe to use service role here
import { createServiceRoleClient } from '@/utils/supabase/service-role'

export async function adminResetAllTodos() {
  const db = createServiceRoleClient()  // ✅ server-only context
  await db.from('todos').delete().neq('id', '')
}
```

**Rules:**
- `SUPABASE_SERVICE_ROLE_KEY` must never have the `NEXT_PUBLIC_` prefix.
- Only import `createServiceRoleClient` from `server/service/`, tRPC routers, or `app/(backend)/` API routes.
- If a file using the service-role client accidentally gets `"use client"`, the build will fail with a missing env var — treat that as the safety net, not the primary guard.
