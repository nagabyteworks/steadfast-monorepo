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

## Virtual protection and opt-in broker stops

- Every managed entry initializes virtual SL and target trailing, but does not
  automatically place a broker SL-LMT. Predefined stop, target, and trailing
  distances remain required and editable.
- The managed entry target is a server-side trailing milestone, not a broker
  target order; reaching this milestone does not exit the position. The server advances
  the existing SL-LMT trigger to the previous target and moves the next target
  out by the configured step. The broker SL-LMT owns managed-stop exits.
- Do not use browser-side price triggers or independent stop-loss trailing.
  A separately configured virtual SL is monitored server-side and may submit
  an exit only when broker stops and other exits are absent or confirmed
  terminal; an uncertain stop or exit blocks it. Deleting the virtual SL does
  not alter a broker stop. A feed outage or unfilled limit can leave risk open.
- New managed entry groups initialize a virtual SL and target with T enabled
  from the first reconciled fill and submitted points; later fills preserve
  the group's levels and edits. The virtual SL is suspended while a broker
  stop is active or uncertain. Previously existing groups are not backfilled.
- With group T disabled, the separate virtual target submits a group exit.
  Use the confirmed owned stop when it can be coordinated; otherwise submit
  fresh limits and leave unidentified/shared broker stops for the user to
  handle manually. Pending stops can reopen or reverse a position.
- Group target T instead advances the virtual SL to the last crossed target
  and the target by the configured trailing step without exiting; it catches
  up across gaps and reverses direction for shorts. It updates a confirmed
  owned group SL-LMT without weakening it, waits for broker confirmation, and
  leaves manual SL-LMT orders to the user. T toggles trailing off/on; turning
  it off keeps the fixed exit target, which may trigger on a subsequent qualifying
  tick. The target trash icon removes that group's target and trailing together,
  without changing SL protection or other legs. New entry fills enable T by default.
- Unset virtual SL and exit targets are inactive LTP-based suggestions, not
  protection. For longs use LTP minus SL points, with a ₹0.05 SL floor, and
  LTP plus target points; reverse directions for shorts. A click adjusts and
  activates the suggested level.
- Initial protection levels use the verified opening fill. Additional fills
  must not change an already-open group's reference level.
- Lots from the same entry order form one displayed/protected group. The
  selected entry quantity determines the default group size; separate
  freeze-split entry orders remain separate groups.
- A group can opt into one owned SL-LMT for its remaining quantity. The table
  parent row reports aggregate status only; SL and target values are edited on
  group rows. Only group rows have SL-LMT +. Clicking + submits immediately
  using the displayed SL as trigger, without a dialog or confirmation.
  The SELL limit is trigger minus one rupee; BUY uses trigger plus one rupee.
  Invalid resulting prices are rejected, not clamped.
  Beside a confirmed trigger, update copies the current SL into the existing
  order and delete cancels it. Pending/uncertain actions cannot be duplicated;
  cancellation must be confirmed before re-arming, and a cancelled group stays
  unprotected (reconciliation never re-arms it) until + is clicked again. Existing virtual-SL edit
  synchronization and group T advancement remain unchanged.
- Group stop requests use Flattrade's literal JSON envelope, with symbol encoding
  applied once at the HTTP boundary. This transport correction does not change
  trigger/limit terms, ownership tags, confirmation requirements, or retry policy.
- Automatically managed sell SL-LMT limits are ₹1 below their triggers; buy
  limits are ₹1 above. A manual stop-dialog update may use a different valid,
  tick-aligned limit. It is persisted/confirmed with the owned stop; the next
  trigger-only edit or target milestone restores the normal ₹1 offset.
  UI price adjustments change the value by ₹1, not by an instrument tick.
- The Buy CE/PE dropdown's stop-loss action protects a BUY with a SELL
  SL-LMT: trigger = max(option LTP minus predefined SL points, ₹1), limit =
  max(trigger minus ₹1, ₹0.05). Sell CE/PE protects a SELL with a BUY SL-LMT
  using plus SL points and the same default limit calculation; an explicitly
  edited BUY limit may also be above the trigger. Broker validation still applies.
  The first available matching quote can fill an untouched trigger; subsequent
  ticks update the live LTP without overwriting prices. The limit follows trigger
  edits until manually edited. Unavailable quotes do not prevent explicit prices.
- Manual SL-LMT placement requires no verified entry group or target history.
  Dropdown lots start at the main Lot / Quantity value. Group plus
  actions use the actual symbol, exchange, product, lot size, side and remaining
  quantity, independently of the main selection.
- Virtual SL and independent exit targets are persisted in the API and
  monitored by the WebSocket service when eligible. UI clients refresh saved
  levels on WebSocket change notifications and reconnect; a saved target is
  not proof that the broker stream or exit execution is currently available.
