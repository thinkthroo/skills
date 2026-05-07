# Component Structure Rules

> All examples use a React SPA with Tailwind CSS, ShadCN UI, and React Hook Form.

---

## `comp-shared-vs-feature`

**Why it matters:** Placing a component in the wrong location either pollutes the shared layer with feature-specific code or forces feature duplication. The rule is simple: one consumer → colocate; two or more consumers → promote to shared.

❌ **Bad — feature-specific component in the shared directory:**

```
src/components/
└── ResourceCard.tsx    ← ❌ only used by the resources feature
```

✅ **Good — colocate with the feature, promote only when shared:**

```
# Used by one feature only
src/features/resources/components/resource-card.tsx

# Used by two or more features → promote
src/components/resource-card.tsx
```

**UI Primitives structure (always shared):**

```
src/components/ui/
├── button/
│   ├── button.tsx
│   └── button.stories.tsx
├── dialog/
│   ├── confirmation-dialog/
│   │   ├── confirmation-dialog.tsx
│   │   └── __tests__/
│   │       └── confirmation-dialog.test.tsx
│   └── dialog.tsx
├── form/
│   ├── form.tsx
│   ├── input.tsx
│   ├── label.tsx
│   ├── select.tsx
│   └── textarea.tsx
├── notifications/
│   ├── notification.tsx
│   └── notifications-store.ts
└── spinner/
    └── spinner.tsx
```

---

## `comp-no-nested-render`

**Why it matters:** Nested render functions defined inside a component are recreated on every render, cannot be independently tested, and grow quickly unmanageable. Extracting them as separate components makes each unit testable and clear.

❌ **Bad — nested render function:**

```tsx
// ❌ renderItems is recreated on every render; can't be tested in isolation
function ResourceList({ resources }: { resources: Resource[] }) {
  function renderItems() {
    return (
      <ul>
        {resources.map((r) => <li key={r.id}>{r.title}</li>)}
      </ul>
    );
  }
  return <div>{renderItems()}</div>;
}
```

✅ **Good — extract as a separate component:**

```tsx
// ✅ Each component is independently testable
function ResourceItems({ resources }: { resources: Resource[] }) {
  return (
    <ul>
      {resources.map((r) => <li key={r.id}>{r.title}</li>)}
    </ul>
  );
}

function ResourceList({ resources }: { resources: Resource[] }) {
  return (
    <div>
      <ResourceItems resources={resources} />
    </div>
  );
}
```

---

## `comp-composition-pattern`

**Why it matters:** Components with many props become hard to use and impossible to extend. The composition pattern (passing components as props or via `children`) allows consumers to customise behaviour without changing the component's interface.

❌ **Bad — too many props for customisation:**

```tsx
// ❌ Adding more customisation requires new props every time
<ConfirmationDialog
  title="Delete?"
  body="Are you sure?"
  confirmLabel="Yes, delete"
  cancelLabel="Cancel"
  confirmVariant="destructive"
  cancelVariant="outline"
  iconName="trash"
  onConfirm={handleDelete}
  onCancel={handleClose}
/>
```

✅ **Good — composition pattern with component props:**

```tsx
// ✅ Each piece is a separate component; consumer owns styling and behaviour
<ConfirmationDialog
  title="Delete?"
  body="Are you sure?"
  triggerButton={<Button variant="destructive">Delete</Button>}
  confirmButton={<Button variant="destructive" onClick={handleDelete}>Yes, delete</Button>}
/>
```

```tsx
// Component definition
type ConfirmationDialogProps = {
  triggerButton: React.ReactElement;
  confirmButton: React.ReactElement;
  title: string;
  body?: string;
  cancelButtonText?: string;
  icon?: 'danger' | 'info';
  isDone?: boolean;
};

export function ConfirmationDialog({
  triggerButton,
  confirmButton,
  title,
  body = '',
  cancelButtonText = 'Cancel',
  isDone = false,
}: ConfirmationDialogProps) {
  // ...
}
```

---

## `comp-tailwind-cn`

**Why it matters:** Tailwind CSS generates styles at build time (zero-runtime), which is safe for React Server Components and avoids JavaScript overhead. The `cn()` helper merges conditional classes without conflicts.

❌ **Bad — string concatenation for conditional classes:**

```tsx
// ❌ Can produce duplicate or conflicting Tailwind classes
const className = `text-sm font-medium ${isActive ? 'text-blue-600' : 'text-gray-600'} ${large ? 'text-lg' : ''}`;
```

✅ **Good — `cn()` helper combines clsx + tailwind-merge:**

