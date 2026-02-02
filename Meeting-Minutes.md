---------------
## Meeting #1 – Project Kickoff & Proposal
**Date:** December 20, 2025  
**Time:** 2:00 PM – 4:00 PM  
**Location:** Online (Discord)  
**Type:** Project Sync & Planning  

### Attendees
- Ava Samimi | 40048117 | Ava-Samimi  
- Mustafa Mohamed | 40201893 | Mustafa-M422  

### Absent
- None

### Note Taker
- Ava Samimi (Google Docs)

---

### Objectives
- Finalize project topic
- Agree on initial scope
- Select official tech stack

---

### Key Decisions
- **Project Topic Defined:**  
  *SubTrackPay* — a web application for tracking recurring subscriptions and bills (monthly, yearly, or custom cycles).
- Decision to include a **Synthetic Data Engine** to generate realistic subscription and billing data for demos and testing.
- Official tech stack agreed upon.

---

### Official Tech Stack (Initial)

#### Backend
- Node.js
- Express
- Prisma ORM
- PostgreSQL

#### Frontend
- React (Vite)

#### DevOps & Quality
- Docker Compose
- GitHub Actions (CI)
- Jest + Supertest
- Structured logging & metrics

---

### Task Allocation
- **Ava:** README, proposal formatting, user stories  
- **Mustafa:** Wiki, diagrams, personas  
- **Both:** Environment setup

---

### Progress After Meeting (Linked to Commits)
- Repository initialized
- Initial README committed  
- Core entities identified (Customer, Package, Subscription, Payment)

Related commits:
- `Update README.md`
- `Add files via upload`
- `Create txt.txt`

---

## Meeting #2 – Scope Refinement & Proposal Update
**Date:** December 25, 2025  
**Time:** 4:00 PM – 6:00 PM  
**Location:** Online (Discord)

---

### Objective
Refine project scope to increase complexity and align with capstone expectations.

---

### Key Decisions
- Shift from a **simple personal tracker** to a **business-oriented subscription & billing platform**
- Updated project description to support:
  - Customers
  - Subscriptions & Packages
  - Billing cycles
  - Payment status & history

---

### Task Allocation
- **Ava:** Update README and user stories (professor format)
- **Mustafa:** Update Wiki, revise diagrams, personas
- **Both:** Issue planning

---

### Progress After Meeting (Linked to Commits)
- README updated to reflect new scope
- Wiki structure expanded
- CI groundwork prepared

Related commits:
- `Update README.md`
- `Merge pull request #38 from Ava-Samimi/feature/update-commit`

---

## Meeting #3 – Authentication & Client Flow Planning
**Date:** January 3, 2026  
**Time:** 3:00 PM – 5:00 PM  
**Location:** Online (Discord)

---

### Objective
Plan authentication flow and client–server security model.

---

### Key Decisions
- Use **Firebase Authentication** for client login
- Protect API routes using Firebase token verification
- Introduce AuthGate on frontend
- Centralize logout functionality

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `Introduce Firebase authentication guard for API`
- `Add AuthGate and Firebase token auth for client requests`
- `Add client login page and hook into auth flow`
- `Add reusable logout button component`
- `Add logout action to entity pages`

---

## Meeting #4 – Synthetic Data Engine & CI Integration
**Date:** January 5, 2026  
**Time:** 2:00 PM – 4:00 PM  
**Location:** Online (Discord)

---

### Objective
Finalize approach for realistic testing, demos, and CI quality control.

---

### Key Decisions
- Implement a **Synthetic Data Seeder** for subscriptions and payments
- Enable payment failures, retries, and due-date logic
- Add GitHub Actions CI for linting and validation

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `Implement synthetic data seeder core`
- `Add seeder entry scripts and dependencies`
- `Configure Docker seeder for synthetic data initialization`
- `Add payments-due generation and validation`
- `Add GitHub Actions CI for lint`
- `Fix CI: remove npm cache (no root lockfile)`

---

## Meeting #5 – UI Refinement & UX Polish
**Date:** January 7, 2026  
**Time:** 4:30 PM – 5:30 PM  
**Location:** Online (Discord)

---

### Objective
Improve frontend usability and consistency.

---

### Key Decisions
- Refactor login page styling
- Improve visual consistency
- Separate styling from logic

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `feat(login): add centered login layout`
- `refactor(login): extract styles into reusable object`
- `style(login): apply dark theme card design and input styling`

---

## Overall Project Status
- Authentication flow complete
- Synthetic data engine implemented
- CI pipeline active
- UI refactor in progress
- Wiki & documentation actively maintained

---

