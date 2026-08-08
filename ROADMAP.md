# Personal Expense Tracker — Build Roadmap

## 1. Project Foundation

- [x] Create the GitHub repository and clone it locally.
- [x] Add `.gitignore`, `README.md`, `AGENTS.md`, `ROADMAP.md`, and the four focused documents under `docs/`.
- [ ] Confirm the supported Node.js version and JavaScript module system.

## 2. API Foundation

- [ ] Initialize the Node.js project inside `api/`.
- [ ] Install Express 5, Zod, and the minimum required dependencies.
- [ ] Configure linting and formatting.
- [ ] Separate the Express application from the listening server.
- [ ] Add validated environment configuration and `.env.example`.
- [ ] Define the standard API error format.
- [ ] Add reusable request-validation middleware.
- [ ] Implement `GET /health`.
- [ ] Add the global 404 handler and centralized error handling.
- [ ] Add a controlled test fixture for centralized error handling.
- [ ] Configure Jest and Supertest.
- [ ] Test health, 404, validation-error, and centralized-error behavior.
- [ ] Add install, run, and test commands to `README.md`.
- [ ] Verify installation and checks from a fresh clone.

## 3. Database Foundation

- [ ] Add PostgreSQL with Docker Compose.
- [ ] Configure separate development and test databases.
- [ ] Initialize Prisma with PostgreSQL.
- [ ] Create a shared Prisma client module.
- [ ] Add safe development and test database commands.
- [ ] Isolate and clean integration-test data reliably.
- [ ] Verify Prisma connectivity with an integration test.
- [ ] Document the local database setup in `README.md`.

## 4. Authentication

- [ ] Define the authentication contract and session or token strategy.
- [ ] Design the `User` model and create the first migration.
- [ ] Implement secure password hashing.
- [ ] Implement registration.
- [ ] Implement login.
- [ ] Implement logout behavior appropriate to the selected strategy.
- [ ] Implement `GET /auth/me`.
- [ ] Add authentication middleware for protected routes.
- [ ] Test successful and failed authentication flows.
- [ ] Test access to protected routes.

## 5. Categories

- [ ] Design and migrate the user-owned `Category` model.
- [ ] Define category endpoint contracts and validation.
- [ ] Implement create, list, rename, and deactivate operations.
- [ ] Enforce duplicate-name and ownership rules.
- [ ] Add category integration tests, including cross-user isolation.

## 6. Payment Sources

- [ ] Design and migrate the user-owned `PaymentSource` model.
- [ ] Define payment-source endpoint contracts and validation.
- [ ] Implement create, list, update, and deactivate operations.
- [ ] Enforce allowed type, currency, active-state, and ownership rules.
- [ ] Add payment-source integration tests, including cross-user isolation.

## 7. Core Expense Domain

- [ ] Define the database representation for money and exchange rates.
- [ ] Define month, date, and timezone handling.
- [ ] Design the user-owned `Expense` model for regular and irregular expenses.
- [ ] Model expense type, status, original currency, automatic-debit expectation, payment source, payment date, and exchange snapshot fields.
- [ ] Add required constraints and indexes.
- [ ] Create and inspect the expense migration.
- [ ] Add tests for core expense invariants.

## 8. Regular Expense Templates

- [ ] Design and migrate the `ExpenseTemplate` model.
- [ ] Relate templates to users, categories, and default payment sources.
- [ ] Define template endpoint contracts and validation.
- [ ] Implement create, list, update, activate, and deactivate operations.
- [ ] Enforce amount, currency, due-day, automatic-debit, and ownership rules.
- [ ] Add template integration tests, including cross-user isolation.

## 9. Monthly Expense Generation

- [ ] Define the selected-month API contract.
- [ ] Implement manual generation from active templates.
- [ ] Create generated expenses with pending status.
- [ ] Copy template values, including automatic-debit expectation, into generated expenses as historical snapshots.
- [ ] Add a database constraint preventing duplicate template-and-month expenses.
- [ ] Make repeated generation idempotent.
- [ ] Verify inactive templates are skipped.
- [ ] Verify later template changes do not mutate generated expenses.
- [ ] Enforce ownership and cross-user isolation during generation.
- [ ] Test pending status, generation, snapshots, isolation, and duplicate prevention.

