# Agreed trading rules

These are requirements, not claims of live-broker certification. See
[implementation status](IMPLEMENTATION_STATUS.md) and
[test status](TEST_STATUS.md) for what has actually been verified.

## Runtime and entry

- Production execution is live through Flattrade only. Do not simulate
  production orders or fall back to simulation.
- Preserve the explicit live-trading gate, session/authentication checks,
  validation and existing safety restrictions. Do not start trading merely
  because the application starts; do not introduce a daily-loss limit.
- Entry orders are 1–10 whole contract lots each. Additional orders may add
  lots; this is not a limit on total position size.
- Automated tests and development verification must use mocked broker
  responses. Do not place real orders.

## Mandatory protection

- Every managed entry is protected by a server-side target-trailing rule and a
  broker SL-LMT. Predefined stop, target, and target-trailing distances are
  always enabled; users may edit the values but may not disable them.
- The target is virtual and stored/advanced by the server. It is not a broker
  target order and reaching it does not exit the position. The server advances
  the existing SL-LMT trigger to the previous target and moves the next target
  out by the configured step. The broker SL-LMT is the only exit trigger.
- Do not use browser-side virtual SL/target triggers or independent stop-loss
  trailing. WebSocket price processing is server-side and advances target
  milestones; it does not submit a virtual exit.
- Initial protection levels use the verified opening fill. Additional fills
  must not change an already-open group's reference level.
- Lots from the same entry order form one displayed/protected group. The
  selected entry quantity determines the default group size; separate
  freeze-split entry orders remain separate groups.
- Each active group has one owned SL-LMT for its remaining quantity. The table
  parent row reports aggregate status only; SL and target values are edited on
  group rows. A group trigger edit updates its existing SL-LMT, and a target
  edit updates the corresponding server state.
- The sell SL-LMT limit is ₹1 below its trigger; the buy limit is ₹1 above.
  UI price adjustments change the value by ₹1, not by an instrument tick.
- Lot-wise grouping is enabled by default. Expansion/collapse only changes the
  view; it must not change protection or broker orders. Hide closed groups
  after one minute.
- Broker cancellation is reflected in the UI after reconciliation. Do not
  release ownership or place a replacement until cancellation is confirmed.
  A confirmed cancellation permits that group to be re-armed without
  affecting siblings.

## Exits and recovery

- Normally, individual exits, partial group exits, symbol exits, and Close All
  coordinate through the owned SL-LMT; never submit a duplicate market exit.
  Close All converts each confirmed stop to a marketable limit. For a partial
  group exit, first reduce and confirm the protective quantity, then submit a
  limit only for the released quantity.
- Broker acknowledgement is not proof of a fill. Reconcile pending,
  partially-filled, filled, cancelled, rejected, and uncertain orders against
  broker evidence. Never blindly retry an ambiguous submission.
- If protection or broker state cannot be confirmed, surface an actionable
  status and block a duplicate exit or stop placement. Do not report the
  position closed until fills are reconciled.
- A manual emergency group exit can place a separate LMT after a definite,
  unfilled protection-placement rejection recorded for the same lifecycle and
  group. It is blocked by other owned stops, outstanding or unknown orders,
  unattributed exits, unverified lots or unusable broker depth and price bands.
  The order owns the symbol until reconciled and is not automatically retried.
  An order missing from a snapshot does not prove an uncertain submission
  cannot arrive later; do not bypass that block.
- The emergency path currently sends only one order, without the required
  three-attempt cancellation/replacement policy. External broker activity can
  race its snapshots, and the quote response timestamp does not certify depth
  freshness.
- The position table may omit a separate SL-LMT status column, but this does
  not change the owned broker stop or managed exit path. Trades shows executed
  trades and order records; Pending Orders shows only active, nonterminal
  broker orders, including open, partially filled, and trigger-pending orders.
- A broker SL-LMT can trigger without filling. Server/feed outage stops target
  advancement; the last accepted broker stop remains subject to broker DAY
  order semantics. Users must verify unresolved orders with Flattrade.
