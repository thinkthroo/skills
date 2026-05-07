# Project Standards Rules

> Tooling configuration for a React + Vite + TypeScript codebase.

---

## `standards-eslint`

**Why it matters:** ESLint catches bugs (unused variables, missing hook dependencies) and enforces architecture rules (no cross-feature imports, naming conventions) automatically. Without it, these violations accumulate silently.

❌ **Bad — no import restrictions:**

```typescript
// No ESLint rule prevents this cross-feature import
import { useDiscussion } from '@/features/discussions/api/get-discussion';
// used inside src/features/comments/ ← architecture violation
```

✅ **Good — ESLint configuration with import restrictions:**

```js
// .eslintrc.cjs
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:import/recommended',
    'plugin:import/typescript',
    'prettier', // eslint-config-prettier — disables conflicting formatting rules
  ],
  rules: {
    // Enforce unidirectional, no-cross-feature imports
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
    }],

    // Enforce kebab-case file and folder names
    'check-file/filename-naming-convention': ['error', {
      '**/*.{ts,tsx}': 'KEBAB_CASE',
    }, { ignoreMiddleExtensions: true }],
    'check-file/folder-naming-convention': ['error', {
      'src/**/!(__tests__)': 'KEBAB_CASE',
    }],
  },
};
```

**What ESLint enforces:**
- No unused variables or imports.
- React hooks rules (dependency arrays, call order).
- No cross-feature imports.
- Unidirectional code flow (shared → features → app).
- `kebab-case` file and folder names.

---

## `standards-prettier`

**Why it matters:** Consistent formatting eliminates style debates in code review. Prettier makes formatting automatic — if auto-formatting fails, it signals a syntax error.

```json
// .prettierrc
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 80,
  "tabWidth": 2,
  "semi": true
}
```

**Rules:**
- Enable **format on save** in your editor.
- Prettier and ESLint work together: Prettier handles formatting; ESLint handles logic.
- `eslint-config-prettier` disables ESLint formatting rules that conflict with Prettier.

---

## `standards-typescript`

**Why it matters:** TypeScript catches entire classes of bugs at build time (null dereferences, typos, wrong argument types). Strict mode catches the most. Disabling strictness or using `any` defeats the purpose.

❌ **Bad — `any` disables type checking:**

```typescript
// ❌ TypeScript can't help here — all type safety lost
function processData(data: any) {
  return data.items.map((item: any) => item.name);
}
```

✅ **Good — strict mode + proper types:**

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

```typescript
// ✅ Explicit types; use unknown when the type is truly unknown
function processData(data: unknown) {
  if (!Array.isArray(data)) throw new Error('Expected array');
  return (data as { name: string }[]).map((item) => item.name);
}
```

**React TypeScript patterns:**

```tsx
// ✅ Component props
type ButtonProps = {
  variant: 'primary' | 'secondary';
  size?: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
  onClick?: () => void;
};

// ✅ forwardRef component
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ variant, size = 'md', children, onClick, ...props }, ref) => (
    <button ref={ref} onClick={onClick} {...props}>{children}</button>
  ),
);
Button.displayName = 'Button';

// ✅ Generic component
type ListProps<T> = {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
};
function List<T>({ items, renderItem }: ListProps<T>) {
  return <ul>{items.map(renderItem)}</ul>;
}
```

**Rules:**
- Strict mode: always enabled.
- No `any` — use `unknown` when the type is genuinely unknown.
- Use Zod for **runtime** validation — TypeScript only checks at compile time.
- When refactoring, update type declarations first, then fix the TypeScript errors.

---

## `standards-husky`

**Why it matters:** Pre-commit hooks prevent broken code from being committed. Running lint and format on commit keeps the main branch clean without relying on developer discipline.

```sh
# .husky/pre-commit
npx lint-staged
```

```js
// lint-staged.config.mjs
export default {
  '*.{ts,tsx}': ['eslint --fix', 'prettier --write'],
  '*.{json,md}': ['prettier --write'],
};
```

**What runs before each commit:**
1. **ESLint** — Lints and auto-fixes changed `.ts`/`.tsx` files.
2. **Prettier** — Formats changed files.

**Setup:**
```bash
npm install -D husky lint-staged
npx husky init
```

---

## `standards-absolute-imports`

**Why it matters:** Relative imports (`../../../components/ui/button`) are fragile — moving a file breaks them. Absolute imports with the `@/` prefix are stable regardless of file depth.

❌ **Bad — relative import hell:**

```typescript
// ❌ Breaks when the file moves; hard to read
import { Button } from '../../../components/ui/button';
import { useResources } from '../../features/resources/api/get-resources';
```

✅ **Good — `@/` absolute imports:**

```typescript
// ✅ Always resolves from src/; unaffected by file location
import { Button } from '@/components/ui/button';
import { useResources } from '@/features/resources/api/get-resources';
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

```typescript
// vite.config.ts
import path from 'path';

export default {
  resolve: {
    alias: { '@': path.resolve(__dirname, './src') },
  },
};
```
