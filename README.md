# OPERA360

**One platform. Every operation. Real-time control.**

OPERA360 is a real-time industry operations management system for small retail and distribution businesses. It brings inventory, customers, employees, supply chain, alerts and reporting into one clean workspace backed by a real SQLite database and live Socket.IO updates.

Built for **IT HAPPENS @ RAALE #18**.

---

## 1. What is included

| Module | What works |
| --- | --- |
| **Overview** | Live KPI cards (Total Products, Low Stock Items, Total Customers, Employees Present, Pending Orders), Inventory Movement / Employee Attendance / Order Status charts, important alerts, recent activity, real-time activity feed, date filter, last-updated time and LIVE connection indicator. |
| **Inventory** | Add / edit / delete products, search and category/status filters, Stock In / Stock Out / signed Adjustment with automatic quantity calculation, reorder-level low-stock alerts, full stock movement ledger. |
| **Customers** | Add / edit / delete customers, statuses, interaction history (calls, emails, meetings, enquiries, follow-ups, notes), follow-up dates, pending / due-today / overdue views and automatic overdue alerts. |
| **Employees** | Register / edit / remove employees with automatic employee IDs, daily attendance, staff self check-in / check-out, present / late / absent / on-leave status, manager attendance correction with permanent audit trail. |
| **Supply Chain** | Supplier directory, purchase orders, forward-only status flow (Placed → Processing → Dispatched → In Transit → Delivered), automatic delayed-shipment detection, receiving an order adds stock and writes a Stock In transaction. |
| **Notifications** | Low-stock, delayed-shipment, overdue-follow-up and attendance alerts; priorities, affected-record links, mark one / mark all read, clear history, live arrival, no duplicate alerts while an issue remains unresolved. |
| **Reports** | Inventory, Stock Movement, Attendance, Customers and Supply Chain reports with Recharts visualisations, date-range presets, category and status filters, and per-tab CSV export of real filtered data. |
| **Access control** | Server-enforced roles: Admin, Manager and Staff. The UI hides actions the signed-in role cannot perform, and every mutating API endpoint checks permissions again. |

Everything is database-backed. There are no frontend-only mock actions.

---

## 2. Tech stack

- **Frontend:** React 18, Vite 6, Tailwind CSS, React Router, Framer Motion, Recharts, Lucide icons, Socket.IO client, React Bits components (DotGrid, Magnet, CountUp, SpotlightCard, BlurText, ShinyText, ClickSpark, TiltedCard).
- **Backend:** Node.js, Express, Socket.IO, JWT authentication, bcrypt password hashing.
- **Database:** SQLite via `better-sqlite3` (WAL mode) with schema initialisation and deterministic demo seeding.
- **Design:** Forest green (`#173F32`) sidebar, cream (`#F4F0E4`) background, cream/white cards, animated dot-grid background, responsive tables and mobile hamburger navigation.

---

## 3. Quick start (local development)

Requirements: **Node.js 20+** and npm.

```bash
# from the repository root
npm install

# run API (:4000) and Vite client (:5173) together
npm run dev
```

Open **http://localhost:5173**.

The API starts on **http://localhost:4000**, creates `server/data/opera360.db` if needed and seeds the demo workspace on first run.

### Useful commands

```bash
npm run dev          # API (:4000) + Vite client (:5173)
npm run dev:server   # API only
npm run dev:client   # Vite client only
npm run build        # production build of the client → client/dist
npm start            # start Express; serves API + Socket.IO + client/dist on PORT (default 4000)
npm run seed         # seed only if the database is empty
npm run reset        # reset all demo data to the original state
```

### Production-style run locally (single port)

```bash
npm run build
NODE_ENV=production JWT_SECRET="$(openssl rand -hex 32)" npm start
# open http://localhost:4000
```

`NODE_ENV=production` requires `JWT_SECRET` (≥ 32 characters); the server refuses to start
with a missing, short or demo-fallback secret. The Express server automatically serves
`client/dist` when it exists, including SPA deep links such as `/inventory`, while `/api/*`
and `/socket.io/*` stay on the API.

