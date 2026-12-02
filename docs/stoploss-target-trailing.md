# Server-managed stop-loss and target trailing

This describes the server-managed Flattrade protection flow. It is not a live
broker certification. Tests use mocked broker responses; do not infer a fill
from an accepted request.

## Protection model

- Every managed entry carries positive predefined stop, target, and target
  trailing distances. The user can change these values, but cannot disable any
  of the three protections.
- The server uses the verified entry fill to calculate levels. The target is a
  virtual server-side milestone; the stop is a broker SL-LMT. No browser-side
  price trigger or independent trailing stop-loss is used.
- Reaching a target milestone does not exit the position. The server advances
  the existing SL-LMT trigger to the previous target and moves the next virtual
  target farther out by the configured trailing step. For a long, the broker
  sell limit is ₹1 below its trigger; for a short, the buy limit is ₹1 above.
- The broker stop remains at its last confirmed price if the server or feed is
  unavailable. A triggered SL-LMT can remain unfilled, so broker order state
  and fills must be checked.

## Entry-order groups and positions

Contract lots filled from the same entry order are one displayed and protected
group. The selected lot quantity is the default group size; orders split to
respect the broker freeze limit form separate groups. Each active group has
one owned SL-LMT sized to its remaining quantity. The table's parent symbol
row shows group counts and aggregate position data, not editable SL or target
prices. Group rows own the stop trigger, virtual target, and exit control.

Lot-wise grouping is enabled by default. Expanding/collapsing the position does
not place, cancel, or combine broker orders. Closed groups remain visible for
up to one minute, then disappear. Stop and target adjustment controls move
prices by ₹1, not by the instrument's tick size.

## Editing and cancellation

Editing a group's SL trigger requests a modification of its existing SL-LMT.
The UI shows the requested price only after broker confirmation. Editing the
target updates the server's virtual target state; the next milestone uses that
saved value. Changes from either the server or UI are reconciled into the same
group snapshot.

If a stop is cancelled through the server, UI, or broker, reconciliation
updates the displayed state. A group can be re-armed only after cancellation is
confirmed; an uncertain or missing broker order retains ownership and blocks
duplicate placement. Editing the group's protection then requests a new
confirmed SL-LMT.

## Exits

Close All/Selected and the parent position Exit button submit a fresh
market-like order, without cancelling/modifying pending orders. Flattrade uses
a marketable LMT because its API rejects MKT. Cancel pending orders manually:
they may fill later and reopen/reverse the position. The API checks current
position side and quantity; it does not require confirmed protection.

Individual group Exit Lot uses the existing confirmed SL-LMT. The API modifies
it to a marketable limit for the exit. For partial coordinated exits, the protective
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
