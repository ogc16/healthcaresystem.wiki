# Getting Started

This guide walks through setting up CarePulse for local development, connecting
it to Appwrite, and verifying that your environment is correctly configured.

If you only need to get the application running, follow:

1. Install prerequisites
2. Clone the repository
3. Configure `.env.local`
4. Start the development server
5. Verify the installation

---

## Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Node.js | 22 or newer | Node 20 is end-of-life. Current project dependencies require modern Node.js releases. |
| npm | 10 or newer | Included with Node.js |
| Appwrite | Cloud or self-hosted | Required for authentication, database, and file storage |

Before continuing, verify your installation:

```bash
node --version
npm --version
```

---

## Clone and Install

Clone the repository and install dependencies:

```bash
git clone https://github.com/ogc16/healthcaresystem.git

cd healthcaresystem

npm install
```

Create your local environment file:

```bash
cp .env.example .env.local
```

> `.env.local` is ignored by Git and must never be committed with real
> credentials.

---

## Configure Environment Variables

The complete reference is documented in:

```text
docs/environment.md
```

Minimum required configuration:

```bash
NEXT_PUBLIC_ENDPOINT=https://cloud.appwrite.io/v1

PROJECT_ID=<your-project-id>
API_KEY=<your-api-key>
DATABASE_ID=<your-database-id>

PATIENT_COLLECTION_ID=<patient-collection-id>
DOCTOR_COLLECTION_ID=<doctor-collection-id>
APPOINTMENT_COLLECTION_ID=<appointment-collection-id>

NEXT_PUBLIC_BUCKET_ID=<storage-bucket-id>

ADMIN_PASSKEY=<random-secret>
SESSION_SECRET=<random-secret>
```

### Important

- Never commit production secrets.
- Use different credentials for development and production.
- Store deployment secrets in your hosting provider's secret management system.

---

## Generate a Session Secret

`SESSION_SECRET` signs both patient and administrative sessions.

Rotating this value invalidates every active session.

Generate a secure value:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

Store the generated value in:

```bash
SESSION_SECRET=<generated-value>
```

---

## Generate an Admin Passkey

The admin dashboard currently uses a shared administrative passkey.

Generate a random value:

```bash
node -e "console.log(require('crypto').randomBytes(24).toString('base64url'))"
```

Store it as:

```bash
ADMIN_PASSKEY=<generated-value>
```

### Security Notes

- Use a long, random value.
- Do not use common passwords or PIN-style codes.
- Rotate the passkey if it is exposed.
- The passkey is validated server-side and is never sent to the client.

See [Security Model](Security-Model.md) for details.

---

## Start the Development Server

```bash
npm run dev
```

Application URLs:

| Area | URL |
| --- | --- |
| Patient Portal | http://localhost:3000 |
| Admin Login | http://localhost:3000/admin/login |

---

## Configure Appwrite

Two Appwrite settings are required outside the codebase.

### 1. Appointment Collection Indexes

Appointment booking relies on indexed queries.

If these indexes are missing, booking requests fail at runtime because Appwrite
rejects unindexed range queries.

| Attribute | Index Type | Purpose |
| --- | --- | --- |
| `primaryPhysician` | `key` | Doctor lookup |
| `schedule` | `key` | Appointment overlap detection |
| `status` | `key` | Excluding cancelled appointments |

---

### 2. Authentication Configuration

Verify the following settings in the Appwrite console.

| Setting | Required | Reason |
| --- | --- | --- |
| Email/Password Authentication | Yes | Required by the login flow |
| User Self-Registration | Optional | Allows direct account creation through Appwrite APIs |
| Storage Bucket Permissions | Review Carefully | Controls access to uploaded files and documents |

Misconfigured authentication settings are among the most common causes of login
failures.

---

## Verify the Installation

Run the standard verification commands:

```bash
npm run typecheck

npm test

npm run build
```

All commands should complete successfully.

### Why This Works Without Credentials

Type checking, tests, and production builds do not require a live Appwrite
connection because Appwrite clients are initialized only when needed.

This allows CI to validate the application without access to production
credentials.

---

## Verify Appwrite Connectivity

To confirm the application can reach Appwrite:

1. Start the development server.
2. Sign in as a patient.
3. Open `/admin`.

Expected behavior:

- Correct configuration displays appointment statistics and dashboard content.
- Missing configuration displays an **"Appwrite is not configured"** diagnostic
  panel identifying the missing environment variables.

This is intentional behavior and not a system crash.

See [Troubleshooting](Troubleshooting.md) for additional diagnostics.

---

## Before Your First Deployment

Review the following checklist before deploying.

### Required

- [ ] Configure `SESSION_SECRET`
- [ ] Configure `ADMIN_PASSKEY`
- [ ] Configure Appwrite environment variables
- [ ] Verify Appwrite indexes
- [ ] Run typecheck, tests, and production build

### Strongly Recommended

- [ ] Review [Security Model](Security-Model.md)
- [ ] Review [Roadmap and Open Gaps](Roadmap.md)
- [ ] Configure error monitoring
- [ ] Verify storage bucket permissions

### Sentry Configuration

Sentry monitoring is disabled unless configured.

To enable reporting:

```bash
SENTRY_DSN=<server-dsn>

NEXT_PUBLIC_SENTRY_DSN=<browser-dsn>
```

To disable reporting entirely, leave both values unset.

---

## Known Limitations

Before handling any sensitive information, review:

- [Security Model](Security-Model.md)
- [Roadmap and Open Gaps](Roadmap.md)

**CarePulse is not currently HIPAA compliant and must not be used to process
real patient data until the documented security and compliance gaps are
addressed.**
