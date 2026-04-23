# Playwright CI & Reporting Reference

Complete GitHub Actions workflows, Slack notifications, and HTML report setups.

## Table of Contents
1. [Basic GitHub Actions Workflow](#1-basic-github-actions-workflow)
2. [Full CI with HTML Report + Slack](#2-full-ci-with-html-report--slack)
3. [Sharded Parallel Runs](#3-sharded-parallel-runs)
4. [Slack Notification Options](#4-slack-notification-options)
5. [GitHub Pages Report Hosting](#5-github-pages-report-hosting)
6. [Environment Secrets Setup](#6-environment-secrets-setup)

---

## 1. Basic GitHub Actions Workflow

```yaml
# .github/workflows/playwright.yml
name: Playwright Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:   # manual trigger from GitHub UI

jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Run Playwright tests
        run: npx playwright test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          TEST_USER_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
          TEST_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
          CI: true

      - name: Upload HTML report
        uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}    # upload even on failure
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

---

## 2. Full CI with HTML Report + Slack

```yaml
# .github/workflows/playwright.yml
name: Playwright Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 8 * * 1-5'       # weekdays at 8am UTC
  workflow_dispatch:

jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium firefox

      - name: Run Playwright tests
        id: run-tests
        run: npx playwright test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          TEST_USER_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
          TEST_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
          TEST_ADMIN_EMAIL: ${{ secrets.TEST_ADMIN_EMAIL }}
          TEST_ADMIN_PASSWORD: ${{ secrets.TEST_ADMIN_PASSWORD }}
          API_TOKEN: ${{ secrets.API_TOKEN }}
          CI: true

      - name: Upload HTML report
        uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report-${{ github.run_id }}
          path: playwright-report/
          retention-days: 30

      - name: Upload test results (JSON)
        uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: test-results-${{ github.run_id }}
          path: test-results/
          retention-days: 7

      - name: Send Slack notification
        if: ${{ !cancelled() }}
        uses: slackapi/slack-github-action@v1.27.0
        with:
          payload: |
            {
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "${{ steps.run-tests.outcome == 'success' && ':white_check_mark:' || ':x:' }} *Playwright Tests — ${{ steps.run-tests.outcome == 'success' && 'PASSED' || 'FAILED' }}*\n*Branch:* `${{ github.ref_name }}`\n*Triggered by:* ${{ github.actor }}"
                  }
                },
                {
                  "type": "actions",
                  "elements": [
                    {
                      "type": "button",
                      "text": { "type": "plain_text", "text": "View Run" },
                      "url": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
                    }
                  ]
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
```

---

## 3. Sharded Parallel Runs

For large test suites — split across multiple workers, merge reports:

```yaml
# .github/workflows/playwright-sharded.yml
name: Playwright Tests (Sharded)

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  test:
    timeout-minutes: 30
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        shard: [1, 2, 3, 4]    # 4 parallel shards

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - run: npm ci

      - run: npx playwright install --with-deps chromium

      - name: Run shard ${{ matrix.shard }}/4
        run: npx playwright test --shard=${{ matrix.shard }}/4 --reporter=blob
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          TEST_USER_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
          TEST_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
          CI: true

      - name: Upload blob report
        uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: blob-report-${{ matrix.shard }}
          path: blob-report/
          retention-days: 1

  merge-reports:
    needs: test
    if: ${{ !cancelled() }}
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci

      - name: Download all blob reports
        uses: actions/download-artifact@v4
        with:
          path: all-blob-reports/
          pattern: blob-report-*

      - name: Merge reports
        run: npx playwright merge-reports --reporter html ./all-blob-reports

      - name: Upload merged HTML report
        uses: actions/upload-artifact@v4
        with:
          name: playwright-merged-report
          path: playwright-report/
          retention-days: 30

      - name: Send Slack notification
        uses: slackapi/slack-github-action@v1.27.0
        with:
          payload: |
            {
              "text": "Playwright sharded tests complete. <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View results>"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
```

---

## 4. Slack Notification Options

### Option A: Incoming Webhook (simple, recommended)

Setup:
1. Go to `api.slack.com/apps` → Create app → Incoming Webhooks
2. Enable incoming webhooks → Add to channel
3. Copy webhook URL → add as GitHub secret `SLACK_WEBHOOK_URL`

In workflow (uses `slackapi/slack-github-action`):
```yaml
- name: Slack Notify
  uses: slackapi/slack-github-action@v1.27.0
  with:
    payload: |
      {
        "text": ":white_check_mark: Tests passed on `${{ github.ref_name }}`"
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
    SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
```

### Option B: playwright-slack-report npm package

Install: `npm i -D playwright-slack-report`

In `playwright.config.ts`:
```typescript
reporter: process.env.CI
  ? [
      ['html'],
      ['json', { outputFile: 'test-results/results.json' }],
      [
        './node_modules/playwright-slack-report/dist/src/SlackReporter.js',
        {
          channels: ['#test-results'],
          sendResults: 'on-failure',   // 'always' | 'on-failure' | 'off'
        },
      ],
    ]
  : [['html', { open: 'on-failure' }]],
```

Set env in CI:
```yaml
env:
  SLACK_BOT_USER_OAUTH_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

### Option C: Custom Slack message with test counts (pure GitHub Actions)

```yaml
- name: Parse test results
  id: parse
  if: always()
  run: |
    if [ -f test-results/results.json ]; then
      PASSED=$(node -e "const r=require('./test-results/results.json'); console.log(r.suites.reduce((a,s)=>a+s.specs.filter(sp=>sp.tests.every(t=>t.results.some(r=>r.status==='passed'))).length,0))")
      FAILED=$(node -e "const r=require('./test-results/results.json'); console.log(r.suites.reduce((a,s)=>a+s.specs.filter(sp=>sp.tests.some(t=>t.results.some(r=>r.status==='failed'))).length,0))")
      echo "passed=$PASSED" >> $GITHUB_OUTPUT
      echo "failed=$FAILED" >> $GITHUB_OUTPUT
    fi

- name: Notify Slack
  if: always()
  uses: slackapi/slack-github-action@v1.27.0
  with:
    payload: |
      {
        "blocks": [
          {
            "type": "section",
            "text": {
              "type": "mrkdwn",
              "text": "${{ steps.parse.outputs.failed == '0' && ':white_check_mark: All tests passed' || format(':x: {0} test(s) failed', steps.parse.outputs.failed) }}\n✅ Passed: *${{ steps.parse.outputs.passed }}* | ❌ Failed: *${{ steps.parse.outputs.failed }}*\nBranch: `${{ github.ref_name }}` | Actor: ${{ github.actor }}"
            }
          },
          {
            "type": "actions",
            "elements": [{
              "type": "button",
              "text": { "type": "plain_text", "text": "View Report" },
              "url": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
            }]
          }
        ]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
    SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
```

---

## 5. GitHub Pages Report Hosting

Host the HTML report on GitHub Pages so anyone can view it without downloading:

### First-time setup

```bash
# Create orphan gh-pages branch
git checkout --orphan gh-pages
git rm -rf .
git commit --allow-empty -m "init gh-pages"
git push origin gh-pages
```

Enable in GitHub: Settings → Pages → Source: `gh-pages` branch, `/(root)` folder.

### Workflow with GitHub Pages deployment

```yaml
- name: Deploy report to GitHub Pages
  if: always()
  uses: peaceiris/actions-gh-pages@v4
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    publish_dir: ./playwright-report
    destination_dir: ${{ github.run_id }}

- name: Post report URL to PR
  if: github.event_name == 'pull_request' && always()
  uses: actions/github-script@v7
  with:
    script: |
      const url = `https://${{ github.repository_owner }}.github.io/${{ github.event.repository.name }}/${{ github.run_id }}/index.html`;
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: `## Playwright Test Report\n[View HTML Report](${url})`
      });
```

---

## 6. Environment Secrets Setup

### Required GitHub secrets

Go to: Repository → Settings → Secrets and variables → Actions → New repository secret

| Secret Name | Description |
|---|---|
| `BASE_URL` | App URL for testing (e.g. `https://staging.myapp.com`) |
| `TEST_USER_EMAIL` | Test user email |
| `TEST_USER_PASSWORD` | Test user password |
| `TEST_ADMIN_EMAIL` | Admin user email (if multi-role) |
| `TEST_ADMIN_PASSWORD` | Admin user password |
| `API_TOKEN` | API token for API tests |
| `SLACK_WEBHOOK_URL` | Slack incoming webhook URL |
| `SLACK_BOT_TOKEN` | Slack bot OAuth token (if using playwright-slack-report) |

### Using secrets in workflow

```yaml
env:
  BASE_URL: ${{ secrets.BASE_URL }}
  TEST_USER_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
  TEST_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
  CI: true
```

### Multi-environment with GitHub Environments

For staging vs production test runs, use GitHub Environments:
1. Go to Settings → Environments → New environment → `staging`
2. Add environment-specific secrets to the `staging` environment
3. In workflow:

```yaml
jobs:
  test:
    environment: staging    # ← pulls from staging environment secrets
    runs-on: ubuntu-latest
    steps:
      - run: npx playwright test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}    # comes from staging env
```

### .env.example (commit to repo)

```bash
# App
BASE_URL=http://localhost:3000

# Test credentials
TEST_USER_EMAIL=testuser@example.com
TEST_USER_PASSWORD=changeme
TEST_ADMIN_EMAIL=admin@example.com
TEST_ADMIN_PASSWORD=changeme

# API
API_TOKEN=your_token_here

# Slack (CI only - set as GitHub secret, not in .env)
# SLACK_WEBHOOK_URL=https://hooks.slack.com/...
```
