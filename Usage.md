Screen-by-screen walkthrough of the app. New here? This is the whole first run:

1. Add a ticker (or click a quick-add chip) and hit **Analyze Stocks**.
2. Watch the researchers light up (which ones depends on the depth tier), then the bull/bear debate and the judge at the deeper tiers.
3. Expand the ticker card and read why it said what it said.
4. Ask the manager a follow-up question in the chat.
5. Optional: add your Alpaca paper keys on the Settings page and the calls become simulated orders.

Need a key first? [Providers](Providers) has the sign-up links. Now the details: The [README](https://github.com/kingabzpro/BetterTradingAgents) covers the pitch and the quick start; this page covers day-to-day use in detail.

![Home screen](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/home.png)

## Run your first analysis

Open the app, add tickers such as `NVDA, AMD, META` (one at a time, paste several at once, or use the quick-add chips, up to 5), pick your outlook (**Day trading**, **Short term**, or **Long term**) and depth (**Fast** = 3 agents: technical + forecast + manager, no debate · **Pro** = 7 agents: market, technical, news and forecast researchers, then bull/bear and the manager · **Max** = 10 agents: all six researchers plus the debate judge), then select **Analyze Stocks**. The outlook is sent to every agent, so they all weigh evidence for the horizon you actually trade; the depth trades thoroughness for speed.

Watch each agent move from waiting to running to complete, with a progress bar per ticker. If an agent fails, its slot says so and the manager still makes a call on the inputs that survived.

![Live agent progress](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/live-analysis.png)

## Read the results

The summary row shows the final call with its evidence-strength label, current price, your horizon, data age (stale and cached states included), analyst coverage with a compact signal split such as `3 bullish / 1 neutral / 1 bearish`, the risk summary, and the estimated model cost of the run. When the deterministic risk gate overrides the manager, the call renders as `Manager: BUY -> Final: HOLD` with the exact flag that caused it.

Expand any ticker to read the decision brief in one order: manager conclusion, the conditions that would change the call (`would_upgrade_if` / `would_downgrade_if`, labeled as conditions, not alerts), risk changes, the bull-versus-bear debate including the judge's verdict (Max depth), analyst evidence, sources with links, and the track record of previous calls graded against SPY.

![Analysis results](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/results.png)

## Chat with the Portfolio Manager

Once a ticker finishes, its result card gets a **Chat with Portfolio Manager** button that opens a per-ticker conversation grounded in that run's research, the debate, and your current holdings. Ask anything personalized, such as whether the stock fits goals beyond this portfolio, what would change the call, or which risk matters most. The manager answers in plain prose, quotes the numbers from the run, and says plainly when a question reaches beyond the research.


Type your follow-up question and select **Send** to continue the conversation about that ticker.

![Follow-up chat with the Portfolio Manager](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/chat.png)

## I Am Feeling Lucky discovery

Select **I Am Feeling Lucky** when you want the app to find research candidates automatically. The backend screens U.S.-listed companies (market cap between $1B and $50B, at least $100M trailing revenue with 10% growth, and over 500,000 average daily shares traded), then ranks them with a momentum score grounded in the published literature: 3-6 month formation momentum that skips the most recent month, path smoothness, 52-week-high proximity, and volatility scaling. Your chosen outlook adjusts the formation weights; the top five candidates go straight into the ticker input and through the normal workflow. The screen is cached for an hour, and the ranking is a research starting point, not a promise.

## Watchlist

Use **Save to watchlist** on a finished result to track that call as a baseline, or open **Watchlist**, enter a ticker and an optional note, and select **Watch**. Each card shows the last and current calls, price movement since the baseline, data age, and a link to the run. Decision and confidence changes are flagged when a comparable new analysis becomes available.

Select tickers and choose **Analyze selected**, or use **Analyze all** for a list of up to five tickers. Each run accepts at most five tickers; for a longer list, select a smaller group. **Refresh** recomputes changes from saved analyses and current prices. The watchlist refreshes manually and does not schedule analyses.


![Watchlist with saved tickers, analysis selection, and call tracking](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/watchlist.png)

## Compare decisions

Select **Compare** on a finished result or beside a ticker in **History**. On the Compare page, choose a saved **Run** and **Ticker**, then select **Add to compare** to place up to three decisions side by side. Compare different tickers, or the same ticker across runs to see how its call evolved.

Aligned rows show the run date, outlook and depth, final call, manager call before the risk gate, evidence strength, and price context. For repeated calls on the same ticker, **What changed** summarizes deterministic differences between runs. Use the arrow buttons to reorder columns, **Remove** to drop one, or **Clear** to start again. The selection is stored in the page URL, so copying the address preserves the chosen columns for anyone with access to those runs on the same app instance.


![Three stock decisions compared side by side](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/compare.png)

## Portfolio: your Alpaca paper account

The paper account **is** the portfolio. Its cash, equity, open positions, and every order this app placed are fetched fresh from Alpaca whenever the page loads; nothing is tracked in a parallel local book. The manager sees the paper holdings when making its next call, and the risk gate's exposure caps use the paper equity. A **Download CSV** action exports the open positions.

![Alpaca paper portfolio](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/portfolio.png)

## Paper trading with Alpaca (optional)

Connect a free Alpaca **paper** account and it becomes the primary portfolio. Add the paper keys on the Settings page (or `ALPACA_API_KEY_ID`, `ALPACA_API_SECRET_KEY`, and `ALPACA_TRADING_ENABLED=1` in `.env`). Three things change:

- Every non-error **BUY** result card offers a **Paper order** review step: symbol, side, notional prefilled from the risk gate's suggested size, buying power, and exposure after. Placement requires an explicit "I reviewed this order" checkbox; nothing ever auto-submits. A run only ever recommends (the call and the suggested size are on the card), and automatic buying is the autopilot's job below.
- The **Trades** page becomes the paper cockpit: equity, cash, buying power, an equity curve, open positions, the orders this app placed with cancel actions, and per-order return since fill with alpha vs SPY.
- Without keys the page shows exactly what to set; there is no separate demo book, the paper account is the single record of holdings.

The adapter is paper-only by construction: the client is built with `paper=True` hardcoded, so no configuration can reach the live broker. Server-side caps apply to every submission (`ALPACA_MAX_ORDER_USD`, `ALPACA_MAX_ORDERS_PER_DAY`, and stale research older than `ALPACA_MAX_DECISION_AGE_HOURS` hours is refused). Paper fills are a simulation, never live-trading proof; the disclosure is on the Trades page.

## Automated trading sessions (autopilot, optional)

With paper trading configured, the Trades page offers an **Automated trading sessions** card: enable it and a background loop runs a full trading session on a schedule with no human click. Each session scans the market for the strongest candidates (the same research-backed screen behind "I Am Feeling Lucky"), adds every held ticker so SELL decisions can act, runs the complete agent pipeline as one ordinary run, and submits the trades it agrees with:

- BUYs need at least `AUTOMATION_MIN_CONFIDENCE` final (risk-gated) confidence, are sized by the risk gate's suggested size, and are skipped for tickers already held (autopilot never adds to a position). SELLs exit held positions when the manager says so.
- Every order goes through the same guarded broker path as a manual click, so the kill switch, per-order and daily caps, and decision-freshness checks still apply. Sessions never trade mock decisions, and scheduled sessions only run while the market is open (a manual "Run session now" may trade a closed market; those orders queue for the next open).
- Sessions are recorded on the card with their decisions and orders, and each links to its analysis run. The toggle is persisted (it survives restarts) and seeded from `AUTOMATION_ENABLED` on first boot; interval, candidate count, confidence bar, outlook, depth, and sells are editable on the Settings page and in [`.env.example`](https://github.com/kingabzpro/BetterTradingAgents/blob/main/.env.example).

## Desktop notifications

The Trades page autopilot card has an **Enable notifications** button. Once the browser permission is granted, every finished autopilot session raises a desktop notification with a short summary: the orders placed, the decisions, or the failure reason. Skipped sessions (for example "market closed") stay silent. The preference lives in the browser's localStorage and the last notified session is remembered, so reopening the page never replays old sessions. Notifications are per-browser: they fire while the Trades page is open.

## In-app settings

The Settings page edits every configuration value in the app, grouped into Connections (LLM, role models, providers), Research (analysis, risk, memory), and Paper trading (Alpaca, autopilot). `.env` values are the default layer; a value saved in the app overrides it and applies immediately, no restart. Secrets go to the OS credential vault (Windows Credential Manager, macOS Keychain, Linux Secret Service), never into the database, and are never returned by the API: the page shows a "configured" chip with where the secret lives. **Reset to .env defaults** drops every override, and the dots on the left show which sections are ready. Details in [Configuration](Configuration) and [Architecture](Architecture).

## Run history

Every analysis is saved and listed newest-first on the **History** page, scoped to an anonymous ID in your browser. A direct `?run=<id>` link reopens a specific result even after a server restart. A running analysis can be cancelled from the live view (finished tickers are kept), and the History page can rerun any finished run with its original tickers, outlook, and depth.


Each run card shows its status, ticker decisions, elapsed time, result count, outlook, depth, and model cost. Use **View run** to reopen the research, **Rerun** to repeat it, **Compare** beside a ticker to inspect its decision alongside another call, or **Download JSON** to export that run.

![Run history with decisions, rerun, comparison, and JSON export actions](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/history.png)

## Data honesty

Forecasts are supporting evidence, never targets: each one is assessed against the ±1σ five-day move implied by the stock's own volatility, and the forecast card says so. Social sentiment with fewer than three posts reads as neutral with low confidence, never as a signal. Cached results keep their original timestamp and are labeled as cached. Every result card shows an estimated model cost at provider list prices, with `cost unknown` when a model has no known price.
