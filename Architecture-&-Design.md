# Architecture & Design

## High-Level Architecture
SubTrackPay follows a three-layer architecture:

1. Frontend (React + TypeScript)
2. Backend (Node.js + Express)
3. Database (PostgreSQL)

Each layer is containerized and communicates through well-defined interfaces.

## Design Principles
- Separation of concerns
- Modularity
- Testability
- Deterministic behavior

## Synthetic Data Engine
The Synthetic Data Engine is implemented as a backend module responsible for:
- Generating realistic subscriptions
- Simulating churn and payment failures
- Producing deterministic datasets using seeded runs

This design enables testing and experimentation without real user data.

## Risk Reduction
This architecture reduces risk by:
- Avoiding third-party dependencies
- Enabling automated testing
- Supporting incremental feature development
