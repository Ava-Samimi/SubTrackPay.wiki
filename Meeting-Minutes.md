
---------------
## 📅 Meeting #1 – Project Kickoff & Proposal
**Date:** December 20, 2025  
**Time:** 2:00 PM – 4:00 PM  
**Location:** Online (Discord)  
**Type:** Project Sync & Planning  

### 👥 Attendees
- Ava Samimi | 40048117 | Ava-Samimi  
- Mustafa Mohamed | 40201893 | Mustafa-M422  

### 👥 Absent
- None

### 🧾 Note Taker
- Ava Samimi (Google Docs)

---

### 🎯 Objectives
- Finalize project topic
- Agree on initial scope
- Select official tech stack

---

### 📝 Key Decisions
- **Project Topic Defined:**  
  *SubTrackPay* — a web application for tracking recurring subscriptions and bills (monthly, yearly, or custom cycles).
- Decision to include a **Synthetic Data Engine** to generate realistic subscription and billing data for demos and testing.
- Official tech stack agreed upon.

---

### 🛠️ Official Tech Stack (Initial)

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

### 📌 Task Allocation
- **Ava:** README, proposal formatting, user stories  
- **Mustafa:** Wiki, diagrams, personas  
- **Both:** Environment setup

---

### 🔧 Progress After Meeting (Linked to Commits)
- Repository initialized
- Initial README committed  
- Core entities identified (Customer, Package, Subscription, Payment)

📎 Related commits:
- `Update README.md`
- `Add files via upload`
- `Create txt.txt`

---

## 📅 Meeting #2 – Scope Refinement & Proposal Update
**Date:** December 25, 2025  
**Time:** 4:00 PM – 6:00 PM  
**Location:** Online (Discord)

---

### 🎯 Objective
Refine project scope to increase complexity and align with capstone expectations.

---

### 📝 Key Decisions
- Shift from a **simple personal tracker** to a **business-oriented subscription & billing platform**
- Updated project description to support:
  - Customers 👤
  - Subscriptions & Packages 📦
  - Billing cycles 📆
  - Payment status & history 💳

---

### 📌 Task Allocation
- **Ava:** Update README and user stories (professor format)
- **Mustafa:** Update Wiki, revise diagrams, personas
- **Both:** Issue planning

---

### 🔧 Progress After Meeting (Linked to Commits)
- README updated to reflect new scope
- Wiki structure expanded
- CI groundwork prepared

📎 Related commits:
- `Update README.md`
- `Merge pull request #38 from Ava-Samimi/feature/update-commit`

---

## 📅 Meeting #3 – Authentication & Client Flow Planning
**Date:** January 3, 2026  
**Time:** 3:00 PM – 5:00 PM  
**Location:** Online (Discord)

---

### 🎯 Objective
Plan authentication flow and client–server security model.

---

### 📝 Key Decisions
- Use **Firebase Authentication** for client login
- Protect API routes using Firebase token verification
- Introduce AuthGate on frontend
- Centralize logout functionality

---

### 🔧 Progress After Meeting (Linked to Commits)
📎 Related commits:
- `Introduce Firebase authentication guard for API`
- `Add AuthGate and Firebase token auth for client requests`
- `Add client login page and hook into auth flow`
- `Add reusable logout button component`
- `Add logout action to entity pages`

---

## 📅 Meeting #4 – Synthetic Data Engine & CI Integration
**Date:** January 5, 2026  
**Time:** 2:00 PM – 4:00 PM  
**Location:** Online (Discord)

---

### 🎯 Objective
Finalize approach for realistic testing, demos, and CI quality control.

---

### 📝 Key Decisions
- Implement a **Synthetic Data Seeder** for subscriptions and payments
- Enable payment failures, retries, and due-date logic
- Add GitHub Actions CI for linting and validation

---

### 🔧 Progress After Meeting (Linked to Commits)
📎 Related commits:
- `Implement synthetic data seeder core`
- `Add seeder entry scripts and dependencies`
- `Configure Docker seeder for synthetic data initialization`
- `Add payments-due generation and validation`
- `Add GitHub Actions CI for lint`
- `Fix CI: remove npm cache (no root lockfile)`

---

## 📅 Meeting #5 – UI Refinement & UX Polish
**Date:** January 7, 2026  
**Time:** 4:30 PM – 5:30 PM  
**Location:** Online (Discord)

---

### 🎯 Objective
Improve frontend usability and consistency.

---

### 📝 Key Decisions
- Refactor login page styling
- Improve visual consistency
- Separate styling from logic

---

### 🔧 Progress After Meeting (Linked to Commits)
📎 Related commits:
- `feat(login): add centered login layout`
- `refactor(login): extract styles into reusable object`
- `style(login): apply dark theme card design and input styling`

---

## 📌 Overall Project Status
- Authentication flow complete ✅
- Synthetic data engine implemented ✅
- CI pipeline active ✅
- UI refactor in progress ✅
- Wiki & documentation actively maintained 📚

---

## 📅 Next Planned Meeting
**Date:** January 7, 2026  After the progress meeting. 
**Focus:** Testing strategy, API validation, and milestone review
