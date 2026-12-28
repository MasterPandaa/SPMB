<p align="center">
  <img src="assets/hero-banner.png" alt="SPMB — Sistem Penerimaan Murid Baru" width="100%">
</p>

<p align="center">
  <strong>Internal Laravel 12 Student Admissions Portal</strong><br>
  Dual-guard admin and applicant authentication, student roster CRUD, and a three-step enrollment workflow.
</p>

<p align="center">
  <a href="#overview">Overview</a> &bull;
  <a href="#system-capabilities">System Capabilities</a> &bull;
  <a href="#architecture--data-model">Architecture &amp; Data Model</a> &bull;
  <a href="#local-setup">Local Setup</a> &bull;
  <a href="#current-scope--handover-notes">Handover Notes</a> &bull;
  <a href="#security--governance">Security</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.2+">
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/UI-Bootstrap%205-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap 5">
  <img src="https://img.shields.io/badge/Bundler-Vite%206-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 6">
  <img src="https://img.shields.io/badge/Scope-Client%20Handover-0D213F?style=flat-square" alt="Client Handover">
</p>

---

## Overview

**SPMB** (*Sistem Penerimaan Murid Baru*) is an internal Laravel 12 web application built for student admissions administration. It separates staff operations from applicant registration through two independent session guards, centralizes student account creation, and structures applicant data capture into three sequential steps backed by MySQL.

This document summarizes the actual codebase state on `main` after merging branch `lutpi` for client management, IT operations, and internal developers.

---

## System Capabilities

### 1. Dual-Guard Session Authentication
- **Administrator Guard (`web`)**: Session-based authentication backed by `App\Models\User` and `AuthController` (`/login`, `/register`, `/logout`, `/dashboard`), with `remember` token handling and session regeneration on sign-in.
- **Applicant Guard (`siswa`)**: Isolated session guard backed by `App\Models\Student` and `SiswaAuthController` (`/siswa/login`, `/siswa/logout`). Applicants authenticate with `nik` and password. On first login, the controller initializes a `draft` `DetailSiswa` row automatically.

### 2. Administrator Student Roster Management
- Protected by `auth` middleware under `/dashboard` and resource routes `/students` (`StudentController`).
- Full create, edit, and delete workflows for student accounts with uniqueness validation on `nisn`, `nik`, and `email`.
- New accounts receive a hashed default password derived from the student's `nik`, with an optional `reset_password` checkbox on edit.

### 3. Three-Step Applicant Enrollment Workflow
Protected by `auth:siswa` under the `/siswa/pendaftaran` prefix (`PendaftaranSiswaController`):

| Step | Route | Captured Data & Rules |
| :--- | :--- | :--- |
| **Step 1 — Biodata & Track** | `GET/POST /siswa/pendaftaran/step1` | Birth place/date, birth certificate registration number (`no_reg_akta_lahir`), religion, full address (`alamat`, `kelurahan`, `kecamatan`, `kabupaten`, `provinsi`), selection track (`Jalur Afirmasi`, `Jalur Prestasi`, `Jalur Domisili`, `Jalur Mutasi`), and optional Family Card upload (`bukti_kk`, PDF/JPG/JPEG, max 2 MB). |
| **Step 2 — Supporting Documents** | `GET/POST /siswa/pendaftaran/step2` | Optional supporting track attachment (`dokumen_pendukung`, same format and 2 MB cap) plus explanatory notes (`keterangan_pendukung`). Replaces previous uploads when resubmitted. |
| **Step 3 — Parent / Guardian Data** | `GET/POST /siswa/pendaftaran/step3` | Required father and mother records (`nama`, `nik`, education, occupation, income, phone) plus optional guardian fields. Transitions `status_pendaftaran` to `submitted`. |
| **Completion** | `GET /siswa/pendaftaran/finish` | Reads the applicant's `Student` and `DetailSiswa` records for submission confirmation. |

---

## Architecture & Data Model

```text
Applicant (/siswa/*) --> auth:siswa --> SiswaAuthController / PendaftaranSiswaController
                                                    |
                                                    v
                                         Student <-> DetailSiswa (MySQL)
                                                    ^
Admin (/dashboard, /students) --> auth (web) --> AuthController / StudentController
```

### Component Map

| Layer | Repository Path | Responsibility |
| :--- | :--- | :--- |
| Routing | `routes/web.php` | Defines redirects (`/` -> `/login`), guest/auth admin routes, and `auth:siswa` enrollment routes. |
| Auth Config | `config/auth.php` | Configures `web` (`users`) and `siswa` (`students`) session guards and Eloquent providers. |
| Controllers | `app/Http/Controllers/` | `Auth\AuthController`, `SiswaAuthController`, `StudentController`, and `PendaftaranSiswaController`. |
| Models | `app/Models/` | `User`, `Student` (`hasOne DetailSiswa`), and `DetailSiswa` (`belongsTo Student`). |
| Migrations | `database/migrations/` | `users`, `password_reset_tokens`, `sessions`, `cache`, `jobs`, `students`, and `detail_siswa`. |
| File Uploads | `storage/app/public/` | Stores uploaded `bukti_kk/` and `dokumen_pendukung/` files keyed by `{nisn}_{timestamp}.{ext}`. |
| Frontend Assets | `resources/views/`, `resources/sass/` | Blade views using Bootstrap 5.3 CDN alongside Vite 6 (`laravel-vite-plugin`, Sass, Tailwind CSS 4 devDependencies). |

