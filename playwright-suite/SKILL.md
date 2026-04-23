---
name: playwright-suite
description: >
  Generate, scaffold, and debug production-grade Playwright test suites using
  TypeScript. Use this skill any time the user wants to: scaffold a new Playwright
  project, write E2E or API tests, build Page Object Models (POM), set up custom
  fixtures, configure playwright.config.ts, write GitHub Actions CI pipelines for
  Playwright, add Slack notifications for test results, set up HTML reporting,
  handle authentication in tests, write API tests alongside UI tests, debug flaky
  tests, or ask about Playwright patterns and best practices. Trigger even for
  casual requests like "write me a test for...", "set up Playwright for my project",
  "how do I test auth in Playwright", "add CI for my tests", or "my Playwright test
  keeps failing". This skill encodes production-grade architecture — POM + fixtures
  + CI + reporting — that Claude gets wrong or inconsistent without this reference.
---

# Playwright Suite Skill

## Overview

This skill produces **production-grade Playwright TypeScript test suites** — not toy examples. It enforces POM architecture, fixture-based dependency injection, proper selector strategy, and CI/reporting integration from the start.

**Without this skill**, Claude commonly produces:
- Flat test files with no POM — selectors and logic scattered everywhere
- Missing `async/await` on locator assertions
- Using `page.waitForTimeout()` (anti-pattern) instead of auto-waiting locators
- Hardcoded credentials instead of env vars / storage state
- `page.$()` (old Playwright API) instead of `page.locator()`
- No fixture setup — manual `new PageClass(page)` in every test
- Missing `baseURL` — hardcoded URLs in every test
- No CI config, no reporting, no Slack notification

**Always read this SKILL.md fully before generating any test code.**
Read `references/architecture.md` for folder structure + full file templates.
Read `references/ci-reporting.md` for GitHub Actions + Slack + HTML report setup.

---

## Project Structure

```
project-root/
├── playwright.config.ts
├── package.json
├── .env.example
├── .gitignore
├── tests/
│   ├── fixtures/
│   │   └── index.ts           ← custom test + expect exports
│   ├── pages/
│   │   ├── BasePage.ts        ← shared navigation/wait helpers
│   │   ├── LoginPage.ts
│   │   └── DashboardPage.ts
│   ├── components/
│   │   └── NavBar.ts          ← reusable UI component objects
│   ├── utils/
│   │   ├── test-data.ts       ← factories / faker helpers
│   │   └── api-helpers.ts     ← API setup/teardown shortcuts
│   ├── auth/
│   │   └── auth.setup.ts      ← global auth setup (storageState)
│   └── specs/
│       ├── login.spec.ts
│       └── dashboard.spec.ts
├── test-results/              ← gitignored, CI artifacts
└── .github/
    └── workflows/
        └── playwright.yml
```

**Rules:**
- All `import { test, expect }` come from `tests/fixtures/index.ts` — never directly from `@playwright/test` in spec files
- Page objects go in `tests/pages/`, reusable UI components in `tests/components/`
- No selector strings in spec files — selectors live only in page/component objects
- No `page.waitForTimeout()` — ever
- All credentials via `process.env` — never hardcoded

---

## playwright.config.ts

```typescript
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';

dotenv.config();

export default defineConfig({
  testDir: './tests/specs',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 4 : undefined,
  timeout: 30_000,
  expect: { timeout: 5_000 },

  reporter: process.env.CI
    ? [
        ['html', { outputFolder: 'playwright-report', open: 'never' }],
        ['json', { outputFile: 'test-results/results.json' }],
        ['github'],
        ['list'],
      ]
    : [['html', { open: 'on-failure' }], ['list']],

  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },

  projects: [
    // Auth setup runs before all test projects
    {
      name: 'setup',
      testMatch: /auth\.setup\.ts/,
    },
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        storageState: 'playwright/.auth/user.json',
      },
      dependencies: ['setup'],
    },
    {
      name: 'firefox',
      use: {
        ...devices['Desktop Firefox'],
        storageState: 'playwright/.auth/user.json',
      },
      dependencies: ['setup'],
    },
    // Add mobile projects as needed:
    // { name: 'mobile-chrome', use: { ...devices['Pixel 5'], storageState: '...' } }
  ],

  // Global setup/teardown if needed
  // globalSetup: './tests/global-setup.ts',
});
```

