# Development and Learning Workflow

## Core Principle

Build one small, professional step at a time while ensuring the user understands and writes the implementation.

Use one Codex task for one roadmap checkbox. A checkbox can require several commands, but the task must not expand into the next checkbox.

## Start a Task

1. Open Codex from the local repository folder.
2. Inspect the current branch, working tree, and existing implementation.
3. Select the first unchecked roadmap checkbox unless the user explicitly chooses another.
4. Read only the product and architecture documentation relevant to that task.
5. Explain the goal, main concept, expected request or data flow, and acceptance criteria.
6. Agree on how the result will be verified before implementation starts.

## Learning Cycle

1. Ask the user to predict the behavior or outline pseudocode when useful.
2. Let the user write the first implementation in VS Code.
3. Inspect and review the saved code.
4. Use this help sequence only as needed:
   - focused question;
   - conceptual hint;
   - pseudocode;
   - partial example;
   - complete solution.
5. Test successful behavior and important failure cases.
6. Ask the user to explain the main flow or design choice in their own words.
7. Review the final diff. Identify and report unrelated changes without modifying them.

## Definition of Done

A roadmap task is complete only when:

- Its acceptance criteria are satisfied.
- Relevant success and failure cases are tested.
- Tests, linting, and formatting pass when applicable.
- The behavior is manually verified when useful.
- The user can explain the main flow and design choice.
- The current task introduced no unrelated changes.

After verification, Codex may mark the roadmap task complete. Codex must then stop before starting the next task.

## Finish a Task

1. Confirm the verification evidence.
2. Update only the completed roadmap checkbox.
3. If the user requests a summary, provide it in the Codex chat; do not create a summary document.
4. Let the user write the commit message, commit, and push.
5. End with the next unchecked roadmap task, without beginning it.

## Git Practice

- Keep commits small, understandable, and single-purpose.
- Review changes before staging them.
- Preserve unrelated work.
- Do not commit secrets, `.env` files, or real personal financial data.
- Avoid destructive Git commands.
- Introduce feature branches and pull requests with an explanation before using them as the normal implementation workflow.
- The user performs commits and pushes.

## Documentation Maintenance

Documentation is read-only by default. A code change does not automatically authorize a documentation change.

`ROADMAP.md` is the only document Codex may update without additional approval, and only after the selected task satisfies the definition of done.

Before editing any other document, Codex must state:

> Proposed documentation update: `[file]` because `[reason]`.

Codex must wait for approval unless the user explicitly requested that documentation change. If future Codex tasks can understand the project correctly without the information, do not save it.

| File | Update only when |
|---|---|
| `ROADMAP.md` | A task was implemented, verified, and understood. Changes to task order or scope still require approval. |
| `docs/BACKLOG.md` | The user explicitly confirms that a useful idea should be saved for a later version. |
| `docs/PRODUCT_SPEC.md` | A confirmed business rule or v1 scope changes. |
| `docs/ARCHITECTURE.md` | A technical direction is explicitly confirmed or the actual stack, structure, data flow, database, or testing approach materially changes. Never update it for speculation. |
| `docs/WORKFLOW.md` | The user deliberately changes the development or learning process. |
| `AGENTS.md` | The user explicitly establishes a new durable instruction for Codex. |
| `README.md` | Setup commands, project structure, or the public project summary materially changes. |

Do not create decision logs, learning notes, task-summary documents, or additional documentation files unless the user explicitly changes this policy.