### Core Tables
- **`students`**: `id`, `nisn` (unique), `nik` (unique), `nama_lengkap`, `email` (unique), `nomor_hp`, `password`, timestamps.
- **`detail_siswa`**: Foreign key `student_id` (`ON DELETE CASCADE`), Step 1 biodata and `jalur_pendaftaran`, Step 2 `dokumen_pendukung` and `keterangan_pendukung`, Step 3 parent/guardian columns, and `status_pendaftaran` enum (`draft`, `submitted`, `verified`, `rejected`; default `draft`).

---

## Local Setup

### Prerequisites
- PHP `^8.2` with required Laravel extensions (`mbstring`, `openssl`, `pdo_mysql`, `fileinfo`)
- Composer 2
- MySQL 8+ (or MariaDB compatible with `.env.example` `DB_CONNECTION=mysql`)
- Node.js 20+ and npm

### Installation Steps
```bash
git clone <repository-url>
cd SPMB
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Configure database access in `.env` (defaults expect database `spmb` on `127.0.0.1:3306`):

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=spmb
DB_USERNAME=root
DB_PASSWORD=
```

Run migrations, optional development seeders, and create the storage symlink:

```bash
php artisan migrate --seed
php artisan storage:link
```

Start the local development server (runs PHP server, queue listener, and Vite concurrently):

```bash
composer run dev
```

Alternatively, start services separately with `php artisan serve` and `npm run dev`.

> **Seeded Fixtures Notice**: `DatabaseSeeder` and `StudentSeeder` populate sample local accounts for testing only. Do not run seeders in staging or production environments.

---

## Current Scope & Handover Notes

The following gaps are present in the current codebase and should be tracked before production rollout:

- **Pending Blade views**: Controller methods exist for `step2`, `step3`, and `finish`, but only `resources/views/pendaftaran_siswa/index.blade.php` and `step1.blade.php` are currently committed. `step2.blade.php`, `step3.blade.php`, and `finish.blade.php` must be added to complete the browser flow.
- **Verification workflow**: The `detail_siswa.status_pendaftaran` enum supports `verified` and `rejected`, and `StudentController::show` is stubbed; admin review and approval screens are planned for a subsequent iteration.
- **Test baseline**: `tests/Feature/ExampleTest.php` expects HTTP `200` on `GET /`, while `routes/web.php` redirects `/` to `/login` (`302`). Feature tests covering both guards and enrollment steps still need to be written.
- **Not yet included**: Multi-tenancy (`institution_id`), CMS publishing modules, DomPDF exports, and Excel exports are **not** present in this repository snapshot.
- **Asset alignment**: Current Blade templates load Bootstrap 5.3, Font Awesome 6.4, and Flatpickr from CDNs while Vite bundles `resources/sass/app.scss` and `resources/js/app.js`. Consolidate onto local bundled assets if deploying in air-gapped networks.

---

## Repository Structure

```text
SPMB/
├── app/
│   ├── Http/Controllers/       # Auth, SiswaAuth, Student CRUD, PendaftaranSiswa
│   ├── Http/Middleware/        # Authenticate, RedirectIfAuthenticated, VerifyCsrfToken
│   └── Models/                 # User, Student, DetailSiswa
├── assets/
│   ├── hero-banner.png         # 1600x686 hero banner
│   ├── logo.svg                # Light-surface outlined vector wordmark
│   └── logo-dark.svg           # Dark-surface outlined vector wordmark
├── config/                     # Application & dual-guard auth configuration
├── database/
│   ├── migrations/             # Framework, students, and detail_siswa schemas
│   └── seeders/                # Local development fixtures (DatabaseSeeder, StudentSeeder)
├── resources/views/
│   ├── auth/                   # Admin login/register & applicant login
│   ├── pendaftaran_siswa/      # Enrollment hub & step1 view
│   ├── students/               # Admin student create/edit views
│   └── dashboard.blade.php     # Admin roster dashboard
├── routes/web.php              # Admin and applicant route groups
├── tests/                      # Pest 3 test scaffold
├── CHANGELOG.md
└── SECURITY.md
```

---

## Security & Governance

Review [`SECURITY.md`](SECURITY.md) before any non-local deployment, particularly regarding seeded credentials, default applicant passwords, and private document storage for `bukti_kk` and `dokumen_pendukung`. Release milestones are tracked in [`CHANGELOG.md`](CHANGELOG.md).

**Maintainer**: Muhammad Luthfi Abdillah (`@MasterPandaa`) — internal handover documentation.
