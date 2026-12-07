# SEP Checkout UI Automation

A Playwright and TypeScript test framework for the SEP checkout flow. The tests
cover selected checks on the application, payment-plan, and payment-review steps.
The framework uses page objects, shared test setup, and JSON test data.

## Prerequisites

- Node.js and npm (Node.js 22 was available in the reviewed environment).
- Google Chrome installed locally; the configured Playwright project uses the
  `chrome` channel.
- Access to a suitable SEP test environment and its credentials.

The previously used application URL is currently unavailable. The UI tests
cannot be verified until an accessible test environment is provided.

## Setup

Install the locked dependencies:

```powershell
npm ci
```

If you do not already have a `.env` file, copy the example and fill in the
values for your test environment:

```powershell
Copy-Item .env.example .env
```

| Variable | Purpose |
| --- | --- |
| `SEP_QA_URL` | Checkout page URL |
| `SEP_USERNAME` | HTTP Basic authentication username |
| `SEP_PASSWORD` | HTTP Basic authentication password |

Playwright loads `.env` when it reads its configuration. Existing shell
environment variables take precedence over values in the file. The `.env` file
is ignored by Git; do not commit it or share it. The URL must be a valid HTTP
or HTTPS URL without embedded credentials. Use HTTPS for remote environments:
HTTP Basic authentication does not encrypt credentials.

The card-entry helper also accepts `CARD_NUMBER`, `CARD_EXPIRATION_DATE`,
`CARD_SECURITY_CODE`, and `ZIP_CODE` as environment variables. These are not
required by the current tests. Use only approved test payment details in a
non-production environment; never commit credentials or real payment data.

Card-entry values can also be added to `.env` when needed.

## Running tests

```powershell
npm run tests
```

Run one spec or tests matching a title:

```powershell
npx playwright test start-refund-date.spec.ts
npx playwright test --grep "refund date"
```

The equivalent npm scripts accept arguments after `--`:

```powershell
npm run test:specific -- start-refund-date.spec.ts
npm run test:tag -- "@smoke"
```

Add a tag to a test title before selecting it by tag.

View the HTML report after a run:

```powershell
npm run report
```

The current configuration runs Google Chrome with one worker and one retry.
It is headed locally and headless when `CI` is set. Traces are recorded on the
first retry, and failure screenshots are included in test artifacts. Reports,
traces, and screenshots can contain sensitive information; handle them
accordingly.

## GitHub Actions

Pushes and pull requests install dependencies, type-check the project, and list
the tests without running them. To run the UI suite when a test environment is
available, configure the GitHub Actions repository secrets `SEP_QA_URL`,
`SEP_USERNAME`, and `SEP_PASSWORD`, then start **Framework CI** manually with
**Run UI tests** selected. The workflow uploads the HTML report for seven days;
restrict repository and artifact access because reports can contain test data.
This workflow checks and tests the framework; it does not deploy an application.

## Project structure

- `tests\` — specs grouped by checkout step.
- `pages\` — page objects containing locators and actions.
- `utilities\` — shared fixture, configuration, checkout helpers, and JSON data reader.
- `data\` — expected product data.
- `playwright.config.ts` — environment loading, browser, runner, and reporting settings.
- `tsconfig.json` — TypeScript settings.
- `.github\workflows\` — GitHub Actions checks and optional UI test run.

## Current limitations

The suite covers a small subset of the checkout flow, and several specs note
remaining scenarios. Update the fixed product dates in `data\qa_data.json` to
match the test environment before running date checks. The configured URL and credentials must
be supplied in `.env` locally or as GitHub Actions secrets; actual payment
submission should only be tested in an approved sandbox.
