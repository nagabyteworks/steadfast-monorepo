# Implementation status

Snapshot: 2026-11-26, current working tree, including uncommitted changes. This
is not a release or deployment approval. See [test status](TEST_STATUS.md) for
the scope and date of the latest runs.

Statuses: **NOT STARTED**, **IN PROGRESS**, **IMPLEMENTED**, **TESTED**, and
**BLOCKED**. An IN PROGRESS item may have passing tests for a subset of its
behavior; that does not make the entire requirement TESTED.

**Independent broker SL-LMT follow-up (2026-12-01 evening; supersedes the
aggregate/target-trailing coupling described below):** SL-LMT has its own
persisted, default-On symbol preference and compact table column between Side
and SL. New protection always creates one order per verified open lot, whether
Lot-wise is expanded or not. Static stops need neither a target nor target
trailing. Entry intent includes stop points even with the predefined virtual SL
toggle Off. Missing PositionBook lot/tick metadata is verified through
GetSecurityInfo before allocation, rather than assuming PositionBook contains it.
Saved virtual rules and On preferences are not broker-order confirmations.
Pending, missing, rejected and partial coverage remain visibly unconfirmed;
rejected/ambiguous batches are not blindly retried.

The SL editor changes broker triggers (all lots from the symbol cell, one from
a lot cell); existing order IDs are reused, with sell limits Rs 1 lower and buy
limits Rs 1 higher. Disabling target trailing retains static SL-LMT protection;
only the separate SL-LMT switch requests cancellation. Lot-wise and Target
trailing columns are narrowed, and desktop/mobile controls remain synchronized.
Legacy aggregate orders are retained for coordinated exit/cancellation and must
be confirmed cancelled before replacement. Virtual independent TSL cannot be
newly combined with broker SL-LMT; use target trailing or switch SL-LMT Off.
This is mocked-test/browser verified, not live-certified or deployed; the
reported account's actual broker rejection has not been inspected.

