Where the project is and where it's going. Last updated: 2026-11-07. The guiding belief: the app already has enough agents; the work that matters makes existing analysis easier to judge, easier to control, and easier to evaluate before adding execution.

The plan lives in three drop-downs: **Complete** (what already works), **Ongoing** (started, not finished), and **Future** (planned, parked, and explicitly ruled out). Release gates and research anchors sit at the bottom.

## Product rules

- Evidence before persuasion. Show freshness, missing inputs, disagreement, and risk adjustments beside every call.
- Keep confidence honest. It means evidence strength until historical results demonstrate calibration; it is not a probability of profit.
- Deterministic code owns money and limits. LLMs summarize evidence; the risk gate sizes and gates positions.
- Paper first, live never by accident. A recommendation and an order are separate user actions with a review step between them.
- Keep the current stack. FastAPI, SQLite, vanilla HTML/CSS/JS, and the installed dependencies cover the planned work.

<details>
<summary><b>✅ Complete</b> - everything shipped so far (37 items)</summary>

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
| P1.9 | Accuracy report: past calls vs realized 21-day performance | Done (2026-10-03; `scripts/accuracy.py` is the report, the page is an opt-in experiment) |
| P1.15 | Point-in-time fundamentals from SEC EDGAR (as filed) | Done (2026-10-12) |
| P1.17 | Settle every due decision, not only the analyzed ticker | Done (2026-10-14) |
| P2.1 | Direct paper-trading result loop | Done (2026-09-29) |
| P2.2 | Deployment and operational hardening: migrations with tested rollback, owner gate, backups, metrics | Done (2026-11-07) |
| P2.3 | Broker sync and failure hardening | Done (2026-10-14) |
| P2.4 | Autopilot expansion: cadence, budget, auto-exit rules, bear-market brake, webhooks | Done (2026-11-07) |
| P2.5 | In-app settings with OS-keychain secrets | Done (2026-10-01) |
| P2.6 | Browser notifications for finished sessions | Done (2026-10-01) |
| P2.8 | Concurrency and run-lifecycle hardening | Done (2026-10-14) |
| P2.9 | Decision-truth and grading fixes | Done (2026-10-03) |
| P2.11 | Local-safety hardening (first slice of P2.2) | Done (2026-10-20) |
| P2.13 | Drawdown brake memory: equity high-water mark | Done (2026-10-20) |
| P2.14 | Run speed: overlap the data phase, budget provider timeouts, time every agent | Done (2026-10-14) |
| P2.15 | CI gate: offline checks and lint on every push | Done (2026-10-20) |
| P2.18 | Bound runaway reasoning: MAX_TOKENS cap + configurable retry budget | Done (2026-10-23) |
| P2.12 | Simplify pass: dead code and duplication deleted | Done (2026-10-23) |
| P2.7 | Guided first-run onboarding with live validation and preflight | Done (2026-10-23); UI card removed 2026-10-24, setup is CLI-only |
| - | Settings full-coverage check: every setting round-trips exactly, API and web UI | Done (2026-10-23, owner-requested off-roadmap) |
| - | Incognito mode: market-only runs with no portfolio, no saving, no trading | Done (2026-10-04, user-requested off-roadmap) |
| - | UI pass: one shared UI layer, decision-first results, real charts | Done (2026-10-12, user-requested off-roadmap) |
| - | Autopilot candidate rotation: recent picks rest, held positions always lead the session | Done (2026-10-14, user-requested off-roadmap) |
| - | Backtest optimization sweep + paired-experiment fixes (per-decision net diffs; CLI crash) | Done (2026-10-21, off-roadmap maintenance) |

#### What shipped, in one breath

The core pipeline: six analysts (market regime included) research in parallel, a bull/bear debate faces a neutral judge at Max depth, and the manager issues a risk-gated BUY/HOLD/SELL with the full reasoning trail. Every call is graded against what the market actually did, and walk-forward backtests enforce holdout honesty with as-filed SEC EDGAR fundamentals. Search and export, Alpaca paper trading with scheduled autopilot, live-applied in-app settings with OS-keychain secrets, browser notifications, and a saves-nothing incognito mode complete the base. Later passes extended the edges:

