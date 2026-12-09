# Test status

This is the latest **observed** test evidence for the current uncommitted
working tree, not a production or end-to-end safety certification.

## Group SL-LMT transport parity: 2026-12-09

- All 25 `brokerStops.test.ts` tests pass. The HTTP transport regression checks
  literal JSON envelopes for placement, modification and cancellation, one-time
  special-symbol encoding, unchanged trigger/limit terms and ownership tags.
- Nine selected `trailingProtection.test.ts` cases pass, covering group plus,
  short-side limits, default entry behavior, manual-order envelope parity,
  HTTP 400 rejections and cancellation.
- API typecheck passes. The official Flattrade SDK source confirms literal
  JSON envelopes and encoded symbols. Production journal output is truncated
  before the failed request; the exact broker-side reason remains unverified.
  No live orders were placed and no deployment was performed.

## Target T toggle and target deletion: 2026-12-08

- 47 focused frontend tests pass in `VirtualStopLevel.test.ts`,
  `useLotPositions.test.ts`, and `PositionsTableComponent.test.ts`:
  T off/on preserves the target, target deletion
  works with trailing on or off, cancels queued edits, and applies the server
  acknowledgement without changing another leg.
- Four focused API tests pass: default trailing on fills, fixed-target behavior
  when paused, and atomic target/trailing deletion with persistence, group
  isolation, unchanged SL, and stale target-trigger rejection.
- The broader target/trailing API selector passes 22 of 23 tests; the previously
  documented `server target trailing is mandatory but its trail distance remains editable`
  fixture still returns 409 instead of 200.
- API and frontend typechecks pass. No live orders or broker-connected UI
  validation were performed.

## Opt-in group SL-LMT: 2026-12-08

- 136 of 138 mocked API tests pass across broker stops, grouped protection,
  reconciliation and risk persistence. The two previously documented
  trading-day fixtures still fail with 409 instead of 200. New cases verify
  no automatic entry stop, explicit group placement, side-correct one-rupee
  limits, stale SL rejection, duplicate blocking, same-order updates,
  cancellation confirmation and explicit re-arming.
- 105 focused frontend tests pass across ten files, including desktop/mobile
  group actions, saved/suggested SL selection, trigger-pending cancellation
  rejection, unsaved-SL draft blocking, unchanged dropdown dialogs and
  virtual-level behavior.
- API and frontend typechecks and the frontend production build pass.
  The existing bundle-size warning remains. No live broker order, deployment
  or broker-connected browser session was used.

## One-way SL synchronization and pending-order editing: 2026-12-07

- 134 of 136 mocked API tests pass across broker stops, entry/target
  protection, reconciliation and risk persistence. The two existing fixed
  trading-day fixture tests still fail with 409 instead of 200. Coverage
  includes grouped/manual SL synchronization, target trailing, unchanged
  direct broker edits, stale terms, rejection, uncertain requests, partial
  fills, total quantities and exit-coverage checks.
- 74 focused frontend tests pass. Both typechecks and the frontend production
  build pass; the existing bundle-size warning remains. No broker-connected
  UI, real order or deployment was tested.

## Default group SL-LMT and controls: 2026-12-07

- Mocked broker-stop and trailing suites cover low-price quote and band checks,
  unsafe and stale quote rejection, recovery, trigger edits, and advancement of
  the same broker order after a target crossing. The same two previously
  documented trailing-protection trading-day fixture tests fail (409 versus 200).
- 57 focused frontend tests pass. Both typechecks and the frontend build pass;
  the existing bundle-size warning remains. No live broker order was placed.

## Managed-entry defaults at all premiums: 2026-12-07

- The API protection suite passes 68 of 70 tests, including normal and
  low-premium defaults, additional groups, delayed position snapshots,
  invalid broker prices, partial fills and preserved edits. The same two
  previously documented trading-day fixture tests fail (409 versus 200).
- The entry, positions, virtual-level and lot-position frontend tests pass
  (48 tests), covering BUY and SELL calls and puts.
  API and frontend typechecks pass. No deployed or live-broker order was tested.

## Manual SL-LMT dialog: 2026-12-07

- 43 focused frontend tests pass, including the mounted trade-page dialog,
  quote identity, late quotes and trigger/limit editing. Frontend typecheck and
  build pass; the existing chunk-size warning remains. No live broker or
  actual order was tested.

## Managed-entry virtual defaults and trades: 2026-12-07

- Six focused mocked API tests pass for long/short defaults, group isolation,
  preserved edits, partial fills and broker-confirmed trailing. The full protection test file
  passes 64 of 66 tests; two existing trading-day fixture failures remain.
- The full frontend suite passes 156 tests. Both typechecks and the frontend build
  pass; the build retains its chunk-size warning. No live broker or order was
  tested.

## Target trailing recheck: 2026-12-04

- **7 API**, **23 frontend** and **25 WebSocket** focused tests pass with
  mocks. At a long target of ₹120 and step ₹10, the exact ₹120 crossing
  advances SL to ₹120 and target to ₹130 without an exit; a later SL
  crossing submits a limit exit for one lot. No live order or deployment
  was tested.

## Group target trailing and responsive layout: 2026-12-03

- **8 focused API tests**, **25 WebSocket monitor/dispatch tests**, and
  **42 frontend tests** pass with mocked data. The API protection file passes
  **59 of 61 tests**; the same two previously documented trading-day fixture
  failures remain. Both typechecks and the frontend build pass; the build
  retains its existing chunk-size warning.
- A local offline trade-view fixture was measured at 320, 375, 390, 768, 980
  and 1440px. The mobile strike controls fit without overlap, and the trade
  container uses the available width. The fixture's broker requests were
  intentionally unavailable; its startup logged network errors. No live
  broker, order, deployment or end-to-end validation was performed.

## Virtual-level WebSocket/UI sync: 2026-12-03

- **4 focused API tests**, **56 WebSocket monitor/lifecycle tests**, and
  **30 frontend tests** pass with mocked broker interactions. Coverage includes
  saved levels and removal, suspended virtual SL, change notifications,
  reconnect, failed refresh and an update racing a local edit.
- Both TypeScript typechecks and the frontend production build pass; Pylance
  syntax checks pass for both changed Python files. The build retains its
  chunk-size warning. No live broker stream, orders or deployment were tested.

