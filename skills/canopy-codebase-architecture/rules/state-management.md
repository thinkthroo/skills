# State Management Rules

> All examples use a **Todo app** (`TodoItem`, `createTodo`, `store/todo/`, etc.).

---

## `state-store-per-entity`

**Why it matters:** One Zustand store per entity keeps each store small, focused, and independently replaceable. A single monolithic store couples unrelated concerns and causes unnecessary re-renders across the whole app when any piece of state changes.

❌ **Bad — one giant store for everything:**

```typescript
// store/index.ts
export const useAppStore = create(() => ({
  // ❌ todos, users, and settings mixed — a change to todos re-renders user components
  todos: [] as TodoItem[],
  users: [] as User[],
  settingsDarkMode: false,
  fetchTodos: async () => { ... },
  fetchUsers: async () => { ... },
}))
```

✅ **Good — one store per entity with a standard five-file structure:**

```
store/todo/
├── index.ts           ← re-exports the store hook and state types
├── initialState.ts    ← TodoStoreState interface + zero-value defaults
├── selectors.ts       ← typed selector functions
├── store.ts           ← createStore() composing all slices + devtools
└── slices/
    └── todo/
        └── action.ts  ← StateCreator with all todo actions
```

```typescript
// store/todo/index.ts
export { useTodoStore, getTodoStoreState } from './store'
export * from './initialState'
```

---

## `state-initial-shape`

**Why it matters:** An explicit TypeScript interface for the state shape prevents `any` creep, makes the store self-documenting, and ensures every consumer knows exactly what data is available and what type it is.

❌ **Bad — untyped or implicit state:**

```typescript
// store/todo/store.ts
const useTodoStore = create(() => ({
  todos: [],              // ❌ inferred as never[] — wrong and fragile
  isLoading: false,
  activeTodoId: null,     // ❌ null instead of undefined — inconsistent
}))
```

✅ **Good — explicit interface + zero-value default object:**

```typescript
// store/todo/initialState.ts

export interface TodoItem {
  id: string
  title: string
  completed: boolean
  dueAt?: string   // undefined = no due date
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

**Rules:**
- Use `undefined` (not `null`) for optional values.
- Loading flags follow the `is<Entity>FirstFetchFinished` pattern.
- All state properties must have explicit types — no `any`.

---

## `state-selectors`

**Why it matters:** Inline selector functions written inside components are recreated on every render, causing extra subscriptions and re-renders. Centralised selectors in `selectors.ts` are stable, reusable, and testable.

❌ **Bad — inline selector with derived computation in the component:**

```typescript
// components/TodoList.tsx
// ❌ Arrow function recreated on every render — new reference every time
const completedTodos = useTodoStore((s) =>
  s.todos.filter((t) => t.completed)    // ❌ derived value computed inline
)
```

✅ **Good — typed selectors in `selectors.ts`, imported into components:**

```typescript
// store/todo/selectors.ts
import type { TodoStoreState } from './initialState'

export const todoSelectors = {
  todos:          (s: TodoStoreState) => s.todos,
  activeTodoId:   (s: TodoStoreState) => s.activeTodoId,
  isLoading:      (s: TodoStoreState) => s.isLoading,
  isFirstFetchFinished: (s: TodoStoreState) => s.isTodosFirstFetchFinished,

  // Derived selectors — computed here, not in components
  completedTodos: (s: TodoStoreState) => s.todos.filter((t) => t.completed),
  pendingTodos:   (s: TodoStoreState) => s.todos.filter((t) => !t.completed),
  activeTodo:     (s: TodoStoreState) =>
    s.todos.find((t) => t.id === s.activeTodoId),
}
```

```typescript
// components/TodoList.tsx
import { useTodoStore } from '@/store/todo'
import { todoSelectors } from '@/store/todo/selectors'

const completedTodos = useTodoStore(todoSelectors.completedTodos)  // ✅ stable, reusable
```

---

## `state-actions-call-services`

**Why it matters:** Actions are the single place allowed to call client services. If components call services directly they bypass state updates; if service calls are scattered across the codebase, caching and loading state become impossible to coordinate.

❌ **Bad — component calls the service directly:**

```tsx
// components/AddTodoButton.tsx
"use client"
import { todoClientService } from '@/service/todo'

export function AddTodoButton({ title }: { title: string }) {
  const handleClick = async () => {
    // ❌ creates the todo but the store never knows — UI is out of sync
    await todoClientService.create(title)
  }
  return <button onClick={handleClick}>Add</button>
}
```

✅ **Good — component calls a store action; action calls the service:**

```typescript
// store/todo/slices/todo/action.ts
import { StateCreator } from 'zustand/vanilla'
import { todoClientService } from '@/service/todo'
import type { TodoStore } from '../../store'

export interface TodoAction {
  fetchTodos: () => Promise<void>
  createTodo: (title: string) => Promise<void>
  deleteTodo: (id: string) => Promise<void>
}

export const createTodoSlice: StateCreator<
  TodoStore,
  [['zustand/devtools', never]],
  [],
  TodoAction
> = (set, get) => ({
  fetchTodos: async () => {
    set({ isLoading: true }, false, 'fetchTodos/start')
    try {
      const todos = await todoClientService.getAll()     // ✅ only actions call services
      set({ todos, isTodosFirstFetchFinished: true, isLoading: false }, false, 'fetchTodos/success')
    } catch {
      set({ isLoading: false }, false, 'fetchTodos/error')
    }
  },

  createTodo: async (title) => {
    const newTodo = await todoClientService.create(title)
    set((s) => ({ todos: [...s.todos, newTodo] }), false, 'createTodo')
  },

  deleteTodo: async (id) => {
    await todoClientService.delete(id)
    set((s) => ({ todos: s.todos.filter((t) => t.id !== id) }), false, 'deleteTodo')
  },
})
```

```tsx
// components/AddTodoButton.tsx
const createTodo = useTodoStore((s) => s.createTodo)  // ✅ calls store action
<button onClick={() => createTodo(title)}>Add</button>
```

---

## `state-devtools-naming`

**Why it matters:** Redux DevTools is invaluable for debugging store mutations. Passing a descriptive action name string as the third argument to `set()` makes the DevTools timeline readable. Without it, every mutation shows as `anonymous`.

❌ **Bad — no action name passed to `set()`:**

```typescript
fetchTodos: async () => {
  set({ isLoading: true })    // ❌ shows as "anonymous" in DevTools
  const todos = await todoClientService.getAll()
  set({ todos, isLoading: false })  // ❌ impossible to distinguish from other mutations
},
```

✅ **Good — every `set()` call has `false` + a descriptive name:**

```typescript
fetchTodos: async () => {
  set({ isLoading: true }, false, 'fetchTodos/start')    // ✅ readable in DevTools timeline

  try {
    const todos = await todoClientService.getAll()
    set(
      { todos, isLoading: false, isTodosFirstFetchFinished: true },
      false,
      'fetchTodos/success'    // ✅ distinguish success from start
    )
  } catch (error) {
    set({ isLoading: false }, false, 'fetchTodos/error')  // ✅ distinguishable error state
  }
},

createTodo: async (title) => {
  const newTodo = await todoClientService.create(title)
  set((s) => ({ todos: [...s.todos, newTodo] }), false, 'createTodo')  // ✅
},
```

**Convention:** Use `'<actionName>/start'`, `'<actionName>/success'`, `'<actionName>/error'` for async actions that have multiple stages.
