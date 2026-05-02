# Workspace File and Folder Overview

This repository is a Playwright test project for the `Saucedemo` workspace.

## Root folder

- `.github/`
  - Contains GitHub Actions CI/CD configuration.
  - `workflows/playwright.yml` defines an automated job to install dependencies, install Playwright browsers, run tests, and upload the test report.

- `.gitignore`
  - Lists files and folders that should not be committed to Git.
  - Usually excludes `node_modules`, Playwright test results, editor files, and other local artifacts.

- `package.json`
  - Defines the Node.js project metadata, dependencies, and scripts.
  - This project uses `@playwright/test` and `@types/node` as development dependencies.

- `package-lock.json`
  - Records the exact installed dependency versions for reproducible installs.
  - It is generated automatically by npm.

- `playwright.config.js`
  - Main Playwright test configuration file.
  - Specifies where tests are located, browser projects (Chromium, Firefox, WebKit), reporters, retry behavior, and shared test options.

- `tests/`
  - Folder where Playwright test files are stored.
  - `example.spec.js` contains sample tests that validate page title and navigation on `https://playwright.dev/`.

## Folder details

- `tests/`
  - `example.spec.js`
    - A test suite written with Playwright.
    - Contains two example tests:
      1. Verify the page title contains `Playwright`.
      2. Click the `Get started` link and verify the `Installation` heading is visible.

## How it fits together

- `package.json` and `package-lock.json` manage project dependencies.
- `playwright.config.js` tells Playwright how to run the tests.
- Tests are written in `tests/` and executed with `npx playwright test`.
- `.github/workflows/playwright.yml` enables automatic test execution on GitHub push or pull request.
- `.gitignore` keeps local and generated files out of version control.