- Used displays broker-reported margin when available; otherwise its labelled
  estimate is open long-option premium and excludes short-position margin.
  Available is an estimate of displayed Funds plus net P&L, not a confirmed
  broker or settlement balance.
- Manual Flattrade SL-LMT always submits a fresh standalone order, without
  checking existing orders, owned-stop uncertainty or contract CSV availability.
  The broker handles existing-order and contract concerns. Captured lot size
  permits ten-lot chunking and is stripped from the broker payload; without a
  hint, the entire quantity is submitted. Positive ordered prices, basic
  payload identity, session/account and trading gates remain.
- Manual SL-LMT submits immediately on user confirmation using the same
  request envelope as ordinary limit orders, retaining stop trigger and limit
  prices. Explicit HTTP 4xx broker rejections without order IDs are shown as
  rejections, not uncertainty. Timeouts/HTTP 5xx/missing acknowledgements stay
  uncertain; neither case authorizes automatic resubmission.
- This manual path does not modify existing owned stops or their target
  lifecycle, even when they are unconfirmed. Standalone stops are not
  automatically enrolled in server target trailing and do not relax entry
  protection requirements. Check remaining orders to avoid over-closing or
  reversing a position; do not retry uncertain or partially submitted totals.
  Changing the dropdown broker/instrument/product requires reopening.
- Lot-wise grouping is enabled by default. Expansion/collapse only changes the
  view; it must not change protection or broker orders. Trade fills are
  processed chronologically with FIFO closes, separate re-entries and reversal
  remainders. Closed historical groups remain visible and faded; closed
  ledger-only groups expire after one minute. Missing/inconsistent history uses
  a coherent ledger or an explicit parent/carry-forward quantity/price row.
  Display history never invents server ownership or protective-order IDs.
- Broker cancellation is reflected in the UI after reconciliation. Do not
  release ownership or place a replacement until cancellation is confirmed.
  A confirmed cancellation permits that group to be re-armed without
  affecting siblings.

## Exits and recovery

- Close All, Close Selected and the parent position Exit button submit fresh
  opposite-side market-like orders, without cancelling/modifying pending
  protection. Flattrade uses a 2%-buffered marketable LMT because API MKT is
  rejected; Shoonya retains MKT. Cancel remaining orders manually: they can
  fill after the exit and reopen/reverse a position. A marketable LMT can
  remain unfilled and does not guarantee execution.
- Managed fresh exits verify current broker position side and remaining
  quantity. They need no confirmed stop or reconstructable opening history.
  They do not reserve protective ownership; external fills and concurrent
  requests from other clients can race the snapshot. Do not retry uncertain
  requests without checking broker orders.
- Owned group Exit Lot controls retain the coordinated SL-LMT path.
  Unowned display/carry groups instead submit fresh opposite-side exits for
  their remaining quantity and actual position identity; synthetic lot IDs
  must never be sent to managed protection/exit endpoints.
  For a partial coordinated group exit, first reduce and confirm the protective
  quantity, then submit a limit only for the released quantity.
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
- The SL-LMT column between Side and SL is a manual-order action column, not
  confirmation of protection. It has a plus action for open positions/groups,
  including positions without verified groups. Trades shows executed
  trades and order records; Pending Orders shows only active, nonterminal
  broker orders, including open, partially filled, and trigger-pending orders.
- A broker SL-LMT can trigger without filling. Server/feed outage stops target
  advancement; the last accepted broker stop remains subject to broker DAY
  order semantics. Users must verify unresolved orders with Flattrade.

## Market data and display

- All action notifications and new actionable notices appear one at a time
  as a top-right toast for at most five seconds. The bell retains newest-first
  history until dismissal/Clear, independently of transient expiry, and closes
  on outside clicks.
  Identical messages are deduplicated; unchanged polling neither restarts
  timers nor re-adds dismissed notices.
- Suppress static server-managed trading boilerplate and textual stream status.
  Trade/broker icon colors convey ready (green), connecting/unknown/stale
  (yellow), and disconnected/failed (red) states.
- Join SL/T/TT without internal gaps or `pt` suffixes, use 16px outer control
  spacing/padding and top/bottom gaps, and remove the today's-expiry label.
  Total Buy/Sell values belong in the upper summary; Gross P&L and Total
  Charges belong below. One-click keys are configured in Settings.
- ATM selection uses actual expiry contracts, independently clamps CE/PE
  offsets and clears selections belonging to another underlying. A pending
  ATM selection is completed when spot arrives; valid manual selections are
  preserved and refreshed contract metadata replaces stale metadata.
- The Flattrade relay replays exchange/token-keyed quotes to late subscribers.
  A missing cache can be initialized from broker REST quotes, with `quoteAt: 0`.
  These prices are display/default values, not proof of live freshness. Cached
  live snapshots keep their original timestamps.