**2026-12-01 update (supersedes the virtual target-trailing entries below):**
Flattrade target trailing uses a broker SL-LMT for the position or for each
independently enabled lot. The backend arms on reconciled fills and advances
broker triggers from WebSocket milestones. The positions table has Lot-wise in
column two and Target trailing next to Target, instead of Type. Confirmed
broker cancellations return only the affected scope to virtual protection.
See [architecture](ARCHITECTURE.md#monitoring-and-exits) for manual/partial
exit coordination and [test status](TEST_STATUS.md) for mocked verification.
Exchange acceptance, market fills and outage recovery are not live-certified.

**Protection-controls follow-up (2026-12-01):** Manual symbol additions no longer
depend on new-entry enable switches, saved levels immediately clear recovered
reconciliation mirrors, and old in-flight rule/lot refreshes cannot overwrite
completed edits. Fill-derived lot IDs match the API ledger and missing records
are synchronized before editing. Target Trailing (new entries) locks the monitor
to Server. Protection cells omit static status prefixes and closed-row broker
levels; confirmation details remain in tooltips. Server virtual crossings run
on WebSocket ticks, with live trailing-SL progress pushed to the app and flushed
before API exit validation. Broker-managed target trailing remains unchanged.
See the latest [test status](TEST_STATUS.md) for mocked validation and limits.
This supersedes earlier table descriptions of disabled-default manual additions
and monitor selection while new-entry target trailing is enabled.

**Table-controls follow-up (2026-12-01):** Lot-wise now owns expansion and
collapse, with no separate Select-column arrow. Symbol fixed SL/target editors
remain independent from lots; in Lot-wise mode the first crossed level wins,
with symbol priority on simultaneous crossings. Broker-covered lots exit through
their existing orders, never a parallel sell. The all-lots trailing control
enables/disables scoped broker stops without overwriting the symbol rule.
Pending/uncertain broker levels are not shown as confirmed editable prices.
The missing-configuration marker no longer blocks a verified first manual
addition, and invalid distances do not suspend an existing valid target.
Detailed errors appear below Close All/Cancel Orders for ten seconds and restart
on replacement. Empty add cells no longer also show a dash; adjustment buttons
remain on set levels. Symbol independent TSL is explicitly blocked in Lot-wise
mode; convert it to fixed SL or use broker trailing on lots. This supersedes
the older table's persisted independent expansion and lot-override descriptions.
Tests and browser checks use mocked data only; no live acceptance/fill claims.

| Requirement | Status | Evidence and limitations | Remaining work / dependencies |
| --- | --- | --- | --- |
| API TypeScript and ESM conversion | TESTED | API runtime and tests are TypeScript in `steadfast-api/src/` and `steadfast-api/test/`; the package uses native ESM and NodeNext resolution with no CommonJS `require`/`module.exports`. `npm run typecheck --prefix steadfast-api` and all 77 API tests pass. | No known migration work remains; preserve the ESM import/export and layered source conventions in future API changes. |
| Production API startup | IN PROGRESS | The Flattrade server-managed trading middleware is initialized before lot route registration. A regression test constructs the router with both SQLite stores and checks its trading gates. | The WebSocket session poll now backs off from 2 to 30 seconds with categorized, de-duplicated logs, and `steadfast-websocket.service` waits for API `/health` before starting (`ExecStartPre`). Not deployed: production logs, systemd behavior, broker authentication and market-data streaming are unverified. |
| Live Flattrade and trading gate | IN PROGRESS | [Flattrade routes](../steadfast-api/src/routes/flattrade.ts) enforce a trading gate, session and 1–10 whole lots per server-managed order; API tests pass. The checked-in production unit explicitly enables trading. A successful response is not a confirmed fill. | Keep the agreed configuration unchanged unless explicitly authorized; add broker readiness and reconciliation before new trades. Verify the unit's live-enabled default against the agreed startup safeguard. |
| No simulated production orders | IN PROGRESS | [/virtual](../steadfast-api/src/routes/virtual.ts) returns 403 in every profile and has a gate test. Production blocks Shoonya; legacy development still supports it. | Explicit PAPER/SIMULATION mode rejection and complete runtime enforcement are not verified. |
| Central broker reconciliation | IN PROGRESS | [Reconciliation service](../steadfast-api/src/services/reconciliationService.ts) starts with the API, runs an initial cycle and schedules three-second bulk reads of positions, M/I orders and trades. It is single-flight, uses a SQLite lease for processes sharing one database, retries with bounded backoff and exposes health/status. Order, cancel, session, uncertain-exit and authenticated WebSocket reconnect events request immediate cycles. | Broker rate limits and long-term history completeness are unverified. Separate hosts with independent SQLite files are not coordinated; only one API service is deployed. No modification-order route exists. |
| First-fill manual and default protection | IN PROGRESS | [Lifecycle reconstruction](../steadfast-api/src/domain/positionLifecycle.ts) and [risk routes](../steadfast-api/src/routes/risk.ts) reconcile same-day position and trade books for manual/default creation and before automated exit. Startup/session expiry suspend rules; the scheduler restores a suspended rule only when broker evidence matches its saved lifecycle and any exit order is resolved. Removing the final rule clears reconciliation state, allowing SL/Target to be re-added; if relevant opening-fill history is absent, manual/default configuration falls back to broker net average, then live LTP. | Contradictory or stale relevant trade history remains `ACTION REQUIRED`; historical carry-forward evidence intake and resolution are not implemented. Rule storage remains symbol-keyed; external trading after the snapshot can invalidate it. |
| Virtual fixed SL and target | IN PROGRESS | [WebSocket monitor](../steadfast-websocket/risk_monitor.py) evaluates server-selected rules; optional UI monitoring checks fresh per-position quotes and sends trigger signals to the API. The API validates monitor, trigger price, reason, revision and opening fill before placing exits. The reconciler independently checks resulting broker state. | API-side quote age is not checked. Reconciliation does not submit an exit based on stale prices if real-time monitoring misses a trigger. |
| Trailing SL and target trailing | IN PROGRESS | Default entry settings now pass selected trailing-stop or target-trailing mode and points to the API; both monitor paths preserve directional arithmetic and avoid non-advancing target-trail increments. | Tick-size validation, quote ordering/freshness, durable error reporting and reliable progress recovery remain incomplete. |
| Centralized exit service | IN PROGRESS | Both server and UI monitors submit trigger signals to the API; neither browser monitor places broker orders directly. Flattrade PlaceOrder acknowledgement persists `exit_pending` and the broker order ID. The reconciler adopts a matching active exit and reconciles terminal/partial order state. | Manual exits still use a separate browser order path; uncertain or unmatched exits remain `ACTION REQUIRED` and are never blindly retried. No shared manual/automatic exit service or bounded cancel/replace policy exists. |
| Percentage partial exits | NOT STARTED | No 25/50/75/100% workflow or confirmed remaining-quantity tracking. | Requires centralized exits, lot rounding/validation, and broker reconciliation. |
| Broker order and fill reconciliation | IN PROGRESS | Three-second cycles compare bulk PositionBook, OrderBook M/I and TradeBook data; order fill summaries, remaining quantity and weighted average fill prices are persisted when changed. Pending exits, active orders and flat positions are reconciled against broker evidence. | Broker history retention/completeness and read-endpoint rate limits are unverified. Cross-day lifecycle recovery, all product types, independent-host locking and complete execution/cancellation resolution remain incomplete. |
| Marketable-LMT exit repricing | NOT STARTED | Existing exit paths use a 2% LTP buffer and a fixed 0.05 tick; no bounded cancellation/replacement lifecycle. | Obtain fresh depth, instrument tick size and price bands; implement the agreed three-attempt policy and confirm cancellation and remaining quantity before replacement. |
| Per-position state and audit history | IN PROGRESS | SQLite persists symbol-keyed rules and opening-fill identity; rule revisions guard trailing progress. | Stable account/exchange/product/lifecycle identity, execution and edit history, timestamp ordering, and safe concurrent updates remain incomplete. |
| Lot-level expandable positions | IN PROGRESS | [Positions table](../steadfast-app/src/components/PositionsTableComponent.vue) expands broker-aggregated positions; parent rows reconcile remaining quantity, weighted averages and P&L from lot records. Desktop and mobile controls toggle the same persisted expansion state, and the desktop checkbox no longer overlays the expand/collapse button. [Lot ledger](../steadfast-api/src/stores/lotLedger.ts) persists protection, execution intent, reserved quantity and broker order/fill state. `/flattrade/lots` supports sync, protection, trigger and individual exit operations. The existing 3-second reconciliation adopts active lot exits and records partial/complete fills. | Lot sync now splits each entry order into contract-lot records (broker `ls`, falling back to the instruments file), keeps quantity without entry fills (carry-forward) as `legacy` lots, trims broker-side exits first-in-first-out, and closes lots of flat positions. Each lot has its own stop-loss/target, editable from the expanded rows; a trigger exits only that lot (the undeclared `sign` that broke lot triggers is fixed). The Exit column takes a lot count (1 to the exitable lots) and exits that many lots first-in-first-out through `POST /flattrade/lots/exit`, one order per lot. Broker lot identity is not guaranteed: allocations are reconstructed from entry fills. Lot stop-loss/target is monitored by the WebSocket service by default (server monitor) and by the browser only when "This tab (UI)" is selected; the SL/Target Monitor switch moves protected lots too. Lot-level trailing is not monitored server-side. A user edit reaches the WebSocket service immediately through the API, and a crossed level is sent to the API at once with the quote time, which the API requires to be under five seconds old. The position-level rule has priority over its lots, one kind at a time: while it is armed with a stop-loss (fixed or trailing) the lots' stop-losses are neither monitored nor triggered, and while it has a target the lots' targets are not; levels it leaves unset stay active on the lots, and the table strikes through an overridden lot level. A lot is also not exited while a position-level exit is running for its symbol. New lots are created by the browser's lot sync, so a position bought and left unattended gets lot protection only after a lot sync. WebSocket lot-specific events and exact manual-trade allocation remain incomplete. |
| UI controls and status | IN PROGRESS | Entry screen exposes fixed SL/target, trailing SL, target trailing, and a server/UI monitor toggle. Position rows omit warning details; concise statuses are shown in the global notification panel. Account data refreshes every three seconds without a page reload. Buy Both/Sell Both submit CE then PE; LMT legs use sequential price dialogs. P&L summary separates gross, estimated tax, other fees, brokerage, total charges and net. UI monitoring requires this tab and fresh quotes. One switch ("SL / Target / Trailing / Lots Monitor": Browser or Server) chooses where fixed SL/target, trailing SL, target trailing and lot levels are watched. Automatic account refresh runs only from 09:00 to 16:00 India time (the Refresh button works at any time). The positions table no longer shows LTP percentage change; the header shows Total Buy Value and Total Sell Value in Indian digit grouping with the after-charges net P&L beside the sell value. A freshly opened position now shows the add stop-loss/target buttons immediately (previously hidden until the next rule sync), and adding with the predefined toggle off or invalid points shows a toast instead of failing silently. | Charges use broker pricing estimates, not contract-note values. Actual exit fills and realized P&L are not yet displayed. No trusted evidence intake/resolution exists for states the broker history cannot verify. |

Virtual rules are not exchange-side protection. Feed, backend, network or broker
failure, or an unfilled order, can leave a position open. Do not treat this
snapshot as evidence that live exits or recovery are safe.