## Mobile positions layout: 2026-12-03

- **21 focused tests** pass across positions and virtual levels, including
  separate mobile SL-LMT and selected-lot exit actions. Frontend typecheck and
  build pass with the existing chunk-size warning.
- A local mock-only position-card fixture was checked at 320px and 390px:
  no horizontal overflow was observed and the panel expanded with its content.
  The full trade page and live broker behavior were not checked.

## Strike controls and position layout: 2026-12-03

- After the column-alignment adjustment, the positions-table suite passes
  **15 tests**. The adjusted spacing has not been rechecked in a browser.
- **26 focused tests** pass across strike selection, expiry selection, virtual
  levels and the positions table. Frontend typecheck and production build pass
  with the existing chunk-size warning.
- A local mock-only browser fixture verified adjacent-strike selection and
  disabled boundaries; desktop exit buttons shared the same right edge. No
  broker connection or orders were used.

## Funds estimates: 2026-12-03

- The focused P&L and broker-display suites pass **16 tests**, covering
  broker-reported and estimated Used, a zero broker margin, missing option
  cost, and Available as Funds plus net P&L independently of Used. Frontend
  typecheck and production build pass with the existing chunk-size warning.
  No broker balances or live settlement were verified.

## Compact manual SL-LMT dialog: 2026-12-03

- The focused manual-stop and positions-table suites pass **22 tests**,
  including sell-stop defaults at and below the ₹1 trigger floor.
- Frontend typecheck and production build pass; the existing chunk-size warning
  remains. The dialog was not visually checked in a browser and no live orders
  were placed.

## LTP-based virtual levels and exit target: 2026-12-03

- The full frontend suite passes **138 tests**; both typechecks and the
  frontend production build pass (existing large-chunk warning).
- The full API suite passes **141 of 143 tests**; the same two documented
  trading-day fixture failures remain. Mocked tests cover group target exits,
  long/short crossing, stale changes, pending external stops, managed-stop
  coordination, and uncertain broker acknowledgements.
- The existing WebSocket risk-monitor and Flattrade lifecycle suites pass
  **54 tests** with `PROFILE=dev` in the existing virtual environment.
- The updated controls have not been visually verified in a browser.
- No live orders were placed. Pending unidentified/shared broker stops remain
  the user's responsibility and can reopen or reverse a position.

## SL/target row and notifications: 2026-12-03

- Frontend typecheck and production build pass; the build retains its existing
  large-chunk warning. A focused selection of 74 table, notification, lot,
  order, P&L and protection tests passes, covering the revised displays, timing,
  outside click, contract-lot parent exits and the existing manual-stop path.
  No live orders or broker balance verification were made.
- The full frontend suite passes **135 tests**; frontend and API typechecks and
  the frontend production build pass. Mocked API tests cover separate virtual
  SL deletion, long/short triggers, stale revisions, external pending stops,
  ambiguous submissions, repeated partial-fill reconciliation, and managed
  unprotected partial group exits, and partial emergency exits after definite
  stop rejection. Used and Available are estimates, not
  certified broker or next-day settlement figures. See
  [implementation status](IMPLEMENTATION_STATUS.md) for safety limitations.
- The full API suite passes **134 of 136 tests**. The two previously
  documented default-protection trading-day fixture failures remain: broker
  stops/lot-wise protection and editable target-trailing distance each expect
  HTTP 200 but receive 409. No live broker orders or deployment were made.

## Manual SL-LMT wire format and HTTP rejections: 2026-12-03

- Two new regressions first failed: manual stops used a different encoded
  envelope from working limit orders, and HTTP 400 `Not_Ok` was reported as
  uncertainty instead of a broker rejection.
- The focused manual-stop/position-exit selection now passes **12 tests**.
  New cases compare exact request envelopes with the working exit path,
  assert encoded symbols/SL-LMT trigger and limit fields, expose HTTP 400
  rejection details with session-key redaction, preserve partially submitted
  order IDs/quantities, and retain uncertainty for timeouts, HTTP 500 and
  contradictory replies containing an order ID. No automatic retries occur.
- Another **36 tests** pass across broker stops, trading gates and route
  account/session enforcement; API typecheck passes.
  All broker responses are mocked; no live orders or
  deployment. Supplied production logs show HTTP 400 invalid-request responses
  but redact the exact broker message, so live acceptance is not established.

## Queued notifications, direct manual stops and history groups: 2026-12-02 UI revision

- Seven targeted frontend suites passed **59 tests**: exact lone/queued timing,
  retained newest-first history, dismissal/Clear, unchanged polling, connection
  colors, summary placement, faded closed rows, direct stop snapshots and
  captured lot sizes, chronological/FIFO closes, flat/re-entry, short reversals,
  carry fallback, product-separated allocations, compatible ownership IDs and
  fresh unowned-group exits.
- Targeted API manual-stop/fresh-exit regression selection passed **10 tests**;
  full broker-stop and trading-gate suites passed **27 tests**. Manual stops
  never read OrderBook or require a contract CSV, leave existing owned/pending
  stops unchanged, split captured larger quantities, and expose rejection,
  partial acknowledged quantities/IDs and uncertain responses without retrying.
- The full trailing-protection run retains the same two documented fixture
  failures (expected HTTP 200, received 409); the revised manual-stop cases pass.
- Both typechecks and the frontend production build pass. Scoped changed
  notification/table/lot/order code passes ESLint; pre-existing unused imports/
  declarations and Bootstrap event-modifier findings remain elsewhere.
- A local browser fixture uses actual Vue components with mocked HTTP/sockets.
  At **1440, 1200, 992, 768 and 375px**, outer gaps/padding measure **16px**,
  SL/T/TT boundaries measure **0px**, and there is no document overflow.
  Closed-row opacity is **0.45**. The corrected history example shows a closed
  three-lot group and a separate five-lot group with two lots remaining.
  The single transient row sits above Total Capital, advances after two
  seconds, disappears after the batch and retains newest-first bell history
  with **1px** separators.
  Settings hotkeys persisted when toggled; Clear emptied history and queue.
  The temporary fixture was removed and its helper server stopped afterward.

No live orders, deployment or broker fill/feed certification. Earlier records
below describe superseded matching-stop and independent below-spot timing.

## All notifications below spot: 2026-12-02 follow-up

