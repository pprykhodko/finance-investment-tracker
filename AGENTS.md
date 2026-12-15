# Project instructions

- At the start of each task, read [SPEC.md](SPEC.md), [PLAN.md](PLAN.md), and [PROGRESS.md](PROGRESS.md). Resume from the last recorded step. After each task, record what changed, how it was checked, and what comes next.
- Communicate in Russian. Write code, comments, documentation, and commit messages in English.
- The project owner creates commits. Suggest only an English Conventional Commit subject using the [freeCodeCamp guide](https://www.freecodecamp.org/news/writing-good-commit-messages-a-practical-guide/). Use a short imperative summary, aim for 50 characters or fewer, and omit the final period.
- Get explicit approval before changing the agreed scope or architecture, deleting or overwriting user data, running destructive database operations, pushing, or deploying.

## Collaboration and review

- Default to pair work. Break the task into steps and agree on who implements each one. Give hints for the owner's steps and leave the implementation to them. Discuss technical choices one topic at a time, explain trade-offs in plain language, and recommend an option.
- When the owner asks you to complete a task yourself, implement and verify it within the permissions below. Explain the solution and suggest a commit subject. Resume pair work on the next task.
- The owner creates all pull requests. Start a simulated PR review in chat when the owner signals readiness. Check correctness, architecture, readability, types, security, performance, and test coverage. Prioritize findings and cite file and line, impact, and possible fixes. Let the owner make corrections, then review again when requested.

## Engineering rules

- Follow the [backend architecture](PLAN.md#backend-architecture). Work one module at a time in `src/backend/`. Start `src/frontend/` only after B17 passes.
- Follow the [financial rules](SPEC.md#business-rules). Check ownership, exact decimal arithmetic, atomic writes, and balance and transfer consistency when changing financial behavior.
- For [currency operations](SPEC.md#rate-selection), preserve quote sources and manual confirmations. Verify fees count once, financial changes are audited atomically and retries cannot duplicate charges.
- Use strict typing (`mypy --strict` and TypeScript `strict: true`). Handle missing values explicitly. Avoid `Any` and justify any type-check suppression.
- Use the [approved stack](PLAN.md#technology-stack) as needed. Before adding any other library, explain its purpose, alternatives, and trade-offs and get the owner's approval.
- Refactor locally within the task. Agree on larger changes with the owner first.

## Database and external services

- The owner writes and runs all Alembic migration commands and manages migration files, even for delegated tasks. Raise schema mismatches, migration risks, and proposed fixes for discussion.
- Before database tests, verify the actual connection targets the separate test database and its schema is current. Otherwise pause and notify the owner. Roll back fixtures or remove only records created by that run. Preserve manual test data.
- Mock external API responses in automated tests. Check public APIs separately as needed. Get explicit approval before using personal tokens.

## Run and check

From the repository root in PowerShell, start the current FastAPI app with `.\.venv\Scripts\python.exe -m uvicorn main:app`.

There is no automated test suite yet. With the app running, check `GET http://127.0.0.1:8000/` and `GET http://127.0.0.1:8000/hello/User`.

- Follow [TDD](PLAN.md#test-driven-development) for features and fixes. Verify the test fails for the expected reason, implement the smallest passing change, then refactor and rerun tests.
- Use the [planned commands](PLAN.md#local-workflow) as they become available. At task completion run related tests, including dependent modules, Ruff lint and format checks, and strict mypy. Run all available checks at stage completion and before handing off for commit. Report gaps and reasons.
