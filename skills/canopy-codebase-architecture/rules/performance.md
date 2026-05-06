# Performance Rules

> All examples use a **Todo app** (`TodoItem`, `createTodo`, `store/todo/`, etc.).

---

## `perf-dynamic-import`

**Why it matters:** Importing a heavy component at the top of a file pulls its entire dependency graph into the initial bundle, increasing Time to First Byte and Largest Contentful Paint. Lazy-loading with `next/dynamic` defers that cost until the component is actually needed.

❌ **Bad — heavy component imported statically:**

```tsx
// app/(platform)/todos/[id]/page.tsx
import { TodoRichEditor } from '@/components/TodoRichEditor'  // ❌ pulls the entire editor bundle on first load

export default function TodoDetailPage() {
  return <TodoRichEditor />
}
```

✅ **Good — lazy-loaded with a loading fallback:**

```tsx
// app/(platform)/todos/[id]/page.tsx
import dynamic from 'next/dynamic'

const TodoRichEditor = dynamic(
  () => import('@/components/TodoRichEditor'),
  {
    ssr: false,          // editor uses browser APIs (window, document)
    loading: () => (
      <div className="h-64 rounded border animate-pulse bg-muted" />
    ),
  }
)

export default function TodoDetailPage() {
  return <TodoRichEditor />
}
```

**Rules:**
- Always provide a `loading` fallback — never let the UI blank out while the chunk loads.
- Set `ssr: false` for components that depend on `window`, `document`, or browser-only libraries.
- Do **not** dynamically import small/cheap components — the extra round-trip costs more than it saves.
- Split at the route segment level first; only go finer-grained when profiling confirms a bottleneck.

---

## `perf-memo`

**Why it matters:** When a parent component re-renders (e.g. because the todo list updated), every child re-renders too by default — even children whose props did not change. `React.memo` short-circuits re-renders of expensive child components when their props are stable.

❌ **Bad — expensive list item re-renders on every parent update:**

```tsx
// components/TodoCard.tsx
export function TodoCard({ todo, onDelete }: Props) {
  // ❌ re-renders whenever the parent's state changes, even if `todo` and `onDelete` didn't
  return (
    <div className="rounded border p-3">
      <span>{todo.title}</span>
      <button onClick={() => onDelete(todo.id)}>Delete</button>
    </div>
  )
}
```

✅ **Good — memoised; only re-renders when `todo` or `onDelete` reference changes:**

```tsx
// components/TodoCard.tsx
import { memo } from 'react'

const TodoCard = memo(function TodoCard({ todo, onDelete }: Props) {
  return (
    <div className="rounded border p-3">
      <span>{todo.title}</span>
      <button onClick={() => onDelete(todo.id)}>Delete</button>
    </div>
  )
})

export default TodoCard
```

**When to use `memo`:**
- The component renders a large subtree or does expensive work.
- Its parent re-renders frequently for unrelated reasons (e.g. a search input in a list page).
- Props are primitive values or stable references (see `perf-use-memo` for stabilising objects/functions).

**When NOT to use `memo`:**
- The component is cheap and re-renders infrequently.
- Props include inline objects or functions recreated each render — stabilise references first.

---

## `perf-use-memo`

**Why it matters:** Derived values computed inline on every render — especially array `.filter()`, `.map()`, `.reduce()` over large lists — waste CPU cycles on renders where their inputs haven't changed. `useMemo` caches the result and recomputes only when dependencies change.

❌ **Bad — expensive filter runs on every render:**

```tsx
// app/(platform)/todos/page.tsx
"use client"

export default function TodosPage() {
  const todos = useTodoStore(todoSelectors.todos)

  // ❌ filter runs on every re-render, even when `todos` hasn't changed
  const completedTodos = todos.filter((t) => t.completed)
  const pendingTodos   = todos.filter((t) => !t.completed)

  return (...)
}
```

✅ **Good — result memoised; recomputes only when `todos` changes:**

```tsx
// app/(platform)/todos/page.tsx
"use client"
import { useMemo } from 'react'

export default function TodosPage() {
  const todos = useTodoStore(todoSelectors.todos)

  const { completedTodos, pendingTodos } = useMemo(() => ({
    completedTodos: todos.filter((t) => t.completed),
    pendingTodos:   todos.filter((t) => !t.completed),
  }), [todos])   // ✅ only recomputes when `todos` reference changes

  return (...)
}
```

