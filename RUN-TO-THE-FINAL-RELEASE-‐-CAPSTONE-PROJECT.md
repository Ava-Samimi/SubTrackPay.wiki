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
