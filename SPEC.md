# Finance Investment Tracker — first-version specification

This specification defines the first locally usable release. [PLAN.md](PLAN.md) defines delivery. The API and data model drafts below support implementation planning, while the feature acceptance criteria define the release requirements.

## Product and access

Finance Investment Tracker is a personal finance and investment management project. The first release focuses on everyday finance. Its baseline includes registration and sign-in, financial accounts, income and expenses, categories, transfers, monthly budgets, and financial analytics. The agreed first-release scope also includes multi-currency accounts and transfers, a subscription calendar with automatic expense recording, and administration for the local installation.

The first version runs locally for the project owner. The owner has one administrator account and can register one or two ordinary accounts for manual tests. The five user-facing sections below describe navigation. Their server operations are listed separately in the [REST API draft](#draft-rest-api).

| Section | User workflow |
| --- | --- |
| Register | Create an account with an email and password. |
| Login | Start a session and access the signed-in sections. |
| Profile | View the login email, edit the display name, and upload an avatar. |
| Home | Manage accounts, categories, income and expenses, transfers, overall and category limits, and financial analytics. |
| Calendar | Add a subscription, select the account to charge, and see upcoming payments. The resulting expenses appear in Home. |

Administrators can list and block users, monitor jobs, retry rate synchronization and review suspicious quotes. Financial records stay private to their owner.

## Features and acceptance criteria

| ID | Feature | Ready when |
| --- | --- | --- |
| S01 | Registration, authentication, and session management | A user can register with email and password, sign in, refresh a session, and sign out. Invalid credentials are rejected. Refresh rotates the credential and logout revokes the session. Protected operations reject unauthenticated access and enforce ownership. |
| S02 | Profile | A signed-in user can see their login email, change their display name, and upload an avatar. The updated profile is visible on the next visit. A user can only change their own profile. |
| S03 | Financial accounts and balances | A user can create and manage accounts with a name, type, currency, and opening balance, including accounts in different currencies. Account balances reflect recorded activity and are shown in the account's currency. Archived accounts retain their history. |
| S04 | Categories | Newly registered users receive starter categories. A user can manage their own income and expense categories. A category used in past transactions can be archived while remaining visible in history. |
| S05 | Income and expenses | A user can record, edit, and delete entries with a date, amount, account, and compatible category. The transaction list supports filtering, search, stable sorting, and pagination. Each mutation is reflected in the account balance. |
| S06 | Transfers and commission corrections | A user can transfer between their own accounts. Both balance effects are applied together. Cross-currency previews work in both directions and follow the commission and editing rules below. The transferred principal is excluded from income, expenses, and limit usage. |
| S07 | Bank exchange rate history | Retain every validated change and the first successful quote each day indefinitely. Preserve gaps, isolate anomalies and apply the [rate selection rules](#rate-selection). |
| S08 | Overall and category limits | For one month, a user can set an overall spending limit and separate category limits. An eligible expense updates the overall limit and its category limit, when configured. Each limit shows spending and the amount remaining. An expense can still be recorded after a limit is exceeded. |
| S09 | Home analytics | Home shows current account balances, period income and expenses, net cash flow, spending by category, historical balances, and monthly limit usage. Results reconcile with recorded operations. Opening balances affect balance history, and transfer principal contributes zero to income and expense totals. Amounts identify their currency. |
| S10 | Subscription calendar and automatic expenses | Add Subscription accepts a service name, next charge date, recurrence, price, currency, and account. The user enters the price and currency manually. The calendar shows upcoming charges. Each due occurrence produces one dated expense and balance update once a usable amount exists, even after downtime or retries. Cross-currency charges follow the rules below. |
| S11 | Administrator account controls | The administrator can list accounts and block them. A blocked account cannot sign in and its active sessions are revoked. Ordinary users cannot use administrative controls. The administrator's access to financial records follows the same ownership rules as any other user. |
| S12 | Administrator job and rate controls | Only administrators can view recent rate and subscription job outcomes, inspect gaps, retry synchronization and approve or reject flagged quotes. These controls expose no private transactions. |

### Rate selection

- Support monobank and PrivatBank accounts in UAH, USD and EUR. Within one bank allow all nine currency combinations between distinct owned accounts. Between banks allow only UAH to UAH. Enforce this in the API and filter destinations in Home. Derive the bank from the accounts.
- For transfers and subscriptions prefer the applicable direct bank quote. For USD/EUR without a direct quote, use the same bank's two legs through UAH and label the result as estimated. Use the bank's sale price when buying foreign currency with UAH and its purchase price when selling it. Switching the fixed side preserves the quote direction.
- Default transfers to the current date and time. Allow backdating and select the most recent applicable observation at or before the operation. For current operations refresh stale quotes first. Use a five-minute freshness window by default. For older manual transfer quotes up to 24 hours old, warn and require confirmation. Beyond that configurable limit or without a quote, require a manual rate or actual amounts. Measure age relative to the operation.
- Keep the applied rate, source and references to the original quotes for each conversion, including both legs when applicable. Manual rates may have no quote reference. A subsequent market move does not reprice a settled operation.
- Report missing observations after downtime. Recover only matching historical data. Never fill a cashless bank gap with a cash rate, an NBU reference rate or a later market quote.

### Transfer calculation and editing

- The user selects two accounts and enters either debit or credit. Preview both amounts, rate, source and commission. Allow corrections to the rate, commission or both actual amounts. Derive the rate after accounting for a known fee. With an unknown fee, label the implied rate as effective.
- Apply reliable operation-specific fees automatically. Distinguish `UNKNOWN`, confirmed `ZERO` and `KNOWN`. Show “Commission not included” for an unknown fee in a quote. Accept a fixed fee or percentage, added on top or withheld from the entered amount.
- Count a transfer fee exactly once as a `Bank fees` system expense in reports, overall limits and any matching category limit. Update or remove its effect with the transfer. Never debit a fee twice.
- The transaction list offers an edit action for a recorded transfer. When editing its commission, the form initially keeps the amount entered at creation fixed. The user can choose to keep the debit or credit fixed, and the backend recalculates the other amount.
- Saving a correction replaces the original debit and credit effects together. Both account balances are recalculated from the corrected transfer and any later activity. For example, with a fixed credit of 100 EUR, correcting a 4,400 UAH debit to include a 44 UAH fee changes the debit to 4,444 UAH and preserves the 100 EUR credit.
- If the user instead keeps the debit fixed at 4,400 UAH, a 44 UAH fee charged in UAH leaves 4,356 UAH to convert. At 44 UAH per EUR, the corrected credit is 99 EUR.

### Subscription currency conversion

- A scheduled charge is recorded against the selected account in the tracker. If the subscription and account currencies differ, the backend calculates the charge using the applicable rate and commission from the bank associated with the account.
- The expense in Home is shown in the account currency. The original amount and currency are retained to explain the conversion.
- After downtime process every missed occurrence separately with its original due date and actual creation timestamp. Recalculate affected balances, reports and limits. Retrying the same schedule and due date must never duplicate an expense.
- Use `CONFIRMED` for a charge with its applicable rate. If the due-date quote is missing, use the last applicable earlier bank rate as `PROVISIONAL`. Correct the same expense atomically if a matching quote arrives.
- Without any usable rate, show `PENDING_RATE` in Calendar without posting an expense or changing the balance. Retry automatically and allow the owner of the subscription to retry or enter the actual debit.
- Manual financial confirmation sets `MANUALLY_CONFIRMED`. Background work must preserve it until the user explicitly restores automatic calculation. Category and description edits alone do not disable automatic updates.

### Spending limit currency

The user chooses one currency for the overall limit and all category limits. For each expense, convert the recorded account-currency amount using the official [National Bank of Ukraine exchange rate](https://bank.gov.ua/admin_uploads/article/Instr_API_KURS_VAL_Full_eng.pdf#page=3) effective on the expense date. Use the converted amount to calculate spending and the amount remaining. This calculation uses the official reference rate. Transfers and subscription conversions use the associated bank as described above.

For example, with limits set in UAH, a 10 EUR grocery expense valued at 440 UAH reduces the remaining overall limit and the remaining grocery limit by 440 UAH. The original amount is still 10 EUR in the transaction list. Later exchange-rate changes leave the conversion for that date unchanged.

## Constraints

- The first release is local. Bank integrations supply rates and any reliably available commission information. The tracker records activity and updates its own balances. Actual charges and transfers take place through the user's bank or subscription service.
- The first release uses conventional application development. AI, machine learning, PyTorch, stock price prediction, RAG, LLMs, vector databases, and AI agents are outside the current scope.
- Review the [later-release candidates](#later-release-feature-candidates) and public deployment after local acceptance.

### Technical acceptance criteria

- Keep development and testing isolated. Each has a separate PostgreSQL container, credentials, persistent volume and Redis instance. Restarting containers preserves both databases, including manually entered test records.
- Reject missing required settings. Database tests must stop before writes if the connected database cannot be verified as the isolated test target. Running the suite twice must preserve manual records. Running the test data script twice must create no duplicates.
- Complete and verify the containerized backend before starting the frontend. Follow the [local workflow](PLAN.md#local-workflow) for setup and checks.
- Require strict typing and at least 80% overall backend line coverage in CI. For module acceptance require 100% for financial calculations including balances, currency conversion, commissions and limits, at least 95% for authentication and access control, and at least 90% for other business logic. Verify branches, boundary values and failures in critical calculations.

## Business rules

| Rule | Required behavior |
| --- | --- |
| Exact money | Use Python `Decimal` for arithmetic and PostgreSQL `NUMERIC` for storage. Represent amounts as decimal strings at the API boundary and include currency information. The backend performs balance, exchange, limit, and analytics calculations. |
| Valid amounts and references | Income, expense, transfer, and limit amounts are strictly positive. Opening balances can be signed. An income or expense uses a category of the same kind. A transfer uses two distinct accounts and has no category. |
| Ownership | Authorize each operation against the authenticated user. Validate the ownership of referenced accounts, categories, and schedules as well as that of the primary record. Apply the same financial ownership rules to the administrator. |
| Atomic updates | Creation, editing, and deletion must keep transactions and balances consistent. Apply both sides of a transfer and any later correction together. Concurrent requests and background retries must preserve the same financial result without duplicate charges. |
| Financial audit log | Record financial changes and automatic corrections atomically with the operation. Keep its ID, action, previous and new financial values, timestamp, user or system actor and reason for automatic changes. A history viewer is deferred. |
| Balances and totals | An opening balance contributes to current and historical balances. It is excluded from income and cash flow totals. Transfer principal moves between accounts and is excluded from income, expenses, and limit usage. Archived accounts and categories still appear in the relevant history. |

## Design decisions to confirm during implementation

- In D04 define precision, rounding, percentage fee bases and fee currencies.
- Specify subscription handling when a commission is unknown and limit conversion when an NBU rate is missing.
- Define multi-currency dashboard totals beyond the agreed limit calculations.
- Confirm which subscription intervals are supported, how a recurring charge behaves at month boundaries, and which local date applies when processing due or missed charges.
- Define how the first administrator is provisioned. Confirm session and avatar handling before implementing identity and profile.

## Local release acceptance

The application starts from the documented instructions with an empty database, migrations apply, and automated tests pass. On the integrated application, the owner can verify these three flows:

1. Register and sign in to a test account, update its profile and avatar, and verify that another account's data is inaccessible.
2. Record an expense and verify that it updates the overall and category limits. Record a cross-currency transfer, correct its commission, and verify both account balances and the exclusion of transfer principal from spending.
3. Verify that a due subscription creates exactly one expense and updates its account balance. View its background job outcome as administrator, then block the test account and verify that its active session ends and it cannot sign in again.

## Draft REST API

The routes below are a design contract for planning and illustrate same-currency operations. Update the account and transfer contracts for the [MVP cross-currency requirements](#transfer-calculation-and-editing). The implementation will publish schemas and examples through FastAPI OpenAPI and Swagger. Design extension APIs with their corresponding feature increments.

The MVP also requires contracts for subscription schedules and expenses, administrative account blocking, job status, rate retries and anomaly decisions. Define these contracts with their backend increments using the [MVP acceptance criteria](#features-and-acceptance-criteria).

### Conventions

- Business routes use `/api/v1`. Resource IDs are UUIDs. Money and ratios are JSON decimal strings without exponent notation. Identify the currency of monetary resource and analytics amounts. The cross-currency payloads will be finalized in D04. Validate monetary precision and scale before persistence.
- Use `YYYY-MM-DD` for effective dates and reporting bounds, `YYYY-MM` for budget month input and output, and UTC timestamps for audit fields. Reporting ranges use inclusive `from` and exclusive `to`.
- Use `Authorization: Bearer <access_token>` for protected routes. The proposed API testing flow accepts a refresh credential in the refresh request body. Confirm browser transport and its security controls in the auth design before implementation.
- Use `201` for creation, `200` for reads and updates, and `204` for successful deletion or logout. Use `401` for missing or invalid credentials, `404` for missing or inaccessible private resources, `409` for state conflicts such as duplicate budgets or newly assigning archived records, and `422` for input validation. Error responses include a stable `code`, a human-readable `message`, and optional field-level `details`.
- Lists that can grow use `limit` and `offset` with defaults of 50 and 0 and a maximum limit of 100. Return `items`, `total`, `limit`, and `offset`. Use a stable ID tie-breaker when sorting. Category and budget lists can use the same envelope as accounts.

### Health and identity

| Method and path | Request and result |
| --- | --- |
| `GET /health/live` | Returns process status. |
| `GET /health/ready` | Checks PostgreSQL connectivity and returns `503` when unavailable. |
| `POST /api/v1/auth/register` | Accepts `email`, `password`, and `display_name`. Creates the user and starter categories atomically and returns the profile. |
| `POST /api/v1/auth/login` | Accepts `email` and `password`. Returns `access_token`, `refresh_token`, `token_type`, and access-token `expires_in` in seconds. |
| `POST /api/v1/auth/refresh` | Accepts `refresh_token`. Returns a new token pair and invalidates the previous refresh token. |
| `POST /api/v1/auth/logout` | Revokes the authenticated session. |
| `GET /api/v1/users/me` | Returns `id`, `email`, and `display_name`. |
| `PATCH /api/v1/users/me` | Updates `display_name` and returns the profile. |

The MVP profile also supports an avatar. Define the upload contract and the avatar field in profile responses before implementing the profile API.

### Accounts and categories

| Method and path | Request and result |
| --- | --- |
| `GET /api/v1/accounts` | Lists owned accounts, including current balances. Supports `include_archived`, default false. |
| `POST /api/v1/accounts` | Accepts `name`, `type`, `opening_balance`, and `opened_on`. Returns the account, its archive status, and current balance. |
| `GET /api/v1/accounts/{id}` | Returns one owned account and current balance. |
| `PATCH /api/v1/accounts/{id}` | Updates `name`, `type`, or boolean `archived` and returns the account. |
| `GET /api/v1/categories` | Lists owned categories. Supports `kind` and `include_archived`, default false. |
| `POST /api/v1/categories` | Accepts `name` and `kind`. Returns the category with its ID and archive status. |
| `GET /api/v1/categories/{id}` | Returns one owned category. |
| `PATCH /api/v1/categories/{id}` | Updates `name` or boolean `archived` and returns the category. |

### Income, expenses, and transfers

| Method and path | Request and result |
| --- | --- |
| `GET /api/v1/transactions` | Supports `from`, `to`, `kind`, `account_id`, `category_id`, description search with `q`, and pagination. Account filtering matches either side of a transfer. Sort by `effective_on` (default descending) or `amount`, with explicit ascending or descending order and an ID tie-breaker. |
| `POST /api/v1/transactions` | Creates an income, expense, or transfer. Returns the stored record and its ID. |
| `GET /api/v1/transactions/{id}` | Returns one owned transaction. |
| `PATCH /api/v1/transactions/{id}` | Updates allowed fields and returns the record. The original kind is fixed. A transfer edit replaces both balance effects atomically. |
| `DELETE /api/v1/transactions/{id}` | Removes the transaction and its balance effects. |

All variants require `kind`, `account_id`, `amount`, and `effective_on`. They accept an optional `description`. Income and expense require a matching `category_id`. Transfers require `destination_account_id` and use `account_id` as the source.

```json
{
  "kind": "transfer",
  "account_id": "d44b14da-4c36-4b1f-adff-5f7133b41430",
  "destination_account_id": "88fe31fb-22b2-4c83-b5e4-5513458360d7",
  "amount": "125.00",
  "effective_on": "2026-09-10",
  "description": "Move money to savings"
}
```

### Budgets and dashboard

| Method and path | Request and result |
| --- | --- |
| `GET /api/v1/budgets` | Requires `month` and returns the month's budgets with `spent_amount`, `remaining_amount`, and `utilization` as a ratio where `1` means 100%. |
| `POST /api/v1/budgets` | Accepts `month`, `limit_amount`, and an optional `category_id`. Omit the category for the overall monthly limit. Returns the budget and utilization. |
| `GET /api/v1/budgets/{id}` | Returns one owned budget with utilization. |
| `PATCH /api/v1/budgets/{id}` | Updates `limit_amount` and returns the budget with utilization. |
| `DELETE /api/v1/budgets/{id}` | Removes the monthly limit. |
| `GET /api/v1/dashboard` | Requires `from`, `to`, and `budget_month`. Returns current account balances, period `income`, `expenses`, and `net_cash_flow`, expense totals by category, daily cash flow and end-of-day balance series for the period, and budget utilization for the requested month. |

The response for a range with no activity returns zero flow totals and an empty category breakdown. The daily series still reflects any opening or carried balances. Analytics follow the [data model](#balance-and-reporting-semantics).

## Draft data model

This logical PostgreSQL draft illustrates same-currency operations. Revise it for the [cross-currency transfer rules](#transfer-calculation-and-editing) before the first finance migration. Confirm monetary precision and scale during that revision.

Extend the draft as the related modules are designed. The table below lists the information the first-release model must represent. Exact columns, keys, and API payloads remain design work.

| Area | Information to represent |
| --- | --- |
| Identity and profile | An administrator role, account blocking and session revocation, and a reference to the uploaded avatar. |
| Accounts and transfers | Account currency and bank association. A cross-currency transfer needs debit and credit amounts, their currencies, the rate and applicable commission, and which amount was fixed for calculation. |
| Conversion and audit history | Operation time, applied rate, source, quote references, fee status and calculation method, manual confirmation and financial audit entries. |
| Rate history | The source, currency pair or reference currency, rate, and the date or timestamp for which it applies. Preserve the context needed to distinguish a dated rate from a provisional fallback. |
| Spending limits | The selected limit currency, calendar month, and optional expense category for each limit. Preserve the expense date used for conversion. |
| Subscriptions and jobs | The service, recurrence, next due date, manually entered amount and currency, and selected account. Associate each recorded expense with its schedule and due date so a retry can update the same occurrence. Keep job status and recent outcomes available to the administrator. |

```mermaid
erDiagram
    USERS ||--o{ AUTH_SESSIONS : owns
    USERS ||--o{ ACCOUNTS : owns
    USERS ||--o{ CATEGORIES : owns
    USERS ||--o{ TRANSACTIONS : owns
    USERS ||--o{ BUDGETS : owns
    ACCOUNTS ||--o{ TRANSACTIONS : primary_account
    ACCOUNTS |o--o{ TRANSACTIONS : destination_account
    CATEGORIES |o--o{ TRANSACTIONS : classifies
    CATEGORIES |o--o{ BUDGETS : limits
```

| Table | Proposed fields and constraints |
| --- | --- |
| `users` | `id`, unique normalized `email`, `password_hash`, `display_name`, audit timestamps. |
| `auth_sessions` | `id`, `user_id`, current `refresh_token_digest`, `expires_at`, nullable `revoked_at`, audit timestamps. Rotate the digest in the same transaction that validates it. |
| `accounts` | `id`, `user_id`, `name`, `type`, signed `opening_balance`, `opened_on`, nullable `archived_at`, audit timestamps. Start with cash, bank, and other types. |
| `categories` | `id`, `user_id`, `name`, `kind` (income or expense), nullable `archived_at`, audit timestamps. Starter categories use the same structure as custom categories. |
| `transactions` | `id`, `user_id`, `kind` (income, expense, or transfer), `account_id`, nullable `destination_account_id`, nullable `category_id`, positive `amount`, `effective_on`, nullable `description`, audit timestamps. A check constraint enforces the valid combination of kind, category, and destination. |
| `budgets` | `id`, `user_id`, nullable `category_id`, `month_start`, positive `limit_amount`, audit timestamps. Require the first day of a month, one overall limit per user and month when `category_id` is absent, and one limit per user, month, and category otherwise. |

Use UUID identifiers, `NUMERIC` for amounts, `DATE` for effective dates and reporting months, and time-zone-aware timestamps for audit fields. Use composite foreign keys that include `user_id` for private account and category references, backed by matching unique keys. Enforce category-kind compatibility and require an expense category when a budget specifies a category. Start with indexes for user transaction history by effective date and ID, and for queries by source account, destination account, and expense category. Confirm index coverage against representative PostgreSQL queries during B17.

### Balance and reporting semantics

- On a given day, an account opened by that day has its opening balance plus all signed entries through that day. Earlier dates contribute nothing. Income adds, expenses subtract, and a transfer subtracts from its primary account and adds to its destination.
- Require the entry date to be on or after the opening date of each affected account. Proposed rules allow negative balances and disallow recording future-dated entries. Keep the opening date and opening balance fixed after account creation in the MVP.
- Treat reporting ranges as start-inclusive and end-exclusive. A calendar month spans its first day through the first day of the next month. Include archived-account history and exclude opening balances and transfer principal from income, expense, and category totals.
- Aggregate end-of-day balances within a currency. Confirm the presentation of cross-currency dashboard totals in D04. An account's archive status does not alter its balance. Budget utilization uses the month's eligible expenses divided by the limit and can exceed 100%. A category limit counts only expenses in its category.
- Archiving prevents assigning the record to a new transaction or budget, while existing references remain readable and may be retained on edit. Transaction deletion removes the entry and its balance effect. Use archive for accounts and categories so their history remains resolvable.

Design extension tables with their feature increment, particularly import identity keys, provider asset identifiers, trade accounting, and historical FX rates.

## Later-release feature candidates

Review these candidates after acceptance of the first local release.

| ID | Capability | Acceptance criteria |
| --- | --- | --- |
| EXT-01 | Financial goals | Create and track savings goals against targets and view progress. |
| EXT-02 | CSV transaction import | Preview mapped rows and validation errors, identify duplicates, and safely retry a confirmed import. |
| EXT-03 | Market data and watchlists | Search supported assets, manage personal watchlists, and view asset details, interactive candlestick charts, and historical prices based on dated OHLCV data. Handle provider outages and limits explicitly. |
| EXT-04 | Investment portfolio | Record stock and ETF buys and sells linked to financial accounts. Show holdings, market value, average acquisition cost, asset allocation, realized and unrealized profit/loss, historical performance, and portfolio analytics. |
| EXT-05 | Scenario simulator | Calculate projections from user-supplied assumptions and expose those assumptions with the result. |
| EXT-06 | Cross-currency reporting | Extend currency conversion beyond spending limits to report totals with a traceable exchange rate, date, and source. |
| EXT-07 | Reports and notifications | Generate financial reports and deliver configured financial notifications. Define report formats and notification triggers before implementation. |
| EXT-08 | Subscription price suggestions | Revisit suggesting service plans and prices from reliable official sources when available. The first release uses manually entered prices. |