---

## 4. Demo accounts

| Role | Name | Email | Password |
| --- | --- | --- | --- |
| Admin | Aarav Mehta | `admin@opera360.demo` | `Admin@123` |
| Manager | Priya Sharma | `manager@opera360.demo` | `Manager@123` |
| Staff | Rohan Verma | `staff@opera360.demo` | `Staff@123` |

The login screen also lists these demo accounts; click one to fill the form.
These credentials are intentionally public for hackathon judging — see [Notes and limitations](#12-notes-and-limitations).

### Permissions

| Capability | Admin | Manager | Staff |
| --- | :-: | :-: | :-: |
| Products / inventory management | ✅ | ✅ | — |
| Stock in / out / adjustment | ✅ | ✅ | ✅ |
| Customers & interactions | ✅ | ✅ | view only |
| Employees management | ✅ | ✅ | view only |
| Attendance correction | ✅ | ✅ | — |
| Own check-in / check-out | ✅ | ✅ | ✅ |
| Suppliers & purchase orders | ✅ | ✅ | view only |
| Reports view | ✅ | ✅ | ✅ |
| Reports CSV export | ✅ | ✅ | ✅ |
| Notifications read / clear | ✅ | ✅ | ✅ |
| Business settings & demo reset | ✅ | — | — |

---

## 5. Guided demo (must-work workflow)

Start from a clean dataset:

```bash
npm run reset
```

Then, as **Admin** (`admin@opera360.demo` / `Admin@123`):

1. Open **Overview**. Note **Total Products = 15**, **Low Stock Items = 4**, and **Rice = 50 units** (reorder level 40).
2. Go to **Inventory** and search for **Rice**. The row shows **50 units** with reorder level **40**.
3. Click the **Out** button on the Rice row (or row menu → **Stock Out**), enter **15**, confirm **Confirm Stock Out · 15 units**.
4. Rice becomes **35 units**, turns **Low Stock**, and the amber low-stock banner lists **Rice 35 / reorder 40**.
5. Open **Notifications**: a **Low stock: Rice** alert is present. Repeated stock-outs while it is still unresolved do not create duplicates.
6. Return to **Overview**: **Low Stock Items** is now **5** and the live activity feed shows the stock-out; the Inventory Movement chart includes the movement.
7. Refresh the browser — Rice is still **35 units** and the alert is still there, because everything is stored in SQLite.

Optional extras:

- Open the **Stock movements** tab to see the transaction with quantity `-15`, resulting balance `35`, user and timestamp.
- Sign in as **Staff** in a second browser window, record a stock-out, and watch the Admin dashboard/notifications update live.
- As **Manager**, correct an attendance record and show the audit trail.
- Advance a purchase order through to **Delivered** and show the product quantity increase.
- Export any report tab as CSV.

Reset the demo at any time with `npm run reset`.

---

## 6. Business rules

- **Low stock:** `quantity < reorder_level` (out of stock when `quantity <= 0`).
- **Stock operations:** stock in/out use positive quantities; adjustments are signed and require a note. Stock can never go negative.
- **Alerts:** one unresolved alert per issue/entity. Alerts resolve automatically when the condition clears; a new alert is created only if the issue re-occurs later.
- **Attendance:** shift start **09:15**; later check-ins are marked **Late**. Corrections require a reason and keep old value, new value, reason, manager and timestamp.
- **Supply chain:** order stages only move forward; **Delivered** orders cannot be edited or deleted and add the ordered quantity to stock with a Stock In transaction.
- **Delayed shipment:** an open order whose expected delivery date is before today.
- **Overdue follow-up:** a customer follow-up date before today.

---

## 7. Project structure

```
.
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── charts/        # chart tooltip/axis helpers
│   │   │   ├── inventory/     # product & stock modals
│   │   │   ├── layout/        # sidebar, topbar, background, account modal
│   │   │   ├── reactbits/     # animated React Bits components
│   │   │   └── ui/            # design-system primitives
│   │   ├── context/           # auth, socket/realtime, toasts, workspace
│   │   ├── lib/               # api.js, config.js (API/socket URLs), format helpers
│   │   └── pages/             # Login, Overview, Inventory, Customers,
│   │                          # Employees, SupplyChain, Notifications, Reports
│   ├── vite.config.js         # dev proxy for /api and /socket.io (dev only)
│   └── dist/                  # production build output (gitignored, built by `npm run build`)
├── server/
│   ├── src/
│   │   ├── routes/            # auth, dashboard, products, customers,
│   │   │                      # employees, suppliers, orders,
│   │   │                      # notifications, reports, settings
│   │   ├── config.js          # env config (PORT, HOST, JWT_SECRET, CORS), roles
│   │   ├── dashboard.js       # KPI + chart aggregation
│   │   ├── alerts.js          # alert generation/resolution + sweep
│   │   ├── realtime.js        # Socket.IO rooms/presence
│   │   ├── db.js              # SQLite connection + schema (env-driven DB path)
│   │   ├── seed.js            # deterministic demo data
│   │   └── index.js           # Express app, static client serving, Socket.IO, startup
│   └── data/                  # local SQLite files (gitignored)
├── render.yaml                # Render Blueprint: web service + persistent disk
├── .env.example               # environment variable template (no real secrets)
└── package.json               # npm workspaces + scripts
```

### Real-time events

Socket.IO rooms are scoped per business. The server emits, and the client subscribes to:

`inventory:updated`, `customers:updated`, `employees:updated`, `attendance:updated`, `suppliers:updated`, `orders:updated`, `users:updated`, `settings:updated`, `dashboard:update`, `activity:new`, `notification:new`, `notifications:changed`, `data:reset`, `presence:update`.

The UI also refreshes data after mutations, so a temporary socket disconnect never leaves stale numbers on screen.

### API summary

| Area | Endpoints |
| --- | --- |
| Health | `GET /api/health` (no auth) |
| Auth | `POST /api/auth/login`, `GET /api/auth/me`, `GET /api/auth/demo-accounts` |
| Dashboard | `GET /api/dashboard?from=&to=`, `GET /api/activity` |
| Products | `GET/POST /api/products`, `PUT/DELETE /api/products/:id`, `POST /api/products/:id/stock`, `GET /api/inventory/transactions` |
| Customers | `GET/POST /api/customers`, `PUT/DELETE /api/customers/:id`, `GET/POST /api/customers/:id/interactions` |
| Employees | `GET/POST /api/employees`, `PUT/DELETE /api/employees/:id`, `GET /api/attendance`, `GET /api/attendance/audit`, `POST /api/attendance/check-in`, `POST /api/attendance/check-out`, `POST /api/attendance/correct` |
| Supply chain | `GET/POST /api/suppliers`, `PUT/DELETE /api/suppliers/:id`, `GET/POST /api/orders`, `PUT/DELETE /api/orders/:id`, `PATCH /api/orders/:id/status` |
| Notifications | `GET /api/notifications`, `POST /api/notifications/:id/read`, `POST /api/notifications/read-all`, `DELETE /api/notifications` |
| Reports | `GET /api/reports?from=&to=&category=` |
| Settings | `GET /api/settings`, `PUT /api/settings/business`, `POST /api/admin/reset-demo` |

All endpoints except `/api/health` and login require `Authorization: Bearer <token>`.

---

## 8. Production deployment on Render

This repository includes a Render Blueprint (`render.yaml`) that provisions a single web
service with a persistent disk. Express serves the API, Socket.IO and the built React SPA on
one HTTPS origin, so the browser calls `/api` and Socket.IO on its own origin and no CORS or
`VITE_*` variables are needed.

### 8.1 Environment variables

| Variable | Required | Example / default | Purpose |
| --- | --- | --- | --- |
| `NODE_ENV` | Yes (Render) | `production` | Enables production mode; requires a strong `JWT_SECRET`; disables the demo secret fallback. |
| `JWT_SECRET` | **Yes in production** | generated random string (≥ 32 chars) | Signs login tokens and Socket.IO auth. Server refuses to start in production if missing, shorter than 32 chars, or equal to the demo fallback. Render Blueprint uses `generateValue: true`. |
| `OPERA360_DB` | Recommended | `/var/data/opera360.db` | Full path to the SQLite database file. The server creates missing parent directories automatically. |
| `OPERA360_DATA_DIR` | Optional | `/var/data` | Directory for the default `opera360.db` when `OPERA360_DB` is not set. |
| `PORT` | Injected by Render | Render sets it automatically (default `4000`) | HTTP port the server listens on. |
| `HOST` | Optional | `0.0.0.0` (default) | Bind address. The server binds `0.0.0.0` by default so Render can route traffic to it. |
| `JWT_EXPIRES_IN` | Optional | `7d` | Login token lifetime. |
| `CORS_ORIGIN` | Only for split deployments | e.g. `https://opera360.onrender.com` | Comma-separated browser origins allowed to call the API/Socket.IO cross-origin. Leave unset for single-service deployment. |
| `PUBLIC_URL` | Optional | `https://opera360.onrender.com` | Base URL used in startup logs. Render also provides `RENDER_EXTERNAL_URL`. |
| `VITE_API_URL` | Only for split deployments (build-time) | `https://opera360-api.onrender.com` | Client API origin. Leave **unset** for the single-service deployment (same-origin `/api`). |
| `VITE_SOCKET_URL` | Only for split deployments (build-time) | `https://opera360-api.onrender.com` | Client Socket.IO origin. Defaults to `VITE_API_URL`, then the page origin. |

See `.env.example` for a copy-ready template. Never commit a real `.env` or real secrets
(the file is gitignored, except the example template).

#### SQLite persistence

- Render's default filesystem is **ephemeral**: without a disk, the database is lost on every
  deploy, restart or spin-down. `render.yaml` therefore attaches a Render **persistent disk**
  mounted at `/var/data` and sets `OPERA360_DB=/var/data/opera360.db`.
- Persistent disks require a **paid instance type**; the Blueprint uses `plan: starter`.
- SQLite on a single disk is a **single-instance** store: keep exactly one instance and do not
  scale horizontally. Deploys briefly restart the service (the disk prevents zero-downtime
  deploys).
- If you only need a throwaway demo on the free plan, remove the `disk:` block and
  `OPERA360_DB` from the service; data will work while the instance is awake but will reset on
  redeploy/restart. For real production data, prefer a managed Postgres migration later.
- Local development keeps using `server/data/opera360.db` with no environment variables.

### 8.2 Deploy with the Render Blueprint (recommended)

1. **Push this repository to GitHub** (see [section 9](#9-github-push-commands)).
2. In the [Render Dashboard](https://dashboard.render.com), click **New + → Blueprint**.
3. Connect your GitHub account and select the `opera360` repository (branch `main`).
4. Render reads `render.yaml` and shows one web service, `opera360`:
   - Runtime: Node · Plan: Starter · Region: Oregon
   - Build command: `npm ci --include=dev && npm run build`
   - Start command: `npm start`
   - Health check path: `/api/health`
   - Disk: `opera360-data` mounted at `/var/data` (1 GB)
   - Env: `NODE_ENV=production`, `NODE_VERSION=22.12.0`, `JWT_SECRET` (auto-generated), `OPERA360_DB=/var/data/opera360.db`
5. Click **Apply**. Render installs dependencies (including Vite/Tailwind dev dependencies
   needed for the build), builds `client/dist`, attaches the disk, generates `JWT_SECRET` and
   starts the service.
6. Watch the deploy logs for lines similar to:

   ```
   🚀 OPERA360 API + realtime server running on https://opera360-xxxx.onrender.com (production, bound 0.0.0.0:10000)
      SQLite database: /var/data/opera360.db
      Socket.IO ready • background alert sweep every 60s
      Web app: served from client/dist
   ```

7. Open the service's `https://<service>.onrender.com` URL and verify:
   - `/api/health` returns `{"status":"ok", ...}`.
   - The login page loads and a demo login reaches the Overview dashboard with LIVE connected.
   - The [guided demo workflow](#5-guided-demo-must-work-workflow) works (Rice 50 → Stock Out 15 → 35, low-stock alert, dashboard updates, survives page refresh and a Render **Manual Deploy / Restart**).
   - Note: the first deploy creates and seeds the database. Later deploys reuse the database on the disk and do **not** re-seed.

### 8.3 Deploy manually without the Blueprint

If you prefer the Render Dashboard UI instead of a Blueprint:

1. **New + → Web Service**, connect the repository.
2. Runtime **Node**, Branch `main`, Region of choice, **Instance Type: Starter** (required for a disk).
3. Build Command: `npm ci --include=dev && npm run build`
4. Start Command: `npm start`
5. Health Check Path: `/api/health`
6. Add environment variables: `NODE_ENV=production`, `NODE_VERSION=22.12.0`, `JWT_SECRET` (generate a random value of at least 32 characters), `OPERA360_DB=/var/data/opera360.db`.
7. Add a disk: Name `opera360-data`, Mount Path `/var/data`, Size `1 GB`.
8. Deploy and verify the same checklist as above. Do not set `PORT` manually — Render injects it.

### 8.4 Split deployment (optional: separate static SPA and API)

The default single-service setup is recommended. If you host the SPA on a different origin
(Netlify/Vercel/Cloudflare Pages) and the API on Render:

- Build the client with `VITE_API_URL=https://<api-origin>` (and optionally `VITE_SOCKET_URL`)
  set as build-time environment variables. The client then calls
  `${VITE_API_URL}/api/...` and connects Socket.IO to `VITE_SOCKET_URL || VITE_API_URL`.
- On the API service set `CORS_ORIGIN=https://<spa-origin>` and keep `JWT_SECRET`,
  `OPERA360_DB`, `NODE_ENV=production`, and the persistent disk as above.
- Health check remains `GET /api/health`; Socket.IO is served at `/socket.io` on the API origin.

---

## 9. GitHub push commands

The repository is initialised on branch `main`. The `origin` remote in this workspace is still
the placeholder `https://github.com/YOUR_USERNAME/opera360.git` and nothing has been pushed.

```bash
cd /Users/girirajm/hackthon_1

# 1. Point origin at YOUR real GitHub repository (create an empty repo first — no README/gitignore)
git remote set-url origin https://github.com/<your-username>/opera360.git
#    (or add it if missing: git remote add origin https://github.com/<your-username>/opera360.git)

# 2. Confirm everything secret/private is ignored
git status --short
git check-ignore -v .env .env.production server/data/opera360.db client/dist/index.html

# 3. Push the existing commit(s) and the deployment commit
git push -u origin main
```

If GitHub asks for credentials, use a Personal Access Token or `gh auth login` (never commit
tokens). Only push after confirming the remote is yours — no force push is needed.

---

## 10. Verification performed

**Production-mode verification** was run against the real production bundle: `npm run build`
then `NODE_ENV=production PORT=4100 OPERA360_DB=/tmp/opera360-prod/data/opera360.db JWT_SECRET=<random> npm start`, using headless Chrome, the live API and the SQLite database:

- production guard: server refuses to start with missing, short, or demo-fallback `JWT_SECRET`; binds `0.0.0.0`; creates the nested `OPERA360_DB` directory; creates and seeds the DB once.
- static serving: `/` and deep links (`/inventory`) return the built SPA; unknown `/api/*` returns JSON 404; hashed assets send immutable cache headers while `index.html` revalidates.
- dashboard: KPIs from SQLite (15 products, 4 low stock, 12 customers, 8 present, 6 pending orders), three Recharts charts with data, LIVE indicator, activity feed.
- demo workflow: Rice 50 → Stock Out 15 → 35, `LOW_STOCK`, low-stock banner and Stock Out ledger row (`-15`, balance `35`), exactly one unresolved `Low stock: Rice` alert, dashboard KPI 4 → 5, browser refresh persists 35, live KPI/activity update in a second (Staff) session.
- inventory: add product with opening stock, Stock In (5 → 15), Stock Out (15 → 12), signed Adjustment (12 → 10), edit, delete, ledger entries and movements tab.
- customers: add with overdue follow-up → automatic overdue alert; log follow-up with a future date → alert resolves; interaction history; edit; delete; follow-ups tab.
- employees: register with auto ID, directory search, edit; Manager correction (reason, times) saved with audit trail record + UI display; Staff self check-out persisted and reflected live on another open Employees page.
- RBAC: Staff UI hides product/customer/supply-chain/employee management actions and shows only own check-out; Staff write API calls return 403; Manager can add products and raise purchase orders.
- supply chain: supplier add/delete, purchase order create (`PLACED`), advance to `PROCESSING` → `IN_TRANSIT`, deliver confirmation, order `DELIVERED`, Sugar stock +12 and Stock In transaction with PO reference; delayed-shipment alerts present from seeded orders.
- notifications: live arrival of `Low stock: Cooking Oil` on another open page, duplicate suppression while unresolved, mark one read, mark all read, clear history with confirmation, resolution and fresh alert after re-breaching the reorder level.
- reports: all five tabs render rows/charts; Last 7 days preset; category filter; Inventory and Stock Movement CSV downloads (in a standard browser session) contain real headers and data such as Rice.
- auth: profile menu account modal, sign out returns to login; mobile (390×844): overview/reports/notifications have no horizontal overflow, hamburger opens sidebar, navigation works and sidebar closes.
- persistence: after killing and restarting the production server with the same `OPERA360_DB` path, Rice stayed 35, Sugar 42, Cooking Oil 6, the delivered order and Test Staffer remained, and the service did not re-seed.

An earlier development-mode verification covered the same modules plus additional CRUD edge cases. No console or page errors were observed on tested flows.

---

## 11. Local website URLs

| URL | What runs there |
| --- | --- |
| `http://localhost:5173` | Vite dev server with proxy to the API (from `npm run dev`) |
| `http://localhost:4000` | Express API, Socket.IO and built SPA (from `npm start` / `npm run dev` backend) |
| `https://<service>.onrender.com` | Public Render deployment — **not yet deployed** from this workspace |

---

## 12. Notes and limitations

- **Not deployed yet:** no push to GitHub and no Render deployment has been performed. A public
  URL and deployment status can only be confirmed after you approve the push and create the
  Render Blueprint/service.
- The `origin` remote in this workspace points to the placeholder
  `https://github.com/YOUR_USERNAME/opera360.git`; replace it with your repository before pushing.
- **SQLite on Render requires a paid instance with a persistent disk** (configured in
  `render.yaml`). Without the disk, data is ephemeral. Use a single instance; do not scale
  horizontally. For larger production use, migrate to a managed database.
- This is a hackathon prototype with one demo business/workspace and no user-management screen.
  Passwords are bcrypt-hashed, but demo accounts and credentials are intentionally public on the
  login screen for judging — replace/remove them before handling real business data.
- In production `JWT_SECRET` is mandatory (≥ 32 chars, not the demo fallback); `render.yaml`
  generates it automatically. `CORS_ORIGIN` defaults to reflecting the request origin, which is
  only needed for optional split deployments.
- Use `npm run reset` before a fresh demo to restore the seeded state (Rice 50 / Sugar 30 /
  Cooking Oil 20, Rice reorder 40), or `POST /api/admin/reset-demo` as Admin.
- Stale unused theme files from an earlier iteration remain in a few component folders; they
  are not imported and do not affect the build or deployment.
