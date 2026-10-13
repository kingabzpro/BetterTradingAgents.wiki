Where the project is and where it's going. Last updated: 2026-10-13. The guiding belief: the app already has enough agents; the work that matters makes existing analysis easier to judge, easier to control, and easier to evaluate before adding execution.

## Product rules

- Evidence before persuasion. Show freshness, missing inputs, disagreement, and risk adjustments beside every call.
- Keep confidence honest. It means evidence strength until historical results demonstrate calibration; it is not a probability of profit.
- Deterministic code owns money and limits. LLMs summarize evidence; the risk gate sizes and gates positions.
- Paper first, live never by accident. A recommendation and an order are separate user actions with a review step between them.
- Keep the current stack. FastAPI, SQLite, vanilla HTML/CSS/JS, and the installed dependencies cover the planned work.

## Status at a glance

| Item | Outcome | Status |
|---|---|---|
| P0.1 | Decision brief users can audit in seconds | Done (2026-09-08) |
| P0.2 | Cancel, rerun, and recover without guessing | Done (2026-09-09) |
| P0.3 | Accessible, mobile-safe core journey | Done (2026-09-09) |
| P1.1 | Historical confidence calibration | Done (2026-09-09) |
| P1.2 | Honest experiment and backtest workflow | Done (2026-09-09) |
| P1.3 | Portfolio-level concentration risk | Done (2026-09-23) |
| P1.4 | Watchlist and decision-change workflow | Shipped 2026-09-25; removed by P1.13 |
| P1.5 | Compare decisions with price context | Shipped 2026-09-25; removed by P1.13 |
| P1.6 | Find, filter, print, and export research | Done (2026-09-27) |
| P1.7 | Market-regime analyst (S&P 500, Nasdaq, VIX, 10-year yield) | Done (2026-10-02, shipped as an analyst instead of a deterministic block) |
| P1.10 | Debate judge replaces the rebuttal round | Done (2026-10-02) |
| P1.11 | Depth tiers rebalanced: Fast 3 / Pro 7 / Max 10, debate skipped at Fast | Done (2026-10-02) |
| P1.12 | Analysis UI modernization: verdict pills, confidence bars, debate strength bar, collapsible sections | Done (2026-10-02) |
| P1.13 | Remove Watchlist and Compare: no added user value | Done (2026-10-03); both restored as opt-in experiments (Settings: Experimentation) |
| P1.14 | TradingView analysis as optional research evidence | Future (feasibility review first) |
| P1.8 | Drop the CrewAI layer | Deferred (keeping CrewAI) |
| P1.9 | Accuracy report: past calls vs realized 21-day performance | Done (2026-10-03; `scripts/accuracy.py` is the report, the page is an opt-in experiment) |
| P2.1 | Direct paper-trading result loop | Done (2026-09-29) |
| P2.2 | Deployment and operational hardening | Planned |
| P2.3 | Broker sync and failure hardening | Planned |
| P2.4 | Auto-exit rules, bear-market brake, webhooks | Planned (base landed) |
| P2.5 | In-app settings with OS-keychain secrets | Done (2026-10-01) |
| P2.6 | Browser notifications for finished sessions | Done (2026-10-01) |
| P2.7 | Guided first-run onboarding | Planned |
| P2.8 | Concurrency and run-lifecycle hardening | Planned (2026-10-03 audit) |
| P2.9 | Decision-truth and grading fixes | Done (2026-10-03) |
| P2.10 | Performance pass: history decode, caches, SQLite | Planned (2026-10-03 audit) |
| P2.11 | Local-safety hardening (first slice of P2.2) | Planned (2026-10-03 audit) |
| P2.12 | Simplify pass: dead code and duplication | Planned (2026-10-03 audit) |
| P2.13 | Drawdown brake memory: equity high-water mark | Planned (2026-10-03) |
| P2.14 | Run speed: overlap the data phase, budget provider timeouts, time every agent | Planned (2026-10-03) |
| P1.15 | Point-in-time fundamentals from SEC EDGAR (as filed) | Done (2026-10-12) |
| P1.16 | Regional benchmarks and multi-market tickers | Planned (2026-10-12, from the TradingAgents comparison) |
| P1.17 | Settle every due decision, not only the analyzed ticker | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.15 | CI gate: offline checks and lint on every push | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.16 | Data breadth: FRED macro and insider transactions | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.17 | Resume an interrupted run from the last completed agent | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.18 | Bound runaway reasoning: max_tokens and a retry budget | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.19 | Local Chronos-2 forecast provider: drop the metered TimeGPT dependency | Dormant (2026-10-13, owner call: no local forecasting in the app) |
| - | Incognito mode: market-only runs with no portfolio, no saving, no trading | Done (2026-10-04, user-requested off-roadmap) |
| - | UI pass: one shared UI layer, decision-first results, real charts | Done (2026-10-12, user-requested off-roadmap) |

