# CLAUDE.md — playwright-suite Skill

A Claude Skill that teaches Claude to produce **production-grade Playwright TypeScript test suites** — enforcing POM architecture, fixture-based dependency injection, proper selector strategy, and CI/reporting integration from the ground up.

---

## Repo Structure

```
playwright-suite-skill/
├── CLAUDE.md                              ← you are here
├── README.md                              ← GitHub docs + install instructions
├── playwright-suite.skill                 ← packaged skill (zip)
└── playwright-suite/
    ├── SKILL.md                           ← primary skill file (~400 lines)
    └── references/
        ├── architecture.md                ← full file templates (POM, fixtures, auth, factories)
        └── ci-reporting.md                ← GitHub Actions + Slack + HTML report setups
```

### File Roles

| File | Purpose | When Claude reads it |
|---|---|---|
| `SKILL.md` | Project structure, playwright.config.ts, selector strategy, BasePage/POM pattern, fixture setup, auth, assertions, env vars, generation checklist | Always — on every Playwright-related request |
| `references/architecture.md` | Full file templates: extended fixtures, component objects (NavBar, Modal, DataTable), multi-role auth, test data factories, API helper fixtures, advanced page objects, package.json scripts | When scaffolding a project or generating specific patterns |
| `references/ci-reporting.md` | Full GitHub Actions YAMLs (basic + full + sharded), Slack notification options (webhook / npm package / custom), GitHub Pages hosting, secrets setup | When setting up CI, reporting, or Slack notifications |

---

## What's Done / What Needs Work

### ✅ Completed

**SKILL.md covers:**
- Full recommended project folder structure
- `playwright.config.ts` — complete production config with multi-project, auth dependency, reporters, retries, timeouts
- Selector priority table (`getByRole` → `getByLabel` → `getByTestId` → never CSS)
- `BasePage` pattern
- Page Object Model — full `LoginPage` example, rules
- Fixture setup — `base.extend<>`, re-exporting `expect`, why specs import from fixtures only
- Authentication — `storageState` pattern, `auth.setup.ts`, `playwright/.auth/` gitignore
- API testing pattern — `request` fixture usage
- Assertion rules — web-first vs sync assertions, full allowed/forbidden list
- Environment variables — `.env.example`, `dotenv.config()` placement
- Generation checklist — 9 items to verify before outputting code

**references/architecture.md covers:**
- Complete extended fixtures file
- `NavBar`, `Modal`, `DataTable` component objects
- Multi-role auth setup (user + admin) with matching `playwright.config.ts` projects
- Multi-role fixtures
- Test data factory with `@faker-js/faker`
- API helper fixture with auto-cleanup pattern
- `RegisterPage` and `DashboardPage` full examples
- `package.json` scripts + test tagging with `@tag`

**references/ci-reporting.md covers:**
- Basic GitHub Actions workflow
- Full CI with HTML report + Slack (Block Kit message)
- Sharded parallel runs with blob report merging
- 3 Slack notification options (webhook action / npm package / custom with test counts)
- GitHub Pages report hosting with PR comment
- Full environment secrets table + `.env.example`

---

### 🔲 TODO — Missing Coverage

**SKILL.md additions:**
- [ ] `test.describe.configure({ mode: 'serial' })` — when to use serial vs parallel
- [ ] `test.skip()`, `test.fixme()`, `test.fail()` — how to handle known issues
- [ ] Visual regression testing — `expect(page).toHaveScreenshot()` pattern
- [ ] `page.route()` — mocking network requests (e.g. mock API for offline tests)
- [ ] Trace viewer — how to use `npx playwright show-trace trace.zip`

**references/architecture.md additions:**
- [ ] **Search/filter page** — pattern for pages with dynamic filtering (lots of await chains)
- [ ] **Infinite scroll / pagination** — how to handle paginated lists in tests
- [ ] **File upload test** — `page.setInputFiles()` pattern
- [ ] **Download test** — `page.waitForEvent('download')` pattern
- [ ] **iFrame handling** — `frameLocator()` pattern
- [ ] **Mobile device emulation** — fixture for device-specific tests
- [ ] **Accessibility tests** — `@axe-core/playwright` integration

