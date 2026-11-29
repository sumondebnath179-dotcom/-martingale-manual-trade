Martingale Manually Trade EA v3.00

Manual Basket Manager for MetaTrader 5 (MT5)

A manual trading assistant Expert Advisor designed to manage BUY and SELL baskets, control trading risk, monitor account conditions, and provide basket-level trade management tools.

The EA is designed for traders who prefer to open trades manually using an on-chart control panel while allowing the EA to manage basket protection and monitoring.

Important: This EA is a manual basket management tool. It does not automatically generate trading signals or guarantee profits.

1. Main Features

* Manual BUY and SELL trading from an on-chart dashboard.
* Single-direction basket management.
* Opposite-direction trade blocking.
* Basket Take Profit (TP).
* Basket Stop Loss (SL).
* Basket Trailing Take Profit.
* Basket Break-Even management.
* Daily loss protection.
* Maximum basket trade limit.
* Spread protection.
* Lot size validation.
* Margin protection.
* Emergency Stop.
* Persistent Emergency Lock.
* Account-wide Close All.
* Close Most Profitable Position.
* Persistent Trailing State.
* Magic Number and Symbol-based trade identification.
* Real-time trading dashboard.
* Automatic daily statistics calculation.

2. Trading Settings

Parameter	Default Value
Lot Size	0.01
Basket Take Profit	$20
Basket Stop Loss	$50
Trailing Take Profit	Enabled
Trailing Distance	$5
Maximum Daily Loss	$100
Maximum Daily Loss Count	2
Maximum Open Trades	20
Maximum Spread	200 points
Click Cooldown	1000 ms
Slippage Deviation	30 points
Magic Number	22001

The default trading parameters can be adjusted through the EA input settings.

3. Single-Direction Basket Management

The EA allows only one trading direction at a time for its managed basket.

BUY Basket:

* BUY positions are allowed.
* New SELL positions are blocked.
* SELL button clicks are rejected while a BUY basket exists.

SELL Basket:

* SELL positions are allowed.
* New BUY positions are blocked.
* BUY button clicks are rejected while a SELL basket exists.

When all managed positions are closed, the trader can start a new BUY or SELL basket.

If mixed BUY and SELL positions are detected, new entries are blocked as a safety measure.

4. Basket Take Profit

The EA monitors the combined floating profit of all managed positions.

Default Basket TP: $20

When trailing is disabled, the EA starts closing the managed basket after the profit reaches the configured target.

When trailing is enabled, reaching the target activates the trailing mechanism instead.

5. Basket Stop Loss

The EA monitors the combined floating profit and loss of the managed basket.

Default Basket SL: -$50

When the basket reaches the configured loss threshold:

* The daily loss counter increases.
* Basket closure begins.
* The EA attempts to close all managed positions and delete managed pending orders.

The server-side protective Stop Loss is calculated using tick-value and volume information. Actual execution loss may differ due to spread, slippage, commissions, swap, market gaps, and broker execution conditions.

6. Trailing Take Profit

The basket trailing mechanism activates when the combined basket profit reaches the configured TP level.

Example:

* Basket TP: $20
* Trailing Distance: $5
* Trailing Peak: $30
* Trailing Stop Level: $25

If basket profit falls to or below $25, the EA starts closing the basket.

The trailing activation state and peak are stored using MetaTrader 5 Global Variables to support recovery after an EA or terminal restart.

7. Basket Break Even

The BE BASKET button attempts to calculate one common break-even Stop Loss price for all managed positions.

Features:

* Calculates a volume-weighted basket break-even level using OrderCalcProfit().
* Includes current position swap.
* Includes historical commissions and fees associated with managed position identifiers.
* Attempts to apply the common Stop Loss to all eligible basket positions.
* Preserves existing Take Profit levels.
* Checks broker Stop Level and Freeze Level restrictions.

The EA rejects the operation when the target cannot be placed safely.

Future closing commission, slippage, and execution differences cannot be guaranteed in advance. Therefore, break-even is an estimate rather than a guaranteed zero-loss exit.

8. Daily Risk Management

The EA tracks daily realized profit and loss using the broker’s server-day history.

The calculation includes:

* Deal Profit
* Deal Swap
* Deal Commission
* Deal Fees

Default limits:

* Maximum Daily Loss: $100
* Maximum Daily Basket SL Count: 2

When either daily limit is reached, new entries are blocked and the EA attempts to close its managed basket.

Daily statistics are recalculated from available deal history after relevant trade transactions and after initialization.

9. Margin Protection

Before opening a new position, the EA uses OrderCalcMargin() to estimate the additional margin requirement.

It checks:

* Projected Free Margin.
* Projected Margin Level.
* Configured minimum margin requirements.

If the projected account conditions fail the configured protection limits, the new trade is rejected.

Default settings:

* Margin Protection: Enabled
* Minimum Free Margin: 0
* Minimum Margin Level: 200%

These checks estimate margin requirements; actual broker margin requirements can change.

10. Dashboard Controls

The on-chart dashboard provides the following buttons:

Button	Function
BUY	Opens a managed BUY position
SELL	Opens a managed SELL position
CLOSE BEST	Closes the most profitable managed position
BE BASKET	Attempts to apply basket break-even protection
CLOSE ALL ACCOUNT	Attempts to close all account positions and delete all pending orders
EMERGENCY STOP	Activates the managed basket emergency lock and starts closure
RESET / UNLOCK	Resets the managed emergency lock when managed exposure is cleared

Account-Wide Close All

The CLOSE ALL ACCOUNT button is different from the normal basket close function.

It attempts to:

* Close every open position across all symbols.
* Delete every pending order across all symbols.
* Include positions and orders belonging to other EAs and Magic Numbers.

The EA remains locked while account-wide closure is pending.

Use this button with extreme caution.

11. Trade Identification

Normal basket management uses:

* Configured trading symbol.
* Configured Magic Number.

Default Magic Number: 22001

Positions and pending orders that do not match the managed Symbol and Magic Number are excluded from normal basket management.

The account-wide Close All function is an intentional exception.

12. Installation

1. Open MetaTrader 5.
2. Open MetaEditor.
3. Navigate to MQL5/Experts.
4. Create a new Expert Advisor file.
5. Name it Martingale_Manually_Trade.mq5.
6. Paste the EA source code.
7. Compile the code.
8. Return to MetaTrader 5.
9. Attach the EA to the desired chart.
10. Enable Algo Trading.
11. Configure the input parameters.

Always test the EA on a Demo account before using it on a live account.

13. Important Risk Disclaimer

This EA does not guarantee profits or prevent all trading losses.

Potential risks include:

* Market gaps.
* High spread.
* Slippage.
* Requotes and rejected trade requests.
* Insufficient margin.
* Broker execution restrictions.
* Partial trade closure.
* Terminal or VPS disconnection.
* Commission and swap costs.

The EA has not been independently verified or backtested as a profitable trading strategy.

The user is responsible for testing, configuration, and trading decisions.

Recommended testing procedure:

1. Compile and resolve all errors.
2. Test on a Demo account.
3. Test BUY and SELL direction blocking.
4. Test basket TP and SL.
5. Test trailing recovery after restart.
6. Test Emergency Stop and Reset.
7. Test account-wide Close All with multiple symbols.
8. Test margin protection under different account conditions.

⸻

Project: Martingale Manually Trade EA
Platform: MetaTrader 5
Language: MQL5
Version: 3.00
Type: Manual Basket Manager
Default Magic Number: 22001