## What shipped, in one breath

Parallel research (six analysts including market regime), a bull/bear debate that a neutral judge cross-examines at Max depth, and a risk-gated BUY/HOLD/SELL call with the full reasoning trail; every call graded against what the market actually did; walk-forward backtests with holdout honesty and as-filed SEC EDGAR fundamentals; search and export; Alpaca paper trading with scheduled autopilot sessions; in-app settings with OS-keychain secrets, applied live; browser notifications for finished sessions; incognito mode that runs the whole pipeline market-only and saves nothing; and a three-part UI pass: one shared UI layer with a drift-guard check suite, a decision-first results experience (verdict, evidence strength, and risk adjustments read at a glance), and real charts for price context, equity versus SPY, and the graded-call record.

## Next up

### P1.14 TradingView analysis (future)

Explore adding TradingView technical analysis to each ticker's research: indicator summaries, timeframe-specific signals, and chart context, with the source, timestamp, and timeframe visible beside the evidence. Feed supported signals into the existing technical analyst and manager brief, and show agreement or disagreement with the app's own analysis.

First verify supported integration options, data availability, licensing, and access requirements; select the smallest viable integration after that review. Keep it optional, retain the current technical analysis when unavailable, and evaluate whether it improves graded outcomes before expanding it. This is a future research item, not an implemented integration.
### P2.2 Deployment and operational hardening

The shared-deployment gate: migrations with tested rollback, owner isolation, backups, and operational metrics. Nothing ships shared before this is done.

### P2.3 Broker sync and failure hardening

A startup and interval reconciliation sweep by client order id, a bulk drift check with an out-of-sync banner, startup recovery before new submissions, partial-fill and concurrency caps, and classified retries on broker read paths.

### P2.4 Autopilot expansion: auto-exit rules, bear-market brake, webhooks

- Auto-exit rules (no LLM): a price-only check evaluates every open position against stop-loss, take-profit, and max-hold rules, submitting exits through a guarded broker sibling; one exit attempt per position and reason per day.
- Bear-market brake: when SPY sits below its 200-day average, sessions still research and still exit, but BUY submissions are recorded as braked.
- Webhook notifications: one plain-text POST per finished session for users who want delivery without a browser tab (the browser-notification slice shipped in P2.6).

### P2.7 Guided first-run onboarding

Detect unconfigured providers from the settings snapshot, walk through key entry with live validation (a one-token LLM ping, an Alpaca account read), and end with a preflight checklist mirroring the autopilot gate ladder. Skippable, and built entirely on the P2.5 settings store.

### P2.8 Concurrency and run-lifecycle hardening

The 2026-10-03 code audit found two check-then-act races on the order path and a few failure modes that only show up under load. One pass: give autopilot sessions a real lock (the "already running" flag is set after three network calls, so two sessions can trade at once), serialize the submit_order guard checks (the open-order dedupe and the daily cap both read-then-act, so concurrent orders slip past), re-check positions before each BUY, give every run an execution deadline so one hung provider call cannot leave runs "running" forever or wedge later runs through the shared in-flight map, snapshot the SSE replay list so mid-run events stop double-delivering, and drop finished runs from memory once they are persisted. While in automation: wrap the corrupt-row JSON load in the listing and move session writes off the event loop.

### P2.9 Decision-truth and grading fixes (done 2026-10-03)

Shipped as one pass. One grading convention everywhere: entry is the last close on/before the decision date, exit the first close on/after the horizon target (weekend and holiday targets walk forward to the next close, so 1-2 day horizons mature instead of silently vanishing), with the close helpers owned by app/memory.py and imported by the backtest harness so live and replay grading cannot drift. Manager decisions must parse exactly (BUY/HOLD/SELL; "DO NOT BUY" is a parse failure), and failed parses are never recorded, so phantom HOLDs stop polluting the track record. The success-event text is built from the configured horizon at call time; StockAnalysis.confidence is bounded to 0-1; order performance inverts the alpha sign for SELL exits; the decisions migration swallows only duplicate-column errors; and the analysis cache key includes the risk settings so a changed position size stops serving stale results. Verified by all 24 offline check groups and the browser smoke; running `uv run python scripts/accuracy.py` back-fills previously ungradeable calls.

