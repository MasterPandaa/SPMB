# Security Policy

## Scope

SPMB is an internal student admissions portal containing personally identifiable information (PII) for applicants, parents, and guardians—including `nik`, `nisn`, birth certificate numbers, family income fields, and uploaded identity documents.

## Mandatory Pre-Production Hardening

Before deploying this codebase to any staging or production environment, complete every item below:

1. **Remove Seeded Credentials**
   - `database/seeders/DatabaseSeeder.php` creates a local test admin account with a weak static password. Disable or exclude development seeders in production and provision staff accounts through a controlled onboarding script with strong, unique passwords.
2. **Replace Default Applicant Passwords**
   - `StudentController::store`, `StudentController::update` (when `reset_password` is checked), and `StudentSeeder` hash the student's `nik` as the initial password. Because `nik` is a predictable identifier, enforce one-time random onboarding tokens or mandatory password rotation on first applicant login.
3. **Protect Uploaded Documents (`bukti_kk`, `dokumen_pendukung`)**
   - `PendaftaranSiswaController` currently writes uploads under `public/bukti_kk/` and `public/dokumen_pendukung/`. Family Cards and supporting certificates must not be publicly accessible via `storage:link`. Move uploads to a private filesystem disk and serve them through authenticated, authorized controller responses with `Content-Disposition: attachment` or verified inline headers.
4. **Restrict Open Admin Registration**
   - `routes/web.php` exposes `GET/POST /register` to unauthenticated guests, creating records in the `users` table (admin guard). Disable public registration or gate it behind an invitation flow / `auth` middleware before exposing the portal beyond localhost.
5. **Enforce Environment & Session Security**
   - Set `APP_ENV=production`, `APP_DEBUG=false`, HTTPS-only cookies (`SESSION_SECURE_COOKIE=true`), and `SESSION_ENCRYPT=true` in production `.env` configuration.
   - Verify `StudentController` and `PendaftaranSiswaController` route protection covers every future admin review endpoint with role checks.
   - Replace CDN scripts/styles if operating under strict Content Security Policy (CSP) or offline network requirements.

## Vulnerability Reporting

Do not open public issues for security vulnerabilities or suspected PII exposure.

Report findings privately to the internal IT lead or repository maintainer (`@MasterPandaa`) with:
- Affected route, controller, or file path.
- Minimal reproduction steps using synthetic test data (never real applicant PII).
- Estimated severity and recommended remediation if known.

Initial triage targets acknowledgment within 2 business days for internal deployments.
