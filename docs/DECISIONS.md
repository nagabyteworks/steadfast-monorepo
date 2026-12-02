# Trading decisions

These entries record decisions from the current conversation. They were recorded
on 2026-11-26; exact decision times and earlier decision dates are not captured.
They do not imply that the implementation is complete.

| Decision | Status | Reason / effect |
| --- | --- | --- |
| Virtual-only protection for every mode | SUPERSEDED (2026-12-01) | Broker SL-LMT now has a separate default-On symbol switch and always allocates one stop order per verified lot. Target trailing controls milestone advancement, not whether the broker holds an SL. |
| Independent per-lot broker SL-LMT (2026-12-01 evening) | SUPERSEDED (latest requirements) | Protection is now one stop per displayed entry-order group, not one stop per contract lot. Lot-wise controls grouping/expansion; the group row edits its stop and target. |
| One-lot maximum entry per order | SUPERSEDED | User clarified 1–10 whole lots per order, with additional orders permitted. It is not a position-size or daily-loss limit. |
| LTP, weighted average, last fill or last submitted order as initial reference | SUPERSEDED | User clarified that the first executed fill of the current open lifecycle is the SL/target reference; weighted average remains separate for P&L. |
| Unproven carry-forward continuity | ACTIVE | Matching quantities and a persisted opening fill do not prove a position stayed open while offline. Do not recover from them without complete authoritative history; flag unidentifiable positions when reconciliation is attempted. |
| API MKT exits | SUPERSEDED | User chose marketable LMT exits, with fresh bid/ask and bounded repricing, because the existing integration encounters API MKT rejection. |
| Virtual risk monitoring | SUPERSEDED (latest requirements) | Browser-side triggers and virtual SL/target exits are removed. Server target milestones only advance the broker SL-LMT; the broker stop owns exits. |
| Manual protection and new-entry defaults (2026-12-01) | SUPERSEDED (latest requirements) | Every managed entry always uses positive stop, target, and target-trailing distances. The user can edit those distances but cannot disable protection. |
| Runtime virtual protection synchronization (2026-12-01) | SUPERSEDED (latest requirements) | The server stores and advances virtual targets; no browser price trigger or trailing-stop-loss path is used. UI edits synchronize through the API and broker confirmation. |
| Compact protection cells (2026-12-01) | SUPERSEDED (latest requirements) | Parent symbol rows show no stop/target values. Group rows own the editable stop trigger and target; there is no target-trailing position column. |
| Independent symbol and lot levels (2026-12-01 follow-up) | SUPERSEDED (latest requirements) | Protection and exits are scoped to entry-order groups; parent-row levels do not create a second symbol-level trigger. |
| Lot-wise expansion and action messages (2026-12-01 follow-up) | ACTIVE | Lot-wise On expands, Off collapses; remove the separate Select-column arrow. Remove the empty-level dash, not the existing price-adjustment buttons. Show specific action/recovery messages below Close All/Cancel Orders for ten seconds, restarting on replacement. |
| Manual protection validation (2026-12-01 follow-up) | ACTIVE | A verified explicit addition can resolve only the missing-configuration marker, not contradictory broker evidence. Reject invalid point distances without suspending existing valid protection. Broker SL-LMT prices become editable only after confirmation. |
| Compact trading UI (2026-12-02) | ACTIVE | Remove the separate SL-LMT status column, put SL/T/TT entry distances together, keep the P&L summary to one desktop row without duplicate brokerage/net labels, and add an active-orders-only tab beside the combined trades view. These are display/filter changes and do not change managed exit behavior. |
| Repricing | ACTIVE | Three total attempts, two seconds between checks, one additional tick per attempt, maximum three ticks adverse from the initial bid/ask, with confirmed cancellation and remaining quantity before replacement. No LTP fallback. |
| Live configuration and verification | ACTIVE | Preserve existing live configuration; do not deploy, enable trading or place real orders during development/testing. Use mocked broker responses. The checked-in production unit's live-enabled setting is a documented deviation from the desired explicit-startup safeguard, not an instruction to change it. |
| Continuous documentation | ACTIVE | Maintain implementation, architecture, trading rules, decisions and test status with each applicable task. Preserve superseded decisions and report actual test evidence. |
| Mandatory server target trailing and grouped SL-LMT (latest requirements) | ACTIVE | Each managed entry-order group has a server-maintained virtual target and one broker SL-LMT. Target milestones advance that existing stop but do not exit. All managed exits convert/coordinate through the owned stop; Close All does not submit a second market exit. SL and target values belong to group rows, and cancellation must be confirmed before re-arming. |
