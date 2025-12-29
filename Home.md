# SubTrackPay – Capstone Wiki

**SOEN 490 – Capstone Software Engineering Project**  
**Concordia University**

## Team Members
- Ava Samimi — 40048117  
- Mostafa Mohamed — 40201893  

## Project Summary
SubstrackPay is a full-stack web application that helps a streaming company manage recurring services, products for future clients with their billing lifecycle, subscritions, payments and future channels purchases. It centralizes the data model around Customers, Packages/Services, Subscriptions, and Payments, making it easy to track who is subscribed to what, what billing plan they are on (monthly / annual), and whether each expected payment has been completed (paid / unpaid).

The system is built with a clear separation between a Node.js + Express REST API and a React (Vite) frontend, backed by a PostgreSQL database using Prisma for migrations and typed database access. The goal is to provide a realistic production-style project structure with clean CRUD endpoints, validation, and predictable local setup through Docker Compose.

On top of basic record management, the app includes an analytics layer that performs statistical calculations from the stored data to generate useful insights such as revenue summaries, subscription counts, payment performance, overdue/unpaid totals, and trend-style metrics over time. These stats are designed to support dashboards and reporting features as the project grows.

This project is containerized with Docker Compose to ensure consistent setup and easy local development.

---

## Wiki Contents
- [[Project Overview]]
- [[Personas]]
- [[Architecture & Design]]
- [[Risk Management]]
- [[Agile Planning & Estimation]]
- [[Testing Plan & Continuous Integration]]
- [[Metrics, Logging & Empirical Data]]
- [[Competition & Novelty]]
- [[Security]]
- [[Legal & Ethical Issues]]
- [[Iteration & Release Notes]]
- [[Meeting Minutes]]
