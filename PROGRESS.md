# Project progress

This log tracks completed work and the next tasks for the first local release. Task IDs and dependencies are defined in [PLAN.md](PLAN.md).

## Next

- **D03 in progress** — Agree on first-administrator provisioning, then sessions, blocking and avatar storage.
- **D04** is unblocked by D02 and can proceed independently of D03.

## Work log

### 2026-12-15 — D02 complete

- Confirmed monobank and PrivatBank for UAH, USD and EUR and dated NBU references for limits. Recorded [provider constraints](PLAN.md#d02-provider-research), conversion and fee rules, audit history, missed subscriptions, retry and anomaly controls. Public sources cannot guarantee cashless history after downtime.
- Updated design and verification tasks and contributor guidance. Checked local links, dependencies, decision coverage and diff whitespace. Runtime behavior remains for the backend tasks. Continue with D03.

### 2026-12-15 — D02 public API research started

- Checked public responses from monobank, PrivatBank and the NBU without tokens. Recorded [sample fields and limitations](PLAN.md#d02-provider-research). Neither bank quote included a transaction fee. Confirm scope before finalizing provider support.

### 2026-12-15 — D01 complete

- Recorded the approved layout, environment isolation, hybrid workflow through B16, B17 containerization, dependencies, checks and coverage criteria. Updated contributor guidance and retained the current demo commands.
- Checked document links, paths, task dependencies and diff whitespace. D01 covers design only. Runtime, dependency and hook checks belong to the implementation tasks. Continue with D02.

### 2026-12-14 — Project skills

- Installed 40 skills from `mattpocock/skills` in `.agents/skills/` and verified each entry in `skills-lock.json` has a corresponding `SKILL.md`. The installer reported medium and critical risk findings that have not been independently reviewed. D01 remains open.

### 2026-12-13 — D01 database access decision

- Confirmed the modular monolith and [asynchronous SQLAlchemy with Psycopg 3](PLAN.md#asynchronous-database-access). Updated the dependency declaration and B02 checks, then checked the plan for conflicting session guidance. Verify the asyncio extra during dependency resolution in B02.

### 2026-12-13 — D01 version approval

- Recorded the [approved backend versions](PLAN.md#approved-backend-versions) and checked SQLAlchemy and FastAPI guidance on synchronous and asynchronous database access. Psycopg 3 supports both approaches. The session model is pending owner confirmation.

### 2026-12-13 — D01 compatibility research

- Poetry 2.4.1 resolved a temporary project targeting Python `>=3.14,<3.15`. A separate binary-only pip dry run succeeded on Windows x64 with CPython 3.14.6. No project dependencies were installed.
- Candidate versions: FastAPI 0.168.0, Uvicorn 0.56.0, Pydantic 2.14.4, SQLAlchemy 2.1.10, Alembic 1.20.1, Psycopg 3.3.10 with binary support, Celery 5.7.0 with Redis support, redis-py 8.2.0, Pytest 9.2.0, Ruff 0.17.7, and mypy 2.4.1.
- Proposed runtime: Python 3.14.11, PostgreSQL 18.7, and Redis Server 8.2.x. Docker Engine was unavailable, so service integration and Linux workers remain untested. Confirm the runtime and driver with the owner before adoption. D01 is still open.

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
