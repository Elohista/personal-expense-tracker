# Personal Expense Tracker

Personal Expense Tracker is a backend-first web application for managing personal expenses. It is also a learning project for practising professional JavaScript backend and full-stack development step by step.

The application is being rebuilt from scratch so that each architectural choice, API rule, database model, test, and frontend integration is understood rather than copied blindly.

## Status

The project is under development. Progress is tracked in the [build roadmap](ROADMAP.md).

## Technical Direction

The target stack is JavaScript, Node.js, Express, PostgreSQL, Prisma, Zod, Jest, Supertest, React, and Vite. The backend is the priority; the frontend will remain minimal until the core API is verified.

See [Architecture](docs/ARCHITECTURE.md) for the current technical design.

## Documentation

- [Build Roadmap](ROADMAP.md) — ordered implementation steps and progress.
- [Product Specification](docs/PRODUCT_SPEC.md) — v1 scope and business rules.
- [Architecture](docs/ARCHITECTURE.md) — stack, structure, request flow, and testing direction.
- [Development Workflow](docs/WORKFLOW.md) — learning process, verification, Git practice, and documentation policy.
- [Backlog](docs/BACKLOG.md) — explicitly deferred ideas for later versions.
- [Codex Working Agreement](AGENTS.md) — instructions Codex must follow in this repository.

## Planned Repository Structure

```text
api/     Backend application and integration tests
web/     Minimal React frontend
docs/    Product, architecture, workflow, and backlog documentation
```

Local installation and run instructions will be added when the backend foundation is implemented.
