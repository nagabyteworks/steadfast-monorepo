# Server-managed stop-loss and target trailing

Group SL-LMT request transport (2026-12-09): placement, modification and
cancellation use the same literal `jData={...}&jKey=...` envelope as working
limit orders and the official Flattrade SDK, not form-encoded JSON. Symbols
are encoded once before sending. This preserves ownership tags and
broker-confirmation safeguards; live acceptance still requires verification
after deployment.

This describes the server-managed Flattrade protection flow. It is not a live
broker certification. Tests use mocked broker responses; do not infer a fill
from an accepted request.

## Protection model

- Every managed entry carries positive predefined stop, target, and target
  trailing distances. The user can change these values, but cannot disable any
  of the three protections.
- The server uses the verified entry fill to calculate levels. The target is a
  virtual server-side milestone; broker SL-LMT is optional. No browser-side
  price trigger or independent trailing stop-loss is used.
- Reaching a target milestone does not exit the position. The server advances
  the existing SL-LMT trigger to the previous target and moves the next virtual
  target farther out by the configured trailing step. For a long, the broker
  sell limit is normally ₹1 below its trigger; for a short, the buy limit is
  ₹1 above. Low-priced sell stops may use the verified lower price band as
  their limit instead.
- The broker stop remains at its last confirmed price if the server or feed is
  unavailable. A triggered SL-LMT can remain unfilled, so broker order state
  and fills must be checked.

## Entry-order groups and positions

Contract lots filled from the same entry order are one displayed and protected
group. The selected lot quantity is the default group size; orders split to
respect the broker freeze limit form separate groups. Each managed entry group has
at most one selected SL-LMT sized to its remaining quantity. The table's parent symbol
row shows group counts and aggregate position data, not editable SL or target
prices. Group rows own the stop trigger, virtual target, and exit control.

Lot-wise grouping is enabled by default. Expanding/collapsing the position does
not place, cancel, or combine broker orders. The display reconstructs opening
orders from chronological, deduplicated fills and allocates opposite fills
FIFO. Buying three lots, selling three, then buying five and selling three
leaves the first group closed and two lots in the second group. Covers and
reversals follow the same allocation rule. Missing/inconsistent history falls
back to a coherent ledger or an explicit parent/carry-forward quantity/price.
Synthetic display IDs never imply server ownership. Closed historical rows
remain visible and faded; ledger-only closed groups expire after one minute.
Stop and target adjustment controls move
prices by ₹1, not by the instrument's tick size.

For a new managed entry, the first reconciled fill initializes a group virtual
SL and a virtual target with T enabled, using the entry group's fill price and
the submitted SL, target and trailing distances. Long SL is fill minus SL points
with a ₹0.05 floor; long target is fill plus target points. Shorts reverse the
signs. This applies to every new managed call or put entry, not only
low-premium options. If the trade book reports a fill before the position book
shows it, reconciliation retains the entry settings and waits for a verified
position. Later fills inherit the group's saved levels, including edits and
deletions; no levels are created before a verified fill. Existing or recovered
groups are not automatically backfilled.

Virtual defaults do not submit broker SL-LMT orders. Background reconciliation
does not arm new groups, including low-priced options. Partially filled entries
retain their settings so later fills inherit group edits. A saved virtual level
is not proof of broker protection or a live monitor.

Only group rows show SL-LMT +; the parent aggregate row has no +. Clicking it
submits immediately with the displayed SL price as trigger, no dialog or
confirmation. The limit is trigger minus ₹1 for a SELL stop and trigger plus
₹1 for a BUY stop. Nonpositive or invalid contract prices are rejected rather
than replaced by a band floor. The server verifies the group and broker books
and persists ownership before submission. An uncertain submission blocks
another placement. Existing selected stops resize as additional entry fills
arrive; unselected groups remain without broker stops.

The virtual SL can be adjusted or deleted per server-owned group.
When unset, its inactive suggested level uses LTP minus configured SL points for a
long, plus those points for a short, with a ₹0.05 floor. Adjusting activates it.
The server monitors it only when broker SL-LMT
and other exits are absent or confirmed terminal. It reserves lots before
submitting marketable limits; unknown acknowledgements remain reserved and
require broker verification. Deleting it never cancels a broker stop.