## 10. Regular Expense Lifecycle

- [ ] List regular expenses by due month.
- [ ] Edit a generated expense without changing its template.
- [ ] Mark an expense paid and record its actual payment date.
- [ ] Allow selection of the actual payment source.
- [ ] Require and store exchange information only when currencies differ.
- [ ] Implement safe correction of paid expenses.
- [ ] Calculate overdue and paid-late information.
- [ ] Add status, category, and payment-source filters.
- [ ] Enforce ownership and cross-user isolation throughout the lifecycle.
- [ ] Test pending, paid, overdue, late-paid, cross-currency, and cross-user cases.

## 11. Irregular Expenses

- [ ] Define irregular-expense endpoint contracts and validation.
- [ ] Implement paid-only irregular-expense creation.
- [ ] Require name or description, amount, original currency, payment date, category, and payment source.
- [ ] Reject pending irregular expenses.
- [ ] Apply same-currency and cross-currency payment rules.
- [ ] List irregular expenses by payment month.
- [ ] Define and implement edit and deletion behavior.
- [ ] Enforce user ownership.
- [ ] Add irregular-expense integration tests, including cross-user isolation.

## 12. Monthly Dashboard API

- [ ] Define the dashboard response contract.
- [ ] Return monthly total, paid, and pending amounts by currency.
- [ ] Include regular expenses according to due month.
- [ ] Include irregular expenses according to payment month.
- [ ] Return category totals by currency.
- [ ] Enforce ownership and exclude every other user's data.
- [ ] Test empty, mixed-status, late-payment, mixed-currency, and cross-user months.

## 13. Backend Completion

- [ ] Audit response, validation, and HTTP-status consistency.
- [ ] Audit ownership checks across every resource.
- [ ] Review database constraints, indexes, and transaction boundaries.
- [ ] Add realistic seed data without personal information.
- [ ] Document current API behavior.
- [ ] Run and review the complete backend test suite.
- [ ] Add backend continuous integration for tests, linting, and formatting.

## 14. Frontend Foundation

- [ ] Initialize the Vite React application inside `web/`.
- [ ] Configure API environment settings and a shared API client.
- [ ] Configure local API access through CORS or a Vite development proxy.
- [ ] Add routing and authentication state.
- [ ] Establish a feature-oriented component structure.
- [ ] Add reusable loading, empty, validation, and server-error states.
- [ ] Verify the production build succeeds.

## 15. Authentication and Settings UI

- [ ] Implement registration, login, and logout.
- [ ] Protect authenticated screens.
- [ ] Implement category management.
- [ ] Implement payment-source management.
- [ ] Verify authentication and ownership-related error handling.

## 16. Regular Expenses UI

- [ ] Implement regular-template management and activation controls.
- [ ] Implement month selection and manual expense generation.
- [ ] Display pending, overdue, and paid regular expenses.
- [ ] Implement generated-expense editing and payment confirmation.
- [ ] Show payment date and paid-late information.
- [ ] Verify the complete regular-expense workflow.

## 17. Irregular Expenses UI

- [ ] Implement irregular-expense entry.
- [ ] Show payment-source and exchange-rate fields when applicable.
- [ ] Implement irregular-expense history and editing.
- [ ] Verify same-currency and cross-currency workflows.

## 18. Dashboard UI

- [ ] Implement month selection.
- [ ] Display total, paid, and pending values separately by currency.
- [ ] Display category totals.
- [ ] Verify empty and populated dashboard states.
- [ ] Verify dashboard values against API responses.

## 19. Production Readiness and Delivery

- [ ] Review setup, architecture, and API documentation for accuracy.
- [ ] Review authentication and authorization security.
- [ ] Review production CORS, rate limiting, and production-safe errors.
- [ ] Expand continuous integration to include frontend linting and production builds.
- [ ] Prepare and document production environment variables.
- [ ] Configure deployment and production database migrations.
- [ ] Confirm private data and secrets cannot be committed or exposed.
- [ ] Run the full automated and manual acceptance tests.
- [ ] Deploy and verify the v1 application.
