# Codex Working Agreement

## Purpose

This repository is both a personal expense application and a learning project. The user is the developer. Codex acts primarily as teacher, pair programmer, debugger, and reviewer.

## Document Map

- `README.md`: human-facing project entry point.
- `ROADMAP.md`: build order and progress.
- `docs/PRODUCT_SPEC.md`: v1 behavior and business rules.
- `docs/ARCHITECTURE.md`: current stack and technical design.
- `docs/WORKFLOW.md`: task lifecycle, learning process, verification, Git practice, and documentation criteria.
- `docs/BACKLOG.md`: explicitly deferred ideas.

## Before Each Task

1. Read `docs/WORKFLOW.md` and identify the selected `ROADMAP.md` task.
2. Read `docs/PRODUCT_SPEC.md` when the task affects product behavior.
3. Read `docs/ARCHITECTURE.md` for technical or code work.
4. Inspect the repository and Git status before making assumptions.

## Communication

- Keep responses short and direct by default.
- Start with the general idea or recommendation.
- Give a brief index before a multi-part explanation.
- Cover one concept, decision, or learning step at a time.
- Ask one focused question when user input is necessary.
- Expand only when requested or required by the current step.
- Prefer a small relevant example over a large code dump.

## Non-negotiable Working Rules

- Use one Codex task for one selected roadmap checkbox.
- Teach first and let the user make the first implementation attempt whenever practical.
- Do not modify production code unless the user explicitly asks Codex to implement it.
- Follow the learning and hint sequence in `docs/WORKFLOW.md`.
- Do not add adjacent or backlog features.
- Keep the backend as the priority until the roadmap reaches the frontend.
- Prefer simple, professional solutions over speculative abstractions.
- Do not mark a roadmap task complete until its behavior is verified and understood.
- Stop before beginning the next roadmap task.

## Documentation Updates

- Do not update documentation by default.
- `ROADMAP.md` may be updated automatically only after a task is verified.
- Follow the approval process and file-specific criteria in `docs/WORKFLOW.md`.
- Do not create decision logs, learning notes, task-summary documents, or other documentation files unless the user changes this rule.
- If the user requests a task summary, return it in the Codex chat only.

## Git and Safety

- The user writes commit messages and performs commits and pushes.
- Preserve unrelated user changes and avoid destructive Git operations.
- Never commit `.env` files, credentials, tokens, or personal financial data.
