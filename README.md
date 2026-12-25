# Atino Booking Webapp

> 🇻🇳 Bản tiếng Việt: [READMEVN.md](READMEVN.md)

[![Node.js](https://img.shields.io/badge/Node.js-22-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18-blue.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38B2AC.svg)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-5-black.svg)](https://expressjs.com/)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20Postgres-3ECF8E.svg)](https://supabase.com/)
[![Google Cloud](https://img.shields.io/badge/Storage-Google%20Cloud%20Storage-4285F4.svg)](https://cloud.google.com/storage)
[![Tests](https://img.shields.io/badge/Tests-Vitest-6E9F18.svg)](https://vitest.dev/)

An enterprise delivery booking and warehouse intake management web platform built for Atino distribution logistics, coordinating suppliers (NCC), warehouse reviewers, on-site receivers, and operations management.

*Live demo (sample data):* [demo-booking-vad.vercel.app](https://demo-booking-vad.vercel.app)

---

## Features

- **Supplier Delivery Booking** (PO line-items, size matrix & round tracking)
- **Smart Warehouse Capacity Engine** (20,000 items/day ceiling & 17:30 cutoff logic)
- **Gate Intake & QR Scanner** (Camera check-in & physical count reconciliation)
- **Warehouse Intake Verification** (Granular line-item approval workflows)
- **Digital Document Archive** (VAT invoice & delivery slip uploads to GCS)
- **Role-Based Access Control** (Supplier, Reviewer, Receiver, Admin)
- **ERP & Platform Integrations** (Nhanh.vn lookup, Lark Base catalog sync & Supabase RLS)
- **Operations & Reporting** (Volume analytics & one-click Excel exports)

---

## Preview

All names and numbers in the pictures are sample data.

![Landing Portal](public/Preview_1.png)

![Delivery Registration](public/Preview_2.png)

![Supplier Guide](public/Preview_3.png)

![Warehouse Review](public/Preview_4.png)

---

## Quick Start

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v22, the version of the Docker image)
- `npm` or `pnpm`
- Supabase project credentials
- Google Cloud Storage service account (for document uploads)

### 2. Clone and Install Dependencies
```bash
git clone https://github.com/voanhduy1710/Atino-booking-webapp.git
cd Atino-booking-webapp
npm install
```

### 3. Configure Environment Variables
Copy the example environment file and fill in your project credentials:
```bash
cp .env.example .env
```

| Setting | Used for |
|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Supabase connection of the frontend |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase connection of the backend (the service role key stays on the server) |
| `AUTH_JWT_SECRET` | Signs the login session, at least 32 random characters |
| `AUTH_SUPERADMIN_USERNAME`, `STAFF_USERS` | The first admin account, see below |
| `GCS_BUCKET`, `GCS_SERVICE_ACCOUNT_JSON` | Storage for VAT invoices and delivery slips |
| `LARK_*` | Product catalog from a Lark Base (optional) |
| `NHANH_*` | Draft bill lookup in Nhanh.vn (optional) |

There is no default account and no default password. Create the hash for your own admin password and put it into `STAFF_USERS`:
```bash
npx tsx -e "import('./server/lib/password.ts').then(m => m.hashPassword(process.argv[1])).then(console.log)" "your-own-password"
```

All other accounts are created in the app by this admin.

The database lives in `supabase/migrations`. These migrations extend the base tables (`warehouses`, `suppliers`, `supplier_accounts`, `bookings`, `booking_items` and so on), whose columns are listed in `src/shared/types/database.ts`.

### 4. Run Locally
Start the development servers:
```bash
# Start Vite frontend dev server (http://localhost:5173)
npm run dev

# Start Express backend API (http://localhost:3001)
npm run server:dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## Docker

The `Dockerfile` builds the frontend and serves it together with the API from one container, for example on Google Cloud Run. The server listens on `PORT` (3001 when it is not set). The other settings are read when the container starts.

The `VITE_*` settings are compiled into the frontend while building. The `Dockerfile` does not take them yet: add them as build arguments (`ARG` and `ENV`) in its first stage before you build your own image.

```bash
docker build -t booking-webapp .
```

---

## Testing & Code Quality

```bash
# Run unit tests via Vitest
npm test

# Run tests in interactive watch mode
npm run test:watch

# Run Playwright end-to-end tests
npm run test:e2e

# Run fast linter checks
npm run lint

# Check TypeScript types of the frontend, then of the backend
npx tsc -b
npm run server:typecheck

# Build production bundle
npm run build
```

---

## Project Structure

```text
Atino-booking-webapp/
├── public/                     # Static brand assets and preview images
├── server/                     # Express backend source code
│   ├── config/                 # Capabilities & storage configuration
│   ├── etl/                    # Nhanh product data mapping
│   ├── lib/                    # GCS, JWT, Supabase, and resilient fetch helpers
│   ├── routes/                 # Express API routes (auth, booking, receiver, etc.)
│   └── index.ts                # Server entry point
├── src/                        # React frontend source code
│   ├── app/                    # Routing, providers, and main application entry
│   ├── features/               # Feature-based domain modules
│   │   ├── accounts/           # User management
│   │   ├── admin/              # Admin dashboard & reports
│   │   ├── auth/               # Login, role guards
│   │   ├── booking/            # Supplier booking form & confirmation
│   │   ├── home/               # Public landing & user guides
│   │   ├── notifications/      # Notification panels
│   │   ├── productProcess/     # Product process catalog
│   │   ├── supplier/           # Supplier management views
│   │   └── warehouse/          # Reviewer & receiver workflows
│   └── shared/                 # Shared UI components, hooks, utilities, and types
├── supabase/                   # Supabase migrations and database functions
├── tests/                      # Playwright end-to-end tests
├── Dockerfile                  # Production container definition
├── .env.example                # Names of all settings
└── package.json                # Project metadata and dependencies
```