## Meeting #6 – Post-UI Review & Next Phase Planning
**Date:** January 7, 2026  
**Time:** 6:00 PM – 6:45 PM  
**Location:** Online (Discord)  
**Type:** Progress Review & Planning  

---

### Objective
Review progress after UI refinement work and define priorities for the next development phase.

---

### Key Decisions
- Confirm UI refactor completion for authentication and entity pages
- Transition focus toward data realism, analytics, and reporting features
- Begin planning analytics data requirements and schema extensions

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `feat(login): add centered login layout`
- `refactor(login): extract styles into reusable object`
- `style(login): apply dark theme card design and input styling`
- `Merge pull request #54 from Ava-Samimi/feature/login-ui-refactor`

---

## Meeting #7 – Mid-January Analytics & Data Strategy Sync
**Date:** January 15, 2026  
**Time:** 3:00 PM – 4:30 PM  
**Location:** Online (Discord)  
**Type:** Architecture & Feature Planning  

---

### Objective
Define analytics scope and align backend data modeling with frontend visualization needs.

---

### Key Decisions
- Introduce a dedicated analytics data layer
- Extend synthetic data engine to support analytics scenarios
- Add initial analytics metrics:
  - Subscription counts
  - Payment status distribution
  - Time-based trends
- Plan reusable analytics hooks for frontend consumption

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `feat(db): add analytics schema and updated seeders`
- `feat(api): implemented analytics routes and updated app entry`
- `feat(client): add analytics hooks`
- `feat(client): add analytics chart components and data`

---

## Meeting #8 – Analytics Dashboard Iteration & UI Alignment
**Date:** January 25, 2026  
**Time:** 2:00 PM – 3:30 PM  
**Location:** Online (Discord)  
**Type:** Iterative Refinement  

---

### Objective
Refine analytics dashboard functionality and align UI behavior across entity pages.

---

### Key Decisions
- Standardize list-mode behavior across subscriptions, packages, and customers
- Replace local fetch logic with centralized API helpers
- Improve labeling, headers, and navigation consistency across entities

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `feat(analytics): refactor subscriptions page with unified hook, list mode, and UI polish`
- `feat(client): polish subscriptions page UI and list mode display`
- `refactor(packages): replace local fetch logic with apiGet/apiFetch`
- `feat(packages): add EntityLeftHeader and improve package labeling`

---

## Meeting #9 – Release Preparation & Feature Consolidation
**Date:** January 29, 2026  
**Time:** 1:00 PM – 2:30 PM  
**Location:** Online (Discord + GitHub)  
**Type:** Release Readiness Review  

---

### Objective
Prepare Release 2 by consolidating analytics, UI refinements, and API extensions.

---

### Key Decisions
- Consolidate analytics work through staged pull requests
- Finalize subscriptions, packages, and payments pages
- Ensure database migrations and export utilities are aligned

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `feat(api): add data routes for JSON files and db schema endpoint`
- `feat(data): add Prisma schema to JSON export utility`
- `refactor(packages): align list-mode API with customers page`
- `updating payments pages (proper hooks, refactoring)`

---

## Meeting #10 – Release Extension & Timeline Alignment
**Date:** January 30, 2026  
**Time:** 12:00 PM – 1:30 PM  
**Location:** Online (Discord + Email)  
**Type:** Timeline Adjustment & Quality Assurance  

---

### Objective
Assess overall project readiness and adjust timeline to preserve delivery quality.

---

### Key Decisions
- Proceed with Release 2 feature completion
- Request a short extension to complete analytics validation and UI polish
- Maintain full project scope while improving reliability and documentation

---

### Extension Outcome
- Extension officially approved by Professor Peter Rigby
- Additional time allocated for:
  - Analytics validation
  - UI and UX polish
  - Synthetic data reliability
  - Documentation alignment

---

### Progress After Meeting (Linked to Commits)
Related commits:
- `Merge pull request #75 from Ava-Samimi/feat/analytics-dashboard`
- `Merge pull request #78 from Ava-Samimi/feat/analytics-dashboard`
- `Merge pull request #79 from Ava-Samimi/feat/packages-page`
- `Merge pull request #80 from Ava-Samimi/release-2-features`

---

## Updated Project Status (End of January)
- Authentication & authorization complete
- Synthetic data engine extended and stable
- Analytics dashboard implemented and integrated
- UI consistency across entities achieved
- CI pipeline active and reliable
- Documentation and validation in final progress

---

## Next Planned Meeting
**Date:** February 2, 2026  
**Focus:**
- Final testing & validation  
- Documentation review  
- Demo readiness and submission checklist  
