# Changelog

All notable changes to the SPMB repository are recorded here following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) conventions.

## [Unreleased]

### Added
- Merged `lutpi` into `main` to consolidate the dual-guard admissions portal, student CRUD, and enrollment schema.
- Brand assets: `assets/hero-banner.png` (`1600x686`), `assets/logo.svg`, and `assets/logo-dark.svg`.
- Handover docs (`CHANGELOG.md` and `SECURITY.md`).

### Changed
- Rewrote `README.md` for client management, IT teams, and developers. It documents actual Laravel 12 routes, database tables, local setup commands, and remaining Blade UI gaps without unsupported claims.

### Removed
- Stale boilerplate graphics (`assets/banner.svg`, `assets/banner-architecture.svg`).

## [2025-04-23] — Branch `lutpi` Integration Milestone

### Added
- Dual-guard authentication config (`siswa` session guard and `students` provider in `config/auth.php`).
- Database migrations and Eloquent models for `students` and `detail_siswa`, linked via `student_id` with cascading deletes.
- `StudentController` resource routes plus admin create/edit views.
- `SiswaAuthController` (`nik`-based login) and `PendaftaranSiswaController`, covering all three enrollment steps alongside file validation and replacement for `bukti_kk` and `dokumen_pendukung`.
- `StudentSeeder` dev fixture and `VerifyCsrfToken` middleware.
- Applicant login, enrollment hub, and Step 1 Blade views (`auth/siswa/login.blade.php`, `pendaftaran_siswa/index.blade.php`, `pendaftaran_siswa/step1.blade.php`).

### Fixed
- Added `name="remember"` in `resources/views/auth/login.blade.php` and switched `AuthController::login` to `$request->has('remember')`.

## [2025-04-22] — Initial Foundation

### Added
- Laravel 12 scaffold (PHP `^8.2`, `laravel/ui`, Vite 6, Bootstrap 5, Tailwind CSS 4, Pest 3).
- Initial `AuthController` (`/login`, `/register`, `/logout`) and base `dashboard.blade.php`.