The notification suite passed **5 tests** covering action and navigation notice
sources, independent exact ten-second expiry, overlapping messages,
deduplication, unchanged polling and navigation timer replacement. Vue
typecheck and production build passed; the existing large-chunk warning remains.
Targeted lint retains the pre-existing unused `value` type parameter in
`globalStore.ts`; notification tests introduce no lint errors.
No live broker calls or orders were made.

## Editable-lot SL-LMT, ATM and compact layout: 2026-12-02

- Focused frontend order, stop-dialog, ATM, catalog, WebSocket, table and lot
  suites: **54 passed**. Cases cover editable lots without a verified group,
  actual position context, preserved prices, malformed acknowledgements,
  independent/clamped ATM selection, refreshed metadata, single-flight catalog
  fetching, retained data on failures and exchange-aware replay timestamps.
- Targeted API manual-stop/fresh-exit tests: **9 passed**; full broker-stop and
  trading-gate suites: **33 passed**. Coverage includes create/update without
  a ledger, unmatched-quantity creation, distinct split-order IDs, custom owned
  limits confirmed across restart, restored milestone offsets, confirmed empty
  books, unavailable books and ambiguous owned/acknowledgement states.
- Python Flattrade lifecycle suite: **30 passed**, including late-subscriber
  cache replay, REST initialization without a live-tick timestamp and live
  subscriptions established before potentially slow quote seeding. Pylance
  syntax check passed; relay diagnostics contain only the existing unused
  `message`/`attempt` hints.
- Both typechecks and the Vue production build passed. Targeted changed
  order/catalog/ATM/stream/table code passes ESLint. Existing TradeView,
  useTradeView and WebSocket-test lint findings remain; the build retains its
  large-chunk warning.
- A local browser fixture mocked all broker HTTP calls and sockets. Actual
  gaps measured **8px** at 1440, 1200, 768 and 375px with no horizontal overflow.
  Message placement, column order, position-dialog defaults (three lots,
  trigger 333.5, limit 332.5), editable quantity and mocked submission passed.
  The fixture is removed after verification.

No live orders, deployment or broker fill/production-feed certification.
Supplied logs show successful symbol requests but do not include quote payloads
proving a live-feed failure. Older test records below describe prior semantics;
the exact-group manual-stop restriction has now been superseded.

## Fresh Close All / position Exit: 2026-12-02

The focused frontend order, stop-loss, lot and position-table suites passed
40 tests. Cases verify fresh exit submission with/without existing stops,
unchanged pending-order submission paths, preserved multi-lot group quantity,
duplicate-click blocking and uncertain-response messages.
The full API trading-gate suite passed nine tests. Targeted mocked API tests
also passed for long/short fresh exits, unchanged existing stops, missing
protection, current side/quantity validation and unavailable prices; existing
coordinated creation/re-arm regression checks passed.
Both typechecks, changed-composable ESLint and the Vue production build
passed. The existing build chunk warning remains. No live orders, deployment
or fill verification occurred. Fresh exits intentionally do not coordinate
protective ownership; manual cancellation and cross-client/snapshot races
remain risks.

## Manual stop-loss dropdown: 2026-12-02

The focused frontend stop-loss, order-management and lot suites passed 29
tests. They cover long/short defaults, PUT LTP selection, preserved edits,
explicit group selection, opposite-side legacy payloads, price validation,
changed context and duplicate-click/error handling. Vue typecheck and the
production build passed; the existing large-chunk warning remains.

The unchanged API lot-route and trailing-protection suites passed 27 of 29
tests. The same two previously documented fixture failures remain:
`broker stops and lot-wise protection cannot be disabled` and
`server target trailing is mandatory but its trail distance remains editable`
expect HTTP 200 but receive 409. Grouped stop creation, group trigger editing
and re-arming after confirmed external cancellation passed.
Those three API paths also passed a separate targeted run. Changed frontend
composables/tests pass ESLint; the trade view retains seven pre-existing
lint errors (Bootstrap event modifiers and unused imports).
All broker calls were mocked. No live orders or deployment were performed.

## Missing protected entry groups: 2026-12-02

The lot-route and ledger suites passed 17 tests, and five focused protection
tests passed, including additive recovery, preservation of an existing stop,
blocking ambiguous allocations and rearming only with verified entry settings.
The focused position-table and lot suites passed 16 tests. Both typechecks and
the Vue production build passed; the build retains its large-chunk warning.
All broker calls were mocked; no live position, stop or deployment was verified.

## Position P&L display: 2026-12-02

The focused position table, lot and P&L suites passed 24 tests; Vue
typecheck and production build passed (the build retains its large-chunk
warning). Tests cover position totals with hidden completed lots, lot
reconciliation, missing lot prices and price factors. No live broker values
or deployment were verified.

## Rejection and emergency-exit follow-up: 2026-12-02

The API now distinguishes an explicitly worded HTTP 4xx `Not_Ok` broker
rejection from an uncertain transport or server failure. Focused mocked
tests cover the Axios response, safe broker-message allowlisting, ambiguous
responses, and absence of an automatic reconciliation retry. A manual emergency
exit now uses retained definite-rejection evidence and a durable order intent;
existing uncertain records are not repaired by this change.

| Validation | Observed result |
| --- | --- |
| Diagnostics, broker-stop and lot-route tests | 32 passed |
| Focused rejected-order and emergency-exit tests | 7 passed |
| API and Vue typechecks | Passed |
| Full API suite with Node source coverage | 105 of 107 passed; two existing trading-day fixture failures described below. Coverage: 83.45% lines, 72.14% branches, 85.06% functions; Node did not report statements. |
| Full Vue unit suite with source coverage | 80 passed in 19 files; 35.16% statements, 67.34% branches, 56.52% functions, 35.16% lines. |
| Vue production build | Passed; existing large-chunk warning. |
| WebSocket suites before this follow-up, config separately | 12 config tests and 67 other tests passed; combined Python statement/branch coverage 79%. Python was unchanged. |

These are package-wide coverage results, not the requested 90% in every
category. No live broker requests, orders or deployment were performed.
Mocked emergency tests cover long/short pricing, invalid quotes, concurrent
clicks, durable uncertainty after restart, contradictory order terms,
unattributed fills, partial/full fill reconciliation, and a manual retry for
the remaining quantity after confirmed partial cancellation. They do not prove
broker depth freshness, external-order race safety or the unimplemented
three-attempt repricing policy.