**Key config rules:**
- `forbidOnly` prevents committed `.only` from breaking CI
- `retries: 2` in CI catches flaky tests without masking real failures
- `storageState` path must match what `auth.setup.ts` writes to
- Always set `timeout` and `expect.timeout` explicitly — don't rely on defaults
- Use `process.env.CI` (set automatically by GitHub Actions) to switch reporter

---

## Selector Strategy

Use this priority order — highest reliability first:

| Priority | Selector | Example |
|---|---|---|
| 1 | `getByRole` | `page.getByRole('button', { name: 'Submit' })` |
| 2 | `getByLabel` | `page.getByLabel('Email address')` |
| 3 | `getByPlaceholder` | `page.getByPlaceholder('Enter email')` |
| 4 | `getByText` | `page.getByText('Welcome back')` |
| 5 | `getByTestId` | `page.getByTestId('submit-btn')` |
| 6 | `locator('[data-testid=]')` | Only if `getByTestId` doesn't work |
| ❌ Avoid | CSS/XPath | `page.locator('.btn-primary')` — fragile |
| ❌ Never | Text position | `page.locator('div:nth-child(3)')` |

**`getByRole` is almost always the right choice for interactive elements.**

---

## BasePage Pattern

Every page class extends `BasePage`:

```typescript
// tests/pages/BasePage.ts
import { Page, Locator } from '@playwright/test';

export class BasePage {
  readonly page: Page;

  constructor(page: Page) {
    this.page = page;
  }

  async goto(path = '') {
    await this.page.goto(path);
  }

  async waitForPageLoad() {
    await this.page.waitForLoadState('networkidle');
  }

  async getTitle(): Promise<string> {
    return this.page.title();
  }
}
```

---

## Page Object Model

```typescript
// tests/pages/LoginPage.ts
import { Page, Locator } from '@playwright/test';
import { BasePage } from './BasePage';

export class LoginPage extends BasePage {
  // Locators as readonly properties
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    super(page);
    this.emailInput    = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton  = page.getByRole('button', { name: 'Sign in' });
    this.errorMessage  = page.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async loginWithEnv() {
    await this.login(
      process.env.TEST_USER_EMAIL!,
      process.env.TEST_USER_PASSWORD!
    );
  }
}
```

**POM rules:**
- Locators are `readonly` class properties — defined once in constructor
- Methods are user-action-oriented: `login()`, `search()`, `addToCart()` — not `clickButton()`
- Page objects don't contain assertions — assertions stay in specs or fixtures
- One file per page/major section — `LoginPage.ts`, `DashboardPage.ts`, `CheckoutPage.ts`

---

## Fixture Setup

All page objects injected via fixtures — never `new PageClass(page)` in spec files:

```typescript
// tests/fixtures/index.ts
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';

// Define fixture types
type PageFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
};

// Extend base test with page object fixtures
export const test = base.extend<PageFixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },
});

// Re-export expect so specs only import from this file
export { expect } from '@playwright/test';
```

**Spec files import ONLY from fixtures:**
```typescript
// tests/specs/login.spec.ts
import { test, expect } from '../fixtures';   // ← always from here

test.describe('Login', () => {
  test('valid credentials redirect to dashboard', async ({ loginPage, dashboardPage }) => {
    await loginPage.goto();
    await loginPage.login('user@example.com', 'password123');
    await expect(dashboardPage.welcomeHeading).toBeVisible();
  });

  test('invalid credentials shows error', async ({ loginPage }) => {
    await loginPage.goto();
    await loginPage.login('bad@example.com', 'wrongpass');
    await expect(loginPage.errorMessage).toContainText('Invalid credentials');
  });
});
```

---

## Authentication Setup

