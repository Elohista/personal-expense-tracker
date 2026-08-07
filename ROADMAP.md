# Personal Expenses App Roadmap

Backend-first roadmap for rebuilding the personal expenses app while learning professional JavaScript development.

Use `[x]` only after a task has been implemented, tested, reviewed, and understood. Use `[ ]` for pending work.

---

## Current Status

- Current milestone: **4. Project and learning setup**
- Current task: **Create the new repository and add the project guidance files**
- Last verified commit: **Not created yet**

Update these three lines at the end of every completed work session.

---

## 0. Working Rules

- Work on one unchecked task at a time.
- Do not start a later task until the current task is verified.
- Keep the backend as the priority; build the frontend only after the core API works.
- Do not add features “just in case.” Put new ideas in the v2 backlog.
- The user writes the first implementation attempt whenever practical.
- Codex explains the concept and expected behavior before showing complete code.
- Codex should use this hint order: question → conceptual hint → pseudocode → partial code → complete solution.
- Comments should explain decisions or non-obvious behavior, not repeat what the code already says.
- Never mark a checkbox complete only because code exists.
- Never commit secrets or `.env` files.
- Prefer one coherent commit per completed task or small group of inseparable tasks.
- Review every diff before committing.

### Definition of Done for Every Task

A task is complete only when:

- Its acceptance criteria are satisfied.
- Relevant success and failure cases are tested.
- Tests, linting, and formatting pass when applicable.
- The behavior is manually verified when appropriate.
- The user can explain the request flow and the main design decision.
- The diff contains no unrelated changes.
- The roadmap is updated.
- The change is committed and pushed by the user.

---

## 1. How to Work Across Codex Chats

Open each new Codex task from the **local repository folder**, not only from a GitHub link. This lets Codex inspect changes made in VS Code before they are committed or pushed.

Start each new chat with:

> Read `AGENTS.md`, `ROADMAP.md`, and `README.md`. Inspect the repository and Git status. Work only on the current unchecked task. Explain the goal and concept first, let me make the first attempt, review my code, and verify it before updating the roadmap.

### Session Start

- Pull the latest changes.
- Confirm the current branch and working-tree status.
- Read the current status and next unchecked task.
- Inspect the existing implementation before suggesting code.
- Define the task’s expected behavior and verification method.

### Session End

- Run the relevant tests and checks.
- Review the diff together.
- Complete a short explain-back question.
- Add useful concepts to `docs/LEARNING_NOTES.md` without turning production code into a tutorial.
- Update `Current Status` and relevant checkboxes.
- Record any new decision in the Decision Log.
- Commit and push the verified change.

---

## 2. Confirmed v1 Scope

### Users and Authentication

- Multiple users are supported.
- Authentication uses email and password.
- Every user can access only their own data.
- OAuth, roles, email verification, and password recovery are deferred.

### Categories

- Categories are created and managed by each user.
- Categories can be renamed and deactivated.
- Expenses and templates reference a category.

### Payment Sources

- Payment sources are created and managed by each user.
- Examples: Banco Galicia ARS, Banco Galicia USD, Mercado Pago, and Cash.
- A source has a name, type, currency, and active/inactive state.
- v1 does not track account balances.
- A template can define a default payment source.
- A generated expense inherits that source, but it can be changed when paid.
- An irregular expense requires a payment source.

### Regular Expenses and Templates

- Regular expenses repeat monthly.
- A template is active or inactive; only active templates generate expenses.
- Generation is manual for a selected month.
- Running generation twice must not create duplicates.
- A template stores a default amount, currency, category, source, and due day.
- The generated monthly expense can be edited independently.
- Editing a template affects future generations only.
- Deactivating a template never changes historical expenses.
- v1 does not require an automatic end date; the user deactivates the template.

### Regular Expense Lifecycle

- A generated regular expense starts as pending.
- It belongs to the month of its due date.
- Marking it paid records the actual payment date.
- A late payment remains in its due month and shows how late it was paid.
- Automatic-debit expenses remain pending until the user confirms payment.

### Irregular Expenses

- An irregular expense is a one-time expense.
- It is entered only after it has been paid.
- It belongs to the month of its payment date.
- Installment-plan automation is deferred to v2.

### Currency

- v1 supports ARS and USD.
- Amounts remain in their original currency.
- Dashboard totals are shown separately by currency.
- A USD payment made from a USD source requires no exchange rate.
- If the expense and payment-source currencies differ, the user enters the actual exchange rate and the app stores that conversion as a historical snapshot.

### Dashboard