An unset virtual target is suggested from LTP plus target points for a
long, or minus points for a short, and remains inactive until adjusted.
With T off, when crossed, the server coordinates a confirmed
owned stop when possible; otherwise it submits reserved marketable limits.
The user must manage any unidentified/shared pending stops manually: they may
reopen or reverse the position. The managed target-trailing milestone remains
separate.

The group target's T control activates virtual target trailing using the
displayed target and a snapshot of the configured target-trailing points.
Crossing the target advances the virtual SL to the last crossed milestone and
the target one step beyond it, without a target exit; shorts advance downward.
The server catches up multiple crossed milestones. It will not weaken an
already tighter virtual or managed broker stop. A confirmed owned group SL-LMT
is modified through its broker-confirmation lifecycle; virtual levels remain
unchanged while confirmation is pending. An uncertain modification blocks
further changes, and the SL/target cells show a warning. A shared managed stop
cannot be trailed for a single group. An explicitly linked manual group stop
uses the same confirmation lifecycle and follows T. Unlinked/manual shared
stops remain under user control. The virtual SL remains suspended
while a broker stop or an uncertain exit exists.

Clicking T toggles trailing off/on. Turning it off keeps the current target
active as a fixed group exit; clicking T again enables trailing using the
configured step. New managed entry fills enable trailing by default.
The target trash icon instead removes the group's target and trailing together,
without changing its SL, broker stop, or another leg. Pending broker confirmation
still blocks changes. The broker's separate managed milestone resumes where applicable.
The underlying virtual levels still depend on the API, WebSocket and live
feed; a saved setting does not guarantee that any broker modification or exit
will be accepted or filled.

The API persists both virtual levels; the WebSocket service loads and evaluates
eligible rules against broker ticks. It notifies connected UIs when saved
levels change and when they connect, and the UI reloads the ledger. A saved
level is not proof that the broker stream is connected, that a stop is eligible
to monitor, or that an exit was filled. Periodic refresh is a fallback if a
notification is missed.

## Editing and cancellation

Editing virtual SL submits a one-way update of the corresponding group SL-LMT
trigger after a 300ms typing/adjustment pause. It modifies the original broker
order, not a replacement. The requested SL shows Pending while the durable
virtual level retains its last confirmed value. Manual SL edits require an
exact trigger match on confirmation, including when lowering a long stop or
raising a short stop. Rejections preserve the confirmed levels; uncertainty
blocks further edits until reconciliation. Deleting virtual SL does not cancel
the broker order. Direct broker trigger/limit edits do not change virtual SL.
Editing a fixed virtual target does not modify the broker stop.
The group SL-LMT cell displays the trigger and update/delete icons. Update
copies the current SL-column price into the existing broker trigger and restores
the side-correct ₹1 limit offset; it does not change virtual SL. Delete requests
broker cancellation without deleting virtual SL or target. Controls are disabled
while the displayed SL has an unsaved draft, when protection status is stale,
or the broker stop is unconfirmed; pending or
uncertain orders are not presented as new orders.

Manual stops selected for an entry group are linked by an explicit order ID,
never by symbol/quantity inference. Linking verifies account, instrument,
opening lifecycle, side, contract prices, DAY validity, unfilled trigger-pending status and
exact remaining group coverage before persisting ownership. New group manual
placements retain this association across restart and bind only after a fresh
broker snapshot. Existing browser group mappings can request the same verified
link; unrelated orders are not adopted. Already protected groups must edit
their existing stop rather than place another.

The Flattrade Pending Orders tab and combined order view offer desktop/mobile
editing of limit price, SL trigger and **total** quantity. Only confirmed
OPEN/TRIGGER_PENDING/partial limit orders are actionable. Fresh books, unchanged
order identity/terms, matching session, unchanged validity, contract tick/lot size and remaining
exit quantity are verified before ModifyOrder. Activated manual stops cannot have
their trigger changed; an owned stop working an exit remains locked by its
existing exit lifecycle. Automatic/linked protection quantity remains tied to
its group; use position exit controls to reduce coverage. Unlinked entry/manual
orders permit quantity changes within broker lot limits and position coverage.
Modification intents survive restart; acknowledgements and timeouts cannot
permit a duplicate submission until fresh broker terms or a terminal state
resolve them. This editor is server-managed Flattrade only; Shoonya is unchanged.