- **UI pass (2026-10-12):** one shared UI layer with a drift-guard check suite, a decision-first results experience (verdict, evidence strength, and risk adjustments at a glance), and real charts for price context, equity versus SPY, and the graded-call record.
- **2026-10-14 hardening:** broker reconciliation sweeps that settle crashed submissions and flag drift, a wall-clock deadline with serialized order guards on every run, and a scheduled settle pass for every due decision. Autopilot also gained a rotating candidate shortlist with held positions first, so the session cap can never drop an open position's sell-or-hold check.
- **2026-10-21 backtest pass:** a one-knob-at-a-time mock sweep (six arms, shared cache, holdout split) whose untouched test period ranked the Max roster clearly ahead of Fast, plus paired-experiment fixes comparing per-decision net returns and surviving a CLI launch.
- **2026-10-23 quick-wins pass:** a MAX_TOKENS cap plus a configurable retry budget, an autopilot deployment budget, bear-market brake, and per-session webhook, ~120 lines of verified-dead code deleted, and a first-run Get-set-up card removed again on 2026-10-24 (setup is the CLI wizard, see P2.7).
- **2026-10-24 forecast passes:** Bako (TimesFM price predictions, 100 free calls/day) is now the single hosted forecast link after TSFM.ai's host went dark and the metered TimeGPT was removed. Calendar-day rows map onto trading-day horizons honestly (a 5-day call used to read the roughly 3-day row), the long-term outlook rose from 21 to 63 trading days, a direct multi-step ridge model reports its out-of-sample skill, and the forecast curve is drawn on the price chart. LLM-only installs are fully populated too, with the sentiment agent reading a deterministic price/volume crowd proxy when no social source is configured.

#### Item details

**P2.3 Broker sync and failure hardening (done 2026-10-14).** A startup sweep plus an interval sweep (`BROKER_SYNC_INTERVAL_MINUTES`, default 15) refresh every non-terminal local order against Alpaca by client order id, settling rows a crash left `pending_submit` or `unknown`, recording partial fills, and always recovering before the automation loop submits anything new. Each sweep also diffs Alpaca's open orders against the local set and surfaces foreign orders as an out-of-sync banner, with `GET /api/broker/sync` capping polling tabs at one broker hit per minute. Read paths retry rate limits, 5xx, and network drops with a short backoff, while auth and validation errors fail immediately.

Verified by the new check_broker_sync group and the whole suite including the browser smoke.

**P2.8 Concurrency and run-lifecycle hardening (done 2026-10-14).** One pass over the 2026-10-03 audit findings: autopilot sessions take a real `asyncio.Lock` before any network call (the old boolean was set only after three network calls), `submit_order` holds a lock across the dedupe and daily-cap checks, and every BUY re-checks positions at order time. Every run has a wall-clock deadline (`RUN_TIMEOUT_MINUTES`, default 30), and the last waiter on a shared in-flight analysis cancels it, so one zombie cannot wedge later runs. SSE reconnects replay from an event snapshot, finished runs leave memory once persisted, and a corrupt session row renders empty.

Verified by the new check_lifecycle group (5 concurrent submits yield exactly 1 POST and 4 conflicts) and the whole suite.

**P2.9 Decision-truth and grading fixes (done 2026-10-03).** One grading convention everywhere: entry is the last close on or before the decision date, exit the first close on or after the horizon target (weekend and holiday targets walk forward, so 1-2 day horizons mature), with the close helpers owned by `app/memory.py` and imported by the backtest harness so live and replay grading cannot drift. Manager decisions must parse exactly ("DO NOT BUY" is a parse failure) and failed parses are never recorded, so phantom HOLDs stop polluting the track record. Confidence is bounded to 0-1, SELL exits invert the alpha sign, the analysis cache key includes the risk settings, and `uv run python scripts/accuracy.py` back-fills previously ungradeable calls.

Verified by all 24 offline check groups and the browser smoke.

**P2.11 Local-safety hardening, first slice of P2.2 (done 2026-10-20).** Four closes from the 2026-10-03 audit. The local-only guard rejects a non-loopback socket peer, the one check header tricks cannot spoof, which stays defense in depth while the bind is 127.0.0.1. `llm_base_url` is validated at every entrance: Settings and the LLM client reject plain-http remote URLs (the API key would travel in cleartext), while https and loopback http stay allowed for local providers like Ollama or vLLM. The news, sentiment, bull, bear, and judge prompts carry the manager's prompt-injection fence, and run detail, cancel, and chat enforce X-Client-ID ownership, so a foreign tab gets the same 404 a missing run gets.