```typescript
// src/utils/cn.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

```tsx
// ✅ Conditional classes without conflicts
const Button = ({ className, variant, size, ...props }: ButtonProps) => (
  <button
    className={cn(
      'inline-flex items-center justify-center rounded-md text-sm font-medium',
      'ring-offset-background transition-colors',
      'focus-visible:outline-none focus-visible:ring-2',
      'disabled:pointer-events-none disabled:opacity-50',
      variant === 'destructive' && 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
      variant === 'outline'     && 'border border-input bg-background hover:bg-accent',
      size === 'sm' && 'h-9 rounded-md px-3',
      size === 'lg' && 'h-11 rounded-md px-8',
      className,  // ✅ consumer can override
    )}
    {...props}
  />
);
```

**Rules:**
- Always use `cn()` for conditional class composition — never string concatenation.
- Accept a `className` prop on every component so consumers can override styles.
- Avoid runtime CSS-in-JS (emotion, styled-components) — Tailwind is zero-runtime.

---

## `comp-shadcn-pattern`

**Why it matters:** ShadCN UI components are delivered as editable source code (not installed as npm packages). You own them, so you can customise them without fighting a library. They are built on accessible Radix UI primitives.

❌ **Bad — installing and using a component library's npm package directly:**

```tsx
// ❌ You can't customise these — they're locked in node_modules
import { Button } from 'some-ui-library';
import 'some-ui-library/styles.css';
```

✅ **Good — ShadCN pattern — components live in your own `src/components/ui/`:**

```tsx
// src/components/ui/button/button.tsx — you own this file
import * as React from 'react';
import { Slot } from '@radix-ui/react-slot';
import { cn } from '@/utils/cn';

export type ButtonVariant = 'default' | 'destructive' | 'outline' | 'ghost' | 'link';
export type ButtonSize = 'default' | 'sm' | 'lg' | 'icon';

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  asChild?: boolean;
  isLoading?: boolean;
}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant = 'default', size = 'default', asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : 'button';
    return (
      <Comp
        className={cn(/* variant + size classes */, className)}
        ref={ref}
        {...props}
      />
    );
  },
);
Button.displayName = 'Button';
```

**Rules:**
- Component names: **PascalCase** (e.g. `ConfirmationDialog`).
- File names: **kebab-case** (e.g. `confirmation-dialog.tsx`).
- Props type: `<ComponentName>Props` (e.g. `ButtonProps`).
- Use `React.forwardRef` for components that need ref forwarding; always set `displayName`.
- Wrap 3rd-party components (e.g. router `<Link>`) to apply consistent defaults.

---

## `comp-form-pattern`

**Why it matters:** An abstracted `Form` component wires React Hook Form and Zod in one place. Consumers get validation, error display, and submission handling without re-implementing the boilerplate each time.

❌ **Bad — raw React Hook Form setup in every form:**

```tsx
// ❌ Boilerplate duplicated in every feature
const { handleSubmit, register, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
});
<form onSubmit={handleSubmit(onSubmit)}>
  <input {...register('title')} />
  {errors.title && <p>{errors.title.message}</p>}
</form>
```

✅ **Good — shared `Form` abstraction:**

```tsx
// src/components/ui/form/form.tsx
import { zodResolver } from '@hookform/resolvers/zod';
import { FormProvider, useForm, FieldValues } from 'react-hook-form';
import { ZodType, z } from 'zod';
import { cn } from '@/utils/cn';

type FormProps<TFormValues extends FieldValues, Schema extends ZodType<any, any, any>> = {
  onSubmit: (data: TFormValues) => void;
  children: (methods: ReturnType<typeof useForm<TFormValues>>) => React.ReactNode;
  schema: Schema;
  className?: string;
  id?: string;
};

export const Form = <
  Schema extends ZodType<any, any, any>,
  TFormValues extends FieldValues = z.infer<Schema>,
>({
  onSubmit, children, schema, className, id,
}: FormProps<TFormValues, Schema>) => {
  const form = useForm<TFormValues>({ resolver: zodResolver(schema) });
  return (
    <FormProvider {...form}>
      <form
        className={cn('space-y-6', className)}
        onSubmit={form.handleSubmit(onSubmit)}
        id={id}
      >
        {children(form)}
      </form>
    </FormProvider>
  );
};
```

Usage:
```tsx
import { Form } from '@/components/ui/form/form.tsx';
import { createResourceInputSchema } from '../api/create-resource';

<Form schema={createResourceInputSchema} onSubmit={handleSubmit}>
  {({ register, formState }) => (
    <>
      <Input
        label="Title"
        error={formState.errors['title']}
        registration={register('title')}
      />
      <Button type="submit" disabled={formState.isSubmitting}>
        Create
      </Button>
    </>
  )}
</Form>
```
