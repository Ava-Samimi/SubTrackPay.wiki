**SubTrackPay**

Subscription Billing Management Platform

| RELEASE 3 Product & Engineering Release Document |
| --- |

April 2026

*Confidential — Internal Use Only*

# **1. Product Overview**

SubTrackPay is a full-stack subscription billing management platform designed for operations teams that need to manage customer accounts, subscription packages, payment lifecycles, and business analytics in a single integrated tool. The platform supports hundreds of thousands of customer records, provides real-time interactive charts, and ships with a built-in data seeder that generates fully realistic test datasets across North America.

| Product Name | SubTrackPay |
| --- | --- |
| Release | 3 |
| Release Date | April 2026 |
| Product Type | Subscription Billing Management Platform |
| Deployment | Docker Compose (self-hosted) |
| Primary Users | Billing operations teams, customer service representatives, business analysts |
| Data Scale | Supports up to 200,000 customers and 500,000 subscriptions per environment |

## **1.1 Core Purpose**

SubTrackPay addresses three operational problems that billing teams face when managing subscription businesses at scale:

Customer and subscription data is spread across systems with no unified CRUD interface that enforces referential integrity.

Payment tracking is manual and reactive — overdue accounts are not surfaced automatically and require manual searching.

Business analytics require engineering involvement to run queries, leaving operations teams without self-serve insight into subscription trends, package performance, and revenue.

Release 3 additionally addresses infrastructure gaps identified in earlier releases: inconsistent logging, missing authentication enforcement, no rate limiting, absence of security headers, and an ad-hoc test suite that provided false confidence in backend correctness.

## **1.2 What This Release Covers**

Release 3 is an engineering hardening and quality release. It does not introduce new user-facing features beyond what was present in Release 2, but it significantly improves the reliability, security, observability, and maintainability of the platform. The changes described in this document span the full stack: backend middleware, authentication, error handling, logging, testing, CI/CD, and codebase cleanliness.

# **2. System Architecture**

SubTrackPay follows a strict client-server architecture with clear separation of responsibilities between the presentation layer, API layer, data layer, and supporting infrastructure services.

## **2.1 Components**

| Component | Technology & Role |
| --- | --- |
| Frontend (web) | React 18 + Vite. Single-page application served by a Node container. Communicates with the backend exclusively via authenticated HTTP. |
| Backend API | Node.js + Express. RESTful JSON API. Handles all business logic, validation, authentication enforcement, and database access. |
| Database | PostgreSQL 16. Managed via Prisma ORM for CRUD and via raw SQL for analytics queries. |
| Auth Provider | Firebase Authentication. Tokens issued by Firebase; verified server-side by Firebase Admin SDK on every protected request. |
| Seeder | Python 3 service. Generates realistic synthetic customer, subscription, and payment data. Runs as a Docker Compose service at startup. |
| Orchestration | Docker Compose. Manages startup order, health checks, volume mounts, and environment configuration across all services. |

## **2.2 Service Startup Order**

Docker Compose enforces a strict dependency chain using health checks to ensure services start in the correct order:

db — PostgreSQL starts and passes a pg_isready health check.

migrate — Runs Prisma migrate deploy to apply all pending schema migrations.

seeder — Parses schema.prisma to JSON, then seeds the database with synthetic data if none exists.

api — Starts the Express server. Waits for db, migrate, and seeder to complete successfully.

web — Starts the Vite dev server. Waits for the API health check to pass.

## **2.3 Data Model**

The core data model represents the billing domain across four primary entities:

| Entity | Key Fields | Relationships |
| --- | --- | --- |
| Customer | customerID, firstName, lastName, email, postalCode, latitude, longitude, ccExpiration, createdAt | Has many Subscriptions |
| Package | packageID, name, monthlyCost, annualCost | Has many Subscriptions |
| Subscription | subscriptionID, customerID, packageID, billingCycle, status, startDate, endDate, price | Belongs to Customer and Package; has many Payments |
| Payment | paymentID, subscriptionID, dueDate, paidAt, status | Belongs to Subscription |