## API diagnostics: 2026-12-02

For the response-message and broker-field diagnostics update, the focused
diagnostics and broker-stop suites passed 26 tests and API typecheck passed.
Tests also check that the lifecycle error is logged while untrusted response
text is withheld and returned unchanged to the client. No live broker request
or deployment was performed for this update.

| Validation | Observed result |
| --- | --- |
| Diagnostics and broker-stop tests | 21 passed |
| Focused trailing-protection entry, rejection, missing-order and lifecycle tests | 4 passed |
| API typecheck | Passed |

Tests check request and broker-response credential exclusion, error
classification, stop-state logging, and a reopened-position lifecycle
mismatch, including missing and malformed observations and mismatched terms.
The full trailing-protection test file also had two failures in
default-rule tests: their fixture uses 2026-12-01 fills while the risk router
uses the current trading day. No live broker requests or deployment were
performed.

## Trading UI refinement: 2026-12-02

| Validation | Observed result |
| --- | --- |
| Focused position, orders/trades, and P&L component tests | 7 passed across 3 files |
| Full Vue unit suite (`TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run`) | 79 passed across 19 files |
| Vue typecheck (`npm run typecheck --prefix steadfast-app`) | Passed |
| Vue production build (`TRADING_ENABLED=false npm run build --prefix steadfast-app`) | Passed; existing large-chunk warning |

Focused regressions verify that the position table omits the SL-LMT status
column, retains saved SL/target levels read-only when broker confirmation is
unresolved, the pending-only view filters active orders on desktop and mobile
without showing trades, and the P&L summary omits duplicate brokerage and
net-P&L labels while laying out six metrics in one desktop row. Filtering
includes active partial-fill and trigger-pending broker order states. The build
and typecheck cover the new order tab and compact SL/T/TT entry inputs.
No live broker requests, orders, or deployment were performed.

## Mandatory server trailing and entry-order groups: 2026-12-01 follow-up

This section supersedes earlier snapshots below that describe independent
per-contract stops, browser triggers, optional target trailing, or trailing
stop-loss behavior.

| Validation | Observed result |
| --- | --- |
| Vue unit suite (`TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run`) | 77 passed across 19 files |
| API suite (`TRADING_ENABLED=false npm test --prefix steadfast-api`) | 91 passed |
| Vue and API typechecks | Passed (`npm run typecheck --prefix steadfast-app` and `npm run typecheck --prefix steadfast-api`) |
| Risk coverage (`TRADING_ENABLED=false npm run test:risk:coverage --prefix steadfast-app`) | 19 passed; 91.09% statements/lines, 75.83% branches, and 100% functions overall; per-file thresholds passed |
| Vue production build (`TRADING_ENABLED=false npm run build --prefix steadfast-app`) | Passed; existing large-chunk warning |

Regressions cover mandatory positive SL/target/trailing entry settings with
server monitoring, grouped row display and ₹1 trigger changes, removal of
browser risk-progress handling, sync invalidation for in-flight snapshots, and
managed exits routed through the lot API even when the local ledger is empty.
Protection methods cannot send a disable request. API tests cover grouped
stops, target milestone advancement on the same SL-LMT, broker cancellation
confirmation, ownership, and partial exits.

All broker calls were mocked. No real orders, deployment, or live broker
acceptance/fill behavior were tested. The build emitted only the existing
large-chunk warning.

## Independent per-lot broker SL-LMT: 2026-12-01 evening

This follow-up supersedes earlier aggregate-stop and trailing-toggle behavior.

| Validation | Observed result |
| --- | --- |
| Vue unit suite (`TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run`) | 137 passed across 20 files |
| API suite (`TRADING_ENABLED=false npm test --prefix steadfast-api`) | 121 passed |
| Vue and API `npm run typecheck --prefix <package>` | Passed |
| Vue production build (`TRADING_ENABLED=false npm run build --prefix steadfast-app`) | Passed; existing large-chunk warning |
| Mocked desktop component browser check, 1280px | Side / SL-LMT / SL order; five expanded lots; editing symbol trigger updated all five; collapse removed lot rows |
| Mocked mobile component browser check, 390 x 844 | Five expanded lot cards; document width 376px, with no horizontal page overflow |

Regressions cover five broker orders for five lots, default-On entry intent
without virtual predefined SL or target trailing, missing contract metadata
verification, individual and bulk trigger edits preserving broker IDs, static
SL-only orders, trailing Off retaining stops, explicit cancellation/re-enable,
broker rejection without blind retry, missing-book uncertainty, verified
startup recovery, separate symbol targets and coordinated exits. UI tests
distinguish enabled intent from confirmed coverage and keep virtual-lifecycle
fixtures explicitly opted out of broker protection.

The desktop Lot-wise, Target trailing and SL-LMT columns measured 46px, 62px
and 68px respectively. Browser transport and test broker calls were mocked.
The temporary browser harness was deleted and its Vite server stopped.
No live API service or broker orders were used, nothing was deployed, and the
reported account's actual rejection was not inspected. Python production code
was unchanged and its suite was not rerun for this follow-up.

## Symbol/lot protection controls follow-up: 2026-12-01

| Validation | Observed result |
| --- | --- |
| Vue unit suite (`TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run`) | 132 passed across 20 files |
| API suite (`TRADING_ENABLED=false npm test --prefix steadfast-api`) | 117 passed, including typecheck |
| Vue and API `npm run typecheck --prefix <package>` | Passed |
| Vue production build (`TRADING_ENABLED=false npm run build --prefix steadfast-app`) | Passed; existing large-chunk warning |
| Local component browser check with mocked Axios transport | Desktop Lot-wise expansion/collapse, all-lots trailing On/Off, independent symbol editors, and add cells without a dash passed |
| Mobile component browser check, 390 x 844 | Two lot cards expanded and collapsed with Lot-wise; no horizontal page overflow |

Focused regressions verify:

- A verified first manual addition clears only the missing-configuration
  marker. Contradictory lifecycle flags remain blocked with detailed reasons.
- An invalid SL distance returns a specific correction without suspending an
  existing target; a corrected SL can then be added.
- Manual symbol/lot trailing places a mocked real `SL-LMT`, waits for broker
  cancellation, and can be re-enabled. Unconfirmed levels render Check broker
  rather than editable confirmed prices.
