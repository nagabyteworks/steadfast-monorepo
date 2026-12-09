# Architecture

This describes the current working tree, not the desired final architecture.
The [implementation status](IMPLEMENTATION_STATUS.md) identifies gaps.

## API source layout

The TypeScript API entry point and configuration live in
[`steadfast-api/src/`](../steadfast-api/src/). Request handlers are grouped
under `routes/` and `middleware/`; broker reconciliation and position lifecycle
logic are separated into `services/` and `domain/`; shared contracts live in
`types/`; SQLite persistence is under `stores/`. API tests remain in
`steadfast-api/test/`, while downloaded broker symbol files and local
development state remain outside `src/`.

`src/app.ts` configures Express and mounts the feature routers. `src/server.ts`
owns store/service construction, listening and graceful shutdown. System
endpoints live in `routes/system.ts`; the Python broker selector and instrument
file updater are services under `services/`.

The API package uses native Node.js ESM with TypeScript `NodeNext` resolution.
TypeScript imports use `.js` specifiers for the emitted/runtime module paths;
source and tests use `import`/`export`, and the API test/typecheck scripts run
through `tsx` and `tsc`.

Protective-order submission inspects Axios HTTP error responses as well as
successful HTTP responses. Among HTTP error responses, only an explicitly
worded broker rejection in a 4xx response is treated as definite; server
errors, malformed responses and contradictory acknowledgements retain
uncertain ownership.
Diagnostics and surfaced errors preserve a broker message only when it
consists entirely of allowlisted non-sensitive vocabulary and punctuation;
other messages are withheld and categorized instead. Diagnostics also record
allowlisted broker field names mentioned in an error, and failed JSON API
responses include their `message` and `error` only when they pass the same
allowlist. These fields can be null even when the response contained text;
request bodies, credentials and arbitrary response text are not logged.
Existing uncertain intents are not automatically cleared or resubmitted.

An unfilled, definite protective placement rejection is retained separately
from active ownership. A manual emergency exit is eligible only for that same
account, instrument, opening lifecycle and lot group, after position, order,
trade and lot checks. The exit claims the symbol in the same SQLite ownership
table before sending a tagged LMT; a missing or ambiguous acknowledgement
retains the claim across restart. Reconciliation matches broker identity and
order terms before applying fills. A contradictory snapshot remains unresolved.
This path currently sends one limit order, not the requested bounded repricing
sequence. Broker quote response time does not certify the underlying depth's
age, and external orders can race the preflight.

## Frontend source layout

The Vue app's source, composables, router, Vite configuration and unit tests use
TypeScript. Vue single-file component scripts use `lang="ts"`; `vue-tsc
--noEmit` checks the app, and Vite loads `src/main.ts` as its entry point.
Domain contracts shared across frontend state and components live in
`steadfast-app/src/types/`.

The API persists virtual levels in the lot ledger and supplies eligible rules
to the WebSocket risk monitor. A digest over active lots' saved virtual levels
detects edits, deletion and suspended stops independently of monitor eligibility.
The WebSocket broadcasts a change notification (not the levels) and sends one
on client connection; the UI reloads the authoritative lot ledger. In-flight
local virtual-level edits defer this refresh until their response is applied.
Periodic API refresh remains a fallback if a notification is missed.
Group target T stores its step and broker-modification intent in the lot
ledger. The monitor reports target crossings to the API, which computes
catch-up milestones and updates virtual levels atomically for the group.
T toggles trailing while preserving the target. Deleting a target atomically
clears its target and trailing step through the symbol-locked virtual-target
endpoint, without changing other groups or the group's SL protection.
For tracked managed entries, reconciliation initializes virtual SL, target and
T from the first verified group fill and the submitted distances. A persistent
per-lot initialization marker preserves edits and propagates group levels to
later partial fills without changing other entry groups. Initialization does not
place a broker stop or create a symbol-level broker rule. Durable per-lifecycle
lot opt-outs prevent background reconciliation from auto-arming new groups.
An already selected group stop can resize as later entry fills arrive. A filled
entry whose position snapshot is missing retains its settings for a later
verified reconciliation.
Owned group stops are modified first; levels advance only after reconciliation
confirms the stop. Existing broker target milestones are suppressed for the
group while T is active.
Virtual SL adjustments use a 300ms frontend debounce and the symbol-locked
API path to modify the same owned group order. The ledger's pending stop with
a null pending target represents a manual SL synchronization; non-null pending
targets represent trailing milestones. Manual SL confirmation requires exact
trigger equality, not the directional comparison used for trailing. Direct
broker edits never reverse-write virtual SL.
Explicit group manual-stop associations are persisted with manual placement
intents, then verified and handed into broker-stop ownership after fresh books.
Legacy browser mappings can request a verified ID-based association. Unrelated
manual stops remain under user control; association never places another order.
`pendingOrderEdits.ts` handles server-managed Flattrade pending-order price,
trigger and total-quantity changes. It validates fresh unchanged broker terms,
contract and exit coverage, reuses owned-stop lifecycle edits, and persists
unowned modification intents in the risk database until fresh books resolve
them. In-flight and uncertain requests are not editable.

