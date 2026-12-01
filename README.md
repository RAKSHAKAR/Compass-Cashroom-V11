# Compass Cashroom Compliance System

A financial compliance and cashroom management platform for daily cashroom count submissions, multi-tier verifications, SLA-tracked approvals, and immutable audit logging across multi-location operations.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
- [API Endpoints (`/v1`)](#api-endpoints-v1)
- [Repository Structure](#repository-structure)
- [Quick Start (Docker Compose)](#quick-start-docker-compose)
- [Local Development Setup](#local-development-setup)
- [Database Seeding & Utilities](#database-seeding--utilities)
- [Testing](#testing)
- [Documentation Index](#documentation-index)

---

## Architecture Overview

```text
┌────────────────────────────────────────────────────────────────┐
│                  Frontend SPA (React 19 + Vite)                │
│   Operator  │  Manager  │  Controller  │  DGM  │  RC  │  Admin │
└───────────────────────────────┬────────────────────────────────┘
                                │ REST / JSON (Bearer JWT)
                                ▼
┌────────────────────────────────────────────────────────────────┐
│                 Backend API (FastAPI /v1 + /docs)              │
│   Auth  •  Locations  •  Submissions  •  Verifications         │
│   Compliance  •  Reports  •  Audit  •  Admin  •  Scheduler     │
└──────────────┬────────────────────────────────┬────────────────┘
               │ SQLAlchemy + Alembic           │ SMTP (aiosmtpd /
               ▼                                ▼ fastapi-mail)
┌──────────────────────────────┐  ┌──────────────────────────────┐
│  SQLite (Dev) / PostgreSQL   │  │  MailCatcher (:1080) / SMTP  │
└──────────────────────────────┘  └──────────────────────────────┘
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, FastAPI `0.115.5`, Uvicorn `0.32.1`, SQLAlchemy `2.0.36`, Alembic `1.14.0`, Pydantic Settings `2.6.1` |
| **Auth & Security** | `python-jose` (HS256 JWT), `passlib` + `bcrypt`, role- and location-scoped dependencies |
| **Email & Scheduling** | `fastapi-mail`, `jinja2`, `aiosmtpd` (local `mailcatcher.py`), `apscheduler` |
| **Frontend** | React `19.2.0`, TypeScript `~5.9.3`, Vite `7.3.1`, Ant Design `6.3.1`, `@tanstack/react-table`, Recharts `3.7.0`, React Router `7.13.1`, SheetJS (`xlsx`) |
| **Testing** | Pytest `8.3.4` + `httpx` (backend), Playwright `1.58.2` (E2E) |
| **Containers & Proxy** | Docker, Docker Compose, Nginx (`frontend/nginx.conf`) |

---

## Role-Based Access Control (RBAC)

Access is enforced by user role and assigned location scope:

| Role | Primary Capabilities |
| :--- | :--- |
| **Operator** | Submit daily cashroom counts via guided form (`OpForm`), Excel bulk upload (`OpExcel`), or chat workflow (`OpChat`); manage drafts (`OpDrafts`) and missed-submission explanations (`OpMissed`) |
| **Manager** | Review, approve, or reject submissions for assigned locations (`MgrApprovals`, `MgrHistory`) |
| **Controller** | Monitor dashboard metrics (`CtrlDashboard`), log scheduled/ad-hoc verifications (`CtrlLog`, `CtrlHistory`), and review DGM activity (`CtrlDgmReview`) |
| **DGM** | Log monthly compliance visits and review regional coverage (`DGMDash`, `DGMLog`, `DGMHistory`) |
| **Regional Controller** | Track cross-location compliance trends (`RcTrends`) |
| **Admin** | Manage users (`AdmUsers`), locations (`AdmLocations`), system thresholds & SLA rules (`AdmConfig`), compliance overview (`AdmCompliance`), Excel imports (`AdmImport`), reports (`AdmReports`), and audit trails (`AdmAudit`) |

---

## API Endpoints (`/v1`)

All API routes in `backend/app/api/v1/router.py` are mounted under `/v1` (interactive docs at `/docs` and `/redoc`, plus `GET /health`):

| Router | Module | Responsibility |
| :--- | :--- | :--- |
| `auth` | `backend/app/api/v1/auth.py` | Login, token refresh, password reset, current user profile |
| `locations` | `backend/app/api/v1/locations.py` | Location & cost center management |
| `users` | `backend/app/api/v1/users.py` | User directory & role/location assignments |
| `config` | `backend/app/api/v1/config.py` | System settings, tolerances, and SLA configuration |
| `submissions` | `backend/app/api/v1/submissions.py` | Cashroom count CRUD, drafts, approvals, Excel imports |
| `verifications` | `backend/app/api/v1/verifications.py` | Controller & DGM verification visits and logs |
| `compliance` | `backend/app/api/v1/compliance.py` | Compliance status, overdue checks, and variance tracking |
| `reports` | `backend/app/api/v1/reports.py` | Aggregated KPI and regional trend reporting |
| `audit` | `backend/app/api/v1/audit.py` | Immutable audit event queries |
| `admin` | `backend/app/api/v1/admin.py` | Admin bulk operations, user/location provisioning, system controls |

---

## Repository Structure

```text
Compass-Cashroom/
├── docker-compose.yml                  # Backend (:8000), Frontend Nginx (:3000), MailCatcher (:1080)
├── DockerSetup.md                      # Docker setup & email log inspection guide
├── CONTRIBUTING.md                     # Contribution workflow & standards
├── E2E_TEST_TRACKER.md                 # End-to-end test execution tracker
├── generate_rc_test_excel.py           # Utility to generate RC test Excel workbooks
├── backend/
│   ├── app/
│   │   ├── main.py                     # FastAPI app, CORS, lifespan scheduler, /health
│   │   ├── api/v1/                     # Versioned REST endpoints (/v1/*)
│   │   ├── core/                       # Config (Pydantic Settings), JWT security, dependencies
│   │   ├── db/                         # SQLAlchemy engine, base, session
│   │   ├── models/                     # ORM models (User, Location, Submission, Verification, Audit, Config, AccessGrant)
│   │   ├── schemas/                    # Pydantic request/response schemas
│   │   ├── services/                   # Audit logger, Jinja2 email sender, APScheduler jobs
│   │   └── templates/email/            # HTML email templates (approvals, rejections, SLA breach, reminders, reset)
│   ├── alembic/                        # Alembic migrations
│   ├── tests/                          # Pytest API & RBAC test suite
│   ├── seed.py                         # 90-day production-style seed script (@compass.com accounts)
│   ├── seed_demo.py                    # Extended demo seed script
│   ├── seed_locations.py               # Location seeder
│   ├── seed_verifications.py           # Verification seeder
│   ├── seed_from_excel.py              # Import seed data from Excel
│   ├── clean_db.py                     # Database reset helper
│   ├── mailcatcher.py                  # Local SMTP catcher + HTTP feed (:1080)
│   ├── .env.example                    # Backend environment template
│   └── requirements.txt                # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── api/                        # Typed API client modules
│   │   ├── components/                 # Shared UI components (KpiCard, etc.)
│   │   ├── pages/                      # Role pages (operator, manager, controller, dgm, regional-controller, admin)
│   │   ├── services/                   # Frontend service helpers
│   │   ├── utils/                      # Access control & shared helpers
│   │   ├── App.tsx                     # Router & layout entry
│   │   └── main.tsx                    # React bootstrap
│   ├── e2e/                            # Playwright E2E test suites
│   ├── public/                         # Excel templates (cashroom-template.xlsx, User_details_sample.xlsx)
│   ├── nginx.conf                      # Production Nginx SPA config
│   ├── Dockerfile                      # Multi-stage frontend build
│   └── package.json                    # Frontend dependencies & scripts
└── docs/
    ├── API_DOC.md                      # Detailed API documentation
    ├── ARCHITECTURE.md                 # System architecture documentation
    ├── CLAUDE.md                       # AI assistant project guidelines
    ├── DB_DESIGN.md                    # Database schema & ERD notes
    ├── DEVELOPER_HANDOVER.md           # Comprehensive developer handover guide
    └── TEST_CASES.md                   # Test case specifications
```

---

## Quick Start (Docker Compose)

See [`DockerSetup.md`](./DockerSetup.md) for full details.

1. Start all services (FastAPI backend, Nginx-hosted React frontend, and local MailCatcher):

   ```bash
   docker compose up --build
   ```

2. Access the running services:
   - **Frontend App**: `http://localhost:3000`
   - **Backend API & Swagger Docs**: `http://localhost:8000/docs`
   - **Backend Health Check**: `http://localhost:8000/health`
   - **MailCatcher Email Feed**: `http://localhost:1080/emails` (or tail logs via `docker logs -f cashroom-mailcatcher`)

> **PostgreSQL in Production:** By default `docker-compose.yml` uses persistent SQLite (`db_data:/app/data/cashroom.db`). To switch to PostgreSQL, configure `.env` from `backend/.env.example`, uncomment the `db` service, `pg_data` volume, and PostgreSQL `DATABASE_URL` in `docker-compose.yml`, and run `docker compose --profile prod up --build`.

---

## Local Development Setup

### 1. Backend (FastAPI)

```bash
cd backend
python -m venv .venv

# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

Create `backend/.env` from [`backend/.env.example`](./backend/.env.example), run database migrations, and start the server:

```bash
alembic upgrade head
uvicorn app.main:app --reload
```

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

Optional local SMTP MailCatcher (in a second terminal with the backend `.venv` active):

```bash
cd backend
python mailcatcher.py
```

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

Available scripts in `frontend/package.json`:

- `npm run dev` — Start Vite dev server
- `npm run build` — Type-check (`tsc -b`) and build production bundle
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build

---

## Database Seeding & Utilities

Run from the `backend/` directory with your virtual environment activated:

```bash
python clean_db.py             # Clear database tables
python seed.py                 # Populate locations + 90-day history & @compass.com accounts
python seed_demo.py            # Populate extended demo dataset
python seed_locations.py       # Seed locations only
python seed_verifications.py   # Seed verifications only
```

Default accounts created by `backend/seed.py` (password: `demo1234`):

| Role | Email |
| :--- | :--- |
| **Admin** | `admin@compass.com` |
| **Operator** | `operator@compass.com` |
| **Controller** | `controller@compass.com` |
| **DGM** | `dgm@compass.com` |
| **Regional Controller** | `rc@compass.com` |

---

## Testing

### Backend Unit & Integration Tests (`pytest`)

```bash
cd backend
pytest
```

Covers authentication, password reset, admin controls, location scoping, submissions, verifications, compliance reports, and audit logs (`backend/tests/`).

### Frontend End-to-End Tests (`Playwright`)

```bash
cd frontend
npx playwright test
```

E2E specs are organized under `frontend/e2e/` (`auth`, `admin`, `operator`, `controller`, `rc-dgm`, `location-scope`, `access-control`, `communication`, `notification`, `workflow`, and `ExcelBugs/`).

---

## Documentation Index

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — System architecture & component interactions
- [`docs/API_DOC.md`](./docs/API_DOC.md) — REST API specification
- [`docs/DB_DESIGN.md`](./docs/DB_DESIGN.md) — Database schema & relationship design
- [`docs/DEVELOPER_HANDOVER.md`](./docs/DEVELOPER_HANDOVER.md) — Full developer onboarding & handover manual
- [`docs/TEST_CASES.md`](./docs/TEST_CASES.md) — Functional & compliance test cases
- [`DockerSetup.md`](./DockerSetup.md) — Docker Compose & MailCatcher setup
- [`E2E_TEST_TRACKER.md`](./E2E_TEST_TRACKER.md) — E2E test tracking matrix
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — Contribution & Git workflow guidelines
- [`frontend/PRD.md`](./frontend/PRD.md) — Product requirements document
- [`frontend/README.md`](./frontend/README.md) — Frontend package documentation
