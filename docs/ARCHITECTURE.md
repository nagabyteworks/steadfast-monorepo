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

## Frontend source layout

The Vue app's source, composables, router, Vite configuration and unit tests use
TypeScript. Vue single-file component scripts use `lang="ts"`; `vue-tsc
--noEmit` checks the app, and Vite loads `src/main.ts` as its entry point.
Domain contracts shared across frontend state and components live in
`steadfast-app/src/types/`.

## Components and trust boundaries

- [Vue app](../steadfast-app/src/) displays positions and rules, submits entry
  and manual-exit requests, and can optionally monitor UI-selected risk rules
  while its page is open. It sends trigger signals to the API; it does not
  submit automatic broker exits itself.
- [Express API](../steadfast-api/src/app.ts) configures broker, order and risk
  routes; [server.ts](../steadfast-api/src/server.ts) initializes persistent
  stores and starts the listener and reconciliation scheduler. The production
  API binds to loopback; CORS/origin checks and the internal token are not user
  authentication.
- [Python WebSocket service](../steadfast-websocket/flattrade/flattrade_websocket.py)
  receives broker LTP updates and feeds the [risk monitor](../steadfast-websocket/risk_monitor.py).
  Server-monitored rules are loaded from the API; UI-monitored rules are only
  monitored in the open browser tab. Both paths send progress and trigger
  requests to the API. An authenticated reconnect also signals the API
  scheduler to reconcile immediately. Server-monitored lot stop-loss/target
  levels are loaded from `GET /flattrade/risk/internal/lots` into a second
  monitor and sent to `POST /flattrade/risk/internal/lots/trigger`. The API
  tells the service to reload as soon as a user edits a rule or lot (the
  `sync_risk` message on the loopback IPC port, collapsed over 100 ms); the
  service also polls every two seconds as a safety net.
  Virtual price crossings are evaluated on each WebSocket tick, even with no
  browser connected; the API does not poll prices to decide these crossings.
  The service broadcasts `risk_progress` for runtime trailing-SL levels on
  connection, rule sync and changed ticks. The app accepts only matching,
  armed, server-monitored revisions and never rolls a trail backwards when
  an older API refresh arrives. Before reporting a trailing-SL crossing, the
  service flushes its current level to `/internal/progress` so API validation
  uses that level rather than an older persisted stop. Progress writes for a
  runtime rule are serialized; failed sync writes remain dirty for retry.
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

## UI refresh and paired entry

The app refreshes account data every three seconds without reloading the page.
Each refresh validates broker tokens and updates funds, orders, positions and
risk rules; an in-flight guard prevents overlapping refreshes. The Buy Both and
Sell Both controls submit the selected CE then PE using the existing order
handlers. For LMT orders, each leg has its own sequential price dialog; canceling
the second dialog leaves the first submitted order unchanged.

The P&L summary shows gross P&L, estimated tax (STT, stamp duty and GST), other
exchange/regulatory charges, brokerage, total charges and net P&L. Net P&L is
gross P&L less the displayed charge total; gross is the position-book realized
P&L plus app-calculated unrealized P&L. Charges are estimates from turnover and
trade-book fills, not broker-reported contract-note charges. Rates are based on
the [Flattrade charges](https://flattrade.in/charges/) and
[Shoonya pricing](https://shoonya.com/pricing) pages and may change; verify the
broker contract note for final charges.

## Rule creation and persistence flow

The predefined SL/target switches apply to new-entry defaults, not explicit
manual additions. A symbol's add buttons reconcile and save only the selected
kind, then immediately mirror the confirmed response. Lot controls use the
server's `symbol:order:L<index>` IDs and synchronize a missing ledger before
saving; an unavailable allocation is reported rather than guessed. Completed
saves invalidate older in-flight rule/lot reads so they cannot hide a new level.
Target Trailing (new entries) forces the virtual monitor to Server and disables
its input, including when restoring conflicting saved browser preferences.

Lot-wise mode controls expansion on desktop and mobile; there is no separate
expand button in Select. A compact SL-LMT column between Side and SL controls
broker-stop creation independently of Target trailing. The SL cell edits all
lot triggers when broker orders exist, displaying Mixed if they differ; lot
SL cells edit only their own trigger. Symbol targets remain separate.
In lot-wise mode the trailing button configures all eligible lots directly,
without replacing the independent symbol rule.

The app schedules default protection after an entry submission and position
refresh. `POST /flattrade/risk/rules/:tsym/default` requests a position book,
trade book and second position book from Flattrade. It compares the position
snapshots, checks the trade totals and reconstructs the first fill of the
current same-day open lifecycle. Manual creation uses the same reconciliation
via `POST /flattrade/risk/rules/:tsym/manual`. Missing, inconsistent or
ambiguous data is rejected for manual reconciliation; it is not replaced
with LTP or average.

[riskStore.ts](../steadfast-api/src/stores/riskStore.ts) saves rules in SQLite keyed by
symbol and stores opening order/fill identity in `risk_lifecycle` keyed by
account and symbol. A matching lifecycle preserves an existing armed rule;
the save checks the rule revision inside a transaction. Rules expire at the
daily session cutoff. Reconciliation failures with an identifiable account
and invalid or incomplete broker data persist a `RECONCILIATION_REQUIRED`
record and suspend an armed rule.
Once flagged, ordinary automatic/manual rule creation remains blocked, except
that a verified manual addition may clear the specific "no saved protection
configuration" marker. Invalid point distances return an actionable validation
error before suspending an existing rule; genuine lifecycle and order
discrepancies remain blocked and retain their detailed reason. The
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

**Independent per-lot broker SL-LMT (Flattrade).** [Trailing protection](../steadfast-api/src/services/trailingProtection.ts)
persists entry settings with an order correlation tag before entry submission.
The reconciler matches fills before arming protection, independent of the entry
tab. [Broker stops](../steadfast-api/src/services/brokerStops.ts) persist an
order ID and versioned operation for each lot in SQLite. Legacy aggregate
orders are supported only for existing ownership/exit/cancellation, not new
placement. The broker-stop preference is default-On, persisted per account
and symbol as explicit opt-outs in `broker_stop_disabled`. It is independent
of `lot_wise_symbol` and rule mode. Static broker stops allow null target/step.
The entry header carries protection intent even with target trailing Off;
the API reconciles fill allocations before placing one DAY SL-LMT per lot.
Missing contract lot/tick sizes are verified via GetSecurityInfo.
`PUT /flattrade/risk/broker-stop/:tsym` enables or requests cancellation of
the lot orders; `PATCH` edits every trigger. Lot protection edits modify a
single order. Both acknowledge intent, not confirmed broker state.
The public rules snapshot includes opt-outs and broker-confirmed order state.

An authenticated WebSocket monitor receives target-only subscriptions only
for broker stops with target trailing enabled. A fresh
quote for the matching exchange and token, with the current rule revision,
requests a modification of the same SL-LMT at the milestone;
neither virtual monitor submits stops for the covered quantity. Broker books
confirm the new terms, fills and cancellations. With the API/feed offline the
last accepted DAY stop remains at the broker, but the next milestone will not
be advanced. A price gap can leave the triggered limit unfilled.

Manual full-scope exits convert that order to a marketable limit. A partial
aggregate exit first reduces the protective quantity, then waits for broker
confirmation before submitting a separate limit for only the released quantity.
Lot exits instead convert the selected lot's order; sibling stops are not
cancelled. Ambiguous submissions block another exit for that scope.
With either table expansion setting, a separate symbol SL/target can request this conversion
when its level crosses first. It never submits a second sell alongside an
owned stop. Unconfirmed orders render as Pending/Check broker, not confirmed
editable prices.

Turning target trailing Off clears the stop's trailing step but does not cancel
it. Turning SL-LMT Off persists the opt-out before cancellation; ownership
remains until broker terminal evidence. Startup recovery verifies saved
lifecycle identity before default-On lot orders are armed. Missing/rejected
coverage is actionable and must not be automatically restored into a state that
resubmits rejected orders. Missing book orders retain uncertain ownership.
No live broker acceptance/fill certification is implied by these flows.

The WebSocket risk monitor evaluates server-selected fixed SL/target and
trailing modes from LTP. The optional UI monitor evaluates UI-selected rules
using fresh per-position quotes while the page is open. Both paths send
revision-checked progress and trigger requests to the API; the browser never
submits an automatic broker exit. Before an automatic exit submission the API checks the stored monitor,
revision and reconciliation flag, fetches position and trade snapshots,
verifies the opening fill against the stored account, instrument and product
identity, and checks the flag again. A successful PlaceOrder acknowledgement
is recorded as `exit_pending` with the broker order ID, not as a completed fill.
The scheduler reconciles known order states and partial fills, adopts a single
matching active exit, and closes the rule only after a flat broker position is
observed with consistent order/trade evidence. On restart, pending exits are
checked against broker state; unresolved or unmatchable requests remain
`ACTION REQUIRED` instead of being retried or silently re-armed. Manual exits
still use the browser order path; automatic and manual exits are not serialized
through a shared position-level exit service **for ordinary, non-broker-owned positions**.

The server monitor and API reject nonpositive/non-finite prices; the API also
checks that the trigger reason matches a crossed fixed rule. The WebSocket
service stamps each trigger with the time it received the price, and the API
rejects a server trigger whose price is older than five seconds (lot triggers
require the stamp; symbol triggers are checked when it is present). The UI
monitor ignores missing, invalid or older-than-30-second per-position quotes,
and the API does not check the age of a price sent by the browser. A trigger the
API did not act on is offered again five seconds after the API last answered
while the rule or lot is still armed there. A lot is exited by only its own
monitor (`server` or `ui`), and not while a position-level exit is running for
its symbol. With Lot-wise off, the aggregate rule overrides lot levels per kind.
With Lot-wise on, separate fixed symbol and lot levels remain active. The
monitor receives the nearer stop/target for each remaining lot, giving the
symbol priority on simultaneous crossings while allowing a lot level to fire
earlier. A symbol crossing therefore exits remaining lots through their scoped
exit coordination. The symbol monitor takes precedence; disabled lot levels
are not re-enabled by a symbol rule. Broker-managed lots expose only the
separate symbol levels to this virtual monitor; their own stop/milestone remains
broker-managed. Inherited entry-trailing templates are not separate symbol
levels. Independent symbol TSL requires Lot-wise off; use lot broker target
trailing otherwise.
Trailing progress is stored without changing the rule revision, and a monitor
switch merges onto the latest stored levels, so target trailing continues from
the advanced levels on either side; progress made since the last push (about
two seconds) is recomputed from the next price. A target-trailing increment that cannot advance after
rounding is logged and left unchanged.

Both current exit paths use a 2% LTP-based marketable-limit buffer with a
fixed 0.05 tick. They do not implement the agreed fresh-depth, price-band and
three-attempt cancellation/replacement policy. Monitoring, network and broker
outages or unfilled orders can leave positions open. Only broker target trailing
maintains a broker-side protective SL; there is no resting profit-target order.

The latest action/recovery message appears below Close All/Cancel Orders for
ten seconds. New messages replace it and restart the lifetime; navigation
notification timers use the same duration and cannot clear newer text early.

## Security and recovery boundaries

The API persists broker sessions and rules in separate SQLite databases.
Session tokens are not encrypted at rest; protect the state directory and
backups. `TRADING_ENABLED` gates order placement/cancellation and server risk
exits, but does not close positions or cancel existing broker orders. There is
no automatic exit submission from reconciliation when LTP monitoring misses a
trigger; the scheduler uses broker evidence for state recovery and does not
infer triggers from stale prices. There is no bounded exit cancel/replace
service. Rule storage is still symbol-keyed, and concurrent external trading
or changes after the last broker snapshot can invalidate it. Flags do not
revoke an order already sent. Polling can temporarily display outdated UI
state. These remain safety risks, and no live broker behavior or rate-limit
behavior has been verified.
