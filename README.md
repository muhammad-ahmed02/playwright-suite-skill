# playwright-suite Skill for Claude

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A Claude Skill that teaches Claude to produce **production-grade Playwright TypeScript test suites** — enforcing Page Object Model architecture, fixture-based dependency injection, proper selector strategy, and CI/reporting integration from the ground up.

---

## The Problem This Solves

Out of the box, Claude generates Playwright tests with bad defaults:

- Raw `page.click()` calls scattered across spec files instead of Page Objects
- `page.waitForTimeout(3000)` everywhere instead of web-first assertions
- CSS class selectors (`.btn-primary`) instead of accessible role-based selectors
- One-off test setup instead of shared `storageState` authentication
- No fixture layer — everything crammed into `beforeEach` blocks
- No CI integration or reporting strategy

This skill corrects all of that. Once installed, Claude follows the Playwright team's own recommended patterns for every test it generates.

---

## What You Get

- **Page Object Model** — every page interaction in a typed class extending `BasePage`
- **Fixture-based DI** — `base.extend<>()` wiring pages, auth, and API helpers; specs import from one fixture file only
- **Correct selector strategy** — `getByRole` first, `getByLabel` second, `getByTestId` last resort, never CSS classes
- **`storageState` auth** — log in once in `auth.setup.ts`, reuse the session JSON across the entire suite
- **Web-first assertions** — `expect(locator).toBeVisible()` (auto-retrying), never `expect(await locator.isVisible()).toBe(true)`
- **GitHub Actions CI** — basic, full (HTML report + Slack), and sharded parallel workflow variants
- **Slack notifications** — Block Kit messages with pass/fail counts via webhook, npm package, or custom script
- **HTML report hosting** — GitHub Pages deployment with automatic PR comment linking to the report
- **Test data factories** — `@faker-js/faker`-powered factories with typed interfaces

---

## Install

1. Download `playwright-suite.skill` from this repo (latest release or directly from the file list)
2. Open [claude.ai](https://claude.ai) and go to **Settings → Skills**
3. Click **Upload Skill** and select the downloaded `.skill` file
4. The skill is now active — start a new conversation and ask Claude to scaffold a Playwright project

---

## Usage

Once installed, Claude will automatically apply the skill's patterns whenever you ask for Playwright help. Some example prompts:

```
Scaffold a Playwright TypeScript project for testing a login flow on https://example.com

Generate a Page Object for the checkout page with addItem, removeItem, and submitOrder methods

Set up a GitHub Actions workflow with sharded parallel runs and Slack notifications

Add multi-role auth fixtures for admin and regular user
```

---

## Repo Structure

```
playwright-suite-skill/
├── README.md                              ← you are here
├── CLAUDE.md                              ← skill development instructions
├── playwright-suite.skill                 ← packaged skill (upload this to Claude)
└── playwright-suite/
    ├── SKILL.md                           ← primary skill instructions (~400 lines)
    └── references/
        ├── architecture.md                ← full file templates (POM, fixtures, auth, factories)
        └── ci-reporting.md                ← GitHub Actions + Slack + HTML report setups
```

---

## Tech Stack Covered

| Area | Details |
|---|---|
| Language | TypeScript |
| Test framework | Playwright Test (`@playwright/test`) |
| Architecture | Page Object Model + Fixture DI |
| Auth | `storageState` (session reuse) |
| Test data | `@faker-js/faker` factories |
| CI | GitHub Actions (basic / full / sharded) |
| Reporting | HTML report, GitHub Pages, Slack Block Kit |
| Environment | `dotenv` + `.env.example` pattern |

---

## Repackaging After Edits

If you modify anything inside `playwright-suite/`, regenerate the `.skill` file before committing:

```bash
# From repo root
zip -r playwright-suite.skill playwright-suite/
```

---

## Contributing

1. Fork this repo
2. Edit files inside `playwright-suite/` (see `CLAUDE.md` for format guidelines)
3. Regenerate `playwright-suite.skill` with the zip command above
4. Open a PR describing what pattern or template you added

Please follow the existing format conventions in `SKILL.md` and `references/` — consistency matters because Claude reads these files literally.

---

## License

MIT — see [LICENSE](LICENSE) for details.