If a stop is cancelled through the server, UI, or broker, reconciliation
updates the displayed state. A group can be re-armed only after cancellation is
confirmed; an uncertain or missing broker order retains ownership and blocks
duplicate placement. Editing the group's protection then requests a new
confirmed SL-LMT.

## Manual SL-LMT dialog

The CE/PE buy/sell dropdowns retain an editable lot/trigger/limit dialog;
position group + bypasses it as described above. Dropdown lots start from the
main form. BUY protection defaults to a SELL trigger at `max(LTP - SL points, 1)`
and SELL protection defaults to a BUY trigger at LTP plus SL points. The
dialog defaults the limit to `max(trigger - 1, 0.05)` on either side; its
manual BUY-stop validation also permits a limit above the trigger. Broker
acceptance remains subject to broker validation.

The dialog shows the latest matching WebSocket quote while connected; a
position snapshot can seed the trigger but is not labeled live. If no price
is available, the first matching quote fills the trigger unless it has been
edited. Later quotes do not overwrite it. The limit follows trigger edits
until manual limit editing is enabled; turning manual editing off restores
the automatic value. Explicit prices remain possible without a quote.

Flattrade `/stopOrder` submits a new standalone SL-LMT directly, without
OrderBook/matching-stop checks, owned-stop gates or a contract CSV lookup.
It uses a symbol lock and durable intent to suspend virtual exits, and rejects
submission while a ledger exit is in flight.
It never modifies an existing stop. A captured lot-size hint permits ten-lot
chunking and is excluded from the broker payload; without it, the broker
validates the full requested quantity. Basic valid prices/payload identity,
account/session and trading gates remain. Standalone orders do
not acquire managed target trailing or change the entry's virtual defaults.

On confirmation, manual SL-LMT uses the same literal JSON request envelope as
the working limit-order path, with `SL-LMT`, explicit trigger and explicit
limit prices. It does not wait for the browser to detect a trigger. HTTP 4xx
`Not_Ok` responses without order IDs display the broker rejection, with the
session key redacted; timeouts, HTTP 5xx or ambiguous acknowledgements still
require broker verification without automatic retry.

Manual submission is permitted even alongside ambiguous existing stops.
Broker acknowledgements do not
prove fills; verify partial/uncertain totals before retrying, and manage other
pending orders to avoid over-closing or reversing the position.
Action and new actionable navigation notices appear as a top-right toast,
one at a time for at most five seconds. Bell history is newest-first with
separators, dismissal, Clear and outside-click closing.
Static trading/stream notices are replaced by green/yellow/red broker icons.

## Exits

Close All/Selected and the parent position Exit button submit a fresh
market-like order, without cancelling/modifying pending orders. Flattrade uses
a marketable LMT because its API rejects MKT. Cancel pending orders manually:
they may fill later and reopen/reverse the position. The API checks current
position side and quantity; it does not require confirmed protection.

Owned group Exit Lot uses the existing confirmed SL-LMT. Unowned history/carry
groups submit fresh exits for their remaining quantity using parent identity,
without sending synthetic IDs to managed endpoints. Server-owned groups without
a broker stop can exit selected ledger lots through reserved marketable limits
after broker checks. For partial coordinated exits, the protective
quantity is reduced and confirmed before a separate limit order is used for
only the released quantity. Ambiguous submissions block retries until broker
state is reconciled. Acknowledgement is not confirmation of execution.

## Validation

From the repository root:

```sh
TRADING_ENABLED=false npm test --prefix steadfast-api
TRADING_ENABLED=false npm run test:unit --prefix steadfast-app -- --run
npm run typecheck --prefix steadfast-api
npm run typecheck --prefix steadfast-app
```

These commands exercise mocked/local logic only. No live broker request, order,
deployment, or fill certification is implied. See
[test status](TEST_STATUS.md) and [implementation status](IMPLEMENTATION_STATUS.md)
for the latest observed results and known limitations.
