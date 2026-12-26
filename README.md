<img width="1254" height="1254" alt="Life-link logo" src="https://github.com/user-attachments/assets/09e81cab-5c77-4fb3-8cb1-a037ae1563fe" />

# Life Link

> Connecting lives through reliable, scalable, and secure emergency and healthcare coordination.

---

## Product Showcase & Demo

### Promo Video (1080p HD)

<p align="center">
  <a href="https://drive.google.com/file/d/18LLFDG-s8f5ynrg_Av1o9coCX8yeYnWV/view">
    <img src="./docs/media/promo-poster.png" alt="Life Link Promo Video — Click to watch on Google Drive" width="100%" />
  </a>
  <br />
  <sub><a href="https://drive.google.com/file/d/18LLFDG-s8f5ynrg_Av1o9coCX8yeYnWV/view">Watch the full 41s HD promo video on Google Drive ↗</a> · <a href="https://black-water-080f8ef10.5.azurestaticapps.net">Live Portal ↗</a></sub>
</p>

### Web Platform (Hospital & Central Blood Bank Portals)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/media/web/03-blood-bank-dashboard.png" alt="Central Blood Bank Operations Dashboard" width="100%" />
      <br /><sub><strong>Central Blood Bank Dashboard</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/media/web/02-hospital-dashboard.png" alt="Hospital Operations Dashboard" width="100%" />
      <br /><sub><strong>Hospital Operations Dashboard</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/media/web/04-inventory-matrix.png" alt="Central Blood Bank Inventory Matrix" width="100%" />
      <br /><sub><strong>Blood Inventory Matrix</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/media/web/05-qr-custody-chain.png" alt="QR Tracking and Chain of Custody" width="100%" />
      <br /><sub><strong>QR Tracking &amp; Chain of Custody</strong></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/media/web/06-documents-review.png" alt="Clinical Documents Review" width="100%" />
      <br /><sub><strong>Documents &amp; Reports Review</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/media/web/01-login.png" alt="Life Link Arabic RTL Sign In" width="100%" />
      <br /><sub><strong>Platform Sign In (RTL)</strong></sub>
    </td>
  </tr>
</table>

### Mobile Application (Flutter · Patient Companion & Donor Flows)

<table>
  <tr>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/01-patient-companion.png" alt="Patient Companion Home" width="100%" />
      <br /><sub>Patient Companion</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/02-donor-home.png" alt="Donor Home Screen" width="100%" />
      <br /><sub>Donor Home</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/03-urgent-alerts.png" alt="Urgent Blood Alerts" width="100%" />
      <br /><sub>Urgent Alerts</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/04-donation-drives.png" alt="Donation Drives" width="100%" />
      <br /><sub>Donation Drives</sub>
    </td>
    <td width="20%" align="center">
      <img src="./docs/media/mobile/05-profile-settings.png" alt="Profile and Settings" width="100%" />
      <br /><sub>Profile &amp; Settings</sub>
    </td>
  </tr>
</table>

---

## 🛠️ Technology Stack

Life Link is engineered with modern, robust technologies tailored for high performance and cross-platform reliability:

| Layer | Technology | Key Highlights |
| :--- | :--- | :--- |
| **Web Frontend** | **React + TypeScript** | Component-driven UI, strong typing, Vite/Next toolchain |
| **Mobile Application** | **Flutter + Dart** | Cross-platform iOS & Android, high frame-rate UX |
| **Backend Service** | **Python + FastAPI** | High-performance asynchronous RESTful APIs & data validation |
| **Database** | **Microsoft SQL Server (MSSQL)** | Enterprise relational database, ACID compliance, stored procedures |

---

## 📁 Repository Structure

```text
Life-Link/
├── .github/
│   ├── CODEOWNERS                 # Area-specific review assignments
│   ├── pull_request_template.md   # Standard PR checklist & metadata template
│   └── workflows/
│       └── ci.yml                 # Automated PR validation & test runner
├── backend/                       # Python + FastAPI backend service
├── web/                           # React + TypeScript web application
├── mobile/                        # Flutter + Dart mobile application
├── database/                      # MSSQL database scripts & migrations
│   └── migrations/                # Versioned SQL schema migration files
├── docs/                          # Architecture & technical documentation
├── .gitignore                     # Repository-wide ignore rules
├── LICENSE                        # Open-source license
└── README.md                      # Project documentation and developer guide
```

---

## 👥 Team Responsibilities & Code Ownership

Our 7-person team is structured with designated area ownership configured in [`.github/CODEOWNERS`](.github/CODEOWNERS):

| Area | Directory | Responsible Role | CODEOWNERS Handle |
| :--- | :--- | :--- | :--- |
| **Global / Architecture** | `/` | Technical Lead | `@tech-lead` |
| **Backend** | `/backend/` | Backend Lead | `@backend-lead` |
| **Database** | `/database/` | Database & Backend Developer | `@database-backend-dev` |
| **Web** | `/web/` | Web Frontend Developer | `@web-frontend-dev` |
| **Mobile** | `/mobile/` | Mobile Developer | `@mobile-dev` |
| **CI/CD & Security** | `/.github/` | Tech Lead + DevOps / Security Engineer | `@tech-lead` `@devops-security-engineer` |

