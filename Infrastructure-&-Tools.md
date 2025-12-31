## Purpose
This page documents the tools, infrastructure, and environment choices used to build and run SubTrackPay, with the goal of ensuring reproducible development and reliable deployment practices.

---

## Development Environment
- **OS:** Cross-platform (Windows/Mac/Linux)
- **Local runtime:** Docker Desktop + Docker Compose
- **Version control:** Git + GitHub

---

## Application Stack
### Frontend
- **React (Vite)** for UI and routing
- Client runs locally at: `http://localhost:5173`

### Backend
- **Node.js + Express** REST API
- API runs locally at: `http://localhost:3001`
- Health endpoint: `/api/health`

### Database
- **PostgreSQL**
- Runs locally in Docker at: `localhost:5432`

### ORM / Data Access
- **Prisma**
- Provides schema definition, migrations, and typed database access

---

## DevOps & Quality
### Containerization
- Docker Compose runs the full stack with consistent local setup

### CI/CD
- GitHub Actions runs automated checks on pushes and PRs:
  - Install dependencies
  - Lint
  - Test
  - Build

### Testing
- Jest + Supertest (API endpoint testing)
- (Optional) React Testing Library for UI tests

---

## Why these tools?
The stack is chosen to:
- Match modern full-stack industry practices
- Keep setup reproducible for TAs and teammates
- Enable strong testing and CI integration
- Support analytics expansion over time