- The selected month shows the total expenses for that month, whether paid or pending.
- Paid and pending totals are shown separately.
- Totals are separated by currency.
- Regular expenses are grouped by due month.
- Irregular expenses are grouped by payment month.
- “Total del mes” replaces the misleading “Flujo real” label.

---

## 3. v1 Technical Direction

- Backend: Node.js, JavaScript, Express 5, PostgreSQL, Prisma, and Zod.
- Tests: Jest and Supertest.
- Database: PostgreSQL in Docker Compose for local development.
- Frontend: React, Vite, and CSS after the backend core is verified.
- Structure: one repository with `api/`, `web/`, and `docs/`.
- Architecture: feature-oriented modular monolith.
- Request flow: route → controller → service → Prisma → PostgreSQL.
- Add abstractions only when they solve a demonstrated problem.

Open technical decision:

- [ ] Confirm JavaScript module system during setup. Recommended default: ES modules.

---

## 4. Project and Learning Setup

- [ ] Create a new GitHub repository for the learning version.
- [ ] Clone it locally and open the folder in VS Code and Codex.
- [ ] Add `ROADMAP.md` to the repository root.
- [ ] Add `AGENTS.md` to the repository root.
- [ ] Create `api/`, `web/`, and `docs/` folders.
- [ ] Add `docs/LEARNING_NOTES.md` for durable explanations and examples.
- [ ] Initialize Git if needed.
- [ ] Create a root `.gitignore`.
- [ ] Create a root `README.md` with the project purpose and structure.
- [ ] Agree on when to introduce feature branches and pull requests.
- [ ] Make and push the first project-setup commit.

---

## 5. Backend Foundation

- [ ] Initialize the Node.js project inside `api/`.
- [ ] Confirm ES modules or CommonJS.
- [ ] Install Express 5 and the minimum development dependencies.
- [ ] Separate the Express app from the server entry point.
- [ ] Add JSON parsing and environment configuration.
- [ ] Add `GET /health`.
- [ ] Add a global 404 handler.
- [ ] Add centralized error handling.
- [ ] Configure Jest and Supertest.
- [ ] Test the health endpoint and 404 behavior.
- [ ] Add linting and formatting.
- [ ] Verify all checks pass.

---

## 6. PostgreSQL and Prisma Foundation

- [ ] Add PostgreSQL with Docker Compose.
- [ ] Create separate development and test databases.
- [ ] Initialize Prisma with PostgreSQL.
- [ ] Create a shared Prisma client module.
- [ ] Learn the difference between the Prisma schema, migration, and generated client.
- [ ] Create and inspect the first migration.
- [ ] Add safe database reset and seed commands for development and tests.
- [ ] Verify a database-backed integration test.

---

## 7. Authentication and User Ownership

- [ ] Design the `User` model.
- [ ] Decide the authentication mechanism before implementing it.
- [ ] Add password hashing.
- [ ] Implement registration.
- [ ] Implement login.
- [ ] Implement logout.
- [ ] Implement `GET /auth/me`.
- [ ] Add authentication middleware.
- [ ] Define a consistent unauthorized error response.
- [ ] Test registration and login success/failure cases.
- [ ] Test that one user cannot access another user’s data.

---

## 8. Categories Feature

- [ ] Design the `Category` model with user ownership.
- [ ] Add category validation schemas.
- [ ] Implement create, list, rename, and deactivate operations.
- [ ] Define duplicate-name behavior.
- [ ] Prevent cross-user access.
- [ ] Add integration tests.
- [ ] Verify the complete request flow.

---

## 9. Payment Sources Feature

- [ ] Design the `PaymentSource` model with name, type, currency, and active state.
- [ ] Add payment-source validation schemas.
- [ ] Implement create, list, update, and deactivate operations.
- [ ] Prevent cross-user access.
- [ ] Add integration tests.
- [ ] Verify the complete request flow.

---

## 10. Regular Expense Templates

- [ ] Design the monthly `ExpenseTemplate` model.
- [ ] Relate templates to users, categories, and default payment sources.
- [ ] Add validation for amount, currency, and due day.
- [ ] Implement create, list, update, activate, and deactivate operations.
- [ ] Ensure template edits never mutate generated expenses.
- [ ] Add integration tests.

---

## 11. Monthly Expense Generation

- [ ] Design the generated regular `Expense` model.
- [ ] Decide and document the selected-month API format.
- [ ] Generate pending expenses from active templates for a selected month.
- [ ] Add a database constraint preventing duplicate template/month expenses.
- [ ] Make repeated generation idempotent.
- [ ] Skip inactive templates.
- [ ] Copy template values as a historical snapshot.
- [ ] Add integration tests for generation and duplicate prevention.

