

| Item | Status | What is implemented / remaining |
|---|---|---|
| **1. Broken lot SL/target trigger** | **Fixed** | Direction comes from the lot side. Each lot can have independent SL/target and exit. |
| **2. Unfilled exit follow-up** | **Pending** | Order/fill reconciliation exists, but automatic cancel-and-reprice is not implemented. |
| **3. Stuck server trigger** | **Fixed** | After the request completes, an unchanged rule still armed on the API becomes eligible for retry after five seconds. |
| **4. Monitor availability / stale prices** | **Partial** | Server monitoring supports symbols and lots without the browser. Server lot triggers require a fresh timestamp; symbol timestamps are checked when supplied. Browser-mode and feed-outage risks remain. |
| **5. Duplicate entry prevention** | **Pending** | No durable entry idempotency key or complete duplicate-submission protection. |
| **6. Manual exit conflicts** | **Partial** | Lot exits reserve their quantity and check for a parent exit in progress. Legacy manual exits and Close All still lack a unified exit coordinator. |
| **7. Cancel Orders protection** | **Pending** | Still selects all OPEN orders, without excluding protective exits. |
| **8. Marketable-limit pricing** | **Pending** | Still uses a 2% buffer and fixed 0.05 tick. |
| **9. Acceptance versus fill** | **Already distinguished** | Submission is not reported as a confirmed fill; reconciliation checks execution later. |
| **10. Two-leg execution risk** | **Pending** | Buy Both/Sell Both remain sequential, not atomic. |
| **11. Rule identity/lifecycle** | **Partial** | Per-lot records exist, but symbol rules and reconstructed lot identities still have lifecycle limitations. |
| **12. Shoonya parity** | **Pending** | These server-side improvements target Flattrade. |
| **Auto-refresh: 9 am–4 pm** | **Implemented** | Automatic account refresh runs **09:00–16:00 IST**. Manual refresh remains available. |

**Additional implemented features:** immediate API-to-WebSocket reload notifications, one Browser/Server switch for virtual protection, and per-kind parent priority outside lot-wise mode. Flattrade target trailing uses broker SL-LMT orders; only the server advances their targets. Individual lot switches and broker cancellations do not affect sibling orders. Protected manual exits are coordinated with those orders rather than placing an overlapping full-size exit.

These are code-level implementations, **not confirmation of live-broker execution reliability**.