### P2.10 Performance pass (after P1.13)

History reads fully decode every saved run's results JSON through Pydantic on every call, and the market-regime context is downloaded four times per ticker per run with no cache. One pass: decode only the summary fields the listing needs (decision, error, cost, tokens) instead of validating whole StockAnalysis models, one shared "newest analysis for ticker" query with early exit for the previous-call lookups, TTL caches for index downloads and close series (SPY fetched once per run, not per ticker), a stable analysis cache key with eviction on insert, WAL mode plus busy_timeout on every SQLite connection (concurrent writes currently drop decision rows silently), one shared httpx client instead of a fresh one per provider call, and deferred yfinance/alpaca imports for faster startup.

### P2.11 Local-safety hardening (first slice of P2.2)

Do this before the app is ever anything but localhost. Require a loopback socket peer in the local-only guard (the Host-header check is spoofable by any non-browser client), validate llm_base_url as https or loopback (today any string is accepted and the API key follows it to that host), add the manager's "treat dossier text as evidence, not instructions" fence to the news, sentiment, bull, bear, and judge prompts (scraped article text currently reaches decision prompts unfenced), and enforce X-Client-ID ownership on run detail, chat, and cancel.

### P2.12 Simplify pass (after P1.13)

About 400 lines of dead and duplicated code from the same audit: dead rebuttal branches in bull and bear (the judge replaced the round), the redundant revalidate_assets middleware, manager.to_result with zero callers, unread constants (DISPLAY in all ten agent modules, EQUITY_PERIODS, models.Signal, the stale AGENTS_BY_DEPTH counts), the byte-identical to_result across the six analysts, the six copies of the sqlite _connect helper, hand-rolled correlation and OLS that the statistics module ships, and page bundles that re-implement util.js helpers instead of importing them.

### P2.13 Drawdown brake memory: equity high-water mark

The drawdown brake shipped 2026-10-03 (with the position-count cap), but it can only see the unrealized loss on open positions: once a SELL settles, that loss drops out of the P&L the gate reads, so an account that took its drawdown through closed losers looks healthy and BUYs freely, exactly the state a brake exists to stop. Persist a local equity high-water mark, snapshotted best-effort whenever the paper account is fetched, and compare current equity against it in the gate; a deposit or withdrawal resets the mark with a note. Alpaca's own fields cannot source this (`realized_pl` is today-only, `last_equity` is yesterday's close), so the local mark is the only honest reference.

### P2.14 Run speed: overlap the data phase, budget provider timeouts, time every agent

Diagnosis (2026-10-03): the pre-agent data phase reached 245 seconds. Three provider calls sit on the critical path serially although none depends on the others: the TimeGPT forecast waits for the whole stock-data gather to finish although it only needs the price history; the Olostep news fallback (45s timeout plus two article scrapes) runs after the gather whenever Finnhub has no news, which is the norm for the small caps discovery picks; and Olostep social carries a 45s timeout inside the gather. yfinance's profile call has no timeout at all and slows to tens of seconds under rate limiting, the market-regime indices download once per ticker instead of once per run, and none of this data is cached between runs. One pass: start TimeGPT and the Olostep fallback concurrently with the gather, cut Olostep timeouts to 15-20 seconds (news degrades gracefully), give yfinance a hard timeout, fetch the indices once per run, and add the short TTL caches shared with P2.10 (prices, news, social, indices, SPY). On top, per-agent time: record the wall time of every stage (data fetch as its own stage, each researcher, debate, judge, manager) on each run, surface it beside the run's cost estimate, and flag any stage that blows its budget in the log so "which agent is slow" is one glance instead of archaeology. The goal is per-agent time and overall speed without changing a single decision: pure scheduling, timeouts, and caching; providers that fail still degrade exactly as gracefully as today.

### P1.15 Point-in-time fundamentals from SEC EDGAR (as filed) (done 2026-10-12)

Shipped as the keyless as-filed vendor `app/tools/sec_edgar.py` plus a `sec_edgar` mode in `build_snapshot` (CLI: `--sec-edgar-fundamentals`), so the fundamental analyst runs in replays honestly instead of being dropped. SEC records the filing date of every figure, so a replay dated T reads the statements exactly as they stood that day: a period that has ended but has not been filed yet is not served, and a figure restated later still reads as first reported. Current-vintage exclusion stays the default, the loud look-ahead flag stays on the `current` opt-in path, and the report labels the as-filed mode as point-in-time with no look-ahead. Verified by the backtest check group (first-reported selection, as-of gate, TTM margins/growth/ROE/EPS, graceful gaps, and a mock replay with the analyst in the roster) and a live two-ticker Max-depth replay against real EDGAR data.

