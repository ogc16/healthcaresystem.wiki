

> Read this document before deploying CarePulse. Read it in full before handling any patient data.

## Contents

- #security-posture
- #admin-authentication
- [Rate Limiting](#rate-limiting)
tication
- #authorization-and-ownership
- #upload-validation
- [Booking Integrity](#booking-integrityporting-a-vulnerability

---

## Security Posture

### Important

**CarePulse is not HIPAA compliant.**

HIPAA compliance requires organizational policies, operational controls,
contracts, and risk management processes beyond the scope of this application.

This document describes the security controls implemented in the application and
the controls that are currently absent.

### Control Status

| Control | Status |
| --- | --- |
| Server-side admin authentication | ✅ Implemented |
| Patient authentication | ✅ Implemented |
| Signed, role-scoped sessions | ✅ Implemented |
| Upload validation by file signature | ✅ Implemented |
| Open redirect protection | ✅ Implemented |
| Rate limiting | ✅ Implemented |
| Audit logging | ❌ Not implemented |
| Field-level encryption | ❌ Not implemented |
| Individual admin accounts | ❌ Not implemented |
| Immediate session revocation | ❌ Not implemented |

The missing controls identified above must be addressed before the system is
used to process real patient information.

---

## Admin Authentication

Administrative access is protected by a shared passkey that is verified
exclusively on the server.

```text
Passkey
    ↓
authenticateAdmin()
    ↓
Rate limit check
    ↓
Constant-time comparison
    ↓
Signed session cookie
    ↓
Redirect to /admin
```

### Session Cookie

Cookie name:

```text
hcs_admin_session
```

Format:

```text
admin.<payload>.<signature>
```

| Attribute | Value |
| --- | --- |
| `httpOnly` | `true` |
| `secure` | `true` in production |
| `sameSite` | `lax` |
| `path` | `/` |
| `maxAge` | 8 hours |

### Session Integrity

Administrative sessions are cryptographically signed.

The signature protects:

- Session expiry
- Session role
- Session payload

Modified cookies are rejected during verification.

### Administrative Secret

The administrative passkey must be stored only in:

```text
ADMIN_PASSKEY
```

Do not use:

```text
NEXT_PUBLIC_ADMIN_PASSKEY
```

Any variable prefixed with `NEXT_PUBLIC_` is embedded into the client bundle and
is visible to end users.

---

## Rate Limiting

CarePulse applies rate limiting to authentication and resource-intensive
operations.

### Current Limits

| Action | Per Subject | Global Ceiling | Window |
| --- | --- | --- | --- |
| Admin sign-in | 5 | 50 | 15 minutes |
| Account creation | 5 | 50 | 1 hour |
| Patient registration | 5 | 100 | 1 hour |
| Appointment booking | 10 | 200 | 1 hour |

### Design Principles

- Per-subject limits are evaluated before global limits.
- Successful admin sign-ins clear the per-subject counter.
- Rejected requests do not extend the lockout window.
- Registration is throttled before file uploads occur.
- Appointment booking is throttled against the acting identity.

### Limitation

Rate-limiting counters are stored in process memory.

As a result:

- Counters reset on application restart.
- Counters are not shared across replicas.
- Limits apply per application instance.

A distributed implementation backed by Redis or a similar datastore is planned.

---

## Patient Authentication

Patient credentials are authenticated by Appwrite.

The application does not store, validate, or compare passwords directly.

```text
Patient Sign Up
    ↓
Validation
    ↓
Appwrite User Creation
    ↓
Appwrite Session
    ↓
Signed Application Session
```

Patient session cookies contain:

```json
{
  "uid": "user-id",
  "sid": "session-id",
  "exp": "expiry"
}
```

### Identity Source

The Appwrite user identifier (`uid`) is the sole source of user identity.

User identifiers supplied by the client are not trusted for authorization
decisions.

---

## Authorization and Ownership

Authorization checks are enforced within the action layer.

### Rules

- Patients may act only on their own records.
- Administrators may act on behalf of patients.
- Ownership checks are performed against stored records.
- Request payloads are not trusted to establish ownership.

### Security Controls

| Area | Protection |
| --- | --- |
| SMS notifications | Recipients are derived from stored appointment ownership |
| User creation | Restricted to validated registration flows |
| Patient registration | Session identity overrides caller-supplied identifiers |
| Patient retrieval | Access restricted to the current session |

### Redirect Validation

Post-authentication redirects are restricted to approved local paths.

The application rejects:

```text
https://example.com
../admin
\admin
/patients/../admin
```

This prevents open redirect vulnerabilities.

---

## Upload Validation

Patient identification documents are validated before being stored.

### Allowed Types

- PDF
- JPEG
- PNG

### Validation Rules

| Validation | Requirement |
| --- | --- |
| Extension | Allowed file type |
| Size | 1 byte to 3 MB |
| Content | File signature must match extension |

### Enforcement

Validation is performed on the server.

Client-side validation exists only to improve user experience and is not relied
upon for security.

> Confirm Appwrite bucket permissions before storing uploaded documents.

---

## Booking Integrity

Appointment creation and scheduling updates perform server-side conflict checks.

### Rule

A physician cannot be assigned overlapping active appointments.

Cancelled appointments do not reserve scheduling capacity.

### Limitation

The current implementation is vulnerable to race conditions.

Concurrent requests may both pass validation before either appointment is
written.

The recommended long-term solution is a database constraint enforcing uniqueness
on:

```text
(primaryPhysician, schedule)
```

---

## Known Gaps

The following controls are not currently implemented.

### 1. Audit Logging

User actions are not recorded.

A complete audit trail is required before handling sensitive patient data.

### 2. Individual Administrative Accounts

Administrative access relies on a shared passkey.

Actions cannot be attributed to individual users.

### 3. Field-Level Encryption

Sensitive patient fields are not encrypted at the application level.

### 4. Immediate Session Revocation

Sessions remain valid until expiration.

Current expiration period:

```text
8 hours
```

### 5. Patient Sign-In Throttling

Patient sign-in relies solely on Appwrite controls.

No application-level throttling is currently applied.

### 6. Client-Supplied Time Zone

Time zones originate from the client and are used only for display and
notification formatting.

They must not be used for security-sensitive decisions.

See [Roadmap and Open Gaps](Roadmap.md) for remediation plans.

---

## Reporting a Vulnerability

Do not report security vulnerabilities through public GitHub issues.

Report vulnerabilities privately to the project maintainers and include:

- Affected version
- Reproduction steps
- Impact assessment
- Proof of concept, where appropriate

Responsible disclosure allows issues to be assessed and remediated before public
discussion.
