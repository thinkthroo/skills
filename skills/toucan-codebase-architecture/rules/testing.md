# Testing Rules

> All examples use Vitest + React Testing Library + Playwright + MSW.

---

## `test-strategy`

**Why it matters:** Unit tests alone give false confidence — they prove the pieces work in isolation but say nothing about whether they work together. Integration tests exercise real user flows against a mocked API and catch the most regressions per test written.

**Testing pyramid (most valuable at the top):**

```
    ╔══════════════════════════════╗
    ║   E2E Tests (Playwright)     ║  ← Highest confidence, slowest, fewest
    ╠══════════════════════════════╣
    ║   Integration Tests          ║  ← MOST VALUABLE — highest ROI
    ║   (Vitest + Testing Library) ║
    ╠══════════════════════════════╣
    ║   Unit Tests (Vitest)        ║  ← Fast, but low confidence alone
    ╚══════════════════════════════╝
```

**Philosophy:**
1. Test **behaviour**, not implementation — if the output is the same, tests should still pass after internal refactors.
2. Integration tests are the priority — passing unit tests don't guarantee the app works.
3. Mock the API at the HTTP level with MSW — never mock modules.
4. Test the **critical path** — login, registration, core CRUD, key workflows.

---

## `test-unit`

**Why it matters:** Unit tests are valuable for pure utility functions and complex business logic where input/output relationships are clear. They run fast and catch regressions in shared code.

**When to write:**
- Shared utility functions (`src/utils/`).
- Complex business logic with many edge cases.
- Shared components with complex behaviour (e.g. `ConfirmationDialog`).

```tsx
// src/components/ui/dialog/confirmation-dialog/__tests__/confirmation-dialog.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ConfirmationDialog } from '../confirmation-dialog';

test('renders dialog content and calls onConfirm when confirmed', async () => {
  const onConfirm = vi.fn();

  render(
    <ConfirmationDialog
      title="Delete Item"
      body="Are you sure?"
      confirmButton={<button onClick={onConfirm}>Confirm</button>}
      triggerButton={<button>Delete</button>}
    />,
  );

  await userEvent.click(screen.getByRole('button', { name: /delete/i }));
  expect(screen.getByText('Are you sure?')).toBeInTheDocument();

  await userEvent.click(screen.getByRole('button', { name: /confirm/i }));
  expect(onConfirm).toHaveBeenCalledTimes(1);
});
```

**Rules:**
- Test by role and accessible name, not by test IDs or class names.
- Use `userEvent` to simulate real user interactions, not `fireEvent`.

---

## `test-integration`

**Why it matters:** Integration tests render full feature routes (not individual components) with a mocked API via MSW. They catch regressions in the interaction between components, hooks, and API calls.

**When to write:**
- Every feature route/page.
- Complex forms with validation and API submissions.
- Multi-step workflows.

```tsx
// src/app/routes/app/resources/__tests__/resources.test.tsx
import { screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { createResource } from '@/testing/data-generators';
import { renderApp } from '@/testing/test-utils';

test('displays a list of resources', async () => {
  const resource = createResource();

  renderApp('/app/resources');

  await waitFor(() => {
    expect(screen.getByText(resource.title)).toBeInTheDocument();
  });
});

test('creates a new resource', async () => {
  renderApp('/app/resources');

  await userEvent.click(screen.getByRole('button', { name: /create/i }));
  await userEvent.type(screen.getByLabelText(/title/i), 'New Resource');
  await userEvent.click(screen.getByRole('button', { name: /submit/i }));

  await waitFor(() => {
    expect(screen.getByText('New Resource')).toBeInTheDocument();
  });
});
```

**Test utilities:**

```typescript
// src/testing/test-utils.ts
import { render } from '@testing-library/react';
import { MemoryRouter } from 'react-router';
import { AppProvider } from '@/app/provider';

export const renderApp = (route = '/') => {
  return render(
    <MemoryRouter initialEntries={[route]}>
      <AppProvider />
    </MemoryRouter>,
  );
};
```

---

## `test-e2e`

**Why it matters:** E2E tests run against the full application in a real browser. They are the only tests that catch issues in the interaction between the frontend and the actual backend (or a fully realistic staging environment).

**When to write:**
- Critical user journeys: login, registration, core CRUD.
- Smoke tests for deployment verification.

```typescript
// e2e/tests/smoke.spec.ts
import { test, expect } from '@playwright/test';

test('user can log in and view the dashboard', async ({ page }) => {
  await page.goto('/auth/login');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');

  await expect(page).toHaveURL('/app/dashboard');
  await expect(page.getByText('Dashboard')).toBeVisible();
});
```

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  use: {
    baseURL: process.env.PLAYWRIGHT_BASE_URL || 'http://localhost:3000',
  },
  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## `test-msw`

**Why it matters:** Mocking individual modules (`jest.mock('@/lib/api-client')`) couples tests to implementation details. MSW intercepts at the HTTP layer — the same way a real server would — so tests are unaffected by internal refactors.

❌ **Bad — mocking the API client module:**

```typescript
// ❌ Mocking internals; tightly coupled to implementation
vi.mock('@/lib/api-client', () => ({
  api: { get: vi.fn().mockResolvedValue([{ id: '1', title: 'Resource' }]) },
}));
```

✅ **Good — intercepting HTTP requests with MSW:**

```typescript
// src/testing/mocks/handlers/resources.ts
import { http, HttpResponse } from 'msw';
import { db } from '../db';

export const resourceHandlers = [
  http.get('/api/resources', () => {
    return HttpResponse.json({ data: db.resource.getAll(), meta: { total: db.resource.count() } });
  }),

  http.post('/api/resources', async ({ request }) => {
    const body = await request.json() as { title: string; body: string };
    const resource = db.resource.create({ id: crypto.randomUUID(), ...body });
    return HttpResponse.json(resource, { status: 201 });
  }),

  http.delete('/api/resources/:id', ({ params }) => {
    db.resource.delete({ where: { id: { equals: params.id as string } } });
    return new HttpResponse(null, { status: 200 });
  }),
];
```

```typescript
// src/testing/mocks/db.ts
import { factory, primaryKey } from '@mswjs/data';

export const db = factory({
  resource: {
    id:    primaryKey(String),
    title: String,
    body:  String,
  },
});
```

**Test data generators:**

```typescript
// src/testing/data-generators.ts
import { faker } from '@faker-js/faker';

export const createResource = (overrides = {}) => ({
  id:    faker.string.uuid(),
  title: faker.lorem.sentence(),
  body:  faker.lorem.paragraphs(),
  createdAt: faker.date.recent().toISOString(),
  ...overrides,
});
```

**Vitest configuration:**

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import path from 'path';

export default defineConfig({
  test: {
    globals:    true,
    environment: 'jsdom',
    setupFiles: ['./src/testing/setup.ts'],
  },
  resolve: {
    alias: { '@': path.resolve(__dirname, './src') },
  },
});
```

**Test file organisation:**

```
src/features/resources/
├── api/
│   └── get-resources.ts
├── components/
│   ├── resources-list.tsx
│   └── __tests__/
│       └── resources-list.test.tsx

src/app/routes/app/resources/
├── resources.tsx
└── __tests__/
    └── resources.test.tsx

e2e/
├── tests/
│   ├── smoke.spec.ts
│   └── resources.spec.ts
└── utils/
    └── helpers.ts
```