**P2.2 Deployment and operational hardening (done 2026-11-07).** The shared-deployment gate closed in four slices. `app/migrations.py` versions schema changes on `PRAGMA user_version`, every step carrying an up and a down, startup applies the pending ones after the module inits, and check_migrations walks a scratch database through upgrade, rollback to zero (data intact, the new column gone), and re-upgrade, so rollback is a tested path rather than a restore from hope. Owner isolation: setting `OWNER_TOKEN` puts every page and API call behind the token, via the X-Owner-Token header for scripts or the session cookie the /login page hands the browser, with a brute-force brake on the login endpoint; unset keeps the loopback-only posture unchanged. Backups: one consistent SQLite online-backup snapshot at startup and every `BACKUP_INTERVAL_HOURS` (0 = off), the newest `BACKUP_KEEP` kept, `GET /api/backups` to list and `POST /api/backups` to run one on demand, and only files the module itself named are ever pruned. Metrics: `GET /api/metrics` returns one read-only snapshot of app version and uptime, database path, size and schema version, run, order, and decision counts, automation state, broker sync, and backups. Verified by the new check_migrations, check_owner_gate, check_backups, and check_metrics groups.

**P2.4 Autopilot expansion (done 2026-11-07).** Session cadence is the minutes-between-sessions setting, live-editable in-app (15 minutes to a week). Portfolio budget (2026-10-23): BUYs stop once autopilot's net deployed notional (its non-rejected buys minus its filled sells, attributed through the automation-owned runs) passes `AUTOMATION_MAX_DEPLOYED_PCT` of equity, and never take cash below `AUTOMATION_CASH_FLOOR_PCT`; the defaults leave only the global risk gate. Bear-market brake (2026-10-23): when SPY sits below its 200-day average (one read per session, unknown data failing open), sessions still research and still exit, but BUY submissions are recorded as braked. Webhooks (2026-10-23): one plain-text POST per finished session to `WEBHOOK_URL`; the browser-notification slice shipped in P2.6. Auto-exit rules (2026-11-07, the last slice): a price-only sweep between sessions, no LLM involved, evaluates every open position against stop-loss, take-profit, and max-hold and submits full exits through broker.submit_exit_order, the guarded sibling that keeps every broker guard except the decision-match checks a price-only exit cannot have; one attempt per position and reason per UTC day, recorded before the order goes out, with the rule name on the order row (`broker_orders.note`) and today's attempts in the automation status API. The rule settings are `AUTOMATION_EXIT_ENABLED`, `AUTOMATION_EXIT_STOP_LOSS_PCT`, `AUTOMATION_EXIT_TAKE_PROFIT_PCT`, and `AUTOMATION_EXIT_MAX_HOLD_DAYS`, all off by default.

Verified by new sections in check_settings, check_run_controls, and check_chat, plus the whole suite.