- Symbol SL/target remain separate from lot levels. Long/short first-crossing
  selection, earlier lot exits, subsequent symbol exits of remaining lots,
  disabled lot levels, and symbol monitor precedence are covered.
- A symbol target crossing converts existing lot stops to LMT exits; repeated
  requests do not create duplicate sells. Existing Close All/selected/count
  managed-exit routing remains covered.
- Symbol independent TSL is explicitly rejected in Lot-wise mode rather than
  silently left unmonitored; fixed symbol SL and lot broker trailing remain
  available.
- The Select-column expander is absent, Lot-wise controls desktop/mobile
  expansion, and empty add cells have no extra dash. Set-level adjustment
  buttons are preserved.
- Notification replacement resets the ten-second lifetime, including in the
  navigation timer, and messages include recovery reasons.

Changed implementation is in the app's protection/risk/lot composables,
protection/global stores, positions/notification/broker-level components and
trade view; API changes cover risk/lot routes, effective lot levels, manual
rule merging and trailing-mode validation. Related tests are in existing
component/composable/API files plus `NotificationComponent.test.ts`.

The browser used a temporary standalone component harness with mock transport,
not a broker-connected account. It was removed and its local Vite server was
stopped. No API service was started for browser verification, no broker orders
were placed, and nothing was deployed. Python/WebSocket production code was
unchanged and its suite was not rerun for this follow-up. Acceptance, fills,
live timing and outage recovery remain unverified.

## SL/target controls and WebSocket synchronization: 2026-12-01

| Validation | Observed result |
| --- | --- |
| Vue unit suite (`TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run`) | 124 passed across 19 files |
| API suite (`TRADING_ENABLED=false npm test --prefix steadfast-api`) | 110 passed, including typecheck and the trailing progress/exit contract regression |
| Python configuration suite (`env -u PROFILE TRADING_ENABLED=false .venv/bin/python -m unittest test_config`) | 12 passed |
| Python startup, Flattrade lifecycle and risk suites (`TRADING_ENABLED=false PROFILE=dev .venv/bin/python -m unittest test_startup test_flattrade_lifecycle test_risk_monitor`) | 67 passed |
| Vue typecheck and production build | Passed; existing large-chunk warning |
| Python syntax checks through Pylance | No syntax errors in changed Python files |

Regressions cover manual add with predefined switches off, immediate recovered
rule mirrors, forced Server selection, per-lot identity and sibling isolation,
late refreshes after edits, compact desktop/mobile cells, and omission of flat
position broker levels. WebSocket tests cover live trailing-SL display updates,
matching revisions, no backward movement from older API snapshots, tick-driven
exits without browser clients, progress-before-exit ordering and failed-progress
retry behavior. The API contract regression demonstrates that an unflushed
trailing stop crossing is rejected and the flushed level permits exactly one
mocked exit.

A local browser check confirmed that conflicting persisted target-trailing/UI
preferences restore Server with a disabled input, and disabling new-entry
target trailing unlocks it. Broker-connected UI flows were not exercised;
protection controls and tick/execution paths were verified with mocked tests.
No live broker orders were placed and nothing was deployed. These results do
not certify feed latency, broker acceptance, fills or outage recovery.

## Coverage and Net P&L layout: 2026-12-01

| Package / scope | Baseline | Final | Target |
| --- | --- | --- | --- |
| Vue app, all included `src/**/*.{ts,vue}` | 36.98% statements/lines, 67.69% branches, 55.21% functions | 39.70% statements/lines, 71.78% branches, 55.59% functions | 90% each |
| API, `src/**/*.ts` with Node test coverage | 86.11% lines, 74.09% branches, 85.95% functions | 86.11% lines, 74.09% branches, 85.95% functions | 90% each reported metric |
| WebSocket, Python production modules with branch coverage | 76.35% statements, 64.33% branches | 80.88% statements, 69.33% branches | 90% each reported metric |

Files changed: added `steadfast-app/src/components/PnlComponent.test.ts`;
expanded `steadfast-app/src/composables/usePnlCalculations.test.ts` and
`steadfast-websocket/test_startup.py`; changed `steadfast-app/src/components/PnlComponent.vue`
and `steadfast-app/src/pages/app/TradeView.vue` for responsive Net P&L
presentation; added the focused coverage script in `steadfast-app/package.json`.

The overall 90% target is **not met**. The frontend remains limited by
uncovered application pages and composables, including `TradeView.vue`
(0% in this run), `useTradeView.ts` (0%), and `useManageBroker.ts` (4.96%).
API gaps include `routes/shoonya.ts` (56.42% lines), `routes/flattrade.ts`
(77.70%), and `services/trailingProtection.ts` (81.90%). WebSocket gaps
include `shoonya/shoonya_websocket.py` (70%), `main.py` (79%), and
`flattrade/flattrade_websocket.py` (74%). The API and Python coverage tools
also do not provide all four requested metrics, so these package results
cannot be combined into an honest monorepo-wide four-metric percentage.

| Validation | Final result |
| --- | --- |
| API suite with `TRADING_ENABLED=false` and source coverage | 109 passed |
| Vue suite with `TRADING_ENABLED=false` and source coverage | 115 passed |
| WebSocket configuration suite, with `PROFILE` unset | 12 passed |
| WebSocket startup, Flattrade lifecycle, and risk-monitor suites with `PROFILE=dev` | 62 passed |
| API and Vue typechecks | Passed |
| Production Vue build | Passed; existing large-chunk warning |
| P&L calculation module, `npm run test:pnl:coverage --prefix steadfast-app` | 10 passed; 100% statements, 90.37% branches, 100% functions, 100% lines |

The P&L summary now uses responsive columns, and the daily buy/sell/net values
wrap as separate responsive metrics rather than clipping the Net P&L at the
right edge. A focused component test verifies all eight summary metrics and
the complete Net P&L value. Additional deterministic calculation tests cover
both broker books, charges, invalid values, and price-field fallbacks.
Five mocked Shoonya lifecycle tests cover credentials, quote delivery,
subscriptions, cleanup, and SDK initialization. No live broker requests,
credentials, accounts, or orders were used.

Reproduce the package coverage reports with:

