# Component Structure Rules

> All examples use a **Todo app** (`TodoItem`, `createTodo`, `store/todo/`, etc.).

---

## `comp-server-first`

**Why it matters:** React Server Components run only on the server — they contribute zero JavaScript to the client bundle. Every unnecessary `"use client"` directive adds to bundle size, slows hydration, and participates in client re-render cycles. The default should always be server; opt into the client only when required.

Add `"use client"` only when the component:
- Uses React state (`useState`, `useReducer`)
- Uses effects (`useEffect`)
- Uses event handlers (`onClick`, `onChange`, etc.)
- Accesses browser APIs (`window`, `localStorage`, `document`)
- Consumes React context that requires the client runtime

❌ **Bad — client directive on a purely display component:**

```tsx
// components/TodoStats.tsx
"use client"   // ❌ no interactivity here — "use client" is unnecessary

export function TodoStats({ total, completed }: { total: number; completed: number }) {
  return (
    <div>
      <p>{completed} of {total} complete</p>
    </div>
  )
}
```

✅ **Good — server component for pure display:**

```tsx
// components/TodoStats.tsx  — no "use client" directive
export function TodoStats({ total, completed }: { total: number; completed: number }) {
  return (
    <div>
      <p>{completed} of {total} complete</p>
    </div>
  )
}
```

✅ **Good — client component justified by interactivity:**

```tsx
// components/AddTodoForm.tsx
"use client"  // ✅ justified: uses useState and onChange

import { useState } from 'react'

export function AddTodoForm({ onCreate }: { onCreate: (title: string) => void }) {
  const [title, setTitle] = useState('')

  return (
    <form onSubmit={(e) => { e.preventDefault(); onCreate(title); setTitle('') }}>
      <input value={title} onChange={(e) => setTitle(e.target.value)} />
      <button type="submit">Add</button>
    </form>
  )
}
```

---

## `comp-ui-library`

**Why it matters:** Installing shadcn/ui components directly into an individual app creates duplicated, unsynchronised component versions across apps. A shared internal UI package means one source of truth, one upgrade path, and consistent design tokens everywhere.

❌ **Bad — installing a shadcn component directly into the app:**

```bash
# ❌ This adds the component only to apps/my-app — other apps get a different version
npx shadcn-ui add button
```

```tsx
// components/AddTodoButton.tsx
import { Button } from '@/components/ui/button'  // ❌ local copy, out of sync
```

✅ **Good — import from the shared UI package:**

```tsx
// components/AddTodoButton.tsx
import { Button } from '@my-org/ui/components/button'     // ✅ shared across all apps
import { Input } from '@my-org/ui/components/input'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@my-org/ui/components/dialog'
```

Adding a new primitive: add it to `packages/ui/src/components/` and it is immediately available in every app.

---

## `comp-feature-colocation`

**Why it matters:** A component used by one page belongs next to that page. Placing it in the shared `components/` folder creates a false impression of reuse and pollutes the shared namespace. Only promote when a second consumer appears.

❌ **Bad — single-use component in shared `components/`:**

```
components/
  TodoDetailPanel.tsx    ← only used by /todos/[id]/page.tsx
  TodoFilterBar.tsx      ← only used by /todos/page.tsx
```

✅ **Good — co-locate with the page that owns each component:**

```
app/(platform)/todos/
  page.tsx
  TodoFilterBar.tsx         ← lives next to its only consumer

app/(platform)/todos/[id]/
  page.tsx
  TodoDetailPanel.tsx       ← lives next to its only consumer
```

When `TodoFilterBar` is needed on a second page, move it:

```
components/
  TodoFilterBar.tsx          ← now shared; used by todos/page.tsx and dashboard/page.tsx
```

---

## `comp-modal-pattern`

**Why it matters:** Modals that manage their own open/close state cannot be controlled by a parent (e.g. opened programmatically, closed after an async action). Accepting `open` and `onOpenChange` as props makes modals composable and testable.

❌ **Bad — modal owns its open state internally:**

```tsx
// components/DeleteTodoModal.tsx
"use client"
import { useState } from 'react'

export function DeleteTodoModal({ todoId }: { todoId: string }) {
  const [open, setOpen] = useState(false)  // ❌ parent cannot control this

  return (
    <>
      <button onClick={() => setOpen(true)}>Delete</button>
      {open && <div className="fixed inset-0 z-50">...</div>}
    </>
  )
}
```

✅ **Good — modal is controlled by props; parent drives open/close:**

```tsx
// components/DeleteTodoModal.tsx
"use client"
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@my-org/ui/components/dialog'
import { Button } from '@my-org/ui/components/button'

type Props = {
  open: boolean
  onOpenChange: (open: boolean) => void
  todoId: string
  onConfirm: () => Promise<void>
}

export function DeleteTodoModal({ open, onOpenChange, todoId, onConfirm }: Props) {
  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent className="sm:max-w-md rounded-xl p-6">
        <DialogHeader>
          <DialogTitle>Delete todo?</DialogTitle>
        </DialogHeader>
        <p className="text-sm text-muted-foreground">This cannot be undone.</p>
        <div className="flex gap-2 justify-end mt-4">
          <Button variant="outline" onClick={() => onOpenChange(false)}>Cancel</Button>
          <Button variant="destructive" onClick={onConfirm}>Delete</Button>
        </div>
      </DialogContent>
    </Dialog>
  )
}
```

```tsx
// app/(platform)/todos/page.tsx
const [deleteOpen, setDeleteOpen] = useState(false)

<DeleteTodoModal
  open={deleteOpen}
  onOpenChange={setDeleteOpen}
  todoId={selectedId}
  onConfirm={handleDelete}
/>
```

---

## `comp-typed-props`

**Why it matters:** Implicit `any` props defeat TypeScript's protection. Explicit prop types document the component's contract, catch misuse at compile time, and make refactoring safe.

❌ **Bad — props typed as `any` or left untyped:**

```tsx
// components/TodoCard.tsx
export function TodoCard(props: any) {   // ❌ no type safety at all
  return <div>{props.title}</div>
}
```

```tsx
// components/TodoCard.tsx
export function TodoCard({ title, onDelete }) {  // ❌ implicit any in JS-style TSX
  return <div onClick={onDelete}>{title}</div>
}
```

✅ **Good — explicit inline or named prop type:**

```tsx
// components/TodoCard.tsx

// Option A — inline type (for simple props)
export function TodoCard({
  title,
  completed,
  onDelete,
}: {
  title: string
  completed: boolean
  onDelete: () => void
}) {
  return (
    <div className="flex items-center justify-between rounded border p-3">
      <span className={completed ? 'line-through text-muted-foreground' : ''}>{title}</span>
      <button onClick={onDelete} className="text-destructive text-sm">Delete</button>
    </div>
  )
}

// Option B — named type (for complex props or when shared)
type TodoCardProps = {
  todo: TodoItem
  onDelete: (id: string) => void
  onToggle: (id: string) => void
}

export function TodoCard({ todo, onDelete, onToggle }: TodoCardProps) {
  return (
    <div>
      <input type="checkbox" checked={todo.completed} onChange={() => onToggle(todo.id)} />
      <span>{todo.title}</span>
      <button onClick={() => onDelete(todo.id)}>Delete</button>
    </div>
  )
}
```