**references/ci-reporting.md additions:**
- [ ] **Allure report** — `allure-playwright` reporter setup + GitHub Pages hosting
- [ ] **Test retry analysis** — how to identify flaky tests from CI runs
- [ ] **Matrix testing** — running against multiple environments (staging/prod) in same workflow
- [ ] **Docker-based CI** — using `mcr.microsoft.com/playwright` official image instead of `npx playwright install`
- [ ] **Caching browsers** — `actions/cache` pattern for Playwright browser binaries

**README.md:**
- [ ] Does not exist yet. Create with:
  - What this skill does (1 paragraph)
  - Problem it solves (Claude's bad defaults)
  - Install instructions (download `.skill` → Claude.ai Settings → Skills → Upload)
  - Repo structure overview
  - Tech stack covered (TypeScript, POM, fixtures, GitHub Actions, Slack)
  - Contributing guide
  - MIT license badge

---

## Node/File Format Guidelines

### When adding a new page object example to `references/architecture.md`

Follow this format:

````markdown
### PageName (brief description)

```typescript
// tests/pages/PageName.ts
import { Page, Locator } from '@playwright/test';
import { BasePage } from './BasePage';

export class PageName extends BasePage {
  readonly someLocator: Locator;

  constructor(page: Page) {
    super(page);
    this.someLocator = page.getByRole('button', { name: '...' });
  }

  async someAction() {
    await this.someLocator.click();
  }
}
```
````

Rules:
- Locators are always `readonly` class properties
- Always extend `BasePage`
- Method names are action-oriented verbs (`submit`, `search`, `addToCart`) — not element-oriented (`clickButton`, `fillField`)
- Never use CSS class selectors (`.btn-primary`) — use accessible selectors

### When adding CI workflow to `references/ci-reporting.md`

Follow this format:
````markdown
## N. Workflow Name

Brief description of what this variant handles.

```yaml
# .github/workflows/filename.yml
name: ...
```
````

Rules:
- Always use `actions/checkout@v4`, `actions/setup-node@v4` (not older versions)
- Always include `if: ${{ !cancelled() }}` on artifact uploads
- Always use `timeout-minutes: 60` on test jobs
- Secrets are referenced as `${{ secrets.SECRET_NAME }}` — never hardcoded
- Include `CI: true` in env for every test run step

---

## Key Facts to Know

- **Never `page.waitForTimeout()`** — this is the #1 anti-pattern. Replace with web-first assertions or `locator.waitFor()`
- **`await expect(locator).toBeVisible()`** — not `expect(await locator.isVisible()).toBe(true)`. The first auto-retries, the second evaluates once
- **Spec files import from `../fixtures`** — never directly from `@playwright/test`. This enforces single import point
- **`getByRole` is the gold standard selector** — it mirrors how assistive technology sees the page and is the most stable
- **`storageState` auth** — log in ONCE in `auth.setup.ts`, reuse the cookie/session JSON across all tests. Never log in per-test
- **`process.env.CI`** — automatically set to `'true'` by GitHub Actions. Use this to switch reporters and enable retries
- **`forbidOnly: !!process.env.CI`** — prevents accidentally committed `.only` from breaking the full suite in CI

---

## Repackaging

After any edits to files inside `playwright-suite/`, regenerate the `.skill` file:

```bash
# From repo root
zip -r playwright-suite.skill playwright-suite/
```

The `.skill` file is a zip of the `playwright-suite/` folder. Always regenerate after content changes.

---

## Testing the Skill

To manually verify a generated test scaffold works:

```bash
# Create a minimal test project
mkdir test-verify && cd test-verify
npm init -y
npm i -D @playwright/test typescript dotenv
npx playwright install chromium

# Paste generated files from Claude, then run:
npx playwright test

# Check report:
npx playwright show-report
```

A passing scaffold on a real URL (e.g. `https://playwright.dev`) with at least one test verifying a visible element confirms the output is valid.
