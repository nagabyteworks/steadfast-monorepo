1. remove the stoploss trailing. 
2. remove browser side virtual sl and traget trigger. keep only the server side sl and target trigger.
3. remove the target trailing column from the position table. by default all orders should be target trailing. all orders and lot wise should have virutal target in the system. the target for each lot or symbol should be maintained in the server and should be up to date with the UI, any changes made in the UI side or Server side should be in sync.
4. user should not able to disable the predefined stoploss or target and target trailing. but user can change the predefined sl and predefined target and predefined target trailing.
5. all exit should happend by sl-lmt only.
6. by default and for all, the target trailing should be enabled, here the target value should be virutal in the server but the sl should be sl-lmt order in the broker (where the trigger price is handled in the sl column).
7. the update in the sl column should immediately update the respective sl-lmt order.
8. the lot wise sl and target should be increased or decreased by 1rs value, not by tick 0,.05 value.
9. by default, all the symbol should be traded by lot-wise.
10. only show the currently trading lot in the table, the closed lots are not need to be shown. once the lot is closed, hide the entry after 1 min.
11. in ui, in the position table lot-wise column, for the symbol (parent) row, user should be able to group the lot. the default lot size should be taken from the current "lot / quantity" input value. if 3 lots is mentioned in the input, then when user place the order, by default that symbol should be grouped by 3 lots, show the grouped 3 lots per row.
12. all stoploss (stoploss trigger price from the sl-lmt) and target value should be handled from the lot rows, not from the parent row (symbol row). no need to show the sl and target value for symbol row. 
13. all orders should foolow the target trailing (Target trailing is different from a fixed target: reaching a milestone advances the SL to the previous target and moves the next target farther out; the milestone itself does not exit. When broker SL-LMT protection is enabled, those milestones can advance the existing broker stops. With virtual-only protection, the server advances the saved levels and the virtual SL can trigger the exit.)
14. all exit should happen via the sl-lmt orders only. when close all button is clicked, modify all the sl-lmt order to execute as market close order.
15. when sl order is canceled from server side or ui side or from broker side, it should reflect in the UI and user should be able to place new sl-lmt order for that lots.