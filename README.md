<p align="center">
  <img width="128" alt="Life Link logo" src="https://github.com/user-attachments/assets/09e81cab-5c77-4fb3-8cb1-a037ae1563fe" />
</p>

<h1 align="center">Life Link (شريان الحياة)</h1>

<p align="center">
  <strong>End-to-end blood supply chain, hospital requisition, and donor coordination platform for Egypt.</strong><br />
  FastAPI · React 19 (RTL) · Flutter · Azure SQL Server · Paymob · QR Chain of Custody
</p>

<p align="center">
  <a href="https://drive.google.com/file/d/18LLFDG-s8f5ynrg_Av1o9coCX8yeYnWV/view"><strong>Demo Video (41s HD) ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://black-water-080f8ef10.5.azurestaticapps.net"><strong>Web Portal ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/youthifyleads/life-link/tree/develop"><strong>Active Codebase (develop) ↗</strong></a>
</p>

---

## Overview

Life Link connects **hospitals**, **central blood banks**, **voluntary donors**, and **patient caregivers** inside a single audited workflow. Instead of informal social-media appeals or manual transport of blood bags by families, the platform enforces clinical governance end to end:

- **Clinical exclusivity:** Only authorized hospital staff issue blood requisitions and upload supporting clinical documents.
- **Controlled inventory and custody:** Blood bank operators allocate specific bags by barcode/QR, track expiry and quarantine status, and record every custody transition.
- **Distance-aware donor matching:** Eligible donors receive shortage alerts ranked by Haversine distance, with automatic quota closure once required units are accepted.
- **Transparent online payment:** Caregivers scan a hospital requisition QR code to view itemized pricing and settle fees through Paymob digital payments.
- **Arabic-first RTL experience:** Both the React web portal and Flutter mobile app support Arabic RTL and English localization.