Group SL-LMT + uses `POST /lots/:lotId/broker-stop`. The symbol-locked service
verifies fresh broker books, group coverage and the saved SL before placing a
durably owned stop with no broker target/step. The group virtual T controls
subsequent trailing. `DELETE` on the same endpoint requests cancellation
through the owned-stop lifecycle; ownership remains until broker confirmation.
The positions cell displays a confirmed trigger and update/cancel icons on
desktop and mobile. Update uses the existing group-protection edit path and
does not reverse-write virtual SL. There is no parent + or position dialog.
Suggested SL prices share the virtual-SL display calculation.

`useStopLossOrder.ts` owns the four dropdowns' dialog. It captures contract identity, displays matching account and
instrument WebSocket prices while connected, and initializes an untouched
trigger from the first available quote or position snapshot. The automatic
limit follows trigger changes until manually edited. It exposes editable
lots/trigger/limit, and prevents overlapping submissions or genuine
broker/instrument/product context changes. Unowned group actions capture their
actual position and displayed SL and submit directly, without opening a dialog.

`submitStopLossOrder` sends this snapshot to Flattrade `/stopOrder`, independently
of verified lot history. The dedicated route retains trading/session/account
and basic payload/price checks, but directly submits a new tagged PlaceOrder.
Manual stops and working limit orders share the same literal
`jData={...}&jKey=...` request envelope, with symbol encoding applied once.
Owned group stop placement and modification now use that same envelope through
the shared `flattradeOrderPayload` helpers, matching the official Flattrade SDK.
Symbol encoding happens only at the HTTP boundary; ledger symbols and
reconciliation identities remain unchanged. Cancel requests use the same
literal envelope without a symbol. Owned stops retain their remarks tags for
recovery after an ambiguous response; no retry or confirmation rules change.
The stop keeps `prctyp: SL-LMT`, `trgprc` and the user-entered limit, rather
than becoming a plain sell limit or waiting for a browser price trigger.
Explicit HTTP 4xx `Not_Ok` rejections without an order ID return the broker
message (session key redacted); timeouts, HTTP 5xx and ambiguous
acknowledgements remain uncertain and are never retried automatically.
It does not read OrderBook, resolve a contract CSV, inspect existing owned
stops, or modify an existing order. It uses the symbol lock and a durable
intent to coordinate with virtual exits, and rejects an in-flight ledger exit. An optional
captured lot-size hint splits larger totals into ten-lot chunks and is never
forwarded to the broker; without it, the broker validates the requested
quantity. Existing stops and target state are unchanged. Standalone stops do
not become managed target-trailing groups. Uncertainty and partially submitted
totals are explicit and never automatically retried.
Legacy Shoonya submissions retain explicit SL-LMT fields without LTP repricing.