### P1.16 Regional benchmarks and multi-market tickers

Alpha is graded against SPY everywhere (`app/memory.py`, `scripts/benchmark.py`, `app/accuracy.py`), which is wrong for any non-US listing and adds FX drift to the scorecard. Add a benchmark resolver (exchange suffix -> regional index, e.g. `^NSEI`, `^N225`, `^HSI`, `^FTSE`, `^GSPTSE`, `^AXJO`, `^BSESN`) and route memory, accuracy, and the benchmark script through it; make the benchmark configurable even for US-only use. Pair with exchange-suffixed ticker support so Hong Kong, Tokyo, London, India, A-share, and crypto tickers resolve and benchmark correctly. Do not promote any multi-market result until the P1.2 holdout harness can score it.

### P1.17 Settle every due decision, not only the analyzed ticker

`get_reflections` grades only the ticker being analyzed, and cross-ticker lessons read already-mature rows, so a decision on a ticker never analyzed again never matures and never enters the track record or the P1.1 calibration. Promote the accuracy sweep into a reusable `memory.settle_pending()` and run it on a schedule (or once per run), so the scorecard fills in without re-analyzing each ticker. The grading rules stay owned by `app/memory.py`; this only changes when they run.

### P2.15 CI gate: offline checks and lint on every push

The repo has no `.github/` at all: the `scripts/check_*.py` suite and the browser smoke only run when a developer remembers `uv run test`. Add a GitHub Actions workflow that runs `uv run test` (the offline groups), `ruff`, and a clean-install import smoke across the supported Python versions, so a broken check or an undeclared dependency fails before merge. Keep the network- and user-file-free property the checks already have.

### P2.16 Data breadth: FRED macro and insider transactions

The market-regime analyst reads indices, VIX, and the 10-year yield only, and the fundamental analyst sees a metrics snapshot. Add a keyless FRED macro vendor (CPI, policy rate, unemployment) as news/market input and an insider-transactions input for the fundamental analyst, each optional and degrading to today's behaviour when unavailable. Both are current-vintage by nature; a replay must withhold them rather than leak later prints.

### P2.17 Resume an interrupted run from the last completed agent

Interrupted runs are saved and reopenable, but a re-run re-executes every agent. Persist each agent's completed result as it lands and let a resume re-run only the missing or failed slots, so a long Max-depth run that fails at the manager does not repay for the six researchers it already finished. Reuse the durable `analysis_runs` row and the SSE replay, and clear the checkpoint once the run completes.

### P2.18 Bound runaway reasoning: max_tokens and a retry budget

A reasoning model that emits unbounded output can hang a run until the LLM timeout. Add `MAX_TOKENS` forwarded to every provider and a configurable `LLM_MAX_RETRIES`, alongside the existing JSON-mode/stream feature-detection and the 429/5xx backoff, so a runaway or a transient rate-limit burst is bounded instead of fatal. Default both to today's effective behaviour.

### P2.19 Local Chronos-2 forecast provider (dormant 2026-10-13, owner call)

The Nixtla quota ran dry mid-October, which motivated a quota-free local forecast link. A complete implementation was built and verified on 2026-10-13 (branch `feat/local-chronos2-forecast`, commit `3579904`): `get_local_chronos_forecast` running Amazon Chronos-2 on CPU through an optional `chronos` extra, a `FORECAST_PROVIDER` setting (`auto` | `nixtla` | `chronos` | `local`), UI labels, stubbed-model units, and a live SPY smoke (0.1s warm inference). The owner then decided against any local time-series model in the app, so the code was stripped from the branch tip and the item parked here. Nothing local remains in the app: the chain is TimeGPT, then TSFM.ai, then the trend model, and backtests blank both hosted keys. To revive: `git checkout 3579904 -- app/tools/market_data.py app/workflow.py app/config.py app/settings_store.py .env.example static/js/render.js app/agents/forecast.py app/quality.py app/main.py scripts/check_quick_wins.py pyproject.toml`, then re-add the `uv sync --extra chronos` step and the backtest guard (`settings.forecast_provider = "local"`). If revived, it must stay out of `auto` (a torch model reachable from the default chain executes inside the offline checks and wrecks their timing).

