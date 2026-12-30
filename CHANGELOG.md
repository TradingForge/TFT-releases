# Changelog

All notable changes to TradingForge Terminal, newest first.

## 1.1.8 - 2026-12-30

### What's new

- The application and its installers are now digitally signed, so Windows can verify the publisher.
- No other changes to the terminal in this version.

## 1.1.7 - 2026-10-27

### What's new

- Market Watch fits its columns faster, and the Symbols dialog scrolls more smoothly, when you have many symbols.
- Title-bar buttons now respond only to the left mouse button.
- Platform icons in grids are now the same size as in the Navigator.

## 1.1.6 - 2026-10-25

### What's new

- Refreshed interface with a new theme, main window, dockable panels and assorted visual polish.
- All dialogs, including the New Order and Modify Order tickets, have a new look.
- The terminal remembers your theme between sessions, the same way it remembers the Auto Trading setting.

## 1.1.5 - 2026-10-17

### What's new

- Hyperliquid accounts now get live quotes, chart bars and the full instrument list.
- Binance Spot shows order sizes as plain numbers instead of scientific notation, and reconnects quickly after a dropped connection.
- Connection failures on Binance, Binance Spot, MT5 and cTrader appear as short, clear Journal messages, including why a Binance Spot account stream timed out.
- The Journal follows its own minimum log level instead of showing every low-level message.
- Startup is faster because saved accounts connect in parallel, and Market Watch and the Trade grid load without freezing the window.
- Cancelling a pending login now works reliably, and account sessions shut down cleanly.
- Scripts correctly detect when a tracked order has been closed.

## 1.1.4 - 2026-10-14

### What's new

- Clarify unavailable Pro update access
- Keep unpacked Pro updates private
- Separate Pro release metadata
- Add private Pro update delivery
- test(mt5): close-by rows keep their real volume (Q6); MT4-only lots/comments not compared
- test(mt5): MT5 vs MT4 callback-parity suite, spec, solutions
- fix(runtime): a running EA re-reads Orders on Connect; detach on removal
- fix(ctrader): login reconcile is silent (rule A1), tests follow
- docs(protocol): rule A1 (silent login reconcile) and doc/connector inconsistencies go to the user
- fix(mt5): history per closing deal, whole-second times, pending price 130, silent login
- Add private Pro update Worker
- test(mt5): MT5 vs MT4 callback-parity suite - work in progress
- docs(mt5): document the MT5 connector
- fix(mt5): a position closed in full is a close, not a modify to 0 lots
- fix(mt5): report the close-by opposite as MT4 does
- feat(mt5): MT5 connector on mtapi mt5api (external plugin) + login test
- Document TFT Pro multi-account access
- feat(binance-spot): park Native SL/TP (decision N-9) - Internally only
- test(binance-spot): decision N-9 - Native SL/TP parked, Internally only
- test(binance-spot): fix test defects W2a/R isolation, E1/E7 inputs, G history multiplicity
- README  edited

## 1.1.3 - 2026-10-06

### What's new

- fix(ctrader): retry login in background and release 1.1.3

## 1.1.3 - 2026-10-06

### Fixes

- cTrader: retry failed initial connections in the background after one login attempt; fix reconnect handoff and logout cleanup.

## 1.1.2 - 2026-10-05

### What's new

- fix(ctrader): replay subscriptions before connect

## 1.1.1 - 2026-10-05

### What's new

