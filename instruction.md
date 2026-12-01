# Task: Raise Steadfast Automated Test Coverage to 90%

Improve automated test coverage for the Steadfast monorepo without changing the trading rules or placing real broker orders.

## Repository

- `steadfast-api/`: Node.js 22, TypeScript, native ESM, Express, SQLite. Tests use `node --import=tsx --test test/*.test.ts`.
- `steadfast-app/`: Vue 3, TypeScript, Vite, Vitest, and Vue Test Utils.
- `steadfast-websocket/`: Python WebSocket, risk-monitor, and startup tests using `unittest`.
- `docs/TEST_STATUS.md`: maintain the repository's latest observed test evidence.
- `docs/stoploss-target-trailing.md`: maintain coverage commands and SL/target behavior.

Read existing test and source files before editing. Reuse their fixtures, mocks, helper functions, coding conventions, and package scripts.

## Safety and scope

1. Set `TRADING_ENABLED=false` for every test and build command unless the task explicitly requires a live-broker check.
2. Never use a real broker, real credentials, a real account, or a live trading endpoint in automated tests.
3. Mock Flattrade/Shoonya HTTP calls, WebSocket feeds, timers, market data, and order responses.
4. Do not change trading strategies or execution rules merely to improve testability.
5. Preserve existing architecture, public behavior, and backward compatibility.
6. Do not disable tests, weaken assertions, exclude business logic to raise percentages, or mock the behavior under test.
7. Refactor production code only when a real testability problem is identified; explain and test any refactor.

## Coverage targets

Establish reproducible baseline and final coverage reports for each testable package and report:

| Metric | Baseline | Final | Target |
|---|---:|---:|---:|
| Statements | Actual | Actual | 90% |
| Branches | Actual | Actual | 90% |
| Functions | Actual | Actual | 90% |
| Lines | Actual | Actual | 90% |

The 90% targets apply to the appropriate source-code scope in each package. The frontend's existing `70.01%` risk-only Vitest threshold is a partial check, not package-wide enforcement. The API's Node coverage currently reports lines, branches, and functions but has no checked-in threshold command and does not report statements. Do not claim monorepo-wide coverage from a single package or a partial test run.

Do not fabricate coverage. If 90% is genuinely unattainable, document exact package metrics, remaining gaps, exclusions with justification, and concrete blockers.

## Baseline and implementation

Before changing source or tests:

1. Inspect package manifests, test configuration, test directories, and existing test utilities.
2. Run the complete existing suites with trading disabled. The WebSocket
   configuration tests must run without `PROFILE=dev`; the other suites use
   the development profile:
   - `TRADING_ENABLED=false npm test --prefix steadfast-api`
   - `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run`
   - `cd steadfast-websocket && env -u PROFILE TRADING_ENABLED=false .venv/bin/python -m unittest test_config`
   - `cd steadfast-websocket && TRADING_ENABLED=false PROFILE=dev .venv/bin/python -m unittest test_startup test_flattrade_lifecycle test_risk_monitor`
3. Run typechecks and production builds:
   - `npm run typecheck --prefix steadfast-api`
   - `npm run typecheck --prefix steadfast-app`
   - `TRADING_ENABLED=false PROFILE=prod VITE_BASE_URL=https://trade.nagabyte.com npm run build --prefix steadfast-app`
4. Generate baseline coverage with the repository's existing toolchain. Use package-specific include/exclude settings and name the source scope.
5. Identify uncovered statements, branches, functions, and lines. Prioritize critical trading behavior, then infrastructure, then UI.

Implement tests incrementally. After each focused phase, rerun the relevant suite and update measured coverage.

## Required high-risk areas

Add meaningful tests for, at minimum:

- BUY/SELL execution, order acceptance versus fill, modifications, cancellations, partial fills, duplicate submissions, status transitions, and broker/network failures.
- Fixed SL, fixed target, trailing SL, target trailing, lot-level SL/target, trigger ordering, milestone ratcheting, price gaps, rapid ticks, simultaneous trigger conditions, partial exits, and repeated-trigger prevention.
- Lot creation, synchronization, legacy lots, quantity/lot allocation, independent lot P&L, parent-versus-lot priority, restarts, and reconciliation.
- Flattrade authentication/session expiry, API parsing, TradeBook/OrderBook/PositionBook retrieval, invalid responses, timeouts, reconnection, and stale or duplicated ticks.
- Central reconciliation for missing/duplicate positions and orders, uncertain exits, partial fills, restart recovery, leases, repeated cycles, and verified versus unverified evidence.
- API validation, authentication/authorization, missing/invalid payloads, HTTP errors, unexpected exceptions, and contract consistency.
- SQLite CRUD, migrations, transactions, rollbacks, concurrent updates, invalid state, and restart persistence.
- Vue rendering and interactions, forms, state, refresh windows, SL/target controls, reconciliation notices, loading/error/empty states, navigation, and WebSocket updates.
- Financial calculations, quantity boundaries, decimal rounding, null/empty/invalid values, stale and out-of-order data, duplicate requests, races, database failures, and interrupted WebSocket/API responses.

Use unit tests for isolated logic, integration tests for module interactions, mocked contract tests for brokers, and end-to-end tests only for stable, important workflows.

## Test quality

Every meaningful test must assert:

- Expected output or state.
- State transitions and side effects.
- Error handling and boundary conditions.
- Broker calls are never real and no live order can be triggered.

Use deterministic fixtures, realistic broker responses, fake timers for time-dependent behavior, and properly awaited async/concurrent behavior. Financial tests must verify precision and rounding behavior.

## Coverage enforcement

Configure or update the existing coverage tooling so each applicable package can enforce 90% for statements, branches, functions, and lines. Coverage configuration must:

- Cover production source, not test files or generated artifacts.
- Return a non-zero exit code below threshold.
- Be runnable with one repository-documented command.
- Include genuine error branches and business logic.
- Keep partial package thresholds clearly separated from monorepo-wide requirements.

Do not lower existing thresholds. Where thresholds cannot yet reach 90%, raise them only after measured evidence and document the remaining blocker.

## Documentation

Update existing documentation, primarily `docs/TEST_STATUS.md`, and `docs/stoploss-target-trailing.md` where commands or risk coverage change. Record:

- Baseline and final metrics.
- Coverage by package/module.
- Added and modified test files.
- Production files modified and why.
- Critical scenarios covered.
- Remaining uncovered code and exclusions.
- Test, coverage, typecheck, build, and reproduction commands.
- Known broker/live-trading limitations.

Update the test-status snapshot only with actual observed results. Clearly label the run date, scope, mocked safety, and any intermediate failures that were resolved.

## Definition of done

The task is complete only when:

- Existing and newly added tests pass.
- Measured overall coverage reaches at least 90% in all four metrics, or a genuine blocker is documented exactly.
- Critical trading behavior has meaningful unit and integration coverage.
- Automated tests cannot place real broker orders.
- Typechecks and production builds succeed.
- No existing functionality is intentionally weakened.
- Reproducible coverage commands exist and CI enforces applicable thresholds.
- `docs/TEST_STATUS.md` contains the actual baseline/final comparison and limitations.