```sh
cd steadfast-api
TRADING_ENABLED=false node --import=tsx --test --experimental-test-coverage --test-coverage-include='src/**/*.ts' test/*.test.ts

cd ../steadfast-app
TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run --coverage --coverage.reporter=text '--coverage.include=src/**/*.{ts,vue}'

cd ../steadfast-websocket
env -u PROFILE TRADING_ENABLED=false .venv/bin/python -m coverage run --branch --source=. --omit='test_*.py' -m unittest test_config
TRADING_ENABLED=false PROFILE=dev .venv/bin/python -m coverage run --append --branch --source=. --omit='test_*.py' -m unittest test_startup test_flattrade_lifecycle test_risk_monitor
.venv/bin/python -m coverage report -m
```

Run the API command from `steadfast-api` (as shown) and the Vue command from
the repository root. The Python commands run `test_config` with `PROFILE`
unset, then run the remaining suites with `PROFILE=dev`. The 90% enforced
command currently applies to the P&L calculation module only;
package-wide 90% enforcement remains blocked by the measured gaps above.
An initial combined Python invocation incorrectly set `PROFILE=dev` for
`test_config`; the profile-separated rerun passed. These tests are code-level
evidence only, not live-trading or deployment certification.

## Broker target trailing: 2026-12-01

| Validation | Observed result |
| --- | --- |
| API TypeScript and full API suite (`TRADING_ENABLED=false npm test --prefix steadfast-api`) | Typecheck passed; 109 tests passed. Mocked cases cover 90/89 → 120/119 with next target 130, shorts, exchange ticks, ambiguous acknowledgements, restart, partial fills, per-lot cancellations, aggregate splits, Close All and closing an orphan stop on a verified flat position. |
| Vue typecheck, unit suite and production build | Typecheck passed; 107 tests passed; Vite built successfully with the existing chunk-size warning. |
| WebSocket `test_risk_monitor` and `test_flattrade_lifecycle` | 46 tests passed, including exchange-specific milestone matching when two exchanges use the same token. |

No live orders were placed, no broker account was used, and nothing was
deployed. Tests do not establish that the exchange will accept a particular
trigger at the current market price or that a triggered limit will fill.

## TypeScript migration validation

| Suite / command | Result | Scope |
| --- | --- | --- |
| `npm run typecheck --prefix steadfast-api` | Passed | API TypeScript with NodeNext/ESM. |
| `TRADING_ENABLED=false npm test --prefix steadfast-api` | 85 passed | API test suite, including system health, broker-selection routes, the lot split/sync, per-lot trigger and lot-count exit tests, server lot-monitor endpoints with quote-freshness checks, rule-change notifications, the symbol-exit guard, parent-over-lot priority and target-trailing hand-off between server and browser monitors. |
| `npm run typecheck --prefix steadfast-app` | Passed | Checks app TypeScript, Vue SFC scripts, tests and tooling config. |
| `npm run test:unit --prefix steadfast-app -- --run` | 96 passed | Full frontend unit suite, parent-over-lot priority in the browser monitor and table, including the 09:00–16:00 IST auto-refresh window, UI-versus-server lot monitor selection, a lot-count exit and per-lot stop-loss/target rendering test and a regression that a position without a synced stop-loss/target mirror entry still shows both add (➕) buttons. |
| `PROFILE=prod VITE_BASE_URL=https://trade.nagabyte.com npm run build --prefix steadfast-app` | Passed | Production Vite build as configured for EC2; reports the existing large-chunk warning. |
| `bash -n deploy.sh` | Passed | Shell syntax only; no EC2 deployment was run. |
| `npm install --include=dev --no-package-lock --dry-run --prefix steadfast-app` | Passed | Confirms the deploy install step ignores the app's stale, gitignored lockfile. |
| `npm run lint --prefix steadfast-app -- --no-fix` | Not clean: 105 findings | Current ESLint run reports unused-variable and case-declaration findings; not addressed in this migration. |

The frontend source, tests and Vite configuration are TypeScript, and Vue
component scripts use `lang="ts"`. Broker interactions in tests are mocked; no
live broker requests or orders were made.

## Full API TypeScript migration: 2026-11-30

| Suite / command | Result | Scope |
| --- | --- | --- |
| `npm run typecheck --prefix steadfast-api` | Passed | Type-checks all API source and test TypeScript files. |
| `npm test --prefix steadfast-api` | 77 passed | Full API suite; API source and tests use TypeScript and native ESM. |
| `npm run test:unit --prefix steadfast-app -- --run src/composables/useDefaultProtectionLifecycle.test.ts` | 21 passed | Frontend integration that imports the API lifecycle module directly. |

The API uses `tsx` to run TypeScript directly, including in production. Startup
also initiated the existing symbol refresh; generated tracked archives were
restored after the startup check.

## API startup middleware ordering

| Suite / command | Result | Scope |
| --- | --- | --- |
| `npm run typecheck --prefix steadfast-api` | Passed | TypeScript syntax and type checking for the API. |
| `TRADING_ENABLED=false npm test --prefix steadfast-api` | 72 passed | Full API suite; the new regression constructs the router with real temporary SQLite stores and verifies lot exit/trigger gates. It reproduced the reported initialization error before the fix. |
| `cd steadfast-websocket && PROFILE=dev API_BASE_URL=http://127.0.0.1:3001 .venv/bin/python -m unittest test_startup test_flattrade_lifecycle test_risk_monitor` | 56 passed | Mocked WebSocket startup, lot monitoring with immediate API triggers, the quote-time stamp, early sync on a user change, trigger retry after the API did not act, reconnection, and session retrieval: API outage with exponential backoff and a single log line, recovery, HTTP/missing/invalid session categories and expired-session replacement. `test_config` (12 passed) must run without `PROFILE=dev`. |
| API smoke test | Passed | Server-managed development mode with fake credentials, temporary state directory and `TRADING_ENABLED=false`: route registration succeeded, `/health` and `/flattrade/lots` returned 200. No real database or broker was used. |

No deployment or production restart was performed; production logs, API health,
WebSocket listener and broker session restoration were not accessible or
verified. These tests do not establish live trading safety. In particular,
the existing lot trigger callback references an undeclared `sign` when
evaluating a supplied trigger price.

## Lot-level positions snapshot: 2026-11-27