`useTradeConfiguration` selects real expiry contracts independently per option
side, defers forced ATM selection until spot arrives and refreshes retained
contract metadata. Catalog requests share a same-broker in-flight fetch and
preserve existing data on HTTP or malformed-response failures. WebSocket
subscriptions use the canonical underlying exchange/token map. The Flattrade
relay retains merged, timestamped quotes and replays them to late subscribers;
REST seeds use timestamp zero and do not update live-health evidence. Frontend
replay handling preserves producer timestamps, including position quote ages.
All requested upstream subscriptions are established before REST seeding, and
each REST seed wait is bounded to ten seconds so it cannot stall the live feed.

## Components and trust boundaries

- [Vue app](../steadfast-app/src/) displays entry-order protection groups,
  submits mandatory entry protection values, and sends group-level edits and
  exit requests to the API. It does not evaluate price triggers. Parent
  position exits and Close All submit fresh market-like exits; group Exit Lot
  retains the coordinated broker-stop exit path.
- [Express API](../steadfast-api/src/app.ts) configures broker, order and risk
  routes; [server.ts](../steadfast-api/src/server.ts) initializes persistent
  stores and starts the listener and reconciliation scheduler. The production
  API binds to loopback; CORS/origin checks and the internal token are not user
  authentication.
- [Python WebSocket service](../steadfast-websocket/flattrade/flattrade_websocket.py)
  receives broker LTP updates and evaluates API-provided managed milestones
  and eligible virtual group rules. Crossings call the API to advance or exit;
  the browser is not a trigger source. The API tells
  the service to reload after a protection edit (loopback `sync_risk` IPC,
  collapsed over 100 ms); the service also polls as a recovery fallback. An
  authenticated reconnect signals the API reconciliation scheduler. Broker
  stops remain at their last accepted levels when the server/feed is offline.
- Flattrade is the live broker. The API rejects `/virtual`; legacy development
  can still expose Shoonya functionality.

## Application-wide reconciliation

[reconciliationService.ts](../steadfast-api/src/services/reconciliationService.ts) is the
only periodic broker-state reconciler. In server-managed mode it starts with
the API, runs an initial cycle, then schedules cycles every three seconds.
Cycles are single-flight; timer ticks during a slow request are skipped, and
order/session/reconnect events can queue an immediate follow-up. API order
submission, cancellation, session changes and uncertain order outcomes signal
it. Protective order modifications are internal to the broker-stop service;
there is no general browser-supplied ModifyOrder proxy.

Each cycle makes bounded sequential bulk reads of PositionBook, OrderBook for
products M and I, and TradeBook. Requests time out after 10 seconds. Failed
cycles use bounded backoff (honoring a capped broker `Retry-After` when
present) and do not stop later attempts. The SQLite lease prevents overlapping
cycles across API processes that share the same state database. It does not
coordinate instances on hosts with separate databases; deployment currently
uses one API service and one local SQLite state directory. Flattrade's actual
read-endpoint rate limits have not been independently verified.

The scheduler validates order/trade fill consistency, persists broker order
quantities and fill summaries only when changed, computes same-day position
metrics, adopts a matching active exit order instead of duplicating it, and
closes or restores rule state only when broker evidence supports the update.
The health endpoint `/health/reconciliation` reports scheduler/cycle status,
position/order counts, discrepancies, repairs, unresolved symbols and last
success; structured cycle logs include the cycle ID and broker-call results.
The rules endpoint also carries the status used by the app's periodic refresh.

The API writes structured `api_request` events for completed or aborted HTTP
requests and `api_outbound` events for Axios calls. Request IDs correlate
request-driven events; background work may have no request ID. Broker stop
intent, request, response, transition and lifecycle-mismatch events carry a
stop ID for correlation. Broker responses are categorized, not logged
verbatim; URLs, request bodies, headers, account IDs and session tokens are
not included in these new events. Response shape and acknowledgment outcomes,
unmatched or invalid order observations, expected versus observed stop terms,
and lifecycle identity comparisons help distinguish reconciliation failures.
Identical consecutive observation issues are suppressed per stop; transactional
stop transitions are logged only after commit. Logs contain trading details and can be
high-volume during polling; protect and retain them accordingly. These
diagnostics do not reveal every broker error or change uncertain-order recovery
or authorize retries.

## UI refresh and paired entry

The app refreshes account data every three seconds without reloading the page.
Each refresh validates broker tokens and updates funds, orders, positions and
risk rules; an in-flight guard prevents overlapping refreshes. The Buy Both and
Sell Both controls submit the selected CE then PE using the existing order
handlers. For LMT orders, each leg has its own sequential price dialog; canceling
the second dialog leaves the first submitted order unchanged.
Call and put strike selectors step through their own sorted contract lists;
each change uses the same market-data subscription path as dropdown selection.
The positions table uses consistent column alignment and padding and aligns exit
actions without changing their quantities or execution paths.
Mobile position groups arrange risk levels and exit actions on separate rows,
while the mobile tab panel expands into the page instead of scrolling internally.

The broker panel shows reported margin used when present; otherwise it labels
open long-option premium as an estimate, excluding short-position margin.
Available is estimated from displayed Funds plus net P&L and is independent of
Used. These values do not certify broker balances or settlement.

The P&L summary shows total capital, net quantity, gross P&L, estimated tax
(STT, stamp duty and GST), other exchange/regulatory fees and total charges in
one desktop row. Daily net P&L remains beside total sell value; the summary
does not repeat brokerage or net P&L. Gross is position-book realized P&L plus
app-calculated unrealized P&L. Charges are estimates from turnover and
trade-book fills, not broker-reported contract-note charges. Rates are based on
the [Flattrade charges](https://flattrade.in/charges/) and
[Shoonya pricing](https://shoonya.com/pricing) pages and may change; verify the
broker contract note for final charges.

The position row uses position-book realized P&L and the same live unrealized
calculation as the P&L summary, not the sum of visible lot groups. If live
calculation inputs are unavailable, broker-provided unrealized MTM is used
when present. Lot-group P&L is based on the ledger's entry and exit data and
the broker price factor; missing lot prices are displayed as unavailable, not
as a calculated zero. Lot-level attribution depends on ledger reconciliation
and may differ from the broker's position-level accounting.

The positions table omits a separate SL-LMT status column; this is a display
change only and does not change broker-stop ownership or managed exit behavior.
Trades combines order and executed-trade records, while Pending Orders shows
only active, nonterminal broker order states (including OPEN, PENDING, partial
fills, and trigger-pending stops). Both order views use the same broker
order/trade refresh.

## Rule creation and persistence flow

Every managed entry submits positive predefined stop, target, and target-trail
distances with `monitor: server`. The controls allow editing the values but
not disabling protection. The API correlates the entry request with broker
fills, reconstructs the verified opening price, and creates one broker SL-LMT
per entry-order group. Contract lots from one submitted order share a group;
separate freeze-split orders remain separate groups.

Display groups are reconstructed from deduplicated trade fills in chronological
order. Opposite fills close groups FIFO; flat/re-entry and long/short reversals
create only the new opening allocation. Each opening order retains its own
quantity, weighted entry/exit prices and remaining quantity. Closed historical
groups remain visible and faded. If history is missing or does not reconcile
to the parent quantity, a coherent persisted ledger is retained when available;
otherwise an explicit parent/carry-forward allocation uses broker quantity and
prices, rather than inventing exits. A display group acquires server ownership
only through compatible genuine ledger IDs, never synthetic history IDs.

Lot-wise is the default table grouping. Parent symbol rows contain aggregate
position/status only; group rows own the independent virtual SL and exit target.
Unset values are LTP-based suggestions marked inactive until adjusted. Their
edits persist independently of broker SL-LMT and managed target trailing.
UI step controls use ₹1 changes,
not the instrument tick. Closed ledger-only groups remain visible for one minute.

Owned group edit and exit actions call the lot-protection API. Unowned display
groups do not expose server protection editors; their Exit Lot submits a fresh
opposite-side order for the displayed remaining quantity using the broker
position's actual identity. Protected
exits modify the group's existing SL-LMT to a marketable limit. A partial exit
reduces the stop quantity and waits for confirmation before submitting a
separate limit for only the released quantity. A server-owned unprotected
group may exit selected ledger lots with separately reserved marketable limits
after broker checks; unowned groups use the fresh-exit path. There is no
browser-side virtual trigger, UI monitor toggle, or independent trailing SL.

[riskStore.ts](../steadfast-api/src/stores/riskStore.ts) saves rules in SQLite keyed by
symbol and stores opening order/fill identity in `risk_lifecycle` keyed by
account and symbol. A matching lifecycle preserves an existing armed rule;
the save checks the rule revision inside a transaction. Rules expire at the
daily session cutoff. Reconciliation failures with an identifiable account
and invalid or incomplete broker data persist a `RECONCILIATION_REQUIRED`
record and suspend an armed rule.
Manual symbol-level rule creation is rejected; protection is configured from
managed entry intent and group-level edits. Invalid distances return an
actionable validation error; genuine lifecycle and order discrepancies remain
blocked and retain their detailed reason. The
scheduler attempts recovery on startup and later cycles, restoring a suspended
rule only when current broker positions/trades reconstruct its saved lifecycle
and any associated exit order is resolved. Backend startup suspends persisted
armed/in-flight rules before the initial broker reconciliation; session expiry
also suspends active rules. Missing, ambiguous or mismatched evidence remains
`ACTION REQUIRED`; no SL/target values are invented. Lifecycle identity alone
cannot establish continuity of a carry-forward position, and historical
order/trade recovery is not implemented.

### Flattrade history evidence

The [Flattrade API documentation](https://pi.flattrade.in/docs) describes
`POST /TradeBook` with fill identifiers, times, quantities and prices;
`POST /OrderBook`; and `POST /SingleOrdHist` for a specified order number.
The reviewed documentation does not establish a retention or completeness
guarantee for the entire offline period, nor a historical date-range query for
the trade book. An individual order's history does not prove that no other
orders closed and reopened the position.

An actual post-reconnect trade-book response has **not** been verified: no
local API health response was available on the checked ports. No service was
restarted and no broker request or order was made for this check. Observing
one response would not by itself establish the broker's retention guarantee.

The UI shows concise recovery statuses and does not display technical
reconciliation details in position rows. It reports `OPEN – PROTECTED` only
when the backend has a recent successful reconciliation; stale or failed cycles
show `OPEN – RECOVERING`. It does not accept documents or offer an override. A
document or user confirmation alone is not independently verified execution
evidence. A safe workflow for evidence unavailable from Flattrade, and any
trusted independent verification source, remain unimplemented.

## Monitoring and exits

**Server target trailing and grouped broker stops (Flattrade).**
[Trailing protection](../steadfast-api/src/services/trailingProtection.ts)
persists entry intent and reconciles broker fills before initializing group levels.
[Broker stops](../steadfast-api/src/services/brokerStops.ts) persist owned
broker order IDs, quantities, versions, and operation state. Contract lots
from one entry-order identity share one stop; separately submitted entry orders
remain separate. Broker stops are opt-in, and only server monitoring is
accepted. A cancelled stop retains ownership until broker terminal evidence
allows the group to be re-armed.

When an owned stop prevents ordinary lot synchronization, missing groups can
be added without changing existing lots or orders only if a complete current-day
position and execution history establishes their identities and quantities.
This additive recovery requires no carry position, no exit or reversal within
the current lifecycle, and existing open lots that match the verified entries.
Recovered lots are marked unprotected; matching persisted entry settings can
initialize virtual levels, but broker stops require explicit selection. Ambiguous
history remains unresolved. The positions table warns if recorded lot
quantities differ from the broker position and displays `Check broker` for
recovered groups without a stop or saved protection levels.

The WebSocket monitor receives target milestones for armed, confirmed stops.
At each crossed milestone it modifies the same SL-LMT trigger to the previous
target and advances the next virtual target by the saved step. The milestone is
not an exit signal. For longs the broker sell limit is ₹1 below its trigger;
shorts use a buy limit ₹1 above. The broker order remains at its last accepted
price when the server/feed is offline, and a triggered limit can remain
unfilled.

Group SL edits modify the owned SL-LMT and are shown as confirmed only after
broker reconciliation. The UI displays saved SL and target levels read-only
while confirmation is unresolved, with the reconciliation warning available
as a tooltip and accessible label; it does not treat those values as broker
confirmation. Target edits update persisted server state. Parent rows have
aggregate status only.

Close All/Close Selected and parent position Exit use `/flattrade/exitOrder`
to submit fresh opposite-side marketable LMT orders without cancelling or
modifying existing protection. The route shares account/session, trading,
contract and quantity gates with entry submission, but does not require entry
target settings or stop ownership. It reads the broker position book, verifies
side/product/exchange and quantity, and derives a 2%-buffered limit from that
snapshot's LTP using the existing price helper. The browser blocks overlapping
clicks for the same symbol; there is no durable cross-client exit claim.
Remaining orders require manual cancellation and can reopen/reverse a position.
Reconciliation still runs after submission; existing orphan-stop cleanup is
unchanged. Group Exit Lot retains the coordinated stop-modification path.
Partial coordinated exits first reduce the stop quantity and wait for
broker confirmation before placing a limit for the released quantity.
Uncertain submissions are not retried; a broker acknowledgement is not a fill.
Broker position/order/trade reconciliation updates remaining quantities and
state. A cancelled stop retains ownership until terminal broker evidence
allows that group to be re-armed.

There is no browser price monitor. The API rejects legacy virtual symbol
trigger requests, but supplies explicitly configured virtual lot SLs to the
server WebSocket monitor, alongside separate group exit targets. Each trigger rechecks the quote, revision, position,
orders and durable stop intents under an in-process symbol lock, then reserves
the lot before sending a marketable limit. Acknowledged orders are reconciled
against fills. Unidentified uncertain submissions remain reserved and cannot
be safely resolved automatically. External clients and separate processes can
race these checks. A target crossing uses the confirmed owned stop when
possible, otherwise reserves lots and sends marketable limits. Per user
instruction, unidentified or shared broker SL-LMT orders remain pending and
must be managed manually to avoid reversal. Separate managed target-trailing
milestones update their own target and existing stop terms, not an exit request. Broker stop
triggering and fills are reconciled from Flattrade order/position/trade books.
An order acknowledgement is retained as pending rather than treated as a fill;
unresolved requests remain blocked from retry until broker state is known.

Owned group exits modify the owned SL-LMT instead of submitting a parallel
market-close order. Monitoring, network and broker outages or an unfilled
triggered limit can leave a position open.

Action messages and newly added actionable navigation notices share a
top-right FIFO toast; each message lasts at most five seconds.
The bell opens retained newest-first history with separators, per-message
dismissal and Clear; an outside click closes the dialog. Dismissal/Clear also remove queued entries. Repeated
messages are deduplicated, and unchanged polling does not extend visibility or
repopulate dismissed history. Static trading boilerplate and stream-status text
are suppressed; trade/broker icons show green for authenticated fresh data,
yellow for connecting/unknown/stale data and red for disconnection or failure.
SL/T/TT inputs share touching columns without point suffixes. Other controls
use 16px gaps/padding, with vertical spacing. Buy/Sell values sit in the upper
summary; Gross P&L/Total Charges sit below. One-click keys are saved in Settings.

## Security and recovery boundaries

The API persists broker sessions and rules in separate SQLite databases.
Session tokens are not encrypted at rest; protect the state directory and
backups. `TRADING_ENABLED` gates order placement/cancellation and server risk
exits, but does not close positions or cancel existing broker orders. The
server cannot advance a target after missing a milestone while its feed is
offline. The broker stop remains subject to DAY semantics and may not fill when
triggered. Concurrent external trading or changes after the last broker
snapshot can invalidate UI state. Flags do not revoke an order already sent.
Polling can temporarily display outdated status. These remain safety risks,
and live broker behavior and rate limits have not been verified.
