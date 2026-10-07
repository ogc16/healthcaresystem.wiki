

Common CarePulse configuration, authentication, Appwrite, deployment, and build
issues.

## Quick Reference

| Symptom | Likely Cause | Jump To |
| --- | --- | --- |
| `Missing required environment variable PROJECT_ID` | Missing Appwrite configuration | missing-required-environment-variable |
| `SESSION_SECRET is not set` | Missing session secret | session_secret-is-not-set |
| Admin sign-in says "not configured" | Missing `ADMIN_PASSKEY` | admin-authentication-not-configured |
| `Too many attempts` | Rate limiter triggered | too-many-attempts |
| `Attribute is not indexed` | Missing Appwrite indexes | booking-fails-with-an-index-error |
| Upload rejected | Invalid type, signature, or size | upload-rejected |
| Existing user cannot sign in | Legacy passwordless account | legacy-accounts-cannot-sign-in |
| Sentry events appear in the wrong project | Incorrect or stale DSN | sentry-events-appear-in-the-wrong-project |
| Lint passes locally but fails in CI | ESLint path mismatch | lint-passes-locally-but-fails-in-ci |
| Hydration mismatch | Theme/render mismatch | hydration-mismatch |

## Quick Health Checks

Run these first:

```bash
node --version
npm --version

npm install
npm run typecheck
npm test
npm run build
```

Inspect your environment:

```bash
# Linux/macOS
cat .env.local

# Windows
type .env.local
```

If the build passes but the application fails at runtime, the cause is usually:

1. Missing environment variables
2. Missing Appwrite indexes
3. Incorrect Appwrite authentication settings
4. Deployment configuration
5. A stale build

---

## Missing Required Environment Variable

### Symptoms

```text
Missing required environment variable PROJECT_ID
```

or an **"Appwrite is not configured"** panel on `/admin`.

### Checks

```bash
cat .env.local
```

Required variables:

```text
NEXT_PUBLIC_ENDPOINT
PROJECT_ID
API_KEY
DATABASE_ID
PATIENT_COLLECTION_ID
DOCTOR_COLLECTION_ID
APPOINTMENT_COLLECTION_ID
```

### Fixes

| Cause | Fix |
| --- | --- |
| `.env.local` missing | `cp .env.example .env.local` |
| Variable missing or empty | Populate it |
| Edited `.env.local` while running | Restart Next.js |
| Missing deployment secret | Configure hosting environment |
| Changed `NEXT_PUBLIC_*` value | Rebuild and redeploy |

> `NEXT_PUBLIC_BUCKET_ID` is only required for uploads and is not checked by
> the admin dashboard.

---

## SESSION_SECRET Is Not Set

### Check

```bash
grep SESSION_SECRET .env.local
```

### Fix

Generate a secure secret:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

Add it to both local and production environments.

> Rotating this value invalidates all active sessions.

---

## Admin Authentication Not Configured

`ADMIN_PASSKEY` is missing.

### Check

```bash
grep ADMIN_PASSKEY .env.local
```

### Correct

```text
ADMIN_PASSKEY=<value>
```

### Wrong

```text
NEXT_PUBLIC_ADMIN_PASSKEY=<value>
```

The passkey must remain server-side.

---

## Too Many Attempts

### Symptoms

```text
Too many attempts. Try again in N minute(s).
```

### Limits

| Limit | Value |
| --- | --- |
| Per IP | 5 attempts |
| Window | 15 minutes |
| Global ceiling | 50 attempts |

### Fix

Wait until the reported lockout period expires.

---

## Booking Fails With an Index Error

### Symptoms

```text
Attribute is not indexed
```

```text
Index not found
```

### Check

Appwrite Console → Database → Appointments → Indexes

Required indexes:

| Attribute | Type |
| --- | --- |
| `primaryPhysician` | `key` |
| `schedule` | `key` |
| `status` | `key` |

See [Getting Started](Getting-Started.md#configure-appwrite).

---

## Upload Rejected

### Allowed Types

```text
.pdf
.jpg
.jpeg
.png
```

### Common Messages

| Message | Meaning |
| --- | --- |
| Unsupported file type | Invalid extension |
| File does not match its extension | Content and extension disagree |
| File too large | Exceeds upload limit |

### Check File Size

```bash
# Linux/macOS
ls -lh file.pdf

# Windows
dir file.pdf
```

### Size Limits

| Limit | Value |
| --- | --- |
| Application validation | 3 MB |
| Next.js body limit | 4 MB |
| Platform limit | 4.5 MB |

---

## Legacy Accounts Cannot Sign In

Accounts created before patient authentication may not have passwords.

### Options

1. Delete and re-register the account.
2. Set a password through Appwrite.
3. Implement a password recovery flow.

See `docs/security.md`.

---

## Sentry Events Appear in the Wrong Project

### Check

```bash
grep SENTRY .env.local
```

### Common Causes

| Symptom | Fix |
| --- | --- |
| Browser events go elsewhere | Rebuild after updating `NEXT_PUBLIC_SENTRY_DSN` |
| Server events go elsewhere | Update `SENTRY_DSN` |
| Events appear unexpectedly | Redeploy a version without a hardcoded DSN |

> Browser DSNs are embedded at build time. Changing runtime variables alone will
> not update an existing build.

---

## Lint Passes Locally but Fails in CI

Run the same command used by CI:

```bash
npx eslint src/app src/components src/lib src/types src/proxy.ts
```

On Windows, `eslint .` may skip files that CI evaluates explicitly.

See [Testing and CI](Testing-and-CI.md#a-trap-on-windows).

---

## Hydration Mismatch

### Symptoms

```text
Hydration failed
```

```text
Server HTML does not match client HTML
```

### Checks

```bash
grep -R "useTheme" src
grep -R "next-themes" src
```

### Cause

A theme provider has been reintroduced without matching server-side rendering.

CarePulse intentionally uses:

```tsx
style={{ colorScheme: "dark" }}
```

with no theme provider.

---

## Collecting Debug Information

Before opening an issue, collect:

```bash
node --version
npm --version
npm run typecheck
npm test
npm run build
```

Include:

- Full error message
- Stack trace
- Operating system
- Node.js version
- Deployment platform
- Local / CI / Production

Never include:

- API keys
- Session secrets
- Admin passkeys
- Appwrite credentials