```typescript
// tests/auth/auth.setup.ts
import { test as setup, expect } from '@playwright/test';
import path from 'path';

const authFile = path.join(__dirname, '../../playwright/.auth/user.json');

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();

  // Wait for redirect to confirm login succeeded
  await page.waitForURL('**/dashboard');
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();

  // Save auth state — reused by all tests via storageState in config
  await page.context().storageState({ path: authFile });
});
```

**.gitignore must include:**
```
playwright/.auth/
test-results/
playwright-report/
```

---

## API Testing Pattern

```typescript
// tests/specs/api.spec.ts
import { test, expect } from '@playwright/test';  // API tests use base, not fixtures

test.describe('Users API', () => {
  test('GET /users returns list', async ({ request }) => {
    const response = await request.get('/api/users', {
      headers: { Authorization: `Bearer ${process.env.API_TOKEN}` },
    });

    expect(response.status()).toBe(200);
    const body = await response.json();
    expect(body).toHaveProperty('users');
    expect(Array.isArray(body.users)).toBe(true);
  });

  test('POST /users creates user', async ({ request }) => {
    const response = await request.post('/api/users', {
      data: { name: 'Test User', email: `test-${Date.now()}@example.com` },
      headers: { Authorization: `Bearer ${process.env.API_TOKEN}` },
    });

    expect(response.status()).toBe(201);
    const user = await response.json();
    expect(user).toMatchObject({ name: 'Test User' });
  });
});
```

---

## Assertion Rules

Always use **web-first assertions** — they auto-retry until timeout:

```typescript
// ✅ CORRECT — web-first, auto-retries
await expect(locator).toBeVisible();
await expect(locator).toHaveText('Submit');
await expect(locator).toContainText('Welcome');
await expect(locator).toBeEnabled();
await expect(locator).toBeChecked();
await expect(locator).toHaveValue('user@example.com');
await expect(locator).toHaveCount(5);
await expect(page).toHaveURL('/dashboard');
await expect(page).toHaveTitle('Dashboard');

// ❌ WRONG — evaluates once, no retry, race condition
expect(await locator.textContent()).toBe('Submit');
expect(await locator.isVisible()).toBe(true);
```

**Never use:**
- `page.waitForTimeout(2000)` — always replace with a web-first assertion
- `page.waitForSelector()` — use `locator.waitFor()` instead
- `page.$()` or `page.$$()` — old API, use `page.locator()`

---

## Environment Variables

`.env.example` (commit this):
```bash
BASE_URL=http://localhost:3000
TEST_USER_EMAIL=testuser@example.com
TEST_USER_PASSWORD=testpassword
API_TOKEN=your_api_token_here
```

`.env` (gitignored, local values):
```bash
BASE_URL=https://staging.myapp.com
TEST_USER_EMAIL=real@email.com
TEST_USER_PASSWORD=realpassword
```

In `playwright.config.ts`:
```typescript
import dotenv from 'dotenv';
dotenv.config();   // Load .env before config reads process.env
```

---

## Generation Checklist

Before outputting any Playwright code, verify:

- [ ] Spec file imports `test, expect` from `../fixtures` — not from `@playwright/test`
- [ ] No `page.waitForTimeout()` anywhere
- [ ] Assertions use `await expect(locator).toBeX()` form — not `expect(await locator.method())`
- [ ] Selectors use `getByRole` / `getByLabel` — not CSS class selectors
- [ ] Credentials come from `process.env` — not hardcoded
- [ ] Page object methods are action-oriented — not `clickSubmitButton()`
- [ ] `playwright.config.ts` has `baseURL` set from env
- [ ] Auth uses `storageState` pattern — not logging in on every test
- [ ] `.gitignore` includes `playwright/.auth/`, `test-results/`, `playwright-report/`

---

## When to Read Reference Files

Read `references/architecture.md` when you need:
- Complete file templates for BasePage, fixtures, auth setup
- Component object pattern (modals, nav bars, data tables)
- Test data factory pattern with faker
- Multi-role auth setup (admin + user)

Read `references/ci-reporting.md` when you need:
- Full GitHub Actions workflow YAML
- HTML report upload and GitHub Pages deployment
- Slack notification setup (webhook + `playwright-slack-report`)
- Sharded test runs with merged reports
- Environment secrets configuration