> *Note: Update placeholder handles in [`.github/CODEOWNERS`](.github/CODEOWNERS) to matching GitHub usernames/team handles.*

---

## 🌿 Branching Strategy & Workflow

We strictly follow a structured Git branching workflow based on **Git Flow** with clear rules:

```
main (Production/Stable) ───●─────────────────────────────────● (Release Merges Only)
                             ▲                                 ▲
                              \                               /
develop (Integration)  ───────●───────●─────────●─────────────● (Integration & Testing)
                               \     /           \           /
feature/*                       ●───●             \         /
                                                   ●───────●  (Feature & Bugfix branches)
```

### Branch Roles
- **`main`**: The stable, production-ready release branch. Only merged from `develop` or release candidates.
- **`develop`**: The primary integration branch where ongoing features are combined and tested.
- **`feature/*`**: Dedicated branches for new features and enhancements.
- **`bugfix/*`**: Dedicated branches for bug fixes and patches.
- **`release/*`**: Preparation branches for upcoming releases and stabilization.

### Branch Naming Conventions
- `feature/<ticket-id>-<short-description>` (e.g. `feature/LL-102-user-auth`, `feature/blood-request-map`)
- `bugfix/<ticket-id>-<short-description>` (e.g. `bugfix/LL-204-fix-mssql-connection-leak`)
- `release/v<major>.<minor>.<patch>` (e.g. `release/v1.0.0`)

---

## 🛡️ Repository Rules & Governance

1. **No Direct Pushes**: Pushing directly to `main` or `develop` is strictly prohibited. All changes must be made via Pull Requests.
2. **Mandatory Code Reviews**: Every Pull Request must receive **at least 1 approval** from the relevant CODEOWNER before it can be merged.
3. **Automated CI Status Checks**: All GitHub Actions workflow checks (`CI Status Check`) must pass successfully.
4. **Protection Against Overwrites**: Force pushes (`git push --force`) and branch deletions are disabled on protected branches (`main`, `develop`).
5. **No Secrets**: Never commit `.env` files, API keys, passwords, private certificates, or database connection strings.

---

## 🗄️ Database Management & Migration Policy

> ### ⚠️ Critical Database Rule
> **Every database schema change must be represented by a migration script committed to GitHub with the related application code.**
> Developers must **NEVER** make undocumented direct schema changes to the shared development, staging, or production databases.

### Migration Guidelines
1. **Versioned Scripts**: Store all SQL migration files in [`database/migrations/`](database/migrations/) following the naming convention:
   ```
   V<NUMBER>__<descriptive_name>.sql
   ```
   *Examples:* `V001__create_initial_schema.sql`, `V002__add_blood_inventory_table.sql`.
2. **Co-located with Code**: Submit the database migration script in the exact same Pull Request that introduces the backend/web/mobile changes requiring it.
3. **Idempotent & Safe**: Write SQL scripts with defensive checks (e.g., `IF NOT EXISTS ...`) to avoid accidental failure on re-runs.
4. **MSSQL Specifics**: Use standard T-SQL DDL syntax. Do not store sensitive database credentials or production connection strings inside migration files.

---

## 🚀 Developer Guide: Step-by-Step

### 1. How to Create a Feature Branch

Always branch off the latest `develop` branch:

```bash
# 1. Switch to develop and pull the latest changes
git checkout develop
git pull origin develop

# 2. Create and switch to your feature branch
git checkout -b feature/your-feature-name

# 3. Work on your changes, write tests, and verify locally
git status
```

### 2. How to Commit Your Changes

Follow clear and conventional commit messages:

```bash
git add .
git commit -m "feat(backend): add emergency request dispatch endpoint"
```

### 3. How to Submit a Pull Request

1. **Push your branch to GitHub**:
   ```bash
   git push -u origin feature/your-feature-name
   ```
2. **Open a Pull Request**:
   - Set the **Base branch** to `develop` (or `main` for release branches).
   - Set the **Compare branch** to `feature/your-feature-name`.
3. **Fill out the Pull Request Template**:
   - Describe the changes clearly.
   - Check off all relevant boxes (Area affected, Quality checklist, Database migration status).
   - Attach UI screenshots or CLI test outputs if applicable.
4. **Assign Reviewers**:
   - The CODEOWNERS file will automatically assign relevant leads.
   - Ensure you receive at least 1 approval.
5. **Verify CI Checks**:
   - Confirm all GitHub Actions CI checks are green (`CI Status Check`).
6. **Merge**:
   - Once approved and green, merge using **Squash and Merge** or **Rebase and Merge** as per project guidelines.

---

## 🔒 Security & Environment Variables

- Create a `.env.example` file in component directories with placeholder variable names (e.g., `DB_HOST=`, `DB_PORT=`, `API_KEY=`).
- Store your local values in `.env` (which is ignored by Git).
- Secrets for CI/CD must be stored in **GitHub Repository Secrets** (`Settings > Secrets and variables > Actions`).

---

## 📄 License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.