**P2.13 Drawdown brake memory: equity high-water mark (done 2026-10-20).** A local `equity_hwm` row plus a gate swap: every successful paper-account read ratchets the mark upward through one atomic upsert that never fails the read it rides on, and the risk gate halts BUYs when equity sits past `MAX_DRAWDOWN_PCT` below the mark, fixing the old open-positions-only view that went blind when a losing SELL settled. Alpaca cannot source this figure (`realized_pl` is today-only, `last_equity` is yesterday's close). Deposits and withdrawals re-baseline via `POST /api/broker/equity-mark/reset`, shown in a portfolio Drawdown baseline card.

Verified by new check_risk and check_broker_sync sections and the whole suite.

**P2.14 Run speed: overlap the data phase, budget provider timeouts, time every agent (done 2026-10-14).** One scheduling pass with identical decisions: `get_stock_data` starts the hosted forecast the moment price history lands, the Olostep news fallback starts as soon as Finnhub comes back empty, and the TimeGPT-then-TSFM chain moved into `market_data.get_hosted_forecast` so backtests replay it unchanged. Olostep calls dropped from 45s to a 20s cap (`OLOSTEP_TIMEOUT`), every yfinance call gained a hard cap through a `wait_for` wrapper that degrades on timeout, and `get_market_context` is cached five minutes so the indices download once per run. Every stage's wall time lands in `StockAnalysis.stage_timings_s`, with over-budget stages logging a warning.

Verified by the new check_run_speed group and the whole suite including the browser smoke.

**P1.15 Point-in-time fundamentals from SEC EDGAR (as filed) (done 2026-10-12).** The keyless as-filed vendor `app/tools/sec_edgar.py` plus a `sec_edgar` mode in `build_snapshot` (CLI: `--sec-edgar-fundamentals`), so the fundamental analyst runs in replays. SEC records the filing date of every figure, so a replay dated T reads statements exactly as they stood that day: an ended but unfiled period is not served, and a later-restated figure still reads as first reported. Current-vintage exclusion stays the default, and the loud look-ahead flag stays on the `current` opt-in path.

Verified by the backtest check group and a live two-ticker Max-depth replay against real EDGAR data.

**P1.17 Settle every due decision, not only the analyzed ticker (done 2026-10-14).** A scheduled settle pass: the accuracy sweep became a reusable `memory.settle_pending()` that grades every decision whose horizon window has closed, so a call on a ticker that never gets analyzed again still reaches the track record, the P1.1 calibration, and the cross-ticker lessons. It runs from a sleep-first background loop every `MEMORY_SETTLE_INTERVAL_MINUTES` (default 60) and before every Accuracy page read, with grading rules still owned by `app/memory.py`.

Verified by new check_memory sections and the whole suite.

**P2.15 CI gate: offline checks and lint on every push (done 2026-10-20).** `.github/workflows/ci.yml` runs `ruff` (the default E4/E7/E9/F selection pinned in pyproject, 16 pre-existing violations fixed) and the offline check suite on Python 3.12 and 3.13 from a lockfile-frozen clean install, for every push to main and every pull request. The runner gained `uv run test offline`, everything except the browser smoke, which needs a system Chromium and flakes enough to cry wolf in a gate (`uv run test all` stays the local ship gate). `scripts/check_imports.py` joined as the clean-install smoke, and standing the gate up immediately caught check_analysis_cache reading tables it never created, now fixed with a self-initialized temp DB.

**P2.18 Bound runaway reasoning: MAX_TOKENS cap + configurable retry budget (done 2026-10-23).** Two settings on the LLM endpoint, both defaulting to today's behaviour. `MAX_TOKENS` forwards to every provider through the one LLM client builder all roles, per-agent overrides, and chat share (0 = the provider's own default), capping a model that would ramble until timeout. `LLM_MAX_RETRIES` makes the smart-retry budget configurable: default 2 keeps the 429/5xx ladder plus one corrective retry for malformed output, 0 fails fast, and the backoff steps (1s, 4s, 16s, capped 60s) extend as the budget grows. Both live-editable in Settings, verified by new check_llm_reliability sections.

**P2.12 Simplify pass (done 2026-10-23).** The 2026-10-03 audit list, verified item by item before deletion: dead rebuttal branches in bull and bear, `manager.to_result` (zero callers), the `DISPLAY` constant in all ten agent modules, `EQUITY_PERIODS`, `models.Signal`, and stale DEBATE_ROUNDS wording. Deduplicated: analyst `to_result` copies into shared `analyst_result` / `scored_result` builders, six SQLite `_connect` copies into `app/db.connect`, and hand-rolled Pearson correlation and log-linear OLS into `statistics.correlation` / `statistics.linear_regression`. Three audit items were skipped as no longer true (`revalidate_assets` became the documented freshness mechanism, the AGENTS_BY_DEPTH counts are current, the JS helpers were already consolidated into ui.js). Net -120 lines.

**P2.7 Guided first-run onboarding (done 2026-10-23; UI card removed 2026-10-24).** `GET /api/onboarding` reported what a fresh profile was missing (the LLM key, the Alpaca paper keys, optional provider keys) plus a preflight checklist mirroring the autopilot gate ladder, and the home page answered with a skippable Get-set-up card whose Test buttons pinged `/api/onboarding/validate/llm` (a capped one-token ping through a throwaway client) and `/validate/alpaca`, and whose Skip recorded a flag row that Settings reset cleared. The owner removed the card on 2026-10-24 because it kept nagging profiles whose keys come from `.env`, which its configured-gates do not count. First-run setup is the `uv run setup` wizard only, and the `/api/onboarding` endpoints, card assets, and check_onboarding group are deleted.

