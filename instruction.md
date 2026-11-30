

## High severity

1. **The lot-level SL/target exit looks broken at runtime.**
   - `flattrade.ts` line 18 only has `declare const sign: number;`. That satisfies the compiler but defines no value.
   - `executeLotExit` uses `sign` on lines 264–281 when it checks whether a trigger crossed the lot's level. This should throw a `ReferenceError`, so lot-level SL/target triggers cannot work.
   - `sign` should come from `lot.side` (long = 1, short = -1).
   - Your status doc already notes this as a known problem.
2. **Exits are a single limit order with no follow-up.**
   - Every exit, whether from SL/target or the Exit button, is one limit order priced 2% through the LTP. Nothing watches it afterwards.
   - A fast move, a price band or a freeze limit can leave it unfilled or only partly filled. The position then stays open with no further attempt.
   - The status doc lists the cancel/replace policy as not started.
3. **A trigger can get stuck in the server monitor.**
   - In `risk_monitor.py`, a rule is marked "triggered" once and never evaluated again.
   - `sync()` keeps that local state as long as the revision number is unchanged.
   - `_send_risk_trigger` only clears the flag if the API call itself failed. If the API answers but doesn't place the exit (a 409 on a stale revision, a reconciliation hold), the rule may stay armed on the server while the monitor ignores it. Treat this as a likely edge case rather than confirmed.
4. **Virtual SL/target only works while the monitor is healthy.**
   - With "This tab (UI)" selected, nothing protects you if the tab is closed, the laptop sleeps or the feed stalls.
   - The UI path ignores quotes older than 30 seconds.
   - The API doesn't check how old the trigger price is. It only checks that the price crossed the level, and it accepts whatever price the client sends.

## Medium severity

5. **Frontend orders aren't idempotent.**
   - `placeOrder` sends no client order ID and has no lock against a double click.
   - After a timeout the code says "Do not retry yet", but nothing stops a retry.
   - Large orders are split into slices, one request each. A failure part-way leaves some lots placed and others not.
6. **Manual exits and Close All are not checked against the server's view.**
   - `closePosition`, `closeAllPositions` and `closeSelectedPositions` send exits straight from the browser's position book, which may be stale.
   - They don't check for an exit already pending from the SL/target flow, so a manual exit can sit on top of an automatic one and flip the position the other way.
   - Any failure shows the same generic "Failed to place order for SL/Target".
7. **"Cancel Orders" cancels everything OPEN.** That includes the protective exit orders the system placed itself, which can strip a position of its exit while the rule still looks armed.
8. **Market orders are faked as limit orders.**
   - Flattrade rejects MKT orders, so they go as LMT with a 2% buffer and a fixed 0.05 tick.
   - The tick size isn't read from the instrument, so prices can be off-tick and get rejected.
   - The 2% is wide on cheap options and gives bad fills.
   - The price comes from the last tick the frontend received, which can be stale.
9. **A "successful" response only means the order was accepted.** The toast says "submitted", and fills are only confirmed later by the 3-second reconciliation.

## Lower severity

10. **Buy Both / Sell Both run the legs one after the other.** If the CE leg fills and the PE leg fails, you're left with one side open.
11. **SL/target is keyed by symbol, not by lot or lifecycle.** Re-entering the same strike, or an exit that fails and is retried, can inherit stale rules.
12. **Some of this is inconsistent between Shoonya and Flattrade.** The server-managed protections and reconciliation only cover Flattrade. Shoonya in the app still uses the older browser-side flow.

If you want to start somewhere, I'd start with #1, which is a quick fix. Next would be #3 and #7, which are small. After that, #2 and #4, which are bigger design work. Want me to start on #1, #3 and #7?


---
the auto refresh should work only between the 9 am to 4 pm. rest of the time it is not needed.