# Deployment Rules

> Covers build, environment variables, CI/CD, caching, and preview deployments
> for a React + Vite SPA.

---

## `deploy-platform`

**Why it matters:** Choosing the right platform reduces operational overhead. All three recommended options provide automatic HTTPS, global CDN, and Git-based deployments out of the box.

| Platform | Best For | Key Features |
|----------|---------|-------------|
| [Vercel](https://vercel.com/) | SPAs, Next.js | Git deploy, preview URLs, edge network |
| [Netlify](https://www.netlify.com/) | JAMstack, SPAs | Serverless functions, form handling |
| [AWS CloudFront](https://aws.amazon.com/cloudfront/) | Enterprise / custom infra | Full control, S3, global CDN |

**Rules:**
- Use Vercel or Netlify for straightforward SPAs — zero-config, instant preview deployments.
- Use AWS CloudFront when you need full infrastructure control or are already on AWS.

---

## `deploy-env-vars`

**Why it matters:** Reading `import.meta.env` directly throughout the codebase means silent `undefined` failures if a variable is missing. A single validated entry point fails loudly at startup and provides a typed interface.

❌ **Bad — reading env vars directly:**

```typescript
// ❌ No validation; silent undefined; not typed; scattered across the codebase
const apiUrl = import.meta.env.VITE_API_URL;
```

✅ **Good — validated `env.ts` module:**

```typescript
// src/config/env.ts
export const env = {
  API_URL:    import.meta.env.VITE_API_URL    as string,
  APP_URL:    import.meta.env.VITE_APP_URL    as string,
  SENTRY_DSN: import.meta.env.VITE_SENTRY_DSN as string,
} as const;

// Optional: validate at startup
for (const [key, value] of Object.entries(env)) {
  if (!value) throw new Error(`Missing required environment variable: ${key}`);
}
```

```typescript
// All application code imports from the module
import { env } from '@/config/env';

export const api = Axios.create({ baseURL: env.API_URL });
```

**Rules:**
- Prefix all client-side env vars with `VITE_` (Vite) or `NEXT_PUBLIC_` (Next.js).
- Never expose secrets (API keys, database URLs) in client-side env vars.
- Use `.env.local` for local development; `.env.production` for production defaults.
- Never commit `.env.local` — add it to `.gitignore`.

---

## `deploy-ci-cd`

**Why it matters:** Automated pipelines catch regressions before they reach production. Running the same checks locally and in CI means no surprises at deploy time.

❌ **Bad — deploying without validation:**

```yaml
# ❌ Skips tests and type checking — broken code goes to production
on: [push]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
```

✅ **Good — full validation pipeline:**

```yaml
# .github/workflows/ci.yml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npm run typecheck

      - name: Unit & Integration tests
        run: npm run test

      - name: Build
        run: npm run build

      # E2E tests run against the preview deployment (Vercel/Netlify provides the URL)
      - name: E2E tests
        run: npm run test:e2e
        env:
          PLAYWRIGHT_BASE_URL: ${{ steps.deploy.outputs.preview_url }}
```

**Pipeline stages in order:**
1. Install dependencies
2. Lint (ESLint)
3. Type check (`tsc --noEmit`)
4. Unit & Integration tests (Vitest)
5. Build (`vite build`)
6. E2E tests (Playwright against preview deployment)
7. Deploy

**`package.json` scripts:**

```json
{
  "scripts": {
    "build":     "tsc && vite build",
    "preview":   "vite preview",
    "lint":      "eslint . --ext ts,tsx",
    "typecheck": "tsc --noEmit",
    "test":      "vitest run",
    "test:e2e":  "playwright test"
  }
}
```

---

## `deploy-caching`

**Why it matters:** Aggressively caching static assets eliminates repeat downloads for returning users. Vite appends content hashes to filenames automatically, so long-lived caches are always safe. HTML must not be cached so new deployments are picked up immediately.

```
# Static assets (JS, CSS, images) — Vite adds content hash to filename
Cache-Control: public, max-age=31536000, immutable
# Example: /assets/index-Dqne4Rnx.js

# HTML entrypoint — must not be cached
Cache-Control: no-cache
# Example: /index.html
```

**Rules:**
- Vite content-hashed filenames make `immutable` caching safe for all assets.
- Set `no-cache` on `index.html` so users always get the latest deployment.
- API responses are managed by React Query's cache — not the CDN.

---

## `deploy-preview`

**Why it matters:** Preview deployments give stakeholders a live, shareable URL for every pull request before it merges. E2E tests run against the preview, not a mock — catching integration issues early.

```
Developer pushes branch
  → CI passes
    → Vercel / Netlify creates preview deployment
      → Unique URL shared in PR comments
        → Stakeholders review the real deployment
          → E2E tests run against the preview URL
            → PR merged → production deployed
```

**Rules:**
- Every PR gets an isolated deployment URL.
- E2E tests target the preview deployment, not `localhost`.
- Preview deployments are automatically removed after the PR merges.
- Vercel and Netlify provide this out of the box with zero configuration.

**Pre-deployment checklist:**
- [ ] All tests pass (unit, integration, E2E).
- [ ] TypeScript compiles with no errors (`tsc --noEmit`).
- [ ] ESLint passes with no errors.
- [ ] Environment variables configured for production.
- [ ] Source maps uploaded to Sentry.
- [ ] Build completes successfully.

**Post-deployment checklist:**
- [ ] Smoke test the deployment.
- [ ] Check Sentry for new errors.
- [ ] Monitor Web Vitals (LCP, FID, CLS).
- [ ] Verify CDN caching is working.
- [ ] Test critical user flows in production.
