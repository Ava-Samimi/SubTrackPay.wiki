# Run to Final Release  
### Billing / SubTrackPay Development History

This document records the **concrete technical changes** that occurred while preparing the Billing application for its final production release.

Only **implemented and verified work** is documented here.

---

# 1. Expanding the Data Model  
## Adding Fields to `Customer` and `Package`

---

### Changes to the `Customer` Model

A required geographic field was added:

- `postalCode`

**Reason for the change:**

- enables realistic customer data generation during seeding  
- supports analytics queries that depend on customer location grouping  
- aligns the schema with the structure already expected by parts of the codebase  

**Technical updates performed:**

- Prisma schema updated  
- Prisma Client regenerated  
- seeding logic updated to populate the new field  

---

### Changes to the `Package` Model

- field 'Name' was added   

---

# 2. Runtime Seeding and In-App Reseeding  
## Moving Seeding to Application Startup and Enabling Reseed During Execution

### Context

Previously, database seeding occurred **outside the running application**, typically as part of:

- manual commands  
- migration/reset workflows  
- development setup steps  

This created friction during testing because:

- the application depended on an **externally prepared database state**  
- reseeding required **stopping the app and rerunning commands**  
- rapid iteration on synthetic data distributions was slow  

---

### Implemented Change: Seeding After Application Startup

Seeding was moved into the **application runtime flow**, so that:

- the database can be seeded **automatically when the app starts**  
- a valid working dataset exists **without manual preparation**  
- development environments become **self-initializing**

This required:

- integrating seeding execution into the server startup lifecycle  
- ensuring seeding runs safely against the current Prisma schema  
- preventing runtime crashes caused by missing data  

---

### Implemented Change: Ability to Reseed While the App Is Running

Support was added for **triggering a reseed during application execution**, without stopping the server.

This enables:

- rebuilding the database state **on demand**  
- immediately testing new synthetic datasets  
- continuing development workflows **without restarting services**

Key technical outcome:

> The database lifecycle is now **controlled from within the running application**,  
> rather than from external CLI-only operations.

---

# 3. Deployment to subtrackpay.com (Points 1–6)

### 1) Initial Objective
Deploy **SubTrackPay** from a localhost-only setup to a publicly accessible production deployment under:

- **https://subtrackpay.com**

This required moving away from direct port access and localhost assumptions toward domain-based routing and HTTPS.

---

### 2) Core Architectural Changes Required for Deployment
Moving to a real domain revealed several local-only assumptions that had to be corrected:

- API calls could no longer rely on `localhost` or Docker-only hostnames (`http://api`)
- HTTPS required eliminating mixed-content (HTTP calls from an HTTPS page)
- Traffic needed a single public entry point with controlled routing

---

### 3) API Path Wiring Changes
Initially, the frontend used API bases such as:

- `http://localhost:3001`
- `http://api`

These fail in production because:
- browsers can’t resolve Docker service names
- mixed HTTP/HTTPS requests are blocked
- hardcoded ports bypass the reverse proxy

**Solution:**
- Standardized the frontend API base to a relative path:

```env
VITE_API_BASE_URL=/api

### 4) Introducing Nginx as Reverse Proxy

To support domain routing and HTTPS, Nginx was introduced to:
- terminate TLS (HTTPS)
- provide one public entry point on 80/443
- route paths to internal services:
/ → frontend
/api/ → backend API

- eliminate direct public exposure of internal service ports

### 5) Final Production Routing Model

The final routing layout is:
- https://subtrackpay.com/ → frontend (internal)

https://subtrackpay.com/api/... → API (internal)

- This made the app work consistently under the domain and removed local-only assumptions.

### 6) Docker Networking Adjustments for Security

- To prevent public access to internal services, Docker port exposure was tightened:
API bound to localhost only:
- 127.0.0.1:3001:3001

Web dev server bound to localhost only:
- 127.0.0.1:5173:5173

- Postgres no longer published publicly (internal Docker network only)

- This ensured that only Nginx (80/443) is public-facing.