| Suite / command | Result | Scope |
| --- | --- | --- |
| `npm run test --prefix steadfast-api` | 70 passed | Full API suite plus lot reservation and partial-fill reconciliation test. |
| `npm run test:unit --prefix steadfast-app -- --run src/components/PositionsTableComponent.test.ts` | 2 passed | Positions table reconciliation UX and three-lot expandable rendering. |
| Accordion regression | 2 passed | Desktop expand/collapse and lot-row rendering. |
| `npm run test:unit --prefix steadfast-app -- --run src/composables/useRiskManagement.test.ts src/components/PositionsTableComponent.test.ts` | 24 passed | Protection remove/re-add regression and three-lot Positions table rendering. |
| `node --import=tsx --test steadfast-api/test/riskRoutes.test.ts steadfast-api/test/riskStore.test.ts` | 37 passed | Re-adding protection, legacy average/LTP fallback, stale-history rejection and lot partial-fill reservation. |
| `npm run build --prefix steadfast-app` | Passed | Production frontend build; Vite reports the existing large-chunk warning. |

Lot allocation is derived from available broker TradeBook fills and is not a
broker-confirmed per-lot position identity. No live broker requests or orders
were made in these runs.

## P&L charge breakdown: 2026-11-26

| Suite / command | Result | Scope |
| --- | --- | --- |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run src/composables/usePnlCalculations.test.ts` | 3 passed | Charge separation, Flattrade BSE options estimates, Shoonya per-order brokerage across partial fills, and net P&L arithmetic. |
| `TRADING_ENABLED=false npm run build --prefix steadfast-app` | Passed | Production frontend build. Vite reports the existing large-chunk warning. |

Displayed fees are estimates from turnover and TradeBook data, not broker
contract-note values. No live broker requests, orders or deployment occurred.

## Three-second UI refresh and paired orders: 2026-11-26

| Suite / command | Result | Scope |
| --- | --- | --- |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run` | 81 passed | Full frontend suite, including sequential CE/PE limit-order progression and cancellation handling. |
| `TRADING_ENABLED=false npm run build --prefix steadfast-app` | Passed | Production frontend build. Vite reports the existing large-chunk warning. |

The app refreshes funds, orders, positions and risk rules every three seconds
without reloading the page. Paired orders use the existing per-leg handlers;
LMT orders prompt separately for CE and PE and stop after cancellation. Tests
use mocks; no live broker requests, orders or deployment occurred.

## Central reconciliation and status UX: 2026-11-26

| Suite / command | Result | Scope |
| --- | --- | --- |
| `TRADING_ENABLED=false npm test --prefix steadfast-api` | 68 passed | Full API suite, including 3-second scheduling, single-flight behavior, bulk multi-position reads, verified recovery, partial/uncertain exits, SQLite lease, status endpoints and mocked order handling. |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run` | 79 passed | Full frontend suite, including concise recovery notices, no reconciliation details in position rows, stale-cycle status handling, monitor selection, protection modes and automatic-sync messaging. |
| `TRADING_ENABLED=false npm run build --prefix steadfast-app` | Passed | Production frontend build. Vite reports the existing large-chunk warning. |
| `cd steadfast-websocket && TRADING_ENABLED=false PROFILE=dev .venv/bin/python -m unittest test_flattrade_lifecycle` | 12 passed | Mocked WebSocket lifecycle/reconnect tests, including the authenticated API reconciliation signal. |
| Pylance file syntax check for `flattrade_websocket.py` | Passed | No Python syntax errors reported. |

An initial API run exposed a null-prototype SQLite-row assertion mismatch; the
test now compares its data fields. Intermediate frontend expectations still
referenced the previous technical/manual-warning text and were updated to
assert concise statuses. A stale-cycle test also verifies that old protection
state is not presented as protected. Subsequent full runs passed. All broker responses were mocked;
`TRADING_ENABLED=false` was used, and no live broker requests, orders or
deployment occurred.

These tests do not verify Flattrade rate limits or history retention, recovery
on a separate host with an independent SQLite database, real-world order/fill
semantics, missed LTP-trigger handling, bounded exit repricing or live trading
safety. A position without verifiable lifecycle evidence remains
`ACTION REQUIRED`; recovery evidence intake is not implemented.

## Restored UI risk controls: 2026-11-26

| Suite / command | Result | Scope |
| --- | --- | --- |
| `TRADING_ENABLED=false npm test --prefix steadfast-api` | 58 passed | Full API suite, including UI-monitor persistence, API-owned UI trigger execution and stale progress-revision rejection with mocked broker calls. |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run` | 77 passed | Full frontend suite, including UI trigger freshness, SL/target/trailing behavior, monitor selection, warning placement and BUY/SELL Side colors. |
| `TRADING_ENABLED=false npm run build --prefix steadfast-app` | Passed | Production frontend build; Vite reports the existing large-chunk warning. |

Targeted ESLint using the repository's legacy configuration still reports
errors in changed files, mainly existing unused imports/variables and undefined
symbols in `useTradeView.ts` and older tests. No live broker requests, orders or
deployment occurred. These checks do not establish live fills, API quote-age
validation, startup reconciliation or safe exit recovery.

## Earlier server-only risk and pending-exit safeguards: 2026-11-26

