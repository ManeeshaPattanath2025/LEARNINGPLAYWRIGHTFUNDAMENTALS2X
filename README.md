# Learning Playwright Fundamentals 2X

A small Playwright Test project with example browser tests against the Playwright documentation website.

## Requirements

- Node.js 20 or later
- npm

## Setup

Install the project dependencies and the browsers used by the Playwright configuration:

```powershell
npm ci
npx playwright install
```

## Run the tests

Run the full test suite:

```powershell
npx playwright test
```

The configuration runs tests in Chromium, Firefox, and WebKit. To run a single browser project:

```powershell
npx playwright test --project=chromium
```

## View the HTML report

Playwright uses the HTML reporter. After a test run, open the report with:

```powershell
npx playwright show-report
```

Test files live in `tests/`, and the Playwright configuration is in `playwright.config.ts`.
