1. when i try to place the sl-lmt order, it shows "A positive SL, virtual target, and target-trailing step are required" but these are not required, these are just optional to place the stoploss order of sl-lmt.
2. as you can see in the image, the sl column shows only the "check broker" message, it should never show this message. it should show  only the sl value, nothing else.
3. in the target column, it shows the green input but it should show the number.
4. in both the sl and target column, implement the style like [ (-) number (+) ] for sl, target column. edit is not needed, but show the delete icon to remove the virutal sl. refer the image. when user clicks the - or + then the value shuould be increase or decreased by 1 point.
5. rename the "lot groups" column name to "Lot". in the symbol column, dont show the id under the lot name (under the "group n - n lot(s)" some number is shown, which is not needed for user).
6. in the broker drop down, reduce the width of the drop down to make it fit. and show whether it is connected or not in green, red color with label like "conneted" and "not connected".
7. when user click the notification (bell icon), and clicks outside, then it should hide the notification dialog.
8. the "total capital" should calculate the percentage based on the net P&L.
9. in the exit column, for the symbol row, show the total number of lots trading in the symbol, not the count of lot group. in the lot group row, if there is more than 1 lot then show it like the parent but if there is only one lot then show only the "exit". dont show the "exit x" (exit with close icon), just show the "exit" label
10. show the table tab "positions", trades and pending orders like tab UI. highlight the active tab.
11. give some gap above  option strike row, there should be some space below the input box of the master symbol and their row of inputs box.
12. dont show the broker message above the total captial row. show the broker message as a toaster in the top right corner for 5 seconds at most.
13. in the top row where, the broker drop down, funds, and used label is shown, show the "available" fund next to the used label. it should be like the fund that will be available for tomorrow (it should include the net p&L amount also).
14. "used" fund is not working correctly. as in the image, i brought 260 quantity (4 lots) of option but in "used" it shows 0.