---

## 12. Regular Expense Lifecycle

- [ ] List regular expenses by due month.
- [ ] Edit a generated expense without changing its template.
- [ ] Mark an expense paid and record `paidAt`.
- [ ] Allow the payment source to be changed at payment time.
- [ ] Allow a paid expense to be corrected safely.
- [ ] Calculate overdue and paid-late information.
- [ ] Keep an expense in its due month after late payment.
- [ ] Add filtering by status, category, and payment source.
- [ ] Add integration tests for pending, paid, overdue, and late-paid behavior.

---

## 13. Irregular Expenses

- [ ] Implement paid-only irregular-expense creation.
- [ ] Require payment date, category, and payment source.
- [ ] Reject pending irregular expenses.
- [ ] List irregular expenses by payment month.
- [ ] Implement edit and delete behavior.
- [ ] Add integration tests.

---

## 14. Multi-Currency Rules

- [ ] Preserve original amounts and currencies.
- [ ] Show ARS and USD totals separately.
- [ ] Require no exchange rate when expense and source currencies match.
- [ ] Require an exchange rate when currencies differ.
- [ ] Store the applied rate and converted amount as a historical snapshot.
- [ ] Test same-currency and cross-currency payments.

---

## 15. Monthly Dashboard API

- [ ] Define the monthly dashboard response contract.
- [ ] Return total, paid, and pending values by currency.
- [ ] Include regular expenses by due month.
- [ ] Include irregular expenses by payment month.
- [ ] Add category totals by currency.
- [ ] Test empty months and mixed paid/pending months.
- [ ] Test late payments and mixed currencies.

---

## 16. Backend Quality Pass

- [ ] Standardize success and error responses.
- [ ] Validate body, path, and query parameters consistently.
- [ ] Map expected business errors to correct HTTP status codes.
- [ ] Review service-layer responsibilities.
- [ ] Review database constraints and indexes.
- [ ] Isolate integration-test data.
- [ ] Add useful filtering, sorting, and pagination where needed.
- [ ] Verify all tests, linting, and formatting pass.

---

## 17. Minimal React Frontend

- [ ] Initialize the Vite React app inside `web/`.
- [ ] Implement registration, login, and logout screens.
- [ ] Implement the monthly dashboard.
- [ ] Implement category management.
- [ ] Implement payment-source management.
- [ ] Implement regular-template management.
- [ ] Implement manual monthly generation.
- [ ] Implement regular-expense pending/paid workflow.
- [ ] Implement irregular-expense entry and history.
- [ ] Show loading, empty, validation, and server-error states.
- [ ] Keep components feature-oriented and avoid one oversized `App.jsx`.
- [ ] Verify the complete user workflow against the API.

---

## 18. Professional Delivery

- [ ] Add realistic, safe seed data.
- [ ] Add continuous integration for tests and linting.
- [ ] Document local setup and architecture in `README.md`.
- [ ] Document important API behavior.
- [ ] Review authentication and authorization security.
- [ ] Add rate limiting and production-safe error behavior.
- [ ] Prepare environment variables for deployment.
- [ ] Deploy only after private data is protected.
- [ ] Run a final acceptance test of the v1 scope.

---

## 19. v2 Backlog

- [ ] In-app reminders for due-soon and overdue expenses.
- [ ] Persistent or dismissible notifications.
- [ ] Credit-card accounts, charges, statements, closing dates, and due dates.
- [ ] Credit-card installment plans.
- [ ] Automatic recurring-expense generation.
- [ ] Account-balance tracking.
- [ ] OAuth login.
- [ ] Email verification and password recovery.
- [ ] Additional recurrence frequencies.
- [ ] Optional cash-flow report grouped by actual payment date.

---

## 20. Decision Log

Add short, dated entries when a decision changes the domain or architecture.

- **2026-08-02:** Use JavaScript rather than TypeScript for this learning project.
- **2026-08-02:** Regular expenses repeat monthly; irregular expenses are paid-only one-time expenses.
- **2026-08-02:** Generate monthly expenses manually from active templates.
- **2026-08-02:** Template changes affect future generations only.
- **2026-08-02:** Group regular expenses by due month and irregular expenses by payment month.
- **2026-08-02:** Keep original ARS/USD currencies and display totals separately.
- **2026-08-02:** Include simple multi-user email/password authentication in v1.
- **2026-08-02:** Move cards and reminders to v2.
