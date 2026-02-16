# Testing

## Overview

This page describes how to run tests before submitting code changes. All tests must pass locally before creating a pull request. CI will also run these checks automatically on every PR.

## Backend Tests
```bash
cd cs4135_backend
./mvnw test
```

This runs all unit and integration tests via JUnit 5. Test results are printed to the console and also available in `target/surefire-reports/`.

## Frontend Tests

### Linting
```bash
cd cs4135_frontend
npm run lint
```

### E2E Tests (Playwright)
```bash
cd cs4135_frontend
npx playwright install   # first time only
npx playwright test
```

Test results are output to the console. To view the HTML report:
```bash
npx playwright show-report
```

## API Tests (Bruno)

API test collections are stored in the repository. To run them:
```bash
npx @usebruno/cli run --env dev
```

Or open the Bruno GUI app and import the collection to run tests interactively.

## Before Submitting a PR

Ensure the following pass before creating a pull request:

| Check | Command |
|-------|---------|
| Backend tests | `./mvnw test` |
| Backend formatting | `./mvnw spotless:check` |
| Frontend lint | `npm run lint` |
| Frontend E2E | `npx playwright test` |

CI runs all of the above automatically on each pull request. PRs with failing checks cannot be merged.