| Suite / command | Result | Scope |
| --- | --- | --- |
| `TRADING_ENABLED=false npm test --prefix steadfast-api` | 57 passed | API unit/integration suite, including trigger validation, browser-trigger rejection, legacy monitor migration, pending-exit startup flagging, lifecycle-race handling and missing order-ID handling. |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run` | 61 passed | Full frontend unit suite; covers fixed SL-only, target-only, both and neither, server-only protection, and preserving advanced settings on existing positions. |
| `cd steadfast-websocket && TRADING_ENABLED=false PROFILE=dev python3 -m unittest test_risk_monitor` | 18 passed | WebSocket monitor tests for invalid prices and non-advancing target-trail increments. |
| `TRADING_ENABLED=false npm run build --prefix steadfast-app` | Passed | Production frontend build; Vite reports an existing large-chunk warning. |
| Pylance file syntax checks | Passed | `risk_monitor.py` and `flattrade_websocket.py`. |

An intermediate frontend run failed because the new disabled-protection test
was placed inside another test; it was moved and the complete suite passed.
The first Python test invocation used the wrong working directory; the
documented targeted command above ran successfully. Full Python test discovery
was attempted but 20 tests could not import because `python-dotenv` is absent
from the available interpreter. Targeted ESLint with the repository's legacy
configuration reported 11 unused/undefined-symbol errors across affected
files; lint is not clean, and no broad lint cleanup was attempted. All tests used fixtures/mocks,
trading was disabled, and no real broker requests or orders were made. These
results do not verify actual fills, order reconciliation, stale-market-data
handling, shared manual/automatic exits or restart recovery.

## Stale-protection safety changes: 2026-11-26

| Suite / command | Result | Scope |
| --- | --- | --- |
| `TRADING_ENABLED=false npm test --prefix steadfast-api` | 53 passed | Mocked API suite, including startup suspension, timeouts, missing sessions, duplicate positions, reopen, partial exit, trigger races, UI trigger validation and refresh failures. Earlier runs passed 51/51 twice and 52/52. |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run` | 82 passed | Full frontend suite, including flagged SL/target triggers. Run twice successfully. |
| `TRADING_ENABLED=false npm run test:risk:coverage --prefix steadfast-app` | 53 passed | Frontend risk modules: 95.29% statements/lines, 87.7% branches, 100% functions; each exceeds 70%. |
| `TRADING_ENABLED=false node --import=tsx --test --experimental-test-coverage --test-coverage-include='**/riskStore.ts' --test-coverage-include='**/routes/risk.ts' --test-coverage-include='**/positionLifecycle.ts' steadfast-api/test/riskStore.test.ts steadfast-api/test/riskRoutes.test.ts steadfast-api/test/positionLifecycle.test.ts` | 31 passed | Final aggregate 90.14% lines, 87.73% branches, 96.61% functions; each file exceeds 70%. Previous runs passed 30 tests with 90.53%/87.94%/96.61% and 91.16%/87.77%/96.55%. |
| `cd steadfast-websocket && TRADING_ENABLED=false PROFILE=dev .venv/bin/python -m unittest test_risk_monitor test_startup` | 27 passed | Selected mocked Python tests, including revision in trigger request. An earlier intermediate run passed 26 tests. |
| Frontend production build | Passed twice | Isolated output, invalid example URL and trading disabled; Vite reported a chunk-size warning. |

Intermediate targeted runs included API failures (18/22 and 25/26) and frontend
failures (47/51) during the changes; those regressions were addressed in the
passing full runs. A subsequent targeted run passed 25/25 API and 51/51
frontend tests before further changes. Pylance syntax checks passed for the two
changed Python files. No live broker responses or orders were used.

These tests do not establish atomicity against external broker actions after
the last snapshot, multi-process order submission, independently verified
historical continuity, or a full WebSocket reconnect/recovery lifecycle.

## Latest runs: 2026-11-26

| Suite / command | Total | Passed | Failed | Skipped | Result and scope |
| --- | ---: | ---: | ---: | ---: | --- |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run src/composables/useRiskManagement.test.ts src/composables/useDefaultProtectionLifecycle.test.ts` | 33 | 32 | 1 | 0 | Intermediate failure: a new test was accidentally nested inside another test; fixed before the full run below. |
| `TRADING_ENABLED=false node --import=tsx --test steadfast-api/test/positionLifecycle.test.ts steadfast-api/test/riskRoutes.test.ts` | 17 | 17 | 0 | 0 | Targeted mocked API reconstruction and manual-protection tests. |
| `TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run` | 80 | 80 | 0 | 0 | Latest Vitest frontend suite; includes the 12 first-fill lifecycle scenarios and the reconciliation notice. Earlier run: 79/79. |
| `TRADING_ENABLED=false npm test --prefix steadfast-api` | 43 | 43 | 0 | 0 | Node API suite, including mocked broker lifecycle and risk routes. |
| `cd steadfast-websocket && TRADING_ENABLED=false PROFILE=dev .venv/bin/python -m unittest test_risk_monitor test_startup` | 26 | 26 | 0 | 0 | Selected WebSocket risk-monitor and startup tests after the user's restoration; not a claim about all Python tests. |
| `TRADING_ENABLED=false npm run test:risk:coverage --prefix steadfast-app` | 51 | 51 | 0 | 0 | Frontend risk tests; aggregate statements 95.29%, branches 87.5%, functions 100%, lines 95.29%. Each configured file exceeded 70%. |
| `TRADING_ENABLED=false node --import=tsx --test --experimental-test-coverage --test-coverage-include='**/riskStore.ts' --test-coverage-include='**/routes/risk.ts' --test-coverage-include='**/positionLifecycle.ts' steadfast-api/test/riskStore.test.ts steadfast-api/test/riskRoutes.test.ts steadfast-api/test/positionLifecycle.test.ts` | 22 | 22 | 0 | 0 | API risk files: each exceeds 70% lines, branches and functions; latest aggregate 90.82%, 85.38%, 94.34%, respectively. The earlier run was 90.52%, 85.24%, 94.34%. |

Frontend production build passed using `TRADING_ENABLED=false`, an invalid
example API URL and an isolated session output directory. Vite reported a
large-chunk warning; the generated output was removed after verification. The earlier targeted test failure was fixed and is covered
by the passing full and coverage runs.

Broker calls exercised by these tests were mocked; no real broker orders were
placed. These runs do not establish end-to-end safety for live execution,
partial fills, bounded repricing, historical carry-forward recovery or concurrency.
The carry-forward test verifies persistence, idempotent rejection of missing
history and continued blocking of rearming, not successful multi-day recovery.
The API suite and coverage run were repeated after adding the rearming block.
The frontend suite and build were repeated after adding the notice. Tests for
verified evidence intake, contradictory documents and successful manual
reconciliation are not implemented because no independent verification source
or resolution workflow is implemented. Earlier
reopen regressions failed because defaults used LTP/average and could reuse an
old rule; those eight cases passed in the latest frontend run.

## Earlier WebSocket run

An earlier run on 2026-11-26 passed 36 selected WebSocket tests against a
different working-tree version. The user subsequently restored the WebSocket
files; that earlier result does not verify the restored code.

## Documentation update

On 2026-11-26 the documentation snapshot was added and contradictory guidance
corrected. Following the restoration, the selected WebSocket suite was rerun
with broker interactions mocked. No real broker interaction or order occurred
during this documentation task.