**Settings full-coverage check (done 2026-10-23, owner-requested).** One question for the whole settings surface: did the change apply exactly? check_settings walks every field in the spec, no samples: each non-secret field saves a probe inside its bounds and must apply and read back exactly, a missing spec field fails, every secret saves and reports configured, and reset restores every `.env` default. The browser smoke covers the web UI leg, with every expected field's data-name input in the DOM and a real int-and-bool save applying exactly what was typed.

</details>

<details>
<summary><b>🚧 Ongoing</b> - started, not finished (0 items)</summary>

Nothing is in progress right now. The next planned work lives under Future.

</details>

<details>
<summary><b>🔭 Future</b> - planned, parked, and ruled out (11 items)</summary>

| Item | Outcome | Status |
|---|---|---|
| P1.14 | TradingView analysis as optional research evidence | Future (feasibility review first) |
| P2.10 | Performance pass: history decode, caches, SQLite | Planned (2026-10-03 audit) |
| P1.16 | Regional benchmarks and multi-market tickers | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.16 | Data breadth: FRED macro and insider transactions | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.17 | Resume an interrupted run from the last completed agent | Planned (2026-10-12, from the TradingAgents comparison) |
| P2.20 | Desktop app for Windows and Linux | Planned (2026-10-22, owner-requested) |
| P2.21 | Layered decision memory: decay, scored retrieval, reflections | Planned (2026-10-22, owner-requested) |
| P2.22 | Cross-platform security and secrets: Windows, macOS, Linux | Planned (2026-10-22, owner-requested) |
| P2.23 | Security hardening pass: rebinding regression test, headers, redaction check, CI supply-chain gate | Planned (2026-10-22, owner-requested) |
| P2.19 | Local Chronos-2 forecast provider: drop the metered TimeGPT dependency | Dormant (2026-10-13, owner call: no local forecasting in the app) |
| P1.8 | Drop the CrewAI layer | Done in v0.3.0 (2026-10-27: replaced with the OpenAI Agents SDK) |

#### Planned, in detail

**P1.14 TradingView analysis (future).** Explore adding TradingView technical analysis to each ticker's research: indicator summaries, timeframe-specific signals, and chart context, with source, timestamp, and timeframe visible beside the evidence. Supported signals would feed the existing technical analyst and manager brief, with agreement or disagreement shown beside them. First verify integration options, data availability, licensing, and access requirements, then select the smallest viable integration. Optional by design, it must improve graded outcomes to expand, and nothing is implemented yet.

**P2.10 Performance pass (after P1.13).** History reads decode every saved run's results JSON through Pydantic on every call, and the market-regime context downloads four times per ticker per run with no cache. One pass fixes it: decode only the summary fields the listing needs (decision, error, cost, tokens), a shared newest-analysis query with early exit, TTL caches for index downloads and close series (SPY once per run), a stable analysis cache key with eviction, WAL mode plus busy_timeout on every SQLite connection (concurrent writes currently drop decision rows silently), one shared httpx client, and deferred yfinance/alpaca imports.

**P1.16 Regional benchmarks and multi-market tickers.** Alpha is graded against SPY everywhere (`app/memory.py`, `scripts/benchmark.py`, `app/accuracy.py`), which is wrong for any non-US listing and adds FX drift to the scorecard. The fix is a benchmark resolver (exchange suffix -> regional index, e.g. `^NSEI`, `^N225`, `^HSI`, `^FTSE`, `^GSPTSE`, `^AXJO`, `^BSESN`) that memory, accuracy, and the benchmark script route through, configurable even for US-only use. Pair it with exchange-suffixed tickers so Hong Kong, Tokyo, London, India, A-share, and crypto tickers resolve correctly, and promote nothing multi-market until the P1.2 holdout harness can score it.

**P2.16 Data breadth: FRED macro and insider transactions.** The market-regime analyst reads indices, VIX, and the 10-year yield only, and the fundamental analyst sees a metrics snapshot. Add a keyless FRED macro vendor (CPI, policy rate, unemployment) and an insider-transactions input, each optional and degrading to today's behaviour when unavailable. Both are current-vintage by nature, so a replay must withhold them before their print dates.

**P2.17 Resume an interrupted run from the last completed agent.** Interrupted runs are saved and reopenable today, but a re-run re-executes every agent. The fix: persist each agent's completed result as it lands and let a resume re-run only the missing or failed slots, reusing the durable `analysis_runs` row and the SSE replay and clearing the checkpoint at completion. A long Max-depth run that fails at the manager then stops repaying for the six researchers it already finished.

