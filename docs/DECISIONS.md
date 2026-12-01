# Trading decisions

These entries record decisions from the current conversation. They were recorded
on 2026-11-26; exact decision times and earlier decision dates are not captured.
They do not imply that the implementation is complete.

| Decision | Status | Reason / effect |
| --- | --- | --- |
| Virtual-only protection for every mode | SUPERSEDED for target trailing (2026-12-01) | Fixed SL/target and independent trailing SL remain virtual. Target trailing now uses one Flattrade DAY SL-LMT per symbol, or per enabled lot. The broker executes the stop; the server, not the browser, advances milestones. |
| One-lot maximum entry per order | SUPERSEDED | User clarified 1–10 whole lots per order, with additional orders permitted. It is not a position-size or daily-loss limit. |
| LTP, weighted average, last fill or last submitted order as initial reference | SUPERSEDED | User clarified that the first executed fill of the current open lifecycle is the SL/target reference; weighted average remains separate for P&L. |
| Unproven carry-forward continuity | ACTIVE | Matching quantities and a persisted opening fill do not prove a position stayed open while offline. Do not recover from them without complete authoritative history; flag unidentifiable positions when reconciliation is attempted. |
| API MKT exits | SUPERSEDED | User chose marketable LMT exits, with fresh bid/ask and bounded repricing, because the existing integration encounters API MKT rejection. |
| Virtual risk monitoring | ACTIVE for non-broker-owned quantities | Never send a virtual exit alongside a protective order. Keep ownership on uncertain acknowledgements; restore virtual levels only after broker terminal evidence. An individually disabled lot does not disable siblings. |
| Manual protection and new-entry defaults (2026-12-01) | ACTIVE | Manual add controls work independently of predefined new-entry toggles. Enabling Target Trailing (new entries) forces and locks Server monitoring, including restored preferences. |
| Runtime virtual protection synchronization (2026-12-01) | ACTIVE | WebSocket ticks own server-side crossing evaluation; the API persists edits and executes exits. Runtime trailing-SL progress is pushed to the browser and flushed before an exit request. Preserve broker-stop ownership and reconciliation safety. |
| Compact protection cells (2026-12-01) | ACTIVE | Show protection values and concise trailing controls, not Recorded/Per lot/repeated trailing labels. Keep broker confirmation details in tooltips and omit historical protection on flat rows. |
| Independent symbol and lot levels (2026-12-01 follow-up) | ACTIVE in Lot-wise mode | Keep separate symbol SL/target editors. Both scopes remain active: symbol priority on simultaneous crossings, earlier lot levels exit their own lot, and symbol crossings exit remaining lots. Convert existing broker stops for covered quantities instead of duplicating exits. Inherited entry-trailing templates are not separate symbol levels. |
| Lot-wise expansion and action messages (2026-12-01 follow-up) | ACTIVE | Lot-wise On expands, Off collapses; remove the separate Select-column arrow. Remove the empty-level dash, not the existing price-adjustment buttons. Show specific action/recovery messages below Close All/Cancel Orders for ten seconds, restarting on replacement. |
| Manual protection validation (2026-12-01 follow-up) | ACTIVE | A verified explicit addition can resolve only the missing-configuration marker, not contradictory broker evidence. Reject invalid point distances without suspending existing valid protection. Broker SL-LMT prices become editable only after confirmation. |
| Repricing | ACTIVE | Three total attempts, two seconds between checks, one additional tick per attempt, maximum three ticks adverse from the initial bid/ask, with confirmed cancellation and remaining quantity before replacement. No LTP fallback. |
| Live configuration and verification | ACTIVE | Preserve existing live configuration; do not deploy, enable trading or place real orders during development/testing. Use mocked broker responses. The checked-in production unit's live-enabled setting is a documented deviation from the desired explicit-startup safeguard, not an instruction to change it. |
| Continuous documentation | ACTIVE | Maintain implementation, architecture, trading rules, decisions and test status with each applicable task. Preserve superseded decisions and report actual test evidence. |
