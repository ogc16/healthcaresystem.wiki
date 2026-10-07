

This document describes the structure of CarePulse, request flows, trust
boundaries, and architectural decisions.

## Contents

- #system-overview
- #architectural-principles
- #directory-layout
- #request-flow-patient-action
- #request-flow-admin-sign-in
- #data-access-layer
- #server-actions
- #sessions
- #error-reporting
- #testing-strategy

---

## System Overview

CarePulse is a single Next.js application using the App Router architecture.

The application follows a thin-client design:

- Authentication is server-side.
- Authorization is server-side.
- Server Actions are the only write path.
- Appwrite provides authentication, database, storage, and messaging services.
- Browser code never receives administrative credentials.

### Component Diagram

```text
┌─────────────────┐
│    Browser      │
│                 │
│ Session Cookie  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    proxy.ts     │
│ Route Protection│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ App Router      │
│ Server Pages    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Server Actions  │
│ Business Logic  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Auth Guards     │
│ Ownership Rules │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Appwrite Client │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Appwrite     │
│ DB/Auth/Storage │
└─────────────────┘
```

### Trust Boundary

```text
Browser
──────────────────────────────── Trust Boundary
Server Actions
Auth Guards
Appwrite Clients
Appwrite
```

Everything above the boundary is assumed to be attacker-controlled.

---

## Architectural Principles

### 1. Identity Comes From the Session

User identity is derived from the signed session.

It is never accepted from:

- Form data
- Query strings
- Request payloads
- Client-side state

### 2. Validation Is Not Authorization

Input validation verifies that data is well-formed.

Authorization verifies that the caller may perform the requested action.

Both checks are required.

### 3. Server Actions Are the Write Boundary

All mutations pass through server actions.

There are no client-side database writes.

### 4. Fail Explicitly

Configuration failures are reported explicitly rather than silently producing
empty results.

---

## Directory Layout

```text
src/
├── app/              App Router pages and layouts
├── components/       React components
├── constants/        Shared constants
├── types/            Global types
├── proxy.ts          Route protection
│
└── lib/
    ├── actions/      Server Actions
    ├── auth/         Sessions, guards, throttling
    ├── uploads.ts    Upload validation
    ├── appointment-slots.ts
    └── appwrite.config.ts

public/
docs/
```

Path aliases:

```text
@/* → src/*
```

---

## Request Flow: Patient Action

Example: Patient books an appointment.

### Sequence Diagram

```text
Patient
  │
  │ Submit Form
  ▼
Server Action
  │
  ├─ Validate Input (Zod)
  │
  ├─ Verify Session
  │
  ├─ Check Ownership
  │
  ├─ Call Appwrite
  │
  └─ Revalidate Route
  ▼
Response
```

### Flow

```text
1. proxy.ts verifies session signature and expiry
2. Server Action receives the request
3. Zod validates input
4. Identity is derived from the session
5. Authorization checks ownership
6. Appwrite performs the operation
7. revalidatePath() refreshes affected views
```

### Security Properties

- User identity is never accepted from the request payload.
- Authorization relies on stored ownership data.
- Database writes occur only after validation and authorization.

---

## Request Flow: Admin Sign-In

Administrative authentication uses a shared passkey.

### Sequence Diagram

```text
Administrator
       │
       ▼
authenticateAdmin()
       │
       ├─ Rate Limit Check
       │
       ├─ Constant-Time Comparison
       │
       ├─ Create Signed Session
       │
       ▼
 Redirect to /admin
```

### Process

```text
1. Read ADMIN_PASSKEY
2. Apply rate limits
3. Compare passkeys
4. Issue signed cookie
5. Redirect to /admin
```

Rate limiting executes before passkey validation to avoid timing-based
information leakage.

See [Security Model](Security-Model.md).

---

## Data Access Layer

Appwrite clients are constructed lazily and only when required.

```ts
client.setProject(requireEnv("PROJECT_ID", PROJECT_ID));
```

### Benefits

#### Build Independence

The application can build without Appwrite credentials because clients are not
constructed during compilation.

This enables CI validation without production secrets.

#### Explicit Errors

Missing configuration generates descriptive errors such as:

```text
Missing required environment variable PROJECT_ID
```

rather than SDK initialization failures.

### Client Types

| Client | API Key | Purpose |
| --- | --- | --- |
| Admin Client | Yes | Database, storage, messaging |
| Account Client | No | User authentication |

### Security Note

Do not replace:

```ts
account.createEmailPasswordSession(...)
```

with:

```ts
users.createSession(...)
```

The former validates credentials.

The latter creates sessions directly through administrative privileges.

---

## Server Actions

Every exported `"use server"` function is a network-accessible endpoint.

Treat exported actions as part of the application's public attack surface.

### Guidelines

- Export only actions intended to be called externally.
- Keep helper functions module-private.
- Validate all inputs.
- Perform authorization checks within the action boundary.

### Current Pattern

```text
Input
   ↓
Validation
   ↓
Authentication
   ↓
Authorization
   ↓
Business Logic
   ↓
Persistence
```

---

## Sessions

Session handling is implemented in:

```text
src/lib/auth/session.ts
```

The implementation is shared by:

- Proxy middleware
- Server Components
- Server Actions

### Token Structure

```text
role.payload.signature
```

### Signing

```text
HMAC-SHA256
```

using:

```text
SESSION_SECRET
```

The signature covers:

- Role
- Claims
- Expiry

A patient session cannot be transformed into an administrative session because
the role is included in the signed data.

---

## Error Reporting

Application data fetches return explicit status values rather than implicit
fallbacks.

Example:

```ts
type RecentAppointments =
  | { status: "ok"; data: AppointmentSummary }
  | { status: "unconfigured"; missing: string[] }
  | { status: "unreachable" };
```

### Rationale

The application distinguishes between:

- Empty data
- Configuration failures
- Service outages

This avoids presenting incorrect operational information to administrators.

---

## Testing Strategy

Unit tests are colocated with implementation files.

```text
*.test.ts
```

### Focus Areas

- Session signing
- Session verification
- Role separation
- Upload validation
- Open redirect protection
- Appointment conflict detection
- Rate limiting
- Configuration reporting

### Design Goal

Tests are isolated from:

- External networks
- Appwrite services
- Remote dependencies

This keeps the suite fast, deterministic, and suitable for CI execution.

See [Testing and CI](Testing-and-CI.md).