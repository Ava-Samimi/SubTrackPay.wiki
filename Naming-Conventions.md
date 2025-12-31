## Purpose
This page defines consistent naming rules used across the SubTrackPay codebase to improve readability, maintainability, and team collaboration.

---

## General Principles
- Names should be **descriptive and unambiguous**
- Avoid abbreviations unless they are widely understood
- Use consistent casing conventions per layer

---

## Frontend (React)
- **Components:** PascalCase  
  Example: `CustomerList`, `PaymentTable`
- **Hooks:** camelCase prefixed with `use`  
  Example: `useCustomers`
- **Files:** kebab-case  
  Example: `customer-list.tsx`
- **Variables & functions:** camelCase  
  Example: `totalRevenue`

---

## Backend (Node.js / Express)
- **Controllers & services:** camelCase  
  Example: `subscriptionController`
- **Routes:** kebab-case  
  Example: `/api/subscriptions`
- **Environment variables:** UPPER_SNAKE_CASE  
  Example: `DATABASE_URL`

---

## Database (PostgreSQL)
- **Tables:** snake_case, plural  
  Example: `customers`, `subscriptions`
- **Columns:** snake_case  
  Example: `billing_cycle`, `created_at`
- **Foreign keys:** `<entity>_id`  
  Example: `customer_id`

---

## Git & Branching
- **Branches:**  
  - `feature/<short-description>`  
  - `fix/<short-description>`  
  - `docs/<short-description>`
- **Commits:**  
  Use short, descriptive messages  
  Example: `add subscription analytics endpoint`