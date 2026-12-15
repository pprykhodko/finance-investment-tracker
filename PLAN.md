# Finance Investment Tracker — first-version implementation plan

[SPEC.md](SPEC.md) defines the first local release. Build and verify the full first-version backend before starting React. Review the later-release roadmap after the local release is accepted.

The tables are in dependency order. A task can start once its listed dependencies are complete. Apply the relevant design decisions before implementation, follow [test-driven development](#test-driven-development), and update the database design and OpenAPI contracts as they change. Task IDs beginning with S refer to the acceptance criteria in [SPEC.md](SPEC.md#features-and-acceptance-criteria).

## Starting point and delivery approach

The repository starts with a FastAPI demo in root `main.py` and two routes, `GET /` and `GET /hello/{name}`. The first backend increment will introduce the package layout, dependency manifest and lockfile, database and migrations, test suite, and CI. The current demo run and check commands are in [AGENTS.md](AGENTS.md).

Implement one backend module at a time and explain significant choices and trade-offs before implementing them. Keep route handlers, domain rules, persistence, and validation separately testable. Introduce abstractions and dependencies where a concrete use case needs them. Use React and TypeScript as a learning goal by building typed screens and forms against the completed backend contract.

The backend milestone is an independently runnable API with the first-release business rules, integrations, tests, and documented contracts in place. The frontend milestone is a working React app integrated with that API. The first release is complete when the integrated app passes the [local acceptance scenarios](SPEC.md#local-release-acceptance). The later roadmap covers public deployment and further features.

### Test-driven development

Use TDD for backend and frontend behavior changes, including bug fixes. Work through one example at a time.

1. **Red** — Write a test for the expected behavior or reproduce the bug in a regression test. Run it and verify that it fails for the expected reason.
2. **Green** — Implement the smallest change that makes the test pass. Rerun the affected tests.
3. **Refactor** — Improve the implementation and tests where needed, then rerun the tests to confirm the behavior still holds.

After each task, run the tests and available quality checks for the affected area. For changes to shared behavior such as authorization or balance calculations, also run checks for dependent modules immediately. Run the full available suite before completing each stage. Record completed checks and any gaps in [PROGRESS.md](PROGRESS.md).

## Technology stack

| Area | Planned stack | Purpose |
| --- | --- | --- |
| API and environments | Python, FastAPI, Pydantic, pydantic-settings, Poetry, Uvicorn | Validate settings and HTTP contracts, lock dependencies and run the ASGI application. |
| Database | PostgreSQL, SQLAlchemy 2 asyncio, Psycopg 3, Alembic | Use asynchronous sessions for application data access, keep related writes in one transaction, and version schema changes. |
| Background jobs | Celery, Redis, Celery Beat | Run scheduled bank rate collection and subscription expense processing with retries. Keep durable financial records, exchange rates, and the required job history in PostgreSQL. |
| Frontend and navigation | React, TypeScript, Vite, React Router | Build the first-release screens and protected navigation after B17. |
| Frontend data and forms | TanStack Query, React Hook Form, Zod | Handle server data, mutations, form state, and request validation. Consider Zustand if a concrete shared client-state use case arises. |
| Styling and charts | Tailwind CSS, shadcn/ui, Recharts | Build the interface and personal finance charts. Reserve Lightweight Charts for the later market data increment. |
| Infrastructure and CI | Docker, Docker Compose, GitHub Actions | Provide reproducible environments and run automated checks. The production candidate adds Nginx and HTTPS. |
| Quality and tests | Pytest, pytest-asyncio, HTTPX, pytest-cov, Ruff, mypy, pre-commit, ESLint, Prettier, Vitest, Playwright | Test async behavior and HTTP requests, measure coverage, check formatting, lint and verify types. |

### Approved backend versions

The owner approved this baseline on 2026-12-13. Introduce each dependency with its planned task. Use Python 3.14.11 for local development, containers, and CI. The compatibility check targeted the Python 3.14 series.

| Area | Versions |
| --- | --- |
| Runtime and tooling | Python 3.14.11, Poetry 2.4.1 |
| HTTP API | FastAPI 0.168.0, Uvicorn 0.56.0, Pydantic 2.14.4 |
| Persistence | PostgreSQL 18.7, `SQLAlchemy[asyncio]` 2.1.10, Alembic 1.20.1, `psycopg[binary]` 3.3.10 |
| Background processing | `celery[redis]` 5.7.0 including Beat, Redis Server 8.2.x. Compatible resolved dependencies include redis-py 8.2.0 and Kombu 5.7.0. |
| Checks | Pytest 9.2.0, Ruff 0.17.7, mypy 2.4.1 |

Verify versions before locking the newly approved pydantic-settings (runtime) and pytest-asyncio, HTTPX, pytest-cov and pre-commit (development). Ruff handles Python linting and formatting. Use mypy in strict mode for types. No separate Flake8 dependency is planned.

## Local workflow

These are target commands from the repository root in PowerShell. Use [the demo instructions](AGENTS.md#run-and-check) until the corresponding tasks land.

Through B16, run FastAPI, owner-managed Alembic, tests and checks locally using Poetry and root `.venv/`. Run PostgreSQL in Docker from B02. Add Redis, Celery workers and Beat in Linux containers at B08. Containerize the API after B16 and verify the full backend in B17.

| Root Compose file | Compose `name` | Default host ports |
| --- | --- | --- |
| `docker-compose-dev.yml` | `finance-tracker-dev` | API 8000, PostgreSQL 5432, Redis 6379, frontend 5173 after B17 |
| `docker-compose-test.yml` | `finance-tracker-test` | Optional API 8001, PostgreSQL 5433, Redis 6380 |
| `docker-compose-prod.yml` | `finance-tracker-prod` | Define during production preparation after local acceptance |

Use three standalone files, separate networks and named volumes per project. Bind local PostgreSQL and Redis to loopback. Keep container ports 5432 and 6379. Start test Redis only for tests that need it.

Keep one private root `.env` and commit only the placeholder template `.env.example`. Allow local port overrides. Use `APP_ENV` to select `DevelopmentSettings`, `TestingSettings` or `ProductionSettings` derived from a shared Pydantic Settings base. Validate required values at startup. Use separate `POSTGRES_` and `TEST_POSTGRES_` variables for `HOST`, `PORT`, `DB`, `USER` and `PASSWORD`. Default to localhost and databases `finance_tracker` and `finance_tracker_test` respectively. Override host and port inside Compose with service names and internal ports.

```powershell
poetry install
docker compose -f docker-compose-dev.yml up -d
docker compose -f docker-compose-test.yml up -d
poetry run uvicorn backend.main:app --reload
```

Start the relevant environment and have the owner prepare its schema before database work. The Uvicorn command is for hybrid development.

### Tests and checks

Pytest selects `testing` before loading settings. Reject matching development and test targets. Verify the actual database identity and schema before writes. Stop on uncertainty. Use fixture rollback where possible. For committed or concurrent tests remove only records owned by that run. Never truncate shared test data. Provide an optional idempotent demo script under `scripts/` restricted to the test database.

Group tests by directory and add markers as needed for `slow`, `database`, `redis`, `concurrency` and `smoke`. Keep unit tests independent of running services. Mock external APIs.

```powershell
poetry run pytest tests/unit
poetry run pytest tests/integration
poetry run pytest tests/api
poetry run pytest -m concurrency
poetry run pytest -m "not database and not redis"
poetry run pytest
poetry run pytest --cov=backend --cov-report=term-missing --cov-fail-under=80
poetry run ruff check .
poetry run ruff format --check .
poetry run mypy src/backend tests
poetry run pre-commit install
poetry run pre-commit run --all-files
```

Configure strict mypy in `pyproject.toml`. At task completion run related tests, lint, formatting and type checks. Review module coverage against [technical acceptance criteria](SPEC.md#technical-acceptance-criteria). Run all available checks at stage completion and before the owner commits. Start simulated review when the owner signals readiness.

Configure root `.pre-commit-config.yaml` for Ruff lint and format checks, strict mypy, unit tests, YAML validation, trailing whitespace and private key detection. Install hooks once. CI repeats these checks and runs integration and API tests with the overall coverage threshold on the full suite.

## 1. Design decisions

| Task | Work | Depends on | Verification |
| --- | --- | --- | --- |
| D01 | **Complete.** Adopt the [approved versions](#approved-backend-versions), [async sessions](#asynchronous-database-access) and [local workflow](#local-workflow). | None | Decisions and target commands recorded. Verify runtime behavior in the backend tasks below. |
| D02 | **Complete.** Support monobank, PrivatBank and dated NBU references for UAH, USD and EUR. | None | Reviewed [provider samples and limits](#d02-provider-research) and agreed on [rate selection](SPEC.md#rate-selection), fees, recovery, audit and administrator controls. |
| D03 | Confirm first-administrator provisioning, session handling, and avatar storage. | None | Record how the administrator is created and describe how logout, blocking, and avatar operations will be verified. |
| D04 | Confirm financial edge cases and update the conceptual data model and API drafts for the agreed first-version flows. Define rounding, percentage fee bases, fee currencies, unknown subscription fees, dated NBU cross-rates and gaps, and dashboard presentation. Confirm calendar recurrence and handling of due or missed charges. | D02 | Walk through example transfers, limit conversions, and subscription charges with and without a dated rate. Record expected balances, expense entries, and any provisional status. Include a short-month recurrence example and a delayed worker run. |

### D02 provider research

Public samples checked on 2026-12-15 without personal tokens. These excerpts illustrate response formats.

| Source | Sample fields | Implications |
| --- | --- | --- |
| [monobank](https://api.monobank.ua/bank/currency) | `{"currencyCodeA":978,"currencyCodeB":980,"date":1797317473,"rateBuy":48.56,"rateSell":49.249}` | Observed EUR/UAH, USD/UAH and EUR/USD. [API documentation](https://api.monobank.ua/docs/index.html) describes a cached list refreshed at most once per five minutes. The authenticated statement example includes commission on recorded activity. |
| [PrivatBank cashless rates](https://www.liqpay.ua/doc/api/public/exchange) | `{"ccy":"EUR","base_ccy":"UAH","buy":"48.50000","sale":"49.26108"}` | `coursid=11` returned EUR/UAH and USD/UAH without a quote timestamp. Track collection time separately. |
| [NBU dated reference](https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?valcode=EUR&date=20250115&json) | `{"cc":"EUR","rate":43.3218,"exchangedate":"15.01.2025"}` | Supports a historical lookup for spending limits. |

For a EUR/UAH quote, the bank sells EUR when the user converts UAH to EUR and buys EUR in the reverse direction. Fixing the destination amount changes the calculation, leaving the quote side unchanged. Neither public bank sample gives a transaction-specific commission. An absent fee is unknown.
The public monobank documentation describes current quotes without a historical lookup. The [PrivatBank archive](https://www.liqpay.ua/doc/api/public/archive?tab=0) describes four years of cash rates. Neither establishes historical cashless card prices. Recover dated [NBU reference rates](https://bank.gov.ua/admin_uploads/article/Instr_API_KURS_VAL_Full_eng.pdf#page=3) for limits only. Show unresolved bank gaps even after a manual retry.

### Rate collection and recovery

1. Normalize provider responses into bank, pair, buy/sell or reference rate, source time when supplied and observation time. Keep adapters independent so new banks and currencies can be added. Validate required fields, supported pairs, positive decimal values and timestamps with Pydantic.
2. Schedule bank checks every five minutes subject to provider constraints. Cache confirmed quotes in Redis for five minutes by default. Refresh stale data on demand and coordinate concurrent requests per provider. Keep validated history in PostgreSQL indefinitely. Save changes and the first successful observation each day. Update last successful check for unchanged quotes and preserve evidence of freshness separately from price changes.
3. Flag deviations above a configurable 10% from the previous confirmed comparable quote. Isolate flagged values, recheck and route unresolved cases to administrator approval or rejection. Exclude unapproved values from calculations and cache.
4. Use Celery for up to five retries with exponential backoff and jitter on transient network failures, timeouts and temporary server errors. Respect `Retry-After` on 429. Stop and log invalid requests, access errors and malformed responses. Record exhaustion and allow subsequent scheduled runs. Keep retries off the interactive request path.
5. On restart identify gaps, attempt supported backfills and process each missed subscription occurrence. Coordinate scheduled and manual retries. Preserve original dates and protect manually confirmed values against concurrent automatic updates.

## 2. Backend

| Task | Work | Depends on | Verification |
| --- | --- | --- | --- |
| B01 | Configure root Poetry files, the `src/backend/` package, typed settings, environment template and FastAPI entry point. | D01 | Install from the lockfile, start the API and test environment selection and missing settings. |
| B02 | Configure isolated dev and test PostgreSQL services, SQLAlchemy asyncio with Psycopg 3 and owner-managed Alembic. | B01 | Verify async dependency resolution, isolation and persistence across restarts. After owner migrations, query via `AsyncSession` and verify rollback. |
| B03 | Add health endpoints, async and HTTP test support, coverage, Ruff, strict mypy, pre-commit and GitHub Actions. | B02 | Test readiness with and without PostgreSQL, reject unsafe test targets and verify manual data survives repeat runs. Check hooks without services and the full suite in CI. |
| B04 | Build identity, password hashing, registration, login, JWT access and refresh, logout, and authorization. Add administrator provisioning, account listing, and blocking. S01, S11. | B02, D03 | Test registration, rejected credentials, rotation, logout, ownership checks, blocked login, active session revocation, and administrator-only access. |
| B05 | Build the profile and avatar API. S02. | B04 | Change a display name and upload an avatar, then reload the profile. Test invalid uploads and attempts to edit another user's profile. |
| B06 | Build accounts, native currencies, bank associations, opening balances, and archiving. S03. | B04, D04 | Create accounts in different currencies, verify opening balances, and test ownership and archive behavior. |
| B07 | Build categories and starter and system `Bank fees` category provisioning on registration. S04. | B04 | Verify starter categories for new users, custom category edits, category ownership, and archived category behavior. |
| B08 | Configure separate dev and test Redis containers, Celery workers and Beat. Persist outcomes and implement [retry and recovery rules](#rate-collection-and-recovery). | B02 | Verify isolation and scheduled job success, failure and retry outcomes including exhaustion and rate limiting. |
| B09 | Build monobank and PrivatBank adapters, validation, Redis caching, permanent history and gap recovery. S07. | B08, D02, D04 | Test directions, stale cache, concurrent refresh, first daily quote, unchanged values, outages, malformed data, anomaly isolation and idempotent retries. |
| B10 | Integrate the official NBU rates used to convert expenses for limits. S08. | B02, D02, D04 | Backfill missing dates and resolve rates on historical expense dates, verify conversions against fixtures, and test missing-rate handling. |
| B11 | Build income and expense entries, balance calculations, same-currency transfers, and transaction listing, interbank restrictions and financial audit logging. S03, S05, S06. | B06, B07 | Test balance changes after create, edit, and delete. Verify transaction queries, account ownership, audit before/after values, rollback, and concurrent writes against PostgreSQL. |
| B12 | Implement transfer previews, snapshots, both fixed sides, actual amounts and commission corrections. S06. | B09, B11 | Test the bank matrix, direct and two-leg quotes, historical cutoffs, stale warnings, all fee states and modes, and atomic edits and deletion including fee and audit effects. |
| B13 | Build overall and category limits with a single selected currency. S08. | B10, B11 | Verify one expense updates both relevant limits at the dated NBU rate. Check that fees count once, principal is excluded and an exceeded limit allows another expense. |
| B14 | Build schedules, missed-charge recovery, manual confirmation and automatic correction. S10. | B09, B11 | Test all [charge states](SPEC.md#subscription-currency-conversion), multiple missed months, same-currency debits, retries racing manual edits, explicit restoration and one balance effect per occurrence. |
| B15 | Expose job outcomes, synchronization gaps, retries and anomaly decisions. S12. | B04, B09, B10, B14 | Test administrator access, quote approval and rejection, safe retries, denial for regular users and privacy of financial data. |
| B16 | Build the Home analytics API. S09. | B12, B13, B14 | Reconcile balances, cash flow, spending by category, history, and limit usage against fixtures with opening balances, transfers, fees, edited transactions, and subscriptions. |
| B17 | Containerize the API after B16 using the root Dockerfile and `.dockerignore`. Finalize OpenAPI, startup instructions and the test-only demo script. Review plans, indexes, security and errors. | B03, B05, B15, B16 | Verify the full backend from a fresh isolated database with owner-applied migrations. Seed twice without duplicates. Run CI, check coverage and verify all endpoints with Swagger or Postman. |

## 3. Frontend and local release

| Task | Work | Depends on | Verification |
| --- | --- | --- | --- |
| F01 | Set up `src/frontend/` with React, TypeScript, Vite, React Router, Tailwind CSS, shadcn/ui, ESLint, Prettier, typed API access, and TanStack Query. | B17 | Build the app, verify public and protected navigation, and make a typed request to the documented backend. |
| F02 | Build Login, Register, and Profile, including token refresh, avatar upload, and sign-out. Use React Hook Form and Zod for forms and validation. S01, S02. | F01 | Register and sign in, update the profile, refresh a session, and verify protected routing after sign-out or session revocation. |
| F03 | Build Home for accounts, categories, transactions, transfers, spending limits, and analytics. Use Recharts for finance charts. S03–S09. | F02 | Exercise expense entry, destination filtering, transfer direction, estimates, stale warnings, actual amounts and fee corrections, filtering, and limit updates against the backend. Verify displayed currencies and balances. |
| F04 | Build Calendar and the Add Subscription form. S10. | F02 | Save a recurring subscription with manually entered pricing and a selected account. Verify future dates charge states, retries, manual corrections, restoration and the resulting expense in the integrated test flow. |
| F05 | Build administrator account controls and background job status views. S11, S12. | F02 | List and block a test account, verify its session is revoked, and check job outcomes, gaps, retry controls, anomaly decisions and ordinary-user access restrictions. |
| F06 | Finish responsive layouts, accessibility, loading, error and empty states, performance checks, local setup, and first-release acceptance. | F03, F04, F05 | Start from an empty database using the documented steps. Run backend checks, frontend checks, Vitest component and integration tests, and Playwright flows. Perform the three [local release acceptance scenarios](SPEC.md#local-release-acceptance) with the administrator and test accounts. |

## Independent tasks

Tasks in each group have no dependency on one another once their stated prerequisites are met. The groups show where work can proceed independently within the backend-first sequence.

| When | Independent tasks |
| --- | --- |
| At the start of planning | D01 local foundation decisions, D02 provider research, D03 identity and profile decisions |
| Once B02, D02, D03, and D04 are complete | B03 health and CI, B04 identity, B08 scheduled job infrastructure, B10 NBU rate integration |
| After B04 and D04 | B05 profile, B06 accounts, B07 categories |
| Once B08, B06, B07, D02, and D04 are complete | B09 bank rate history and B11 transactions |
| Once B09, B10, and B11 are complete | B12 cross-currency transfers, B13 spending limits, B14 subscription processing |
| After F02 | F03 Home, F04 Calendar, F05 administrator views |

## Backend architecture

### Structure and ownership

Install `backend` from `src/backend/`. Reserve `src/frontend/` for React after B17. Keep migration files in `src/migrations/`, tests in `tests/` with shared fixtures in `tests/conftest.py`, and CI in `.github/workflows/`. Keep `pyproject.toml`, `poetry.lock`, `alembic.ini`, Docker and environment files at the root.

Use a modular monolith with one PostgreSQL database per environment. Sharing a database across modules allows atomic financial updates while keeping service ownership explicit.

| Module | Owns | Collaborates with |
| --- | --- | --- |
| Identity | Users, credentials, sessions, profile, administrator roles, and account blocking | Invokes category seeding during registration. Supplies authorization for administrative job status views. |
| Accounts | Account metadata, opening balances, archive lifecycle | Uses transaction reads for account balances |
| Categories | Category management, starter categories, archive lifecycle | Used by identity, transactions, and budgets |
| Transactions | Income, expenses, transfers, and balance deltas | Validates account and category references through their repositories |
| Exchange rates | Bank and NBU rate integration, stored rates, and scheduled refresh | Supplies bank rates for transfers and subscription debits and dated NBU rates for limits |
| Subscriptions | Recurrence schedules, scheduled expenses, and provisional debit corrections | Uses exchange rates and the transaction service to record and correct expenses |
| Budgets | Monthly category limits and utilization | Uses expense aggregates and category ownership |
| Analytics | Read-only dashboard, cash flow, spending and balance series | Uses account and transaction read queries |
| Goals and import (later) | Goal progress, CSV previews and import batches | Imports through the transaction service within a batch transaction |
| Market data and watchlists (later) | Provider adapters, assets, OHLCV history, watchlists | Supplies dated prices to portfolio analytics |
| Portfolio (later) | Holdings, trades, cost basis and performance | Uses market data and financial accounts |
| Extended finance (later) | Simulations, cross-currency reports, and notifications | Uses portfolio and personal finance read queries |

Within each module, route handlers translate HTTP requests and resolve the current user. Pydantic schemas define input and output contracts. Services enforce use-case rules and control transaction boundaries. Repositories perform database queries and can flush changes within the caller's transaction. SQLAlchemy models describe persisted data. Keep shared code focused on configuration, database session setup, cross-module error mapping, and other demonstrated needs. For cross-module operations, call the owning service or a focused repository or read query. Use database startup and migration tooling independently of the HTTP application.

For example, the transaction service checks ownership of both transfer accounts and owns the database transaction that records the transfer. Balance queries reflect both sides of that record. A scheduled subscription charge calls the same expense use case used by the API. Celery workers and Beat run as separate processes using the same application modules and ownership rules.

### Architecture trade-offs

| Option | Benefit | Cost |
| --- | --- | --- |
| Single app organized primarily by technical layer | Simple startup and shared database transactions. A practical structure for a small CRUD app. | Accounts, spending, budgets, and investment rules would be spread across shared route, service, and repository directories. |
| Modular monolith with layers within each domain module | Keeps each financial workflow together and supports atomic cross-module operations in PostgreSQL. One backend API is straightforward to run, test, and integrate. | Modules share a deployment and database. Developers must explicitly maintain ownership and dependency boundaries. |
| Independently deployed services | Individual capabilities can be released and scaled separately. | Network failures, retries, distributed consistency, and operational tooling increase complexity, especially when an operation affects multiple financial records. |

The project uses the modular monolith so the first release can verify financial consistency while keeping the code navigable as more features arrive. Revisit service separation if a capability develops a concrete need for independent scaling, releases, or fault isolation.

### Asynchronous database access

D01 confirms the modular monolith and asynchronous SQLAlchemy 2 with Psycopg 3. Configure `create_async_engine()` with the `postgresql+psycopg` dialect and use `async_sessionmaker` for application sessions. Use async handlers for database I/O and keep pure financial calculations synchronous.

Give each independent concurrent task its own `AsyncSession`. Pass the same session through the sequential steps of one financial operation so the service can commit or roll back all changes together. Load required relationships explicitly. In B08, verify how Celery workers manage event loops and database connections before reusing async services.

### Technical proposals to confirm

| Decision | Proposal and trade-off | Confirm before |
| --- | --- | --- |
| Authentication | Use short-lived access JWTs and rotating refresh JWTs backed by revocable database sessions. Store refresh credential digests, lock the session during rotation, and check session state on protected requests so logout takes immediate effect. That adds a database read per protected request. Review token lifetimes, reuse handling, and browser transport before implementing auth. | D03 and B04 |
| Money and time | Keep account balances in their native currencies and use exact decimals. A user-entered effective date avoids implicit time zone conversion in date-based reporting. Confirm time zone, precision and rounding for UAH, USD and EUR. | D04 and B06 |
| Balance computation | Derive balances from opening balances and entries, with a single record per transfer. This removes a source of drift and makes history reconstructable. Profile grouped reads before adding stored balances or snapshots. | B06 and B11 |
| Financial write coordination | For a transaction mutation, lock the existing entry for edits and deletes, then lock affected accounts and referenced categories in a documented order. Include old and new references when editing. Archive operations take the same relevant row locks. Validation and writes run in one transaction. This serializes overlapping mutations and can add contention on busy accounts. | B11 and B12 |
| Scheduled jobs and external data | Plan Celery, Redis, and Celery Beat for scheduled rate collection and subscription expenses in B08, B09, and B14. Persist results that the administrator needs to inspect and make operations safe to retry. Introduce the market provider adapter in a later increment after evaluating coverage, licensing, history, quotas, and cost. | B08 for MVP jobs, later for market data |
| Investment accounting and FX | Define average-cost, fees, precision, valuation dates, and cash-account effects before designing trade storage. Define currency conversion and rates before extending monetary models. | Before the later portfolio and reporting increments |

### Verification strategy

- Unit tests cover money validation, sign rules, budget utilization, and analytics calculations.
- PostgreSQL integration tests exercise ownership, foreign keys, migrations, rollback, edits, deletes, and concurrent writes using independent sessions.
- HTTP tests cover authentication, validation errors, resource isolation, filtering, and response schemas. Use OpenAPI and Swagger or Postman to verify the released contract.
- Integration tests for external data use controlled responses for timeouts, rate limits, retries, and stale data. Keep time and provider responses controllable in tests.
- Verify corrections against a known ledger containing both a transfer and later account activity. Compare recorded balances and totals after creation, correction, and deletion. Check that transfer principal does not inflate income or expenses.
- Exercise the scheduled expense flow with repeated job delivery, a missing dated bank rate, and subsequent rate correction. Check the original expense ID and date, the account balance, and the administrator's recorded job outcome.
- Run the backend independently using the documented environment, migrations, development data, and CI checks before initializing the frontend.

## Later-release roadmap

Revisit the [feature candidates](SPEC.md#later-release-feature-candidates) after the local release is accepted. For each accepted increment, design and verify its backend before extending its frontend.

| Candidate | Implementation and dependencies | Verification |
| --- | --- | --- |
| Goals and CSV import | Build savings goals and progress tracking. Add CSV parsing, validation, previews, duplicate detection, and idempotent imports using the transaction service. Expose goal progress and CSV upload, preview, and validation feedback. | Verify goal progress, row-level feedback, duplicate handling, and safe retry of a confirmed import. |
| Market data and watchlists | Choose a market provider, then build its adapter, asset and historical price models, scheduled OHLCV collection, asset search, and watchlists. Add asset details, historical prices, and candlestick charts with Lightweight Charts. | Verify scheduled refresh, idempotent writes, caching, provider failures and rate limits, and ownership of watchlists. |
| Investment portfolio | Use asset data and financial accounts to build portfolio and trade models for stock and ETF buys and sells. Add holdings, allocation, market value, average cost, realized and unrealized profit and loss, historical performance, analytics endpoints, and corresponding screens. | Reconcile example trade histories against cash movements, holdings, and independently calculated realized and unrealized results. |
| Scenarios, reporting, and notifications | Build scenario calculations and an interactive simulator. Extend reporting with cross-currency totals and generate financial reports. Define and implement notification triggers and delivery. | Verify reproducible projections, converted totals with traceable exchange rates, report output, and notification behavior. |

### Production release candidate

1. Perform full-stack integration testing and resolve integration issues.
2. Review application security and configure production Docker Compose, Nginx, and HTTPS.
3. Finalize CI/CD, deploy after approval, and verify production startup and key user flows.
4. Prepare screenshots and architecture diagrams, finalize the README and project documentation, and release `v1.0.0`.