**P2.20 Desktop app for Windows and Linux.** One installer per platform, the server starting on launch, the UI in its own window, no terminal and no browser tab. The FastAPI core, SQLite storage, and vanilla web UI stay unchanged (Product rules: keep the current stack), so the work is the shell, packaging, and an update path, staying local-only. Start with a feasibility review of the smallest shell covering both platforms without adding a frontend build step.

**P2.21 Layered decision memory: decay, scored retrieval, reflections.** Upgrade the lesson store into layered memory in the FinMem shape (arXiv 2311.13743), as pure data and prompt work inside the existing memory module with no new dependencies. Short-term memory holds this run's evidence, an intermediate layer holds recent graded calls, and a deep layer holds lessons that survived repeated grading. Each layer carries its own decay rate, retrieval scores candidates by recency, relevance, and importance so the manager brief carries the few events that matter, and a reflection after each graded outcome explains what the evidence got wrong. Only reflections that keep proving out promote to the deep layer.

**P2.22 Cross-platform security and secrets: Windows, macOS, Linux.** Keys live in the OS keychain via keyring today, mapping to Windows Credential Manager, macOS Keychain, and Linux Secret Service, but headless Linux (servers, containers) often has no secret service at all. Add a documented fallback for those environments (an encrypted secrets file or injected environment, clearly scoped, never committed), verify each backend on all three operating systems, and run a general security pass over the whole surface (local bind and peer guards, header checks, the P2.2 deployment boundary).

**P2.23 Security hardening pass (OWASP-informed).** A focused pass that keeps the local-only posture and closes the gaps a 2026 review would flag:

- A DNS-rebinding regression test. The P2.11 Host and Origin guards already block the classic rebinding vector behind the 2025 MCP SDK CVE, and a dedicated check keeps it that way by replaying attacker Host headers (foreign domains, numeric-IP variants, port tricks) against every route.
- Security headers on every response: a strict CSP, X-Content-Type-Options, X-Frame-Options, Referrer-Policy. Cheap here because the UI is one-origin vanilla JS.
- A secrets-never-logged guarantee (OWASP LLM02, Sensitive Information Disclosure): a check asserts key values never appear in logs, run reports, SSE events, or error text.
- A CI supply-chain gate: pip-audit for known dependency CVEs plus secret scanning on every push, beside the existing ruff and offline checks.
- Light per-endpoint rate limits on the local API to bound resource exhaustion (OWASP Unbounded Consumption, with the LLM side of the same risk already bounded by P2.18).

#### Parked

**P2.19 Local Chronos-2 forecast provider (dormant 2026-10-13, owner call).** The Nixtla quota ran dry mid-October, motivating a quota-free local link, and a complete implementation was built and verified on 2026-10-13 (branch `feat/local-chronos2-forecast`, commit `3579904`): `get_local_chronos_forecast` running Amazon Chronos-2 on CPU through an optional `chronos` extra, a `FORECAST_PROVIDER` setting (`auto` | `nixtla` | `chronos` | `local`), UI labels, stubbed-model units, and a live SPY smoke (0.1s warm inference). The owner then decided against any local time-series model in the app, so the code was stripped from the branch tip and the item parked. Nothing local remains: the chain is Bako TimesFM (the only hosted link since 2026-10-24, when the owner dropped both TimeGPT and TSFM.ai), then the trend model, and backtests blank the hosted key. To revive: `git checkout 3579904 -- app/tools/market_data.py app/workflow.py app/config.py app/settings_store.py .env.example static/js/render.js app/agents/forecast.py app/quality.py app/main.py scripts/check_quick_wins.py pyproject.toml`, then re-add the `uv sync --extra chronos` step and the backtest guard (`settings.forecast_provider = "local"`). If revived, it must stay out of `auto`: a torch model reachable from the default chain executes inside the offline checks and wrecks their timing.

#### Explicitly deferred