- cTrader support is now available in TradingForge Terminal. Run MQL4 Expert Advisors directly on supported cTrader accounts through the official cTrader Open API.
- To connect a cTrader account, create an Open API application and obtain its Client ID and Client Secret: [Register a cTrader Open API application](https://help.ctrader.com/open-api/api-application/).

## 1.1.0 - 2026-10-04

### What's new

- Binance Spot: Expert Advisors can't use OrderClose on a partly filled pending order, and its stop loss and take profit are set only after the order fills completely.

## 1.0.19 - 2026-09-29

### What's new

- Adds Binance Spot trading, with live order updates, trade operations, and account reconciliation.
- Places Binance stop-loss and take-profit orders natively on the exchange, falling back to terminal-side handling when needed.
- Mirrors stop-loss and take-profit changes made on the Binance website into the terminal.
- Cancels protective orders left behind when a Binance trade closes while the order is still being placed.
- Makes Binance account reconciliation after a restart or reconnect more reliable.
- Speeds up cTrader Expert Advisors, with faster first prices at startup, always-current account info, and margin estimates ready before you need them.
- Fixes the cTrader connector starting up before its session is connected.

## 1.0.18 - 2026-09-27

### What's new

- cTrader: stop loss and take profit are always held on the broker's server, and the "Internally" SL/TP mode and the unused LotSize account setting have been removed.
- cTrader: stop loss and take profit on market orders are set at the exact prices your EA asked for.
- cTrader: profit/loss, tick value and margin are shown in your account's deposit currency, and MODE_MARGINREQUIRED uses the broker's own margin figure.
- cTrader: EAs receive OnOrderUpdate after every order change, and trade reports are more complete.
- cTrader: open orders and positions load before the account shows as logged in, partially closed trades keep their history after a resync, and price feeds are more reliable.
- Binance: the instrument list stays cached for the week and refreshes each Monday, so it loads faster, and the sandbox URL hint now points to testnet.binancefuture.com.
- Editing an account no longer logs a false "deploy failed" message.

## 1.0.17 - 2026-09-08

### What's new

- Run MQL4 scripts alongside your Expert Advisors, with a new Scripts folder and Navigator entries for browsing and launching them.
- Start, monitor, and stop script runs directly from the Runtime grid.
- Assign different scripts to the same slot, with a new Copy To action and a Run dialog that sizes correctly.
- Clicking Run no longer starts the same script twice.
- Scripts that don't define OnInit no longer log a warning.
- Expert Advisors now match MT4's results in more cases.
- Security and stability fixes.

## 1.0.16 - 2026-09-04

### What's new

- forum_words  added
- Polish TFT marketing site and release documentation
- docs(readme): name the test EA in the Performance caption (3 indicators + decision per tick)
- docs(readme): add Performance section — tick-to-trade latency vs MetaTrader 4
- perf: hand the argument array to reflection instead of copying it
- perf: compute a handler's parameter count once, not per invoke
- fix(logging): make the MT4LIB silencer the FIRST rule, so the guard works
- 1.0.15 => 1.0.16
- perf: stop allocating three delegates per tick
- docs(marketing): build the real static site from the landing design

## 1.0.15 - 2026-08-31

### What's new

- Account equity now includes credit, so your balance matches what your broker reports.
- Expert Advisors react faster to incoming ticks, cutting the delay before orders reach your broker.
- Product details and license now point to tradingforge-terminal.com.

## 1.0.14 - 2026-08-27

### What's new

- Maintenance and internal improvements.

## 1.0.13 - 2026-08-27

### What's new

- Security and stability fixes.
- Documentation adds new ways to support the project, including card, PayPal, and crypto donations.

## 1.0.12 - 2026-08-26

### What's new

- Expert Advisors and price history updates run more smoothly, with fixes for rare timing glitches that could cause erratic behavior.
- Your account limit now follows your license tier, which is shown in the About window and title bar; the Backends row is removed.
- The Single Account Mode dialog now makes clear that the one-account limit applies only to the Beta tier.
- The guide now explains the three ways Binance stop loss and take profit can be handled: internally, by the exchange, or manually.
- The guide now explains the Windows SmartScreen "Windows protected your PC" prompt, which appears only the first time you run a new release.

## 1.0.11 - 2026-08-24

### What's new

- Maintenance and internal improvements.

## 1.0.10 - 2026-08-23

### What's new

- Binance positions and closed trades now show the actual execution price of each order.

## 1.0.9 - 2026-08-22

### What's new

- Live orders on real accounts are now sized with live exchange limits, not demo limits.
- Live prices no longer freeze ΓÇö the mark price keeps updating.
- Take-profit and stop-loss orders placed from the exchange's web order form now appear in the terminal and no longer drop your account connection.
- Pending orders filled while the terminal was offline keep their ticket, magic number, and TP/SL after reconnecting.
- Connection status now tracks the market data feed accurately.
- Security and stability fixes.

## 1.0.8 - 2026-08-20

### What's new

- Triggered buy-stop and sell-stop orders now become open positions correctly on Binance.
- A take-profit order placed outside the terminal no longer corrupts your order list or drops the broker connection.
- Corrected the misspelled "Commission" column header in the Trade grid.
- Help > About and the README now show the current support contact address.
- Refreshed documentation with a clearer overview diagram and an up-to-date main-window screenshot.

## 1.0.7 - 2026-08-18

### What's new

- Indicator calls (iMA, iRSI, and other i* functions) on a different symbol or timeframe than the chart now return that symbol's and timeframe's values instead of the chart's own indicator.
- Double-click an order in the Trade grid to open a Modify Order ticket.
- The Modify Order button now becomes active as soon as you start typing a new value, instead of staying greyed out.
- Uninitialized string variables in Expert Advisors now start empty instead of containing a stray quote character.

## 1.0.5 - 2026-08-14

### What's new

- The New Order ticket no longer freezes when it's opened before your account has connected to the broker.

## 1.0.4 - 2026-08-14

### What's new

- Place market orders with the new New Order dialog.
- Double-click a symbol in the market watch to open an order ticket, with the familiar MT4 lot size list.
- Place manual orders even when Auto Trading is switched off.
- Binance orders now show their client order ID in the journal, so they are easier to match with your exchange history.
- Expert Advisors that use the DeMarker indicator now compile correctly on PCs set to comma decimal formatting.

## 1.0.3 - 2026-08-14

### What's new

- Expert Advisors that read text from byte arrays now get the full text instead of a blank string.
- Check for and install updates from inside the terminal.
- Updates no longer stall partway through.
- 32-bit and 64-bit versions can be installed side by side and run independently.
- Uninstalling keeps your Workdir MQL4 folder, Expert Advisors, and includes; everything else the terminal installed is removed.
- Security and stability fixes.

## 1.0.2 - 2026-08-13

### What's new

- Expert Advisors that read text from byte arrays now get the full text instead of a blank string.
- Check for and install updates from inside the terminal.
- Updates no longer stall partway through.
- 32-bit and 64-bit versions can be installed side by side and run independently.
- Uninstalling keeps your Workdir MQL4 folder, Expert Advisors, and includes; everything else the terminal installed is removed.
- Security and stability fixes.

