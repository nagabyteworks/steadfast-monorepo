# Implementation status

Snapshot: current uncommitted working tree. This is not a release or deployment
approval. See [test status](TEST_STATUS.md) for the latest observed results.

Opt-in group SL-LMT (2026-12-08): new fills initialize virtual levels only;
they do not place broker stops. Group + submits immediately from the displayed
SL, with a one-rupee SELL/BUY limit offset below/above the trigger. Parent +
has been removed. Confirmed trigger prices have update-from-SL and cancel
icons instead of trigger inputs. Placement and cancellation use symbol-locked,
durable broker ownership; uncertain actions block duplicates, and cancellation
must reconcile before another +. The CE/PE dropdown dialog is unchanged.

SL synchronization and pending editing: virtual SL edits debounce for 300ms
and modify the corresponding group SL-LMT, with confirmed virtual levels
retained until an exact broker trigger match. Direct broker edits do not change
virtual SL. Explicitly associated manual group stops acquire verified durable
ownership and follow SL edits and target trailing; unrelated manual orders do
not. The server-managed Flattrade orders view permits limit, SL trigger and
total-quantity edits with fresh-book, identity, contract and exit-coverage
checks. Group protection quantities remain tied to the position/group.
Unconfirmed/uncertain actions retain ownership and durable modification
intents rather than allowing blind retries. No live broker certification.

Managed entries no longer attempt broker SL-LMT orders after fills.
An explicit group addition rejects an invalid or nonpositive one-rupee-offset
limit instead of silently substituting another price.
Group actions modify only confirmed owned stops and show pending or
uncertain broker state. Target trailing advances an existing stop after broker
confirmation. Partial fills preserve group edits. Existing untracked
positions are not backfilled. Live broker and deployment verification are pending.
For managed entries at any premium, a trade arriving before its position
snapshot no longer causes the saved entry settings to be discarded.

Manual SL-LMT dialog follow-up (2026-12-07): dropdown actions initialize the
dialog before opening it. Matching live quotes update the display, an
untouched trigger initializes from the first available price, and the
automatic limit follows trigger edits until manual limit editing is enabled.
Disconnected quotes are not presented as live. Broker acceptance is unverified.

New managed entry groups initialize their independent virtual SL and trailing
target after a verified fill, using the fill and submitted point distances.
Later partial fills inherit group edits. The trades view renders every broker
execution and reports unavailable books rather than treating errors as empty.
These changes have only been verified with mocks, not a live broker.

UI follow-up (2026-12-03): group virtual SL and independent exit target use
numeric displays with one-point adjustment buttons. Unset levels show
LTP-based suggestions, without an inactive text label, are activated by a click.
The positions table uses consistent column alignment and padding and aligns
Exit buttons; call and put strike selectors offer adjacent-strike
buttons as well as the existing dropdown and wheel selection.
The trade page uses a fluid-width desktop container; on narrow screens the
call and put symbols and strike selectors stack into aligned columns.
On mobile, position groups use separate SL and target rows and a distinct
SL-LMT/exit action row; the panel grows with its content rather than nesting a
fixed-height scroller. Daily values and position tabs use a compact layout.
The separately persisted virtual SL can be adjusted and deleted without
deleting the broker SL-LMT. Manual SL-LMT submission does not require target
or target-trailing settings. Parent and group exit quantities count contract
lots; managed partial group exits first confirm the reduced broker stop.
Parent exits submit fresh orders and do not adjust or cancel pending stops.

The broker selector now labels session connectivity, notifications use a
five-second maximum toast and the bell closes on outside clicks, and position
tabs have an active state. Net P&L already drives Total Capital percentage.
Used shows broker `marginused` when available, otherwise estimated open
long-option quantity times entry average and price factor; this fallback
excludes short-position margin. Available is estimated as displayed Funds plus
net P&L. These are not verified settlement balances: funds may already reflect
trading cash flows, and settlement/charges can differ. Missing required inputs
display N/A. Total Capital percentage
retains its prior capital denominator so risk thresholds do not change.

Virtual-level synchronization (2026-12-03): the API ledger remains the
durable source of virtual SL and exit targets. The WebSocket service monitors
eligible rules and signals clients when saved levels change; browsers reload
the ledger, including after reconnects. A refresh arriving during a local edit
is deferred until the edit finishes. This does not certify stream availability
or change the existing suspension of virtual SL while broker protection exists.

