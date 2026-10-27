How the system is built. The [README](https://github.com/kingabzpro/BetterTradingAgents) covers what a user sees and [Usage](Usage) how to drive it; this page explains the workflow and the interesting bits inside each feature.

## The stack

One FastAPI process runs on your machine: a vanilla HTML/CSS/JS frontend (no build step), the REST API, the SSE streams, and the background autopilot loop. SQLite is the only local storage; the paper account lives at Alpaca, read fresh on every request. Any OpenAI-compatible LLM works, role by role: a cheap fast model for researchers, a stronger one for the manager.

The page shell is server-rendered from one template, with app/pages.py filling the shared navigation and static/js/ui.js holding cross-page behavior. scripts/check_ui.py keeps helpers, nav markers, and design tokens from drifting. Assets carry no version stamps because no-cache plus ETag revalidates everything.

## The workflow

```mermaid
flowchart LR
    T["📈 Tickers<br/>up to five"] --> D["📡 Market data<br/>yfinance core · optional Finnhub / Olostep / Bako"]
    D --> S["🔬 Researchers in parallel<br/>market · technical · fundamental · news<br/>sentiment (crowd proxy) · forecast (hosted → local trend)"]
    S --> B["⚔️ Bull vs bear debate<br/>+ judge at Max · skipped at Fast"]
    B --> PM["👔 Portfolio Manager"]
    TR["📜 Every call graded vs SPY"] -.-> PM
    PA["🏦 Paper account"] -.-> PM
    PM --> RG["🛡️ Risk gate<br/>sizing · caps vs paper equity · forecast check"]
    PA -.-> RG
    RG --> OUT["✅ BUY · HOLD · SELL"]
    OUT --> C["💬 Manager chat"]
    OUT --> O["🧾 Paper order"]
```

What happens when you hit **Analyze Stocks**:

1. **Run created.** The API validates the tickers, persists a run row, and spins a coordinator that fans out events. Every state change is persisted, so History reopens anything and a restart settles interrupted runs honestly. Each run carries a wall-clock deadline (`RUN_TIMEOUT_MINUTES`, default 30), so a hung provider call fails it; a finished run leaves memory after a short reconnect grace once its row is saved. SSE replays iterate a snapshot of the event list, so reconnecting tabs never see an event twice.

    Incognito runs persist nothing: they skip the portfolio fetch, decision-memory reads and writes, past-run comparisons, and the shared analysis cache, and are never attributed to a client id. A beacon to the discard endpoint drops the run when its page closes. The manager prompt says the portfolio is "NOT SHARED" (stronger than "UNAVAILABLE"), and logs never record which ticker an incognito run analyzed.
2. **Market data gathered.** yfinance pulls six months of prices, Finnhub adds fundamentals and company news, Olostep runs the sentiment search, Bako supplies the 5-day forecast. Each has a built-in fallback, and the result card reports who answered and how fresh the data is.
3. **Researchers work in parallel.** Six analysts exist (market regime, technical, fundamental, news, sentiment, forecast); each tier picks its roster. The market analyst reads the S&P 500, Nasdaq, VIX and the 10-year yield, so every call knows the weather it trades in. Each analyst is one LLM call over deterministic, precomputed indicator data, with one classified retry per failure: 429/5xx waits and retries, a rejected JSON mode drops to plain, a rejected stream drops streaming; malformed output gets one retry with the validation error fed back. One agent failing never kills a run; its slot says so, and downstream agents are told the input is missing.
4. **Bull and bear debate (Pro and Max).** Each side writes the strongest case from the same research. At Max, a neutral judge cross-examines both cases against the data and returns calibrated strengths plus a verdict naming what survived, replacing the old self-scored rebuttal round. Fast skips the debate; the manager weighs the research directly.

## Depth tiers

| Tier | Agents | Roster |
|:---|:---:|---|
| Fast | 3 | Technical + Forecast + Manager: price action and projection weighed directly, no debate, no news fetch |
| Pro | 7 | Market + Technical + News + Forecast researchers, then Bull/Bear and the Manager |
| Max | 10 | All six researchers, plus Bull/Bear, the Judge, and the Manager |

Old "medium" and "expert" values normalize to Pro and Max everywhere, so saved runs and old links keep working; runs without the judge or market rows show "Not recorded".

5. **The manager decides.** It weighs the debate, the current paper holdings, and the graded track record of past calls, then emits a pre-gate BUY/HOLD/SELL with confidence, suggested size, and change conditions.
6. **The risk gate owns the money.** Deterministic code sizes and caps every position before anything trades (see Risk gate below); when it overrides the manager, the result renders as "Manager: BUY -> Final: HOLD", never silently.
7. **Execution, paper only.** A BUY/SELL can become a paper order through the explicit review step, then the guarded Alpaca paper path with idempotent order ids, per-order and daily caps, and freshness checks. Everything lands in the paper account, the single holdings record.
8. **Live and durable.** SSE streams every agent state to the run view, and completed runs are saved to SQLite with per-ticker chat available.

## Autopilot sessions

A background asyncio loop runs whole sessions on a schedule. Each session discovers candidates (the momentum screen behind "I Am Feeling Lucky"), adds every held ticker so SELL decisions can act, runs the normal pipeline as one ordinary run, then submits the agreed trades through the same guarded broker path a human click uses. A session lock taken before any network call keeps a schedule tick and a manual "Run now" from trading at once. The loop survives crashes, cancels sessions that run too long, and records every session with its decisions, orders, and errors.

Candidate selection carries a memory: names analyzed in the last `AUTOMATION_CANDIDATE_COOLDOWN_DAYS` days stay off the shortlist, backfilled from the ranking only if the fresh pool runs short. Held positions lead the session ticker list, so the session cap can never drop an open position's sell-or-hold check. BUYs need a confidence bar and a position re-check at order time, and never join an existing position.

Three deterministic brakes ride on top. The deployment budget caps autopilot's net deployed notional (non-rejected buys minus filled sells, attributed through the automation-owned runs) as a share of equity with a cash floor. The bear-market brake records BUYs as braked while SPY sits below its 200-day average; research and exits continue, and unknown data fails open. Each finished session gets a best-effort webhook POST.

## Broker reconciliation

Paper trading assumes the local order book and Alpaca agree, so they are checked: a sweep runs at startup (before autopilot may submit anything) and every 15 minutes. It refreshes every non-terminal local order against Alpaca by client order id, settling crash-left pending or unknown rows and pulling partial fills into the row.

The same sweep diffs Alpaca's open orders against the local set; an order this app didn't place is drift, shown as an out-of-sync banner on the portfolio page. Broker reads retry rate limits and 5xx with a short backoff; auth and validation errors fail immediately, and the order POST path retries nothing blindly.

## Settings and secrets

A single field spec drives the Settings page and API: 53 settings, 10 of them secrets. Non-secret overrides live in SQLite; secrets go to the OS credential vault (Windows Credential Manager, macOS Keychain, Linux Secret Service) instead. Precedence is keychain/DB override over .env default, values apply live with no restart, and Reset restores the .env defaults.

The API never returns a secret value. Without an OS keychain, secrets fall back to the local database unencrypted and the UI says so.

## Local API hardening

The server binds to 127.0.0.1 only, and middleware closes the browser drive-by vectors that remain. Non-loopback Host headers (DNS rebinding) are rejected, and so is any request whose Origin names a different site. Same-origin fetches, navigation, and plain curl are unaffected.

## Browser notifications

The Trades page polls autopilot status while open, so a completed or failed session raises an opt-in desktop Notification with a short summary. Dedupe state lives in localStorage: finished sessions get stamped so nothing replays, and skipped ones stay silent.

## Forecasting

Each analysis includes a five-trading-day price forecast from Bako (TimesFM on Vertex AI, precomputed per-symbol predictions refreshed daily), falling back to a local 60-day log-linear trend fit computed from the same yfinance closes. The cards and run footer say which model answered (`forecast_method`); Bako is keyed on the ticker alone, so it starts as soon as the run knows it.

The reported close lands at the run's outlook horizon: next session for day trades, five trading days for short term, about a month for long term. A dedicated analyst weighs the projection against the same ±1σ five-day noise band the risk gate uses; the band ships precomputed, so the annualized volatility figure is never mistaken for a five-day band. A projection is supporting evidence, not a target. Backtests blank the hosted key and grade the trend model.

## Social sentiment

The Sentiment Analyst runs a site-restricted search over Reddit and StockTwits and weighs the crowd skeptically. Fewer than three posts reads as neutral with low confidence, never as a signal, and results link the underlying threads.

With no social source configured (LLM-only installs), the agent instead reads a deterministic crowd proxy computed from the same yfinance data: 5-day and 21-day momentum, relative volume, and distance from the 6-month high. The run labels it as a proxy.

Backtests have no point-in-time social archive, so replays use the honest neutral while the live-path proxy stays off, keeping replayed decisions identical.

## Decision memory

Every completed run records its call plus calibration provenance. Past decisions are graded once their window closes (default 21 days) on realized return and alpha vs SPY. On the next run of the same ticker the manager sees the most recent graded calls and cross-ticker lessons, instructed to treat them as weak evidence.

A scheduled settle pass grades every due decision on its own clock, so a call on a ticker never analyzed again still reaches the track record and calibration. Lessons are deterministic sentences by default; LLM-written reflections are opt-in.

## Risk gate

Deterministic code owns money and limits; LLMs summarize evidence. Every BUY is sized by volatility, then capped by the max-position, max-invested, and min-cash fractions. A forecast beyond the stock's plus-or-minus one sigma noise band, scaled to the run's outlook horizon, downgrades the trade, and downgrades are flagged with the exact reason.

The caps read the Alpaca paper account (cash, equity, open positions), so a BUY is checked against what you actually hold. When the broker cannot be reached, the BUY still surfaces but carries an `exposure caps skipped: portfolio unavailable` flag.

## Discovery: I Am Feeling Lucky

The backend screens U.S.-listed companies (market cap 1B-50B dollars, real revenue with growth, liquid shares). Ranking uses a momentum score grounded in the published literature: 3-6 month formation momentum skipping the most recent month (Jegadeesh and Titman 1993), path smoothness (Da, Gurun and Warachka 2014), 52-week-high proximity (George and Hwang 2004), and volatility scaling (Barroso and Santa-Clara 2015). The selected outlook changes the formation weights; the screen is cached for an hour.

## Cost estimation

Every result carries a cost estimate computed from per-role token usage against a dated list-price table, with overrides for custom endpoints. An unpriced model reports a floor or "cost unknown", never a confident wrong number. Mock mode records no tokens and shows nothing.
