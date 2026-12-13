# Project progress

This log tracks completed work and the next tasks for the first local release. Task IDs and dependencies are defined in [PLAN.md](PLAN.md).

## Next

- **D01** — Agree on the Python version, SQLAlchemy session model, and local API, database, and test workflows.
- **D02** and **D03** are also ready to start independently. They cover supported banks and currencies, and the administrator, session, and avatar design.

## Completed work

### 2026-12-13 — Contributor guidance interview

- Completed the interview and updated [AGENTS.md](AGENTS.md) with pair work, delegated implementation, simulated reviews, strict typing, TDD, dependency and refactoring rules, and database and external API permissions.
- Checked the original instructions and local links. D01 remains next.

### 2026-12-13 — Test-driven development and verification scope

- Added the Red, Green, Refactor cycle and the agreed task and stage checks to [PLAN.md](PLAN.md#test-driven-development). Checked the section link and verification rules.
- Continue the contributor guidance interview before editing [AGENTS.md](AGENTS.md). The selected learning mode is pair work with agreed steps for the owner to implement. D01 remains the next project task.

### 2026-12-12 — Project context and decisions

- Reconciled the initial project brief and later decisions with [SPEC.md](SPEC.md) and [PLAN.md](PLAN.md). Added the first-release scope and workflows, financial rules and examples, planned stack, architecture trade-offs, and the bank research and design questions to carry forward.
- Verified the documented technology stack, feature-to-task coverage, 27 draft API routes, local links, and the backend-first gate. D01 remains next.

### 2026-12-09 — Documentation consolidation

- Moved the first-version business rules, API draft, data model, and future feature criteria into [SPEC.md](SPEC.md). Incorporated module responsibilities, design proposals, verification, and the later roadmap into [PLAN.md](PLAN.md).
- Verified all 27 draft API routes, the transfer example, the ERD, database and feature tables, module responsibilities, and links between the root documents. Kept the local release ahead of later extensions. The source drafts remain in `docs/`. D01 remains next.

### 2026-12-09 — Documentation comparison

- Compared the root specification, plan, and progress log with all five files in `docs/`. The core first-version requirements agree, but the earlier roadmap schedules extensions before React. The API contracts, ERD, and backend design notes also contain details absent from the root documents.
- Retained `docs/` because it is not redundant. D01 remains next.

### 2026-12-09 — Commit message rules

- Read the freeCodeCamp guide and recorded in [AGENTS.md](AGENTS.md) that the owner creates commits and the assistant suggests English Conventional Commit subjects. D01 remains next.

### 2026-12-09 — Short contributor instructions

- Recreated [AGENTS.md](AGENTS.md) with the resume and progress update rules, the current FastAPI run and check instructions, and the actions that require approval.
- Verified Uvicorn is installed in the local environment and checked both demo handlers directly. The workspace blocks loopback HTTP connections. There is no automated test suite yet.
- Renamed the progress log to `PROGRESS.md` and preserved the earlier entries. D01 remains next.

### 2026-12-09 — First-version planning documents and progress tracking

- Agreed on the first local release scope, constraints, feature acceptance criteria, and three manual acceptance scenarios. Recorded them in [SPEC.md](SPEC.md).
- Recorded tasks, dependencies, verification steps, and independent work in [PLAN.md](PLAN.md). Verified that each feature has an implementation task, the task dependencies are acyclic, and frontend work depends on backend completion.
- Created this log and added the update rule to [AGENTS.md](AGENTS.md). The design tasks D01–D04 are pending.