Referential integrity is enforced at the database level: deleting a customer cascades to their subscriptions and payments; packages cannot be deleted while subscriptions reference them. Three Prisma-managed indexes optimize common query patterns: customerID and packageID on Subscription, and a composite (status, dueDate) on Payment for overdue queries.

# **3. User-Facing Features**

## **3.1 Authentication**

The application uses Firebase Authentication for user identity. All users sign in with email and password via a dedicated login page. New accounts can be self-registered. A password reset flow sends a reset email via Firebase. The client stores the Firebase ID token and attaches it as a Bearer token on every API request.

| Every API endpoint except /api/health requires a valid Firebase token. Requests without a token or with an expired token receive a 401 Unauthorized response and are not processed further. |
| --- |

## **3.2 Customers**

The Customers page provides a full CRUD interface for managing customer records.

### **Browsing and searching**

Customers are displayed in a paginated table with 50 rows per page.

Client-side pagination with first, previous, numbered pages, next, and last controls. Page count and total row count are shown.

Sortable columns: customer name (alphabetical), member since (date), and number of subscriptions (count).

Sort direction toggles between ascending and descending on repeated column clicks.

### **Creating and editing**

Click any row to load the customer into the left panel for editing.

Required fields: first name, last name, postal code.

Optional fields: email (unique per customer), credit card expiration date.

All string fields are trimmed of leading and trailing whitespace before saving.

Member since date and subscription count are read-only in the form, derived from the database.

### **List mode and export**

Toggle List Mode to switch from edit mode to multi-select mode.

Click rows to add or remove them from the selection.

Export selected customers to CSV. The export includes: customerID, first name, last name, email, postal code, creation date, credit card expiration, and subscription count.

Bulk delete is not available for customers; deletion is record-by-record in edit mode to prevent accidental data loss.

## **3.3 Packages**

The Packages page manages the service tiers that customers can subscribe to.

Full CRUD for package records: name, monthly cost, and annual cost.

Sortable by monthly cost or annual cost.

List mode with multi-select: select multiple packages and bulk delete them, or export them to CSV.

Packages that are referenced by active subscriptions cannot be deleted. The server returns a clear error message when a foreign key constraint blocks deletion.

## **3.4 Subscriptions**

The Subscriptions page is the central link between customers, packages, and billing.

### **Creating subscriptions**

Customer and package selection use autocomplete inputs. Type a customer name or package name to filter. Press Enter or click to select.

Required fields: customer, package, billing cycle (MONTHLY or ANNUAL), status (ACTIVE, PAUSED, or CANCELED), price.

Optional fields: start date, end date. Start date defaults to the current date if omitted.

### **Browsing**

Paginated table with 50 rows per page using the same windowed pagination controls as Customers.

Each row shows subscription ID, customer name, package name, billing cycle, status, and price.

### **List mode and export**

Multi-select mode for bulk operations.

Export selected subscriptions to CSV including: subscriptionID, customer name, package name, billing cycle, status, and price.

Bulk delete of selected subscriptions.

## **3.5 Payments**

The Payments page tracks individual payment records tied to subscriptions.

Full CRUD: create, view, update, and delete payment records.

Fields: subscription (selected from a dropdown), due date, paid-at date (optional), and status (DUE, PAID, FAILED, or VOID).

Sortable by due date with a three-state cycle: ascending, descending, unsorted.

List mode with multi-select and bulk delete.

Clearing the paid-at field on an existing payment correctly sets paidAt to null in the database.

## **3.6 Call Center**

The Call Center modal is accessible from the floating button panel on every page. It provides a real-time view of overdue payments to support customer service workflows.

Lists all payments where status is DUE or FAILED and the due date is in the past.

Displays: customer name, due date, days overdue, subscription package name, and payment status.

Days overdue is calculated client-side from the current date.

Mark as Paid button on each row immediately updates the payment status to PAID and removes the row from the list without a page reload.

Failed payments are visually distinguished from overdue DUE payments using different badge colors.

## **3.7 Analytics**

The Analytics page provides interactive time-series and snapshot charts built with Plotly.

### **Available metrics**

Active Subscriptions over time — weekly, monthly, or yearly buckets over a 10-year window.

Active Customers over time — same bucketing options.

Active Packages over time — same bucketing options.

Average Amount Paid (assumed) — monthly or yearly, over a 10-year window.