- Local time-series forecasting (P2.19): the owner wants no local forecasting model anywhere in the app; see the parked note above for the preserved implementation and the revival recipe.
- Dropping the CrewAI layer (owner decision 2026-10-01 was to keep it; superseded 2026-10-27, done in v0.3.0): the measured case for a swap existed all along, since the eight agents are prompt-only calls over precomputed data exercising no tools, delegation, or memory features, with a heavy dependency tree and a hidden second LLM call on malformed JSON. What kept it was the agent abstraction, LiteLLM provider routing, the path to real tool use later, and the "powered by CrewAI" identity. The swap to the OpenAI Agents SDK kept the prompts and the decisions identical (live A/B: 0/6 decision flips, prompt tokens flat, runs ~32% cheaper) while cutting the venv from 959 MB to 308 MB.
- More analyst personas: measure the six current researchers first (per-component attribution and cost awareness, arXiv 2603.27539).
- More debate rounds beyond round one plus the judge: only ship if the paired holdout experiment wins.
- Trader risk personalities: if ever explored, add personality as a paired-experiment dimension and let the holdout verdict decide.
- Live chain-of-thought UI: the current optional token stream should stay off by default.
- Real-money trading or unattended orders: outside this educational project's safety boundary.
- Gamified streaks, confetti, leaderboards, and pressure notifications: they do not improve decision quality (see the [SEC digital engagement statement](https://www.sec.gov/newsroom/speeches-statements/gensler-dep-request-comment)).
- A frontend framework migration: revisit only when vanilla code blocks a measured product need.
- TypeSafe Jev integration: researched 2026-09-23 and parked; the strongest fit was claim verification beside the risk flags, but at single-user scale the savings are pennies. Revisit when per-judgment cost matters or the verification feature is wanted.
- Tool-calling agents that fetch their own data (TradingAgents runs analysts over tools with a `max_tool_rounds` cap): this project pre-fetches data and passes a deterministic payload, which is cheaper, faster, and immune to hallucinated tool calls (the upstream changelog is mostly tool-signature and wrong-symbol fixes). Keep the payload design unless adaptive fetching shows a measured edge in the paired harness.
- Five-tier rating (Buy / Overweight / Hold / Underweight / Sell): the risk gate, sizing, and paper-order path are built on ternary BUY/HOLD/SELL, and the track record is graded on direction. Keep ternary unless a paired experiment shows the extra tiers change graded outcomes.
- A CLI-first headless surface and a LangGraph rewrite: the web UI, SSE stream, and scheduled autopilot already cover unattended runs, and the framework is freshly settled on the OpenAI Agents SDK (v0.3.0), so a second rewrite would need a measured win.

</details>

## Release gates

| Release | Must be true |
|---|---|
| Trustworthy research | P0 complete; freshness, coverage, cancellation, keyboard, and mobile checks pass |
| Evidence-based logic | P1.1 and P1.2 complete; a holdout report with baselines and sample sizes exists |
| Paper execution | P1.3, P2.1, P2.3, and P2.8 complete; duplicate, partial-fill, rejection, cancel, sync, and concurrent-order tests pass |
| Shared deployment | P2.2 complete; owner isolation and migration rollback are tested (met 2026-11-07) |

## Research anchors

What the TradingAgents paper (arXiv 2412.20138) actually supports, and what it does not:

- **Debate, reflection, and risk oversight are the load-bearing parts.** The deterministic risk gate is this project's testable stand-in for the paper's risk team, extended to concentration (P1.3).
- **The paper's headline numbers are not a benchmark to chase.** Three months, three tickers, and Sharpe figures the authors themselves flag as window artifacts. This is why the backtest harness refuses current-vintage fundamentals, demands baselines, holdouts, and bootstrap intervals, and why nothing is promoted on a thin sample.
- **Look-ahead is the known failure mode of LLM agent backtests** (Profit Mirage, arXiv 2510.07920; Look-Ahead-Bench, arXiv 2601.13770; Summoning the Oracle, arXiv 2605.24564). The point-in-time defaults and the memorization-risk flag on real-LLM replays stay exactly as strict as they are.
- **Per-component attribution and cost awareness** (arXiv 2603.27539) are the instruments for judging additions; the paired harness and the per-run cost estimate exist for that reason.
- **The OWASP Top 10 for LLM Applications (2026 edition)** maps onto this app's design: prompt injection leads the list (the P2.11 fences), sensitive information disclosure is second (keychain storage plus the P2.23 secrets-never-logged guarantee), excessive agency is third (the deterministic risk gate owns money; the LLM only summarizes), and unbounded consumption sixth (P2.18's token and retry budgets).
- **Live arenas are where agent evaluation now happens** (Agent Market Arena, arXiv 2510.11695). The paper-trading loop is this project's private version of the same instrument.

The momentum-score citations behind the discovery screen live on [Architecture](Architecture).
