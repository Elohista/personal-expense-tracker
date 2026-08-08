# Architecture

## Direction

The project is backend-first. The core API and its business rules must be verified before building the minimal frontend.

The target is a simple, feature-oriented modular monolith. Abstractions should be introduced only when they solve a demonstrated problem.

## Target Stack

### Backend

- Node.js
- JavaScript; do not introduce TypeScript unless the user explicitly changes this direction
- Express 5
- PostgreSQL
- Prisma ORM
- Zod
- Jest
- Supertest

### Frontend

- React
- Vite
- CSS

### Development

- PostgreSQL through Docker Compose
- Git and GitHub
- VS Code and Codex

## Repository Structure

```text
api/     Backend application, database integration, and API tests
web/     Minimal frontend that consumes the API
docs/    Product, architecture, workflow, and backlog documentation
```

## Backend Request Flow

```text
HTTP request → route and middleware → controller → service → Prisma → PostgreSQL
```

- Routes define endpoints and attach middleware.
- Controllers translate between HTTP requests/responses and application operations.
- Services contain business rules and ownership checks.
- Prisma handles database access.
- Zod validates data at application boundaries.
- Expected errors are mapped consistently to appropriate HTTP responses.

Business rules are defined in [PRODUCT_SPEC.md](PRODUCT_SPEC.md), not duplicated here.

## Database Direction

- PostgreSQL is the relational source of truth.
- Prisma migrations version schema changes.
- Development and integration tests use separate databases.
- Integration-test data must be isolated and cleaned reliably.
- Critical invariants use database constraints when practical, not only application checks.
- Seed data must be fictional and contain no personal financial information.

## Testing Direction

- Jest is the test runner.
- Supertest exercises the Express application through HTTP.
- The Express app is separated from the listening server so tests can import it safely.
- Integration tests cover successful behavior, validation failures, authorization, ownership, and important business rules.
- Linting and formatting are part of verification.

## Frontend Direction

- The frontend exists to provide a real user interface over the verified API.
- Components are organized by feature.
- Avoid placing the application in one oversized `App.jsx`.
- Loading, empty, validation, and server-error states are treated as required behavior.