## Explicitly deferred

- Local time-series forecasting (P2.19): the owner wants no local forecasting model anywhere in the app; see the dormant note above for the preserved implementation and the revival recipe.

- Dropping the CrewAI layer (owner decision 2026-10-01: keep CrewAI). The measured case for the swap was that the eight agents are prompt-only calls over precomputed data, exercising no tools, delegation, or memory features, with a heavy dependency tree and a hidden second LLM call on malformed JSON. The call is to keep it: the agent abstraction, LiteLLM provider routing, and the shortest path to real tool use later are worth it, and "powered by CrewAI" is part of the project. If keeping: pin the CrewAI version so a major cannot break the pipeline, and revisit only if dependency weight or the hidden-retry behavior becomes a real problem.
- More analyst personas: measure the six current researchers first (per-component attribution and cost awareness, arXiv 2603.27539).
- More debate rounds beyond round one plus the judge: only ship if the paired holdout experiment wins.
- Trader risk personalities: if ever explored, add personality as a paired-experiment dimension and let the holdout verdict decide.
- Live chain-of-thought UI: the current optional token stream should stay off by default.
- Real-money trading or unattended orders: outside this educational project's safety boundary.
- Gamified streaks, confetti, leaderboards, and pressure notifications: they do not improve decision quality (see the [SEC digital engagement statement](https://www.sec.gov/newsroom/speeches-statements/gensler-dep-request-comment)).
- A frontend framework migration: revisit only when vanilla code blocks a measured product need.
- TypeSafe Jev integration: researched 2026-09-23 and parked; the strongest fit was claim verification beside the risk flags, but at single-user scale the savings are pennies. Revisit when per-judgment cost matters or the verification feature is wanted.
- Tool-calling agents that fetch their own data (TradingAgents runs analysts over tools with a `max_tool_rounds` cap): this project pre-fetches data and passes a deterministic payload, which is cheaper, faster, and immune to hallucinated tool calls (the upstream changelog is mostly tool-signature and wrong-symbol fixes). Keep the payload design; revisit only if adaptive fetching shows a measured edge in the paired harness.
- Five-tier rating (Buy / Overweight / Hold / Underweight / Sell): the risk gate, sizing, and the paper-order path are built on ternary BUY/HOLD/SELL, and the track record is graded on direction. Keep ternary unless a paired experiment shows the extra tiers change graded outcomes.
- A CLI-first headless surface and a LangGraph rewrite: the web UI, SSE stream, and scheduled autopilot already cover unattended runs, and the CrewAI stack is a deliberate keep (see above).

## Release gates

| Release | Must be true |
|---|---|
| Trustworthy research | P0 complete; freshness, coverage, cancellation, keyboard, and mobile checks pass |
| Evidence-based logic | P1.1 and P1.2 complete; a holdout report with baselines and sample sizes exists |
| Paper execution | P1.3, P2.1, P2.3, and P2.8 complete; duplicate, partial-fill, rejection, cancel, sync, and concurrent-order tests pass |
| Shared deployment | P2.2 complete; owner isolation and migration rollback are tested |

## Research anchors

What the TradingAgents paper (arXiv 2412.20138) actually supports, and what it does not:

- **Debate, reflection, and risk oversight are the load-bearing parts.** The deterministic risk gate is this project's testable stand-in for the paper's risk team, extended to concentration (P1.3).
- **The paper's headline numbers are not a benchmark to chase.** Three months, three tickers, and Sharpe figures the authors themselves flag as window artifacts. This is why the backtest harness refuses current-vintage fundamentals, demands baselines, holdouts, and bootstrap intervals, and why nothing is promoted on a thin sample.
- **Look-ahead is the known failure mode of LLM agent backtests** (Profit Mirage, arXiv 2510.07920; Look-Ahead-Bench, arXiv 2601.13770; Summoning the Oracle, arXiv 2605.24564). The point-in-time defaults and the memorization-risk flag on real-LLM replays stay exactly as strict as they are.
- **Per-component attribution and cost awareness** (arXiv 2603.27539) are the instruments for judging additions; the paired harness and the per-run cost estimate exist for that reason.
- **Live arenas are where agent evaluation now happens** (Agent Market Arena, arXiv 2510.11695). The paper-trading loop is this project's private version of the same instrument.

The momentum-score citations behind the discovery screen live on [Architecture](Architecture).
