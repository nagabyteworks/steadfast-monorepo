# Agreed trading rules

These are requirements, **not claims that the current implementation meets
them**. For deviations and blockers see [implementation status](IMPLEMENTATION_STATUS.md).

## Runtime and entry

- Production execution is live through Flattrade only. No paper or simulated
  production execution, fake broker acknowledgements or fallback to simulation.
- Preserve the explicit live-trading gate, session/authentication checks,
  validation and existing safety restrictions. Do not start trading merely
  because the application starts; do not introduce a daily-loss limit.
- Entry orders must be 1–10 whole contract lots per order. Additional orders
  may add lots; this is not a limit on total position size.
- Do not place real broker orders during automated tests or development
  verification. Tests use mocked broker responses.

## Virtual protection and first fill

- **SL-LMT** is a separate, default-On switch per symbol, independent of Target
  trailing and Lot-wise expansion. Each verified open lot gets its own broker
  DAY SL-LMT: five whole lots require five distinct orders, never one aggregate
  symbol order. Target trailing only controls advancement of these stops.
  With SL-LMT Off, virtual SL/target monitoring remains available. A long uses a sell
  limit ₹1 below its trigger; a short uses a buy limit ₹1 above. Triggering a
  limit order does not guarantee a fill.
- Turning Target trailing Off must not cancel broker SL-LMT orders. The SL-LMT
  switch cancels the symbol's lot orders, with ownership retained until broker
  confirmation. A cancellation at Flattrade returns only that remaining lot to
  virtual monitoring; sibling orders remain unchanged. Do not silently retry a
  rejected or ambiguous protection batch.
- With SL-LMT enabled, the SL cell is the broker trigger editor. Editing the
  symbol cell updates every lot's existing order; an individual lot edit updates
  only that lot. Limits remain one rupee beyond each trigger in the exit direction.
  Mixed triggers are explicitly shown as Mixed. Broker confirmations, not saved
  rule flags, determine whether editable protected prices can be displayed.
- The reference for the initial SL/target is the **first executed fill of the
  current open-position lifecycle**, not LTP, broker average, an order price or
  a later added fill. Keep weighted average separately for P&L.
- Additional entries must preserve the first-fill reference and existing
  levels. A fully closed position ends its lifecycle; reopening the same
  symbol starts a new one. Recover using broker history and durable state;
  if the reference cannot be established, flag it for reconciliation/manual
  confirmation rather than guessing.
- Current behavior: startup suspends existing armed rules and reconciliation is
  checked before automatic exit submission. Multi-day continuity and safe
  recovery of carried positions are not implemented. A flagged symbol remains
  blocked until manual reconciliation, but the resolution workflow is not yet
  implemented; existing positions may be left without virtual protection.
- Rules and controls must be independent per position. SL, target and target
  trailing points are editable; confirmed state must be shown accurately.
- With Lot-wise on, symbol SL/target levels are separate from lot levels.
  Symbol protection has priority on simultaneous crossings, but an earlier
  lot crossing exits that lot; a later symbol crossing exits remaining lots.
  Do not disable lot levels merely because a symbol level exists. For a lot
  with an active broker stop, a symbol crossing must coordinate an exit through
  that order instead of placing a duplicate exit.
- Lot-wise controls expansion and collapse; Select contains only selection.
  Keep Lot-wise and Target trailing columns compact; place SL-LMT between Side
  and SL. A default-On preference without confirmed orders must show a warning,
  not imply broker protection.
  An empty open-position protection cell shows its add control without a
  placeholder dash. Keep the existing price-adjustment buttons on set levels.
- Show actionable errors below Close All/Cancel Orders for ten seconds or
  until replaced by a newer message. A requested or acknowledged broker order
  is not confirmed protection: show Pending/Check broker until verified.
- Predefined SL/target toggles govern new entries only. Explicit add controls
  must arm the chosen symbol or lot independently of those toggles, subject to
  reconciliation, valid distances and broker-protection ownership checks.
  Target Trailing (new entries) selects Server monitoring and locks that switch.
- Server-selected virtual SL/target levels are evaluated on WebSocket price
  ticks, including without a browser. Crossings request execution through the
  API immediately; persistence and broker validation remain API responsibilities.

## Trailing and triggers

- With target trailing enabled, an SL is enabled and independent SL trailing is
  disabled. Crossing a target moves the SL to the previous target and advances
  the target by the latest configured trail points; the milestone itself does
  not exit. Process all crossed milestones. For shorts use the opposite
  direction. Prices must remain positive and align with the instrument tick.
- With target trailing disabled, crossing the fixed target initiates an exit;
  a crossed SL also initiates an exit. Do not move an automatic SL backwards.
  Handle duplicate, stale and out-of-order prices and concurrent edits safely.

## Exits and recovery

- Centralize manual, automatic and 25%, 50%, 75% and 100% exits, with
  per-position serialization, whole-lot validation, confirmed remaining
  quantity and protection of any remainder.
- Use aggressive marketable **LMT** exits, not API MKT exits. Use fresh best
  bid for sells and best ask for buys, actual instrument tick size and exchange
  price bands. Never use LTP as a fallback for missing or stale depth.
- At most three total attempts: initial order plus two replacements, with two
  seconds between reconciliation/repricing. Initial aggression is one tick
  beyond the applicable best quote, increasing by one tick per attempt, and
  never beyond three ticks adverse from the **initial** bid/ask reference.
- Confirm prior order status and cancellation, and reconcile actual filled and
  remaining quantities, before sending a replacement; never overlap exits.
  If depth is missing or stale, retain any active order, track its status,
  retry fresh depth and alert. After three unsuccessful attempts, stop automatic
  repricing, alert and retain the position as open until reconciled.
- Reconcile pending, partial, filled, cancelled, rejected and uncertain orders
  against Flattrade, including after disconnect/restart. Never treat a broker
  acknowledgement as a confirmed execution or blindly retry a timeout.