```tsx
// Stabilise a callback passed to a memoised child
const handleDelete = useCallback(
  (id: string) => deleteTodo(id),
  [deleteTodo]   // deleteTodo is a stable store action reference
)
```

**Rules:**
- Dependency arrays must be exhaustive — include every value read inside the callback.
- Do not memoize trivial operations (boolean checks, string concatenation) — the overhead exceeds the savings.
- Prefer deriving values in Zustand selectors (`todoSelectors.completedTodos`) before reaching for `useMemo`.

---

## `perf-debounce`

**Why it matters:** Firing an API call or expensive computation on every keystroke creates a thundering herd of requests and makes the UI feel sluggish. Debouncing collapses a burst of rapid calls into one call that fires after the user pauses.

❌ **Bad — saves on every keystroke:**

```tsx
// components/TodoTitleInput.tsx
"use client"

export function TodoTitleInput({ todoId, initialTitle }: Props) {
  const updateTodo = useTodoStore((s) => s.updateTodo)

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    // ❌ API call on every keystroke — 10 characters = 10 requests
    updateTodo({ id: todoId, title: e.target.value })
  }

  return <input defaultValue={initialTitle} onChange={handleChange} />
}
```

✅ **Good — debounced save fires 800 ms after the user stops typing:**

```tsx
// components/TodoTitleInput.tsx
"use client"
import { useDebouncedCallback } from 'use-debounce'

const SAVE_DEBOUNCE_MS = 800

export function TodoTitleInput({ todoId, initialTitle }: Props) {
  const updateTodo = useTodoStore((s) => s.updateTodo)

  const debouncedSave = useDebouncedCallback(async (title: string) => {
    await updateTodo({ id: todoId, title })
  }, SAVE_DEBOUNCE_MS)

  return (
    <input
      defaultValue={initialTitle}
      onChange={(e) => debouncedSave(e.target.value)}  // ✅ fires once after pause
    />
  )
}
```

**Rules:**
- Use `use-debounce` — do not roll a manual `setTimeout` / `useRef` pattern.
- Store the delay as a named constant (`SAVE_DEBOUNCE_MS`) so it is easy to tune.
- For debounced callbacks that mutate server state, cancel pending calls on unmount:
  ```tsx
  useEffect(() => () => debouncedSave.cancel(), [debouncedSave])
  ```

---

## `perf-fine-grained-selectors`

**Why it matters:** `useStore()` with no selector returns the entire store object. Because Zustand uses referential equality, any mutation — to any part of the store — triggers a re-render in every component subscribed this way. Fine-grained selectors subscribe only to the slice a component actually uses.

❌ **Bad — subscribing to the whole store:**

```tsx
// components/TodoCount.tsx
"use client"
import { useTodoStore } from '@/store/todo'

export function TodoCount() {
  // ❌ re-renders whenever ANY piece of the todo store changes
  const store = useTodoStore()
  return <span>{store.todos.length} todos</span>
}
```

✅ **Good — subscribing only to the needed slice:**

```tsx
// components/TodoCount.tsx
"use client"
import { useTodoStore } from '@/store/todo'
import { todoSelectors } from '@/store/todo/selectors'

export function TodoCount() {
  // ✅ re-renders only when `todos` array reference changes
  const todos = useTodoStore(todoSelectors.todos)
  return <span>{todos.length} todos</span>
}
```

**For multiple values — use `useShallow` to avoid reference inequality:**

```tsx
import { useShallow } from 'zustand/react/shallow'
import { useTodoStore } from '@/store/todo'

// ✅ object selector — useShallow prevents re-render when values are the same
const { todos, isLoading } = useTodoStore(
  useShallow((s) => ({ todos: s.todos, isLoading: s.isLoading }))
)
```

**Action selectors do not need `useShallow`** — Zustand action functions are stable references:

```tsx
const createTodo = useTodoStore((s) => s.createTodo)  // ✅ stable — no useShallow needed
const deleteTodo = useTodoStore((s) => s.deleteTodo)  // ✅ stable
```
