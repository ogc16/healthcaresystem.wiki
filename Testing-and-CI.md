
This document describes the project's automated quality gates, testing strategy,
and continuous integration workflow.

## Contents

- #continuous-integration
- #running-checks-locally
- #windows-eslint-caveat
- #test-suite
- #testing-guidelines
- #end-to-end-testing
- #adding-ci-checks

---

## Continuous Integration

The workflow defined in `.github/workflows/ci.yml` runs on:

- Pushes to `main`
- Pull requests targeting `main`

### Pipeline

```text
npm ci
    ↓
TypeScript
    ↓
ESLint
    ↓
Vitest
    ↓
Production Build
```

### Configuration

| Setting | Value |
| --- | --- |
| Runner | `ubuntu-latest` |
| Node.js | 22 |
| Timeout | 15 minutes |
| Permissions | `contents: read` |

Concurrent runs targeting the same ref are cancelled automatically to avoid
duplicating work.

### Current Status

- ✅ Type checking
- ✅ Linting
- ✅ Unit tests
- ✅ Production build

Current test count: **96 tests**.

---

## Running Checks Locally

Run the same validation steps used by CI:

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

Or run the complete pipeline:

```bash
npm run typecheck &&
npm run lint &&
npm test &&
npm run build
```

All checks pass without Appwrite credentials.

Appwrite clients are created lazily, allowing type checking, testing, and build
verification to run without external services or secrets.

---

## Windows ESLint Caveat

### Problem

`eslint .` does not always traverse the same files on Windows as it does on
Linux.

This can result in:

- Local lint checks passing
- CI lint checks failing

### Verification

Run ESLint using explicit paths:

```bash
npx eslint src/app src/components src/lib src/types src/proxy.ts
```

### Recommendation

Treat Linux CI as the authoritative result and use explicit paths when
investigating lint discrepancies locally.

---

## Test Suite

Tests are co-located with the code they cover.

| File | Scope |
| --- | --- |
| `session.test.ts` | Session signing, expiry, role separation |
| `return-path.test.ts` | Open redirect prevention |
| `uploads.test.ts` | Upload validation and file signature checks |
| `appointment-slots.test.ts` | Scheduling conflict detection |
| `rate-limit.test.ts` | Rate limiting behaviour |
| `appwrite.config.test.ts` | Configuration validation and error reporting |

### Coverage Areas

The suite focuses on security and business-critical behaviour:

- Authentication
- Authorization
- Session integrity
- Upload validation
- Open redirect protection
- Appointment scheduling
- Rate limiting
- Configuration validation

---

## Testing Guidelines

### No External Dependencies

Tests should not depend on:

- Network access
- Appwrite services
- External APIs
- Real credentials

The entire suite should remain deterministic and execute in seconds.

### Time-Dependent Code

Inject time rather than waiting for it.

Preferred:

```ts
const clock = (start = 1_700_000_000_000) => {
  let current = start;

  return {
    now: () => current,
    advance: (ms: number) => {
      current += ms;
    },
  };
};
```

Avoid:

```ts
await new Promise(resolve => setTimeout(resolve, 1000));
```

### Isolate State

Tests should not share mutable state.

For rate-limit testing:

```ts
const limiter = createRateLimiter(...);
```

Create a new limiter instance per test.

### Environment Variables

Snapshot and restore environment variables when modifying `process.env`:

```ts
const snapshot = { ...process.env };

afterEach(() => {
  process.env = snapshot;
});
```

This prevents state leakage between tests.

---

## What Should Be Tested

Security and correctness take priority.

When modifying any of the following areas, tests should accompany the change:

- Authentication
- Authorization
- Session handling
- Upload validation
- Appointment scheduling
- Redirect handling
- Rate limiting
- Environment configuration

A change is not complete until a failing test demonstrates the behaviour it
introduces or protects.

---

## End-to-End Testing

There is currently no Playwright or end-to-end test suite.

This is a known limitation tracked in the
[Roadmap and Open Gaps](Roadmap.md).

The primary workflows require:

- Running application services
- Valid Appwrite credentials
- Accessible Appwrite infrastructure

As a result, E2E testing requires more infrastructure than the current unit
test suite.

---

## Adding CI Checks

New checks should be added to:

```text
.github/workflows/ci.yml
```

### Principles

#### Keep CI Credential-Free

CI should run successfully in:

- Forks
- Pull requests
- External contributions

Steps that require secrets should skip gracefully when credentials are absent.

#### Order Steps by Cost

Place checks in the following order:

```text
TypeScript
    ↓
Lint
    ↓
Test
    ↓
Build
```

Fast failures should occur before expensive operations.

### Before Adding a New Check

Ask:

1. Does it require external credentials?
2. Can it run in a fork?
3. Can it fail deterministically?
4. Is the signal worth the additional execution time?

Checks that fail quickly and consistently provide the greatest value.

---

## Troubleshooting CI Failures

### Reproduce Locally

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

### Lint Fails Only in CI

Run:

```bash
npx eslint src/app src/components src/lib src/types src/proxy.ts
```

### Build Fails but Tests Pass

Run:

```bash
npm run build
```