Group target T (2026-12-03) switches the independent target from an exit into
server-monitored trailing. The API persists the step, catches up crossed
milestones, and waits for owned broker stop confirmation before updating the
group's displayed virtual levels. Unconfirmed changes show a warning and block
edits; unlinked manual stops remain the user's responsibility. T now toggles
trailing off/on, keeping the fixed exit target when off. The separate target trash
icon clears the group's target and trailing step together, preserving SL and
other legs. New fills enable trailing by default. These flows are verified with mocks only; an SL-LMT can
still be rejected, remain unfilled, or require reconciliation.

The current protection contract is mandatory server-side target trailing with
one owned SL-LMT per managed entry-order group. The server stores virtual target
milestones and advances the same broker stop; milestones do not exit. Browser
virtual triggers and independent stop-loss trailing remain disabled in the
browser. An explicitly configured separate server virtual SL may submit an
exit only without an active or uncertain broker stop/exit. An independent
virtual exit target is separately persisted and monitored; the existing managed
target-trailing milestone remains a distinct rule. Group rows own virtual SL
and exit target values; parent symbol rows show aggregate status only.
Owned group Exit Lot routes through the confirmed group stop. Unowned
history/carry groups use fresh exits without synthetic ownership IDs. Close All/Selected and
parent position Exit instead submit fresh market-like exits; pending orders
must be cancelled manually.

An accepted request is not a confirmed broker order or fill. All automated
validation uses mocks/local state; no live orders were placed, nothing was
deployed, and broker acceptance, fills, outages, and end-to-end recovery have
not been certified.

Manual SL-LMT follow-up (2026-12-03): manual stops now share the working
limit-order literal JSON request envelope and one-time symbol encoding.
Group SL-LMT transport fix (2026-12-09): owned placement/modification/cancellation
now use the same shared literal envelope, matching the official Flattrade SDK
instead of form-encoding the complete JSON body. Special symbols are encoded
once at the HTTP boundary; owned recovery tags and confirmation safeguards stay
intact. Mocked transport and group-action regressions pass; live acceptance and
deployment have not been verified.
The compact manual stop dialog omits the description; sell-stop defaults use
a ₹1 minimum trigger and a ₹0.5 lower limit. Buy-stop defaults are unchanged.
HTTP 4xx `Not_Ok` rejections without order IDs surface broker messages with
session-key redaction, including partial submission failures. Supplied logs
prove broker rejection, not the exact invalid field; live acceptance after
the encoding fix remains unverified. Manual SL-LMT submissions omit broker
`remarks`/`ordersource` tags so they remain normal user-placeable orders rather
than server-managed/algo stops. Timeouts/5xx/ambiguous replies retain
uncertainty without automatic retry.

| Requirement | Status | Evidence and limitations | Remaining work / dependencies |
| --- | --- | --- | --- |
| API TypeScript and ESM conversion | TESTED | API runtime and tests are TypeScript in `steadfast-api/src/` and `steadfast-api/test/`; the package uses native ESM and NodeNext resolution with no CommonJS `require`/`module.exports`. The current suite and typecheck are recorded in [test status](TEST_STATUS.md). | Preserve the ESM import/export and layered source conventions in future API changes. |
| Production API startup | IN PROGRESS | The Flattrade server-managed trading middleware is initialized before lot route registration. A regression test constructs the router with both SQLite stores and checks its trading gates. | The WebSocket session poll now backs off from 2 to 30 seconds with categorized, de-duplicated logs, and `steadfast-websocket.service` waits for API `/health` before starting (`ExecStartPre`). Not deployed: production logs, systemd behavior, broker authentication and market-data streaming are unverified. |
| Live Flattrade and trading gate | IN PROGRESS | [Flattrade routes](../steadfast-api/src/routes/flattrade.ts) enforce a trading gate, session and 1–10 whole lots per server-managed order; API tests pass. The checked-in production unit explicitly enables trading. A successful response is not a confirmed fill. | Keep the agreed configuration unchanged unless explicitly authorized; add broker readiness and reconciliation before new trades. Verify the unit's live-enabled default against the agreed startup safeguard. |
| No simulated production orders | IN PROGRESS | [/virtual](../steadfast-api/src/routes/virtual.ts) returns 403 in every profile and has a gate test. Production blocks Shoonya; legacy development still supports it. | Explicit PAPER/SIMULATION mode rejection and complete runtime enforcement are not verified. |
| Central broker reconciliation | IN PROGRESS | [Reconciliation service](../steadfast-api/src/services/reconciliationService.ts) starts with the API, runs an initial cycle and schedules three-second bulk reads of positions, M/I orders and trades. It is single-flight, uses a SQLite lease for processes sharing one database, retries with bounded backoff and exposes health/status. Order, cancel, session, uncertain-exit and authenticated WebSocket reconnect events request immediate cycles. | Broker rate limits and long-term history completeness are unverified. Separate hosts with independent SQLite files are not coordinated; only one API service is deployed. No modification-order route exists. |
| API diagnostics | IN PROGRESS | Structured request and outbound-call events and broker-stop intent, acknowledgment, observation, transition, and lifecycle-mismatch events provide correlation, expected-versus-observed terms, categorized broker failures and mentioned allowlisted broker field names. Failed JSON API responses and broker messages composed entirely of allowlisted non-sensitive vocabulary and punctuation are retained verbatim; other messages are withheld. Axios HTTP 4xx responses with an explicitly worded rejection now use the broker rejection path rather than being discarded as missing responses. | The original invalid field remains unknown; the complete message is not always safe to retain, and this fix cannot retroactively resolve existing uncertain stops. Production volume, broker acceptance, deployment and log retention remain unverified. Ambiguous submissions still require reconciliation. |
| First-fill entry protection | IN PROGRESS | [Lifecycle reconstruction](../steadfast-api/src/domain/positionLifecycle.ts) and [trailing protection](../steadfast-api/src/services/trailingProtection.ts) correlate managed entry orders with verified fills, group contract lots by entry-order identity, and arm mandatory target-trailing state plus a broker SL-LMT. The selected entry distances are required and no manual/static/virtual-only fallback is exposed. | Incomplete or ambiguous broker history remains a reconciliation blocker. Cross-day continuity and live broker behavior are unverified. |
| Server target milestones and broker SL-LMT | TESTED | The server WebSocket monitor receives target milestones for owned stops and modifies the same confirmed SL-LMT; the milestone does not submit an exit. Broker stop ownership prevents a parallel virtual exit. App target values synchronize to the server snapshot; parent rows do not expose SL/target prices. | A server/feed outage stops target advancement; a broker-triggered limit can remain unfilled. End-to-end timing and outage recovery are not live-certified. |
| Separate server virtual SL | TESTED (mocked) | Group virtual SL is stored independently and can be removed without cancelling an SL-LMT. The server checks the revision, fresh quote, broker position and orders, reserves before submission, and uses a marketable LMT. Active or uncertain managed/manual broker stops suspend it; an in-flight lot exit blocks a new manual stop. | Unknown manual-stop or virtual-exit acknowledgements without order IDs remain suspended with no resolution UI. External broker actions and separate API processes can race snapshots; feed outages and unfilled limits leave positions open. |
| Independent virtual exit target | TESTED (mocked) | New managed entry groups initialize the target with T enabled; an unset target remains an LTP-based suggestion. With T disabled, a fresh crossing exits through the confirmed owned group stop when possible, otherwise submits reserved marketable limits. | On the user's instruction, unidentified/shared broker SL-LMT orders are left pending and require manual cancellation; they can reopen or reverse a position. Unknown submissions and external/process races remain unresolved; no live broker validation. |
| Coordinated group exits | IN PROGRESS | Group Exit modifies the owned SL-LMT for a full exit and confirms reduced protection before a partial released-quantity limit. Server-owned groups without a stop can submit separately reserved limits for selected ledger lots, after broker checks. After a definite protection rejection, selected lots may use the existing emergency path with verified depth. Parent Exit and Close All use the separate fresh-exit path below. | Unknown submissions remain reserved without a resolution UI; the emergency path lacks three-attempt repricing. External trading can race snapshots, and acknowledgements are not fills. No live verification has been performed. |
| Percentage partial exits | NOT STARTED | No 25/50/75/100% workflow or confirmed remaining-quantity tracking. | Requires centralized exits, lot rounding/validation, and broker reconciliation. |
| Broker order and fill reconciliation | IN PROGRESS | Three-second cycles compare bulk PositionBook, OrderBook M/I and TradeBook data; order fill summaries, remaining quantity and weighted average fill prices are persisted when changed. Pending exits, active orders and flat positions are reconciled against broker evidence. | Broker history retention/completeness and read-endpoint rate limits are unverified. Cross-day lifecycle recovery, all product types, independent-host locking and complete execution/cancellation resolution remain incomplete. |
| Marketable-LMT exit repricing | NOT STARTED | Existing exit paths use a 2% LTP buffer and a fixed 0.05 tick; no bounded cancellation/replacement lifecycle. | Obtain fresh depth, instrument tick size and price bands; implement the agreed three-attempt policy and confirm cancellation and remaining quantity before replacement. |
| Per-position state and audit history | IN PROGRESS | SQLite persists symbol-keyed rules and opening-fill identity; rule revisions guard trailing progress. | Stable account/exchange/product/lifecycle identity, execution and edit history, timestamp ordering, and safe concurrent updates remain incomplete. |
| Grouped positions and UI | TESTED (display/mocked); server recovery IN PROGRESS | [Positions table](../steadfast-app/src/components/PositionsTableComponent.vue) reconstructs chronological deduplicated trade fills with FIFO closes, separate re-entries and reversal remainders. Each opening order retains its prices, quantity and remaining lots. Closed historical rows remain faded; ledger-only closed groups expire after one minute. Missing/inconsistent history uses a coherent ledger or explicit parent/carry-forward prices and quantity. Compatible genuine IDs alone attach server ownership; unowned rows expose no managed protection editor and use fresh group exits. | Display fallback does not repair or certify server protection. Server lifecycle recovery still requires complete verified history/settings and excludes ambiguous carry/exited/reversed lifecycles. Live broker evidence remains unverified. |
| Other UI controls | IN PROGRESS | Entry points remain editable, but the form always sends server monitoring with mandatory positive SL, target, and target-trail distances, shown together as SL/T/TT inputs. Trades combines orders and executed trades; Pending Orders filters to active, nonterminal broker order states. The position row uses broker realized P&L and live calculated unrealized P&L independently of visible lot groups, consistent with the summary. Lot groups use the broker price factor and indicate unavailable prices. Browser price triggers remain disabled; group T switches the independent virtual target between trailing and exit modes. Owned group Exit Lot uses the lot-exit path; unowned display groups, Close All/Selected and parent Exit submit fresh market-like orders. | Broker latency, order acceptance/fills, and production interaction remain unverified. Lot-level attribution depends on ledger reconciliation. P&L charge calculations are estimates, not broker contract-note charges. |
| Manual stop-loss dropdown and position actions | TESTED (mocked) | All CE/PE dropdowns and open-position/group plus actions share an editable-lot, two-price dialog. Fresh SL-LMT submissions do not require virtual settings; they use the symbol lock and durable intents to prevent a simultaneous virtual exit, and block while a ledger exit is in flight. Captured lot size permits ten-lot chunking but is stripped from broker payloads. Existing owned stops/targets remain unchanged. | Basic payload/prices, trading and session/account gates remain. Broker validation and ambiguous/partial totals require manual verification. An uncertain intent without an order ID remains suspended; standalone stops do not acquire target trailing. No live orders or deployment. |
| ATM, quote initialization and compact layout | TESTED (mocked/local browser) | Existing expiry/ATM, quote replay and timestamp-zero REST initialization remain unchanged. SL/T/TT share touching inputs with no point suffixes; outer controls have measured 16px gaps/padding and vertical spacing at 1440/1200/992/768/375px without document overflow. Buy/Sell values move to the upper summary; Gross P&L/Total Charges move below. Today's-expiry label is removed; one-click keys live in Settings. | Production feed behavior, broker acceptance and fills remain unverified; REST/cache data can be old. Browser validation uses mocked transport/data. |
| Fresh Close All and parent position Exit | TESTED (mocked) | Fresh marketable LMT exits bypass protective-order coordination, leaving pending orders unchanged at submission. The shared broker route retains trading/session/account/contract/quantity gates and checks a fresh position-book snapshot for side and remaining quantity. UI click guards and error/uncertainty messages remain; group-count quantities are preserved. | Manual cancellation is required to avoid later reopening/reversal. Snapshot races, cross-client duplicates, broker acceptance and fills are not live-verified. Owned group Exit Lot and subsequent reconciliation/orphan cleanup remain unchanged. |
| Queued notifications and history | TESTED | A top-right toast shows one message for at most five seconds. Bell history is newest-first with separators, per-message dismissal and Clear; outside clicks close the dialog. Unchanged polling cannot extend display or repopulate dismissed history. | Verified with unit tests; no live broker interaction. |

The target remains virtual and depends on a live server feed for milestone
advancement; the SL-LMT is broker-side but can trigger without filling. Network,
backend, or broker failure can leave a position open. Do not treat this
snapshot as evidence that live exits or recovery are safe.
