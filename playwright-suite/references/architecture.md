# Playwright Architecture Reference

Full file templates for production Playwright TypeScript projects.

## Table of Contents
1. [Complete Fixture Setup](#1-complete-fixture-setup)
2. [Component Object Pattern](#2-component-object-pattern)
3. [Multi-Role Auth Setup](#3-multi-role-auth-setup)
4. [Test Data Factories](#4-test-data-factories)
5. [API Helper Fixture](#5-api-helper-fixture)
6. [Advanced Page Object Examples](#6-advanced-page-object-examples)
7. [package.json Scripts](#7-packagejson-scripts)

---

## 1. Complete Fixture Setup

### Extended fixtures with all page objects and helpers

```typescript
// tests/fixtures/index.ts
import { test as base, expect, Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';
import { NavBar } from '../components/NavBar';

// Add every page/component you need here
type PageFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  navBar: NavBar;
};

export const test = base.extend<PageFixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },

  navBar: async ({ page }, use) => {
    await use(new NavBar(page));
  },
});

export { expect } from '@playwright/test';
```

---

## 2. Component Object Pattern

Reusable UI components that appear across multiple pages (modal, nav, data table).

```typescript
// tests/components/NavBar.ts
import { Page, Locator } from '@playwright/test';

export class NavBar {
  readonly page: Page;
  readonly userMenuButton: Locator;
  readonly logoutButton: Locator;
  readonly homeLink: Locator;

  constructor(page: Page) {
    this.page = page;
    this.userMenuButton = page.getByRole('button', { name: /user menu/i });
    this.logoutButton   = page.getByRole('menuitem', { name: 'Log out' });
    this.homeLink       = page.getByRole('link', { name: 'Home' });
  }

  async logout() {
    await this.userMenuButton.click();
    await this.logoutButton.click();
    await this.page.waitForURL('**/login');
  }

  async goHome() {
    await this.homeLink.click();
  }
}
```

```typescript
// tests/components/Modal.ts
import { Page, Locator } from '@playwright/test';

export class Modal {
  readonly page: Page;
  readonly container: Locator;
  readonly closeButton: Locator;
  readonly confirmButton: Locator;
  readonly cancelButton: Locator;

  constructor(page: Page, testId = 'modal') {
    this.page          = page;
    this.container     = page.getByTestId(testId);
    this.closeButton   = this.container.getByRole('button', { name: 'Close' });
    this.confirmButton = this.container.getByRole('button', { name: 'Confirm' });
    this.cancelButton  = this.container.getByRole('button', { name: 'Cancel' });
  }

  async waitForOpen() {
    await this.container.waitFor({ state: 'visible' });
  }

  async confirm() {
    await this.waitForOpen();
    await this.confirmButton.click();
    await this.container.waitFor({ state: 'hidden' });
  }

  async dismiss() {
    await this.waitForOpen();
    await this.cancelButton.click();
  }
}
```

```typescript
// tests/components/DataTable.ts
import { Page, Locator } from '@playwright/test';

export class DataTable {
  readonly page: Page;
  readonly table: Locator;
  readonly rows: Locator;

  constructor(page: Page, tableTestId = 'data-table') {
    this.page  = page;
    this.table = page.getByTestId(tableTestId);
    this.rows  = this.table.getByRole('row').filter({ hasNot: this.table.getByRole('columnheader') });
  }

  async getRowCount(): Promise<number> {
    return this.rows.count();
  }

  // Get cell text at row (0-indexed) and column name
  async getCellText(rowIndex: number, columnName: string): Promise<string> {
    const headers = await this.table.getByRole('columnheader').allTextContents();
    const colIndex = headers.findIndex(h => h.trim() === columnName);
    if (colIndex === -1) throw new Error(`Column "${columnName}" not found`);
    const cells = this.rows.nth(rowIndex).getByRole('cell');
    return (await cells.nth(colIndex).textContent()) ?? '';
  }

  async clickRowAction(rowIndex: number, actionLabel: string) {
    await this.rows.nth(rowIndex)
      .getByRole('button', { name: actionLabel })
      .click();
  }

  async sortBy(columnName: string) {
    await this.table
      .getByRole('columnheader', { name: columnName })
      .click();
  }
}
```

---

## 3. Multi-Role Auth Setup

When your app has multiple user roles (admin, regular user, etc.):

```typescript
// tests/auth/auth.setup.ts
import { test as setup } from '@playwright/test';
import path from 'path';

// Define auth file paths — must match storageState in playwright.config.ts
export const USER_AUTH_FILE  = path.join(__dirname, '../../playwright/.auth/user.json');
export const ADMIN_AUTH_FILE = path.join(__dirname, '../../playwright/.auth/admin.json');

setup('authenticate as user', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.waitForURL('**/dashboard');
  await page.context().storageState({ path: USER_AUTH_FILE });
});

setup('authenticate as admin', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_ADMIN_EMAIL!);
  await page.getByLabel('Password').fill(process.env.TEST_ADMIN_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.waitForURL('**/admin');
  await page.context().storageState({ path: ADMIN_AUTH_FILE });
});
```

### playwright.config.ts for multi-role

```typescript
projects: [
  { name: 'setup', testMatch: /auth\.setup\.ts/ },

  {
    name: 'user-tests',
    use: { storageState: 'playwright/.auth/user.json' },
    dependencies: ['setup'],
    testMatch: /specs\/user\/.*.spec.ts/,
  },

  {
    name: 'admin-tests',
    use: { storageState: 'playwright/.auth/admin.json' },
    dependencies: ['setup'],
    testMatch: /specs\/admin\/.*.spec.ts/,
  },
],
```

### Multi-role fixtures

```typescript
// tests/fixtures/index.ts — multi-role version
import { test as base, expect } from '@playwright/test';
import { DashboardPage } from '../pages/DashboardPage';
import { AdminPage } from '../pages/AdminPage';

type Fixtures = {
  dashboardPage: DashboardPage;
  adminPage: AdminPage;
};

export const test = base.extend<Fixtures>({
  dashboardPage: async ({ page }, use) => await use(new DashboardPage(page)),
  adminPage:     async ({ page }, use) => await use(new AdminPage(page)),
});

export { expect } from '@playwright/test';
```

---

## 4. Test Data Factories

```typescript
// tests/utils/test-data.ts
// Install faker: npm i -D @faker-js/faker

import { faker } from '@faker-js/faker';

export type UserData = {
  name: string;
  email: string;
  password: string;
};

export type ProductData = {
  name: string;
  price: number;
  sku: string;
};

export const createUser = (overrides: Partial<UserData> = {}): UserData => ({
  name:     faker.person.fullName(),
  email:    faker.internet.email(),
  password: faker.internet.password({ length: 12 }),
  ...overrides,
});

export const createProduct = (overrides: Partial<ProductData> = {}): ProductData => ({
  name:  faker.commerce.productName(),
  price: parseFloat(faker.commerce.price({ min: 10, max: 500 })),
  sku:   faker.string.alphanumeric(8).toUpperCase(),
  ...overrides,
});

// Use in tests:
// const user = createUser({ email: 'fixed@email.com' });
// const product = createProduct();
```

---

## 5. API Helper Fixture

Combine UI + API in a single fixture for fast test setup/teardown:

```typescript
// tests/fixtures/api-fixture.ts
import { test as base, APIRequestContext } from '@playwright/test';

type ApiFixtures = {
  apiContext: APIRequestContext;
  createUserViaApi: (data: { name: string; email: string }) => Promise<{ id: string }>;
  deleteUserViaApi: (id: string) => Promise<void>;
};

export const test = base.extend<ApiFixtures>({
  apiContext: async ({ playwright }, use) => {
    const context = await playwright.request.newContext({
      baseURL: process.env.BASE_URL,
      extraHTTPHeaders: {
        Authorization: `Bearer ${process.env.API_TOKEN}`,
        'Content-Type': 'application/json',
      },
    });
    await use(context);
    await context.dispose();
  },

  createUserViaApi: async ({ apiContext }, use) => {
    const createdIds: string[] = [];

    await use(async (data) => {
      const response = await apiContext.post('/api/users', { data });
      const user = await response.json();
      createdIds.push(user.id);
      return user;
    });

    // Auto-cleanup after each test
    for (const id of createdIds) {
      await apiContext.delete(`/api/users/${id}`).catch(() => {});
    }
  },

  deleteUserViaApi: async ({ apiContext }, use) => {
    await use(async (id: string) => {
      await apiContext.delete(`/api/users/${id}`);
    });
  },
});

export { expect } from '@playwright/test';
```

Usage in spec:
```typescript
import { test, expect } from '../fixtures/api-fixture';

test('admin can view newly created user', async ({ page, createUserViaApi }) => {
  // Create user via API (fast) instead of going through UI
  const user = await createUserViaApi({ name: 'Test User', email: 'test@example.com' });

  await page.goto('/admin/users');
  await expect(page.getByText(user.email)).toBeVisible();
  // user is auto-deleted after test via fixture cleanup
});
```

---

## 6. Advanced Page Object Examples

### Form Page with validation

```typescript
// tests/pages/RegisterPage.ts
import { Page, Locator } from '@playwright/test';
import { BasePage } from './BasePage';

export class RegisterPage extends BasePage {
  readonly nameInput: Locator;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly confirmPasswordInput: Locator;
  readonly submitButton: Locator;
  readonly nameError: Locator;
  readonly emailError: Locator;
  readonly passwordError: Locator;

  constructor(page: Page) {
    super(page);
    this.nameInput            = page.getByLabel('Full name');
    this.emailInput           = page.getByLabel('Email address');
    this.passwordInput        = page.getByLabel('Password', { exact: true });
    this.confirmPasswordInput = page.getByLabel('Confirm password');
    this.submitButton         = page.getByRole('button', { name: 'Create account' });
    this.nameError            = page.getByTestId('name-error');
    this.emailError           = page.getByTestId('email-error');
    this.passwordError        = page.getByTestId('password-error');
  }

  async goto() {
    await this.page.goto('/register');
  }

  async fillForm(data: {
    name: string;
    email: string;
    password: string;
    confirmPassword?: string;
  }) {
    await this.nameInput.fill(data.name);
    await this.emailInput.fill(data.email);
    await this.passwordInput.fill(data.password);
    await this.confirmPasswordInput.fill(data.confirmPassword ?? data.password);
  }

  async submit() {
    await this.submitButton.click();
  }

  async register(data: Parameters<typeof this.fillForm>[0]) {
    await this.fillForm(data);
    await this.submit();
  }
}
```

### Dashboard with dynamic content

```typescript
// tests/pages/DashboardPage.ts
import { Page, Locator } from '@playwright/test';
import { BasePage } from './BasePage';

export class DashboardPage extends BasePage {
  readonly welcomeHeading: Locator;
  readonly statsCards: Locator;
  readonly recentActivity: Locator;
  readonly createButton: Locator;

  constructor(page: Page) {
    super(page);
    this.welcomeHeading  = page.getByRole('heading', { name: /welcome/i });
    this.statsCards      = page.getByTestId('stats-card');
    this.recentActivity  = page.getByTestId('activity-feed');
    this.createButton    = page.getByRole('button', { name: 'Create new' });
  }

  async goto() {
    await this.page.goto('/dashboard');
  }

  async getStatValue(statName: string): Promise<string> {
    const card = this.statsCards.filter({ hasText: statName });
    return (await card.getByTestId('stat-value').textContent()) ?? '';
  }

  async isLoaded(): Promise<boolean> {
    await this.welcomeHeading.waitFor({ state: 'visible', timeout: 5000 });
    return true;
  }
}
```

---

## 7. package.json Scripts

```json
{
  "scripts": {
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "test:headed": "playwright test --headed",
    "test:debug": "playwright test --debug",
    "test:chrome": "playwright test --project=chromium",
    "test:firefox": "playwright test --project=firefox",
    "test:smoke": "playwright test --grep @smoke",
    "test:ci": "playwright test --reporter=github,html,json",
    "test:report": "playwright show-report",
    "codegen": "playwright codegen",
    "install:browsers": "playwright install --with-deps"
  },
  "devDependencies": {
    "@playwright/test": "^1.49.0",
    "@faker-js/faker": "^9.0.0",
    "dotenv": "^16.0.0",
    "typescript": "^5.0.0"
  }
}
```

### Test tagging (use `@tag` in test names)

```typescript
test('login works @smoke @auth', async ({ loginPage }) => { ... });
test('checkout flow @smoke @checkout', async ({ ... }) => { ... });
test('admin can export data @admin', async ({ ... }) => { ... });
```

Run tagged tests:
```bash
npx playwright test --grep "@smoke"
npx playwright test --grep-invert "@admin"   # skip admin tests
```