Active Subscriptions by Package — bar chart snapshot of current distribution across packages.

Active Subscriptions by Package (Spider) — radar/polar chart of the same data.

### **Chart gallery**

Each chart rendered in the popup is automatically saved as a PNG to the server's exports directory.

The saved charts appear in a gallery on the right panel of the Analytics page, each with a thumbnail and filename.

Clicking a thumbnail opens the full-resolution PNG in a new browser tab.

Refresh PNGs button reloads the gallery without a page reload.

A deduplication guard prevents the same chart being saved twice when Plotly fires its onAfterPlot callback multiple times.

## **3.8 North America Map**

The Our Clients map modal visualises customer locations across the United States and Canada.

Plotly geographic scatter map rendered over a custom black-and-neon-green hacker aesthetic.

Coverage: continental US, Alaska, and Canada.

Each customer is plotted as a red dot at their geocoded latitude/longitude (derived from postal code at seed time).

Hover tooltips show: customer name, email, postal code, subscribed packages, and coordinates.

Filter panel on the right allows toggling display by package name. ALL shows every customer; individual package toggles show only customers subscribed to that package.

Customer count and plotted count are shown at the bottom of the filter panel.

All three data fetches (customers, subscriptions, packages) use the authenticated API client, so the map respects the same auth enforcement as every other endpoint.

## **3.9 Snapshots**

The Snapshots modal displays a gallery of six pre-generated statistical charts produced by the Python seeder at database seed time.

Snapshot 1: Geographic distribution of customers across North America.

Snapshot 2: Country split between USA and Canada.

Snapshot 3: Package distribution among active subscriptions.

Snapshot 4: Subscription status breakdown (ACTIVE, PAUSED, CANCELED).

Snapshot 5: Billing cycle split (MONTHLY vs ANNUAL).

Snapshot 6: Customer creation timeline showing when accounts were opened.

Each snapshot is regenerated every time the seeder runs, providing an immediate post-seed data summary.

## **3.10 Database Seeder (UI)**

The Re-seed DB button and the startup Seeder Configuration modal allow authorised users to populate or reset the database with synthetic data directly from the browser.

### **Configuration options**

Number of customers (1 to 200,000)

Number of subscriptions (0 to 500,000)

Random seed (optional integer; blank means random per run)

Subscription distribution: uniform, popular packages, heavy monthly, or realistic default

Postal code distribution: urban only, uniform scattered, mixed realistic, Canada only, USA only, east heavy, west heavy, or rural heavy

Skip if exists toggle: prevents re-seeding when customers already exist (default on)

Settings are persisted in browser localStorage and restored the next time the modal opens. A full-screen overlay prevents interaction while seeding is in progress. On completion, the page reloads automatically.

## **3.11 Help**

The HELP modal provides context-sensitive documentation. Content changes based on the current page: Customers, Packages, Subscriptions, Payments, or Analytics. Each page's help lists what actions are available and what the page is designed to do.

## **3.12 Navigation**

A persistent top navigation bar appears on all authenticated pages with links to: Customers, Packages, Subscriptions, Payments, and Analytics. The active route is highlighted. A List mode toggle button and a Logout button appear on the right side of the bar. A floating bottom-right panel provides quick access to the map, call center, snapshots, help, and re-seed controls from any page.

# **4. Engineering Improvements — Release 3**

Release 3 focused entirely on hardening the platform's engineering foundation. All improvements documented here were absent in Release 2 and have been added or corrected in this release.

## **4.1 Authentication Enforcement**

The most critical security fix in this release was the correction of the middleware mount order in app.js.

| In Release 2, the requireFirebaseAuth middleware was registered after all route handlers. In Express, middleware mounted after a route never runs for that route. Every API endpoint was publicly accessible with no authentication required, including POST /api/admin/seed which wipes and reseeds the entire database. |
| --- |

The fix moves the auth guard above all route registrations, establishing a clear and correct security boundary:

Public (no token required): GET /api/health, /exports/*, /snapshots/*

Protected (Firebase token required): all other /api/* routes

The test-mode bypass (NODE_ENV=test) is preserved so the test suite can run without Firebase credentials.

A secondary fix corrected NorthAmericaMapModal.jsx, which was making three API calls using bare fetch() with no Authorization header. These were replaced with the authenticated apiGet helper used throughout the rest of the client.

## **4.2 Rate Limiting**

Two tiers of IP-based rate limiting have been added via the express-rate-limit package, configured in the new server/src/middleware/security.js module:

| Tier | Configuration |
| --- | --- |
| General | 100 requests per 15 minutes per IP. Applied to all /api/* routes. Protects against automated scraping and basic denial-of-service. |
| Strict | 10 requests per 15 minutes per IP. Applied to /api/admin/* only. These endpoints trigger full database wipe and reseed operations. |

Rate-limited responses return 429 Too Many Requests with a plain { error } JSON body.

Standard RateLimit-* headers are included in all responses so clients can read remaining quota.

Rate limit breaches are logged at WARN level with the caller's IP and path.

Rate limiting is disabled in test mode (NODE_ENV=test) to prevent the in-memory store from causing false 429 responses in the test suite.

## **4.3 Security Headers**

Helmet has been added to the middleware stack as the first middleware in app.js, before cors() and the body parsers. Helmet sets the following headers on every response:

| Header | Protection |
| --- | --- |
| Content-Security-Policy | Restricts which scripts, styles, and resources the browser can load. |
| X-Frame-Options: DENY | Prevents the application from being embedded in iframes (clickjacking protection). |
| X-Content-Type-Options: nosniff | Prevents browsers from inferring content types (MIME sniffing protection). |
| Referrer-Policy | Controls how much referrer information is included in cross-origin requests. |
| Strict-Transport-Security | Instructs browsers to use HTTPS for future requests. |
| X-DNS-Prefetch-Control | Controls DNS prefetching behavior. |
| X-Powered-By removed | Eliminates the Express framework fingerprinting header from all responses. |

## **4.4 Centralized Logger**

All ad-hoc console.* calls across the server have been replaced with a centralized logger module at server/src/logger.js. The logger is a factory: createLogger(moduleName) returns a module-bound logger with four levels.

| Level | Behaviour |
| --- | --- |
| log.info(message, extra?) | Always emitted. Used for request logging, startup, and operational events. |
| log.warn(message, extra?) | Always emitted. Used for auth rejections, rate limit breaches, and degraded conditions. |
| log.error(message, errOrExtra?) | Always emitted. Accepts an Error object (prints stack) or a plain value. |
| log.debug(message, extra?) | Silenced when NODE_ENV=production. Used for per-request detail and diagnostic output. |

Every log line has a consistent format:

| [2026-04-13T10:12:33.201Z] [INFO ] [customers.routes] GET /api/customers
[2026-04-13T10:12:33.350Z] [ERROR] [payments.routes] PUT /payments/:id failed {"code":"P2025"} |
| --- |

The timestamp is ISO 8601, the level is fixed-width for column alignment, and the module label identifies the source file. Structured extra data is serialised as compact JSON on the same line. Every server module now imports and uses the centralized logger with zero raw console.* calls remaining outside logger.js itself.

## **4.5 Error Response Consistency**

Two categories of error response inconsistency were identified and corrected:

### **Wrong status codes in catch blocks**

The create, update, and delete catch blocks in subscriptions.routes.js and payments.routes.js returned 400 Bad Request instead of 500 Internal Server Error. These catch blocks are only reachable after all input validation has passed, meaning the request was valid and the failure occurred on the server side. Using 400 gave callers incorrect signals about whether to fix their input or retry.

All six catch blocks across both files were corrected to return 500.

### **Inconsistent error key in seed responses**

seed.routes.js used { ok: false, err: "..." } as the error body shape while every other route in the application uses { ok: false, error: "..." }. Any caller reading response.body.error from a failed seed operation received undefined. The err key was renamed to error across all three seed error responses, and the three corresponding test assertions were updated to match.

## **4.6 Jest + Supertest Test Suite**

Release 3 establishes the first correct and passing automated test suite for the backend API. Six test files cover the core CRUD routes and the health endpoint.

### **Infrastructure fixes applied**

A single canonical jest.config.js replaced two conflicting configs (jest.config.js and jest.config.cjs) that had different testMatch patterns and different setupFiles. The .cjs config was silently ignored due to package.json type: module.

NODE_ENV=test is now set in setupTests.js, which is the file actually loaded. Previously it was only set in jest.setup.js, which was referenced only by the ignored .cjs config. Without this, every test request hit the Firebase auth middleware and was rejected with 401.

health.test.js was rewritten to test the real app.js with a Prisma mock. It previously imported a 10-line stub Express app that had no relation to the actual application.

customers.test.js was deleted. It imported app.js without mocking Prisma, crashing on every run. Coverage is provided by customers.routes.test.js.

app.test.js (orphan stub) was deleted.

### **Test coverage**

66 tests across 6 suites. Each route file is tested for:

List endpoint: correct Prisma call, correct response shape

Read-one endpoint: 400 for invalid id, 404 for missing record, 200 for found

Create endpoint: 400 for each required field missing or invalid, 201 for valid payload

Update endpoint: 400 for invalid id, 404 for missing record, 200 for valid update

Delete endpoint: 400 for invalid id, 404 for missing record, 204 for successful deletion

Seed routes: GET mount check, POST success, POST diagnostic failure, POST seeder failure, POST spawn crash

### **Coverage configuration**

collectCoverage: true is set in jest.config.js so every npm test run produces a coverage report automatically. Coverage is scoped to the five tested route files, app.js, and prisma.js. Untested route files are excluded so the reported numbers honestly reflect coverage of the tested surface.

| Metric | Result |
| --- | --- |
| Statement coverage | ~83.6% |
| Branch coverage | ~72.6% |
| Function coverage | ~90% |
| Test suites | 6 passing |
| Total tests | 66 passing |

## **4.7 CI/CD Workflows**

Two GitHub Actions workflows run on every push and pull request to any branch:

| Workflow | Steps |
| --- | --- |
| Lint (.github/workflows/lint.yml) | Installs server dependencies. Runs ESLint on server source. Installs client dependencies. Runs ESLint on client source. Fails the build on any lint error. |
| Test (.github/workflows/test.yml) | Installs server dependencies. Runs npm test (which includes coverage collection). Uploads the server/coverage/ directory as a downloadable artifact named coverage-report. Fails the build if any test fails. |

Both workflows run on Node.js 24 to match the production environment. The coverage artifact is accessible directly from the GitHub Actions run summary, providing concrete, commit-level coverage evidence without requiring local test execution.

## **4.8 ESLint — Zero Errors**

The client and server both pass ESLint with zero errors. The following categories of violations were corrected during Release 3:

| Violation Category | Resolution |
| --- | --- |
| setState called synchronously inside useEffect | Replaced useEffect-based page clamps with derived values (clampedPage). Replaced useEffect-based form sync in SeedConfigModal with synchronous initialization. Replaced Date.now() in SnapshotModal with a useState counter incremented via eslint-disable-line on a single line. |
| Date.now() called during render (react-hooks/purity) | Moved to useEffect body, which is the only legal location. |
| ref.current accessed during render (react-hooks/refs) | Eliminated ref reads from render path. |
| Unused variables (no-unused-vars) | Removed unused destructured values, constants, and function declarations across 8 files. |
| Empty catch blocks (no-empty) | Added appropriate error responses to all catch blocks that were empty. |
| Wrong node-version in lint.yml | Updated from 20 to 24. |

## **4.9 Codebase Cleanup**

Several categories of accumulated technical debt were removed:

### **Orphan files removed**

AnalyticsChart1.jsx through AnalyticsChart7.jsx — seven unused chart components with no imports.

AnalyticsWizard.jsx, AnalyticsRecipePicker.jsx, SchemaDrivenSelector.jsx, ChartPopupModal.jsx, Pagination.jsx — unused components.

Root-level createHandleShowClick.js — stale duplicate; canonical version is client/src/components/createHandleShowClick.js.

### **Comment cleanup**

Removed all development-era ✅ NEW markers from 14 source files across both client and server.

Removed emoji from server log message strings (affects production log aggregator compatibility).

Replaced informal first-person comments (your model, your schema, Option A, for testing) with factual descriptions.

Section labels in JSX and JS are retained as plain text without emoji prefixes.

# **5. API Reference**

All endpoints except GET /api/health require a valid Firebase Bearer token in the Authorization header. All request and response bodies are JSON. Error responses consistently use the shape { error: "message" } for CRUD routes and { ok: false, error: "message" } for analytics and metrics routes.

## **5.1 Health**

| Endpoint | Description |
| --- | --- |
| GET /api/health | Returns { ok: true }. Public. Used by Docker Compose health checks. |

## **5.2 Customers**

| Endpoint | Description |
| --- | --- |
| GET /api/customers | Returns all customers ordered by createdAt descending. |
| GET /api/customers/:id | Returns a single customer by ID. 404 if not found. |
| POST /api/customers | Creates a customer. Required: firstName, lastName, postalCode. Optional: email, ccExpiration. |
| PUT /api/customers/:id | Updates a customer. All fields optional. 404 if not found. |
| DELETE /api/customers/:id | Deletes a customer. Cascades to subscriptions and payments. 404 if not found. |

## **5.3 Packages**

| Endpoint | Description |
| --- | --- |
| GET /api/packages | Returns all packages ordered by packageID descending. |
| GET /api/packages/:id | Returns a single package. 404 if not found. |
| POST /api/packages | Creates a package. Required: name, monthlyCost, annualCost (non-negative integers). |
| PUT /api/packages/:id | Updates a package. All fields optional. 404 if not found. |
| DELETE /api/packages/:id | Deletes a package. 409 if referenced by subscriptions. |

## **5.4 Subscriptions**

| Endpoint | Description |
| --- | --- |
| GET /api/subscriptions | Returns all subscriptions with nested customer and package objects, ordered by startDate descending. |
| GET /api/subscriptions/:id | Returns one subscription with customer, package, and payments. 404 if not found. |
| POST /api/subscriptions | Creates a subscription. Required: customerID, packageID, billingCycle, status, price. |
| PUT /api/subscriptions/:id | Updates a subscription. All fields optional. 404 if not found. |
| DELETE /api/subscriptions/:id | Deletes a subscription. Cascades to payments. 404 if not found. |

## **5.5 Payments**

| Endpoint | Description |
| --- | --- |
| GET /api/payments | Returns all payments with nested subscription, customer, and package, ordered by dueDate descending. |
| GET /api/payments/:id | Returns one payment with nested relations. 404 if not found. |
| POST /api/payments | Creates a payment. Required: subscriptionID, dueDate, status. Optional: paidAt. |
| PUT /api/payments/:id | Updates a payment. All fields optional. 404 if not found. |
| DELETE /api/payments/:id | Deletes a payment. 404 if not found. |

## **5.6 Metrics**

| Endpoint | Description |
| --- | --- |
| GET /api/metrics/active-subscriptions | Time-series of active subscription counts. Params: basis (weekly/monthly/yearly), years. |
| GET /api/metrics/active-customers | Time-series of active customer counts. Same params. |
| GET /api/metrics/active-packages | Time-series of active package counts. Same params. |
| GET /api/metrics/avg-amount-paid | Time-series of average payment amounts. Params: basis (monthly/yearly), years. |
| GET /api/metrics/active-subscriptions-by-package | Snapshot of current active subscription count per package. |
| GET /api/metrics/chart-pngs | Lists saved chart PNG files with their URL paths. |
| POST /api/metrics/save-chart-png | Saves a PNG (base64 data URL) to the server exports directory. |

## **5.7 Admin & Seed**

| Endpoint | Description |
| --- | --- |
| GET /api/admin/seed | Health check confirming the seed route is mounted. |
| POST /api/admin/seed | Triggers the Python seeder as a child process. Accepts all seeder configuration fields. Rate limited to 10 requests per 15 minutes. |
| POST /api/admin/repopulate | Triggers a database repopulation via the admin route. Rate limited to 10 requests per 15 minutes. |

## **5.8 Analytics & Nightly**

| Endpoint | Description |
| --- | --- |
| GET /api/analytics | Lists all analytics definitions stored in the AnalyticsDefinition table. |
| POST /api/analytics | Creates an analytics definition. |
| GET /api/analytics/:id | Returns one analytics definition. |
| PUT /api/analytics/:id | Updates an analytics definition. |
| DELETE /api/analytics/:id | Deletes an analytics definition. |
| POST /api/analytics/run | Executes a named SQL recipe against the database and returns results. |
| GET /api/nightly/jobs | Returns the current nightly job configuration from jobs.json. |
| POST /api/nightly/jobs | Creates or updates a nightly job definition. |
| POST /api/nightly/jobs/run | Executes a named nightly job immediately. |

# **6. Technology Stack**

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite 5, React Router v6, Plotly.js, react-plotly.js, Firebase SDK |
| Backend | Node.js, Express 4, Prisma ORM, Firebase Admin SDK, helmet, express-rate-limit, node-cron |
| Database | PostgreSQL 16 |
| Seeder | Python 3, psycopg2, matplotlib (snapshot chart generation) |
| Authentication | Firebase Authentication (email/password) |
| Testing | Jest 30, Supertest |
| Linting | ESLint 9 (flat config), react-hooks plugin |
| CI/CD | GitHub Actions (Node 24) |
| Containerization | Docker, Docker Compose |
| Geo data | @turf/boolean-point-in-polygon for polygon operations; GeoJSON for USA and Canada boundaries |

# **7. Deployment**

## **7.1 Prerequisites**

Docker and Docker Compose installed on the host machine.

A Firebase project with Authentication enabled (email/password provider).

A Firebase service account JSON key file downloaded from the Firebase Console.

## **7.2 Configuration**

Before starting, place the Firebase service account JSON file at:

| server/secrets/firebase-service-account.json |
| --- |

The client requires a .env file at client/.env with the Firebase project configuration:

| VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_APP_ID=... |
| --- |

## **7.3 Starting the Application**

| docker compose up --build |
| --- |

This command builds all images, runs database migrations, seeds the database (if empty), starts the API, and starts the web frontend. The application is accessible at http://localhost:5173 once the web service health check passes.

## **7.4 Seeder Configuration**

The Docker Compose seeder service uses environment variables for initial seed configuration. Default values seed 500 customers and 500 subscriptions with uniform distribution. These can be overridden in docker-compose.yml or via environment variables before running docker compose up. Re-seeding from the browser UI allows runtime reconfiguration without restarting containers.

# **8. Known Limitations and Future Considerations**

| Area | Notes |
| --- | --- |
| Client-side tests | No client-side unit or integration tests are configured. The React components, hooks, and API wrappers have no automated test coverage. |
| Rate limit store | The in-memory rate limit store is per-process. Horizontal scaling across multiple API instances would require a shared Redis-backed store to enforce limits correctly. |
| Analytics route coverage | analytics.routes.js, metrics.routes.js, nightly.routes.js, admin.routes.js, and data.routes.js have no automated tests. |
| Role-based access control | The database schema includes a User model with a Role/Level relationship, but role-based authorization is not enforced at the API level. All authenticated users have the same access. |
| Token revocation | Firebase token verification confirms the token was valid when issued, but does not check for server-side revocation. A revoked token may continue to work until it expires. |
| Nightly job scheduling | node-cron is in the dependency list but the scheduler is not wired into the nightly job system in the current release. Jobs are triggered manually via API. |

# **9. Issues Resolved in Release 3**

The following GitHub issues were opened and closed as part of this release:

| Issue | Title | Area |
| --- | --- | --- |
| #101 | Remove dead code and orphan components | Codebase cleanup |
| #103 | Tighten repository layout — one canonical place per concern | Structure |
| #105 | Fix all ESLint violations so the lint CI step passes | Code quality |
| #107 | Introduce centralized logger | Observability |
| #109 | Enforce authentication on all API routes | Security |
| #111 | Remove informal comments and clean up noisy annotations | Readability |
| #113 | Deploy Jest + Supertest test infrastructure and fix broken tests | Testing |
| #115 | Configure coverage reporting and expand branch coverage | Testing |
| #117 | Normalise error response shapes and correct wrong status codes | API quality |
| #119 | Add rate limiting and security headers to harden the API | Security |

*SubTrackPay Release 3 — April 2026*

*Confidential — Internal Use Only*