> **Branch note:** Active full-stack implementation (`backend/`, `web/`, `mobile/`, `database/`) lives on the [`develop`](https://github.com/youthifyleads/life-link/tree/develop) branch. `main` tracks production releases merged via pull request.

---

## Product Showcase & Demo

### Promo Video (1080p HD)

<p align="center">
  <a href="https://drive.google.com/file/d/18LLFDG-s8f5ynrg_Av1o9coCX8yeYnWV/view">
    <img src="./docs/media/promo-poster.png" alt="Life Link promo video poster linking to Google Drive" width="100%" />
  </a>
  <br />
  <sub><a href="https://drive.google.com/file/d/18LLFDG-s8f5ynrg_Av1o9coCX8yeYnWV/view">Watch the full 41s HD promo video on Google Drive ↗</a></sub>
</p>

### Web Portal (Hospital & Central Blood Bank Staff)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/media/web/03-blood-bank-dashboard.png" alt="Central Blood Bank Operations Dashboard" width="100%" />
      <br /><sub><strong>Central Blood Bank Operations</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/media/web/02-hospital-dashboard.png" alt="Hospital Operations Dashboard" width="100%" />
      <br /><sub><strong>Hospital Operations Dashboard</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/media/web/04-inventory-matrix.png" alt="Blood Bank Inventory Matrix" width="100%" />
      <br /><sub><strong>Blood Inventory Matrix &amp; Alerts</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/media/web/05-qr-custody-chain.png" alt="QR Tracking and Chain of Custody" width="100%" />
      <br /><sub><strong>QR Tracking &amp; Chain of Custody</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/media/web/06-documents-review.png" alt="Clinical Documents Review" width="100%" />
      <br /><sub><strong>Clinical Documents Review</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/media/web/01-login.png" alt="Life Link Arabic RTL Sign In" width="100%" />
      <br /><sub><strong>Platform Sign In (RTL)</strong></sub>
    </td>
  </tr>
</table>

### Mobile App (Flutter · Donors & Patient Caregivers)

<table>
  <tr>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/01-patient-companion.png" alt="Patient Companion Mode" width="100%" />
      <br /><sub>Caregiver Mode</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/02-donor-home.png" alt="Donor Home Screen" width="100%" />
      <br /><sub>Donor Home</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/03-urgent-alerts.png" alt="Urgent Shortage Alerts" width="100%" />
      <br /><sub>Urgent Alerts</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/04-donation-drives.png" alt="Nearby Donation Drives" width="100%" />
      <br /><sub>Donation Drives</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/05-profile-settings.png" alt="Profile and Settings" width="100%" />
      <br /><sub>Profile &amp; Settings</sub>
    </td>
  </tr>
</table>

---

## System Architecture

```mermaid
flowchart LR
    subgraph Clients["Client Applications"]
        Web["React 19 + TypeScript<br/>(Hospital, Blood Bank, Admin)"]
        Mobile["Flutter + Dart<br/>(Donor &amp; Caregiver Modes)"]
    end

    subgraph API["Backend API (FastAPI)"]
        Routers["15 v1 Routers<br/>(100 endpoints)"]
        Services["Domain Services<br/>(RBAC, Matching, Custody)"]
        Repos["Repository Layer<br/>(Memory / SQLAlchemy)"]
        Routers --> Services --> Repos
    end

    subgraph Data["Data &amp; Cloud Services"]
        SQL["Azure SQL / MSSQL<br/>(24 tables, 14 migrations)"]
        Blob["Azure Blob Storage<br/>(Clinical Docs + SAS)"]
        Email["Azure Comm. Email<br/>&amp; Firebase FCM"]
        Pay["Paymob Gateway<br/>(Cards &amp; Wallets)"]
    end

    Web -->|REST / JWT| Routers
    Mobile -->|REST / JWT + OTP| Routers
    Repos --> SQL
    Services --> Blob
    Services --> Email
    Services --> Pay
```

The backend isolates persistence behind repository interfaces (`backend/app/repositories/interfaces/`), allowing deterministic in-memory execution for fast automated tests and SQLAlchemy/pyodbc against Azure SQL Server in deployment (`REPOSITORY_BACKEND`).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python, FastAPI (`0.115`), Pydantic v2, SQLAlchemy 2.0, Alembic, JWT (`python-jose`), `bcrypt`, `pyodbc` / `aioodbc` |
| **Web Portal** | React 19, TypeScript, Vite, React Router 7, TanStack Query 5, Radix UI, Tailwind CSS, `react-hook-form` + `zod`, `i18next` (AR/EN), `jsbarcode`, `qrcode`, Vitest, Playwright |
| **Mobile App** | Flutter (Dart `>=3.3`), `flutter_bloc`, `go_router`, `dio` + `retrofit`, `get_it` + `injectable`, `mobile_scanner`, `qr_flutter`, Firebase Messaging (`FCM`), `flutter_secure_storage` |
| **Database** | Microsoft SQL Server / Azure SQL (24-table core schema, 14 versioned SQL migrations `000`–`013`, views, stored procedures, audit triggers) |
| **Cloud & Integrations** | Azure Static Web Apps, Azure App Service (Docker), Azure Blob Storage (SAS streaming preview), Azure Communication Services Email, Paymob payment gateway, GitHub Actions CI/CD |

---

## Roles & Access Control

Authorization is enforced strictly on the backend (`require_roles()` plus per-institution scoping).

| Role | Client | Primary Responsibilities |
| :--- | :--- | :--- |
| **System Admin** | Web | Full platform oversight, user and institution management, audit logs |
| **Hospital Staff** | Web | Create emergency blood requests, upload clinical docs, track dispatch, print requisitions |
| **Blood Bank Operator** | Web | Manage blood bag inventory, allocate units by barcode, set pricing, dispatch donor alerts |
| **Medical Lead** | Web | Review clinical documentation and provide medical oversight |
| **Platform Support** | Web | Operational tracking, payment status checks, and user assistance |
| **Donor / Caregiver (`NormalUser`)** | Mobile | Switch seamlessly between Donor mode (alerts, responses, history, reward vouchers) and Caregiver mode (QR scan, journey tracking, Paymob payment) |

---

## Backend API Surface (`backend/app/api/v1/`)

The API exposes **100 routes across 15 domain routers**:

`auth` · `otp` · `users` · `institutions` · `requests` · `inventory` · `blood_bags` · `documents` · `donors` · `caregiver` · `vouchers` · `payments` · `qr` · `notifications` · `device_tokens`

Key backend capabilities:
- **Authentication:** Email/password JWT sign-in plus phone OTP flow.
- **Request & custody lifecycle:** Creation, acknowledgment, confirmation, unit allocation, barcode verification, preparation, completion, and full audit log.
- **Documents:** Upload to Azure Blob Storage with secure SAS/streaming preview, authenticated download, and deletion.
- **Donor matching & rewards:** Haversine proximity matching, quota enforcement (`422 REQUEST_ALREADY_FULFILLED`), donation history, and partner voucher lifecycle.
- **Automated tests:** **116 pytest test functions** across 18 test files under `backend/app/tests/`.

---

## Database Schema & Migrations

All schema changes are tracked as idempotent SQL scripts in `database/migrations/` (plus a consolidated `database/LifeLink_Full_Database.sql` on `develop`):

| Migration | Purpose |
| :--- | :--- |
| `000_create_schema_migrations.sql` | Migration tracking table for idempotency |
| `001_initial_schema.sql` | Core 24-table relational schema (RBAC, institutions, requests, bags, audit logs) |
| `002_indexes.sql` | Foreign-key and high-frequency query indexes |
| `003_views.sql` | Operational reporting and inventory views |
| `004_procedures_and_triggers.sql` | Stored procedures and audit trail triggers |
| `005_seed_data.sql` | Roles, permissions, sample institutions, and QA accounts |
| `006`–`009` | Notification request links, allocation/request unit pricing, Paymob gateway fields |
| `010`–`013` | Donor GPS coordinates, MVP auth & bag custody history, clinical seed data, voucher lifecycle |

---

## Repository Structure

```text
life-link/
├── .github/
│   ├── CODEOWNERS                  # Area ownership for PR reviews
│   ├── pull_request_template.md    # Standard PR checklist
│   └── workflows/                  # CI, Docker publish, Azure SWA deploy, beta release
├── backend/                        # FastAPI service, repository layer, Alembic, 116 pytest tests
├── web/                            # React 19 + TypeScript portal (Hospital / Blood Bank / Admin)
├── mobile/                         # Flutter app (Donor & Caregiver modes, Arabic RTL)
├── database/                       # MSSQL migrations (000-013) & full schema script
├── docs/
│   ├── media/                      # Curated web, mobile & promo poster assets
│   └── README.md                   # Architecture & API contract references
├── PRODUCT.md                      # Product requirements & clinical constraints (develop)
└── README.md
```

---

## Local Development

Switch to `develop` to run the full application locally:

```bash
git clone https://github.com/youthifyleads/life-link.git
cd life-link
git checkout develop
```

### 1. Backend (FastAPI)

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Run backend tests:

```bash
pytest
```

### 2. Web Portal (React + Vite)

```bash
cd web
npm install
cp .env.example .env        # Set VITE_API_BASE_URL=http://localhost:8000/api/v1
npm run dev
```

### 3. Mobile App (Flutter)

```bash
cd mobile
flutter pub get
flutter run
```

---

## Branching & Contribution Rules

- **`main`:** Protected production release branch (changes via Pull Request + passing `CI Status Check` only).
- **`develop`:** Primary integration branch where active features are merged and tested.
- **`feature/*` / `bugfix/*` / `release/*`:** Short-lived branches opened from `develop`.
- Every database schema change must ship as a versioned SQL migration in `database/migrations/` within the same pull request as dependent application code.
- Never commit `.env` files, API keys, or database credentials. Use GitHub Repository Secrets for CI/CD.

---

## License

See [LICENSE](LICENSE) for license details.
