# CarePulse Wiki

Welcome to the CarePulse operational handbook.

This wiki explains how the application works, how to run it locally, how it is
structured, and what security, operational, and architectural limitations
currently exist.

It is written for developers joining the project, contributors reviewing
changes, and maintainers returning after time away. Where controls are
incomplete, assumptions exist, or known risks remain, this documentation states
that explicitly.

---

## Project Resources

| Resource | Link |
| --- | --- |
| Repository | https://github.com/ogc16/healthcaresystem |
| Issues | https://github.com/ogc16/healthcaresystem/issues |
| Wiki | https://github.com/ogc16/healthcaresystem/wiki |

---

## At a Glance

CarePulse is a patient registration and appointment scheduling system with an
administrative dashboard.

### Technology Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16.3, React 19, TypeScript |
| Backend | Appwrite (Authentication, Database, Storage, Messaging) |
| Styling | Tailwind CSS |
| Validation | Zod |
| Forms | React Hook Form |
| Testing | Vitest |
| Monitoring | Sentry |

### Current Status

| Area | Status |
| --- | --- |
| Local Development | ✅ Supported |
| Automated Testing | ✅ Supported |
| CI/CD Pipeline | ✅ Enabled |
| Production Build | ✅ Verified in CI |
| HIPAA Compliance | ❌ Not compliant |
| Audit Logging | ❌ Not implemented |
| Field-Level Encryption | ❌ Not implemented |
| Role-Based Admin Controls | ⚠ Limited |
| Shared Admin Passkey | ⚠ Present |

Before deploying or making security-sensitive changes, review the
[Security Model](Security-Model.md) and
[Roadmap and Open Gaps](Roadmap.md).

---

## Documentation Index

| Page | Purpose |
| --- | --- |
| [Getting Started](Getting-Started.md) | Set up a development environment and run the application locally |
| [Architecture](Architecture.md) | Understand application structure, data flow, and integration points |
| [Security Model](Security-Model.md) | Review authentication, authorization, trust boundaries, and security controls |
| [Testing and CI](Testing-and-CI.md) | Run tests, understand quality gates, and interpret CI failures |
| [Troubleshooting](Troubleshooting.md) | Diagnose common development, deployment, and configuration issues |
| [Roadmap and Open Gaps](Roadmap.md) | Track known limitations, architectural debt, and planned improvements |

---

## Repository Structure

```text
app/                Next.js App Router pages, layouts, and route handlers
components/         Shared UI components
lib/                Application services, utilities, and integrations
constants/          Shared constants and configuration values
types/              TypeScript types and interfaces
tests/              Automated tests
public/             Static assets
docs/               Technical reference documentation
wiki/               Wiki source files
```

For implementation details and design rationale, see
[Architecture](Architecture.md).

---

## Additional Documentation

Technical reference material that is maintained closer to the codebase lives
under the repository's `docs/` directory:

https://github.com/ogc16/healthcaresystem/tree/main/docs

Topics documented there include:

- Environment configuration
- Authentication configuration
- Upload validation
- Security implementation details
- Operational reference material

The wiki provides operational and onboarding guidance, while `docs/` serves as
the implementation reference.

---

## Build and Quality Standards

Every push to `main` is validated through the CI pipeline.

Current quality gates include:

- TypeScript type checking
- ESLint validation
- Automated unit tests
- Production build verification

Changes should not be merged unless all required checks pass.

Contributors are expected to:

1. Run tests before opening a pull request.
2. Keep documentation aligned with code changes.
3. Update security documentation when authentication or authorization changes.
4. Add or update tests for changes to business logic.
5. Document known limitations rather than hiding them.

---

## Security Notice

### Important

**CarePulse is not currently HIPAA compliant and must not be used to process,
store, or manage real patient data.**

Several controls expected in healthcare systems are either incomplete or
unimplemented, including:

- Audit logging
- Field-level encryption
- Fine-grained administrative authorization
- Comprehensive compliance controls

Known limitations and planned remediation work are tracked in:

- [Security Model](Security-Model.md)
- [Roadmap and Open Gaps](Roadmap.md)

A successful build or passing test suite does not imply regulatory compliance.

---

## Publishing to GitHub Wiki

GitHub Wikis are stored in a separate Git repository.

Changes pushed to the main application repository do **not** automatically
publish to the wiki.

```bash
git clone https://github.com/ogc16/healthcaresystem.wiki.git

cp wiki/*.md <wiki-clone>/

cd <wi*i-clone>

git add .
git commit -m *Update wiki"
git push
```

### Imp*rtant Note About Links

Paths such*as:

```text
../docs/security.md
`*`

work when browsing the reposito*y source tree but will not resolve*in the
published GitHub Wiki becau*e the wiki repository does not con*ain the `docs/`
directory.

If doc*mentation must be accessible from *he published wiki, either:

- Copy*the required files into the wiki r*pository, or
- Use absolute reposi*ory URLs such as:

```text
https:/*github.com/ogc16/healthcaresystem/*lob/main/docs/security.md
```

###*Naming Convention

Wiki pages use *yphenated filenames such as:

```t*xt
Getting-Started.md
Security-Mod*l.md
Testing-and-CI.md
*`*

*his keeps GitHub Wiki URLs predict*ble and avoids issues with special*characters in page names.
``*`*