# Roadmap

The roadmap moved here from `docs/ROADMAP.md` in the main repository; backtest reports it references stay in [`backtests/`](https://github.com/kingabzpro/BetterTradingAgents/tree/main/backtests).


Practical next steps for turning the current research demo into a trustworthy
decision workspace. Last updated: 2026-10-01.

This roadmap is ordered by user value and risk reduction, not novelty. The app
already has enough agents. The next releases should make existing analysis easier
to judge, easier to control, and easier to evaluate before adding execution.

## Product rules

- Evidence before persuasion. Show freshness, missing inputs, disagreement, and
  risk adjustments beside every call.
- Keep confidence honest. It means evidence strength until historical results
  demonstrate calibration; it is not a probability of profit.
- Deterministic code owns money and limits. LLMs summarize evidence; `app/risk.py`
  sizes and gates positions.
- Paper first, live never by accident. A recommendation and an order are separate
  user actions with a review step between them.
- Keep the current stack. FastAPI, SQLite, vanilla HTML/CSS/JS, and the installed
  dependencies cover the planned work.

## Current baseline

Already shipped:

- parallel technical, fundamental, news, sentiment, and forecast research
- bull/bear debate with an optional rebuttal round
- portfolio-aware deterministic sizing and exposure caps
- decision memory graded against realized returns and SPY
- walk-forward backtests, with current-vintage fundamentals clearly flagged
- per-role models, classified retries, and optional token streaming
- durable run history, reconnect recovery, per-ticker retry, and a one-hour
  analysis cache
- decision brief with trust state (ROADMAP P0.1): the manager's pre-gate call is
  preserved and shown beside the final risk-adjusted call, `would_upgrade_if` /
  `would_downgrade_if` conditions ship with every decision, a server-computed
  `data_quality` object reports data age, outlook-aware staleness, analyst
  coverage, and provider fallbacks, and the summary row shows a compact analyst
  signal split; cached results keep their original `as_of`
- run controls (ROADMAP P0.2): `POST /api/runs/{run_id}/cancel` stops a running
  analysis, keeps finished ticker results, persists a `cancelled` status that can
  never flip back to completed, and always emits one terminal
  `analysis_completed` event; the live view gets a Cancel button that becomes
  Run again / Analyze another after the run ends, and the Runs page offers
  one-click Rerun with the original tickers, outlook, and depth
- source links, data timestamps, provider labels, responsive result cards, and
  keyboard-visible focus styles
- responsive portfolio cards, skip navigation, semantic page landmarks,
  mobile-sized touch targets, and higher-contrast primary actions
- accessibility and small-screen completion pass (ROADMAP P0.3): outlook and
  depth selectors behave like native radio groups (one tab stop, arrow-key
  selection), Escape closes the evidence disclosure and manager chat and
  returns focus to the control that opened them, ticker-tag removal and CSV
  preview dismissal return focus instead of dropping it to the page, the
  per-agent status cells are no longer live regions (one polite announcement
  per finished ticker plus the run-level status), the icon-only tag remove
  button keeps its compact look but gains a 44 by 44 CSS-pixel hit area,
  `[role=button]` elements show visible keyboard focus, and the CSV preview
  table reflows into labeled cards on narrow screens; verified by
  `scripts/check_browser_smoke.py` (keyboard-only journey in a system
  Chromium, focus order, accessible names, and no page-level horizontal
  scrolling at 320 px and 640 px) plus the manual screen-reader protocol in
  `docs/ACCESSIBILITY.md`
- historical confidence calibration (ROADMAP P1.1): every recorded decision
  carries its scope (outlook, depth, manager model, policy version) and the
  manager's pre-gate call, evidence strength renders as Low/Moderate/Strong
  with the raw value secondary, each result card shows the bucket's real
  track record or `Track record unavailable` with its sample size
  (`CALIBRATION_MIN_OBSERVATIONS`, default 30), HOLD buckets report missed
  upside and avoided downside instead of an invented win rate, the manager
  emits `probability_beat_spy` against a frozen success event scored with a
  reliability table and Brier loss, and `uv run python -m app.calibration`
  regenerates the full report from SQLite with no LLM calls
- honest experiment and backtest workflow (ROADMAP P1.2): replays exclude
  current-vintage fundamentals by default (opt-in via
  `--allow-current-fundamentals` with a loud look-ahead warning), every
  report ships a reproducibility manifest (code revision, decision policy
  version, config, snapshot hashes, seeds), reports include all-HOLD,
  buy-and-hold, and deterministic-momentum baselines under identical costs,
  `--holdout` splits tune from untouched test dates with positioned sample
  sizes, bootstrap intervals, and promotion verdicts that refuse thin or
  inconclusive results, and `--paired` compares two runs differing in exactly
  one dimension (depth, rebuttals, forecast, sentiment, model) over a shared
  cache with a paired-difference interval
- portfolio concentration risk (ROADMAP P1.3): a sized BUY is checked against
  the holdings whose daily returns correlate with it at/above 0.7
  (`concentration_check` in `app/risk.py`, pure Python), and when the
  correlated group plus the suggested size would pass `MAX_CORRELATED_PCT`
  (default 25% of equity) the result carries a warning-only concentration
  flag with before/after exposure; missing price history reports
  `concentration unknown` instead of a clean pass, the `ConcentrationCheck`
  object carries `ok` / `high` / `unknown` (absent on pre-P1.3 results), and
  the result card renders the warning beside the risk flags
- estimated model cost per run (first slice of the P2.2 run metrics): every
  result carries a per-role `cost_estimate` priced against a dated list-price
  table (`app/cost.py`; `LLM_PRICE_IN`/`OUT` override for custom endpoints),
  shown on result cards, the run summary, and the Runs page, with `cost
  unknown` instead of a wrong number for unpriced models
- first-run onboarding: an interactive setup wizard (`uv run setup`, stdlib
  only, provider presets with verified endpoints, optional one-token key
  test) plus `uv run app` / `uv run test` entry points, and this wiki as the
  documentation home (deep guides moved out of the README)
- estimated model cost per run (first slice of the P2.2 run metrics): each
  result carries a `cost_estimate` priced per role from recorded token usage
  against a dated list-price table (`app/cost.py`; `LLM_PRICE_IN`/`OUT`
  override it for custom endpoints), result cards show a `Model cost` fact
  beside the token count, the summary panel totals the run, the Runs page
  shows each run's estimate, and a model with no known price renders `cost
  unknown` / a floor instead of a confident wrong number
- watchlist with decision-change tracking (ROADMAP P1.4): a SQLite-backed
  watchlist stores a baseline call per ticker (usually snapshotted from a
  saved run), and listing compares it to the newest completed reanalysis as
  `changed` / `no_change` / `not_reanalyzed` with decision and evidence-bucket
  movement, price move since the baseline against a live quote (never a fake
  zero), data age, and unresolved risk flags; `Analyze selected` / `Analyze
  all` stay under `MAX_TICKERS`, manual refresh only
- decision comparison and price context (ROADMAP P1.5): a shareable
  `/compare` view (selection held in the URL) lines up to three decisions on
  the same rows - final and manager call, evidence strength, analyst split,
  price, forecast, data age, risk flags, suggested size - with keyboard
  add/remove/reorder and columns stacked as labeled cards at 320 px; every
  expanded result gets a native-SVG six-month price-context chart whose
  analysis mark, current price, and estimate-labeled forecast are all also
  stated as text, and repeat analyses lead with a deterministic `What
  changed` summary (`app/changes.py`, structured fields only, never an LLM)
- Alpaca paper trading (ROADMAP P2.1): a paper-only Alpaca adapter
  (`app/broker.py`, official `alpaca-py` SDK with `paper=True` hardcoded, so no
  configuration can reach the live broker) turns finished BUY/SELL decisions
  into paper orders through an inline review step with an explicit
  "I reviewed this order" confirmation; the Portfolio page hosts the whole
  paper view: account summary, an equity curve, positions, the local order
  lifecycle with reconcile-on-read and cancel, per-order return since fill
  with alpha vs SPY, and a CSV download of the open positions; server-side
  caps cover per-order notional, daily order
  count, and decision freshness, a kill switch (`ALPACA_TRADING_ENABLED`)
  gates submissions, and credentials never leave the server or appear in any
  response, log, or error (`/trading` redirects to the Portfolio page)
- search, filters, and portable reports (ROADMAP P1.6): instant client-side
  search plus status, outlook, depth, decision, and date-range filters with
  newest/oldest sort on the Runs page, ticker search and sort by value,
  return, ticker, and age (direction toggle) on the Portfolio page; active
  filters render as removable chips with a Clear filters action, a distinct
  no-match state separate from the empty-account state, filter state is
  preserved in the URL, and the mobile toolbar collapses into a labeled
  disclosure that keeps the filter count visible; a `Print brief` action
  prints one decision (call, manager-to-risk change, evidence, conditions,
  sources, timestamps, disclaimer) on a light grayscale-safe sheet via print
  CSS with no navigation or controls, and exports cover one run as JSON from
  the existing run-detail response plus the visible portfolio rows as CSV,
  both through browser APIs with no new endpoints or libraries
- automated paper-trading sessions (autopilot base, `app/automation.py`,
  committed 2026-10-01): a background asyncio loop runs full research-and-trade
  sessions on a schedule with no human click; discovery candidates plus held
  tickers go through the ordinary pipeline, BUYs need the confidence bar and
  are never added to an existing position, SELLs only exit held positions,
  every order rides `broker.submit_order` so all manual-click guards still
  apply, and sessions persist with decisions, orders, and errors on the
  Portfolio page card with a persisted on/off toggle and a manual "run now"
- in-app settings with OS-keychain secrets (ROADMAP P2.5): a sidebar Settings
  page edits every `.env` value with live apply (no restart), secrets go to
  the OS credential vault via keyring and never touch the database or any API
  response, saved overrides live in SQLite on top of the `.env` defaults with
  a Reset action, and a drive-by guard middleware rejects non-loopback Host
  headers and cross-site Origin headers (see [Architecture](Architecture))
- browser notifications for finished autopilot sessions (ROADMAP P2.6): an
  opt-in Notification on the Trades page fires once per completed or failed
  session with a summary, deduped across reloads; skipped sessions stay
  silent

## Priority map

| Priority | Outcome | Area | Effort | Gate |
|---|---|---|---|---|
| P0.1 | Decision brief users can audit in seconds | UI/UX + API | M | Done (2026-09-08) |
| P0.2 | Cancel, rerun, and recover without guessing | UX + run logic | S | Done (2026-09-09) |
| P0.3 | Accessible, mobile-safe core journey | UI quality | S-M | Done (2026-09-09) |
| P1.1 | Historical confidence calibration | Logic + evaluation | M | Done (2026-09-09) |
| P1.2 | Honest experiment and backtest workflow | Evaluation | M | Done (2026-09-09) |
| P1.3 | Portfolio-level concentration risk | Risk logic + UI | M | Done (2026-09-23) |
| P1.4 | Watchlist and decision-change workflow | Product UX | M | Done (2026-09-25) |
| P1.5 | Compare decisions with visual price context | Product UX | M | Done (2026-09-25) |
| P1.6 | Find, filter, print, and export research | Workspace UX | S-M | Done (2026-09-27) |
| P1.7 | Deterministic market-regime context on every decision | Data + UI | S | Anytime after P0 |
| P1.8 | One direct LLM call per agent: drop the CrewAI layer | Run logic + dependencies | S-M | Before P2.2 metrics work |
| P2.1 | Direct paper-trading result loop | Integration | L | Done (2026-09-29) |
| P2.2 | Deployment and operational hardening | Platform | M | Before any shared deployment |
| P2.3 | Broker state stays in sync and fails loud | Broker + operations | M | With P2.2 |
| P2.4 | Autopilot expansion: auto-exit rules, bear-market brake, webhook notifications | Automation + broker | M | After the automated-sessions base lands |
| P2.5 | In-app settings with OS-keychain secrets, applied live | UX + config + security | S-M | Done (2026-10-01) |
| P2.6 | Browser notifications for finished autopilot sessions | UX | S | Done (2026-10-01) |
| P2.7 | Guided first-run onboarding in the web UI | UX + config | M | After P2.5 |

## P0 - Make today's analysis useful

### P0.1 Decision brief and trust state

**Status: complete (2026-09-08).** Shipped as `manager_decision` /
`manager_confidence` preserved beside the final risk-adjusted values, the
`DataQuality` object from `app/quality.py`, `would_upgrade_if` /
`would_downgrade_if` on the manager schema, the reworked summary row with
signal split and `Manager: BUY -> Final: HOLD` rendering, cached-result
badging, and `scripts/check_decision_brief.py`. Kept below for the record.

**Problem.** The summary table is compact, but users must open each result to learn
when the data was fetched, which inputs were missing, why analysts disagreed, and
whether the risk gate changed the manager's call. The model's original decision is
currently overwritten by the risk gate, so that change cannot be shown explicitly.

**Build.**

- Preserve `manager_decision` and `manager_confidence` on `StockAnalysis`, then keep
  `decision` and `confidence` as the final risk-adjusted values.
- Add a server-computed `data_quality` object: data timestamp, expected/available
  analysts, failed analysts, stale flag, and provider fallbacks. Define stale from
  the selected outlook, not one global threshold.
- Change the first visible result row to show: final call, evidence-strength label,
  current price, horizon, data age, analyst coverage, and a risk-adjusted badge.
- Put a compact signal split directly below it, such as `3 bullish / 1 neutral /
  1 bearish`. Derive it from existing analyst results; do not add an LLM call.
- Make the expanded brief follow one reading order: decision summary, risk changes,
  bull/bear disagreement, analyst evidence, sources, then prior outcomes.
- Add two structured manager fields, `would_upgrade_if` and `would_downgrade_if`,
  limited to conditions supported by the dossier. Label them as conditions, not
  alerts or guaranteed price levels.
- On cached results, show `cached` and the original `as_of` time. Never make a
  zero-second cache hit look like newly collected research.

**Acceptance.**

- A user can identify freshness, coverage, disagreement, and risk intervention
  without expanding a card.
- A manager BUY downgraded to HOLD renders `Manager: BUY -> Final: HOLD` with the
  exact deterministic risk flag.
- Old persisted runs still parse with safe defaults for every new field.
- The table remains readable at 360 px, 768 px, and 1440 px without horizontal page
  scrolling.

**Why now.** FINRA identifies inaccurate or misleading GenAI output presented as
fact as a decision-making risk. The UI should therefore make data provenance and
system intervention part of the primary result, not secondary detail
([FINRA 2026 GenAI guidance](https://www.finra.org/rules-guidance/guidance/reports/2026-finra-annual-regulatory-oversight-report/gen-ai)).

### P0.2 Run controls: cancel, rerun, and clear status

**Status: complete (2026-09-09).** Shipped as the `cancelled` run status in
`app/models.py`, `RunStore.cancel()` in `app/runs.py` (cancels the run's child
ticker tasks and any in-flight analysis it is the sole consumer of, then leaves
`_execute` to persist partial results and emit exactly one terminal
`analysis_completed`), `POST /api/runs/{run_id}/cancel`, the live view's Cancel
button with its Run again / Analyze another follow-ups, Runs-page Rerun links
that carry the original tickers, outlook, and depth, and
`scripts/check_run_controls.py`. Kept below for the record.

**Problem.** Runs survive navigation and individual failures can be retried, but a
user cannot cancel a slow or mistaken run. The backend also has no `cancelled`
state, and the history screen does not offer a one-click rerun with the same
outlook and depth.

**Build.**

- Retain the task created by `RunStore.create()` and add
  `POST /api/runs/{run_id}/cancel`.
- Add `cancelled` to run status models. Cancel child ticker tasks, persist the
  partial results, and always emit one terminal `analysis_completed` event.
- Add a visible Cancel button during a run. After completion, replace it with
  `Run again` and `Analyze another`; keep the original tickers, outlook, and depth.
- In Runs, add `Rerun` for completed/failed/cancelled items and explain partial
  results in plain text.
- Keep completed ticker results when the rest of a run is cancelled. Never record
  a decision for an interrupted ticker.
- Explain that cancellation stops this pipeline from advancing but may not revoke
  an LLM request already accepted by an external provider.

**Acceptance.**

- Cancel reaches a terminal UI state within one second after the server accepts it.
- Refreshing a cancelled run restores the same partial results and status.
- Repeated cancel requests are harmless, and a cancelled run cannot later flip to
  completed.
- One offline check covers cancellation during data fetch and during agent work.

### P0.3 Accessibility and small-screen completion pass

**Status: complete (2026-09-09).** Shipped as the radio-group keyboard model in
`static/js/options.js` (roving tabindex, arrow and Home/End selection), the
Escape-and-refocus handlers on result cards and the manager chat in
`static/js/render.js` / `static/js/chat.js`, focus recovery after ticker-tag
removal (`static/js/tickers.js`) and CSV preview dismissal
(`static/js/portfolio.js`), the shift from per-agent live regions to one
polite announcement per finished ticker (`static/js/events.js`), the 44 by 44
hit area on the icon-only tag remove button and visible focus for
`[role=button]` elements (`static/css/analysis.css`, `base.css`), CSV preview
table reflow (`static/css/portfolio.css`), the automated browser smoke test
`scripts/check_browser_smoke.py` (dev-only playwright dependency, launches a
system Edge/Chrome, no browser download), and the manual screen-reader
protocol on the wiki Accessibility page. Kept below for the record.

**Build.**

- Test the full keyboard path: add/remove ticker, select outlook/depth, start,
  cancel, open evidence, and retry.
- Announce meaningful state changes through the existing live regions, but do not
  announce every token or progress tick.
- Verify focus returns to the initiating control when disclosures or review panels
  close and moves to the results heading when a run finishes.
- Give every icon-only control a programmatic name and a minimum 44 by 44 CSS-pixel
  target where layout allows.
- Ensure tables reflow into labeled cards at narrow widths and that 200% text zoom
  does not hide actions or totals.
- Add one automated browser smoke test for the core journey plus a documented
  manual screen-reader check. Do not change frontend frameworks for this work.

**Acceptance.** The home, results, runs, and portfolio journeys work without a
mouse; focus is always visible; status changes are announced once; no core action
is lost at 320 CSS pixels or 200% zoom.

W3C's guidance specifically calls for visible keyboard focus and programmatic
status messages, including progress and completion updates
([focus visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html),
[status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)).

## P1 - Prove and improve the logic

### P1.1 Calibrate confidence from outcomes

**Status: complete (2026-09-09).** Shipped as the evidence-strength labels
(Low/Moderate/Strong first, raw value second) with a per-card track-record
line fed by `GET /api/calibration`, the `Track record unavailable` gate
(`CALIBRATION_MIN_OBSERVATIONS`, default 30, sample size always shown), the
calibration provenance columns on every recorded decision (outlook, depth,
manager model, `policy_version` `2026-09-a`, frozen `success_event`), the new
`probability_beat_spy` manager field scored with a reliability table and Brier
loss, and the one-command SQLite report `uv run python -m app.calibration`
plus `scripts/check_calibration.py`. Kept below for the record.

**Problem.** Manager confidence is model-authored evidence strength. A value such as
`0.72` has not been shown to mean a 72% win rate, yet numeric percentages can imply
that precision.

**Build.**

- Keep the UI label `evidence strength`; use Low/Moderate/Strong as the primary
  display and the raw value as secondary detail.
- Add an evaluation query over mature decisions grouped by decision, outlook,
  depth, model, and confidence bucket. For BUY/SELL, return directional hit rate,
  positive-alpha rate, mean alpha, and median alpha. For HOLD, show missed upside
  and avoided downside instead of inventing a win rate. Always return sample size.
- Show `Track record unavailable` until a bucket has enough mature observations.
  Use a configurable minimum, default 30, and always show `n`.
- Add a manager probability field only after its success event and horizon are
  frozen in the schema. Score it with a reliability table and Brier loss; do not
  relabel existing confidence.
- Version decision policy and prompt configuration in every recorded decision so
  outcomes from materially different systems are not pooled silently.

**Acceptance.** No screen calls model confidence a probability. Historical rates
always show their sample size and configuration scope. A calibration report can be
regenerated from SQLite with one command and no LLM calls.

Reliability diagrams compare predicted probabilities with observed frequencies,
while proper scores such as Brier loss assess probabilistic predictions
([scikit-learn calibration guide](https://scikit-learn.org/stable/modules/calibration.html)).

### P1.2 Honest experiment and backtest workflow

**Status: complete (2026-09-09).** Shipped as fundamentals-excluded-by-default
replays (`app/backtest/data.py` strips them from cached snapshots too;
`--allow-current-fundamentals` opts back in with a large report warning), the
reproducibility manifest beside every report (`app/backtest/manifest.py`:
code revision, decision policy version, config, per-snapshot hashes, seeds),
the baselines block (all-HOLD, per-ticker buy-and-hold, deterministic
momentum under the same costs), the `--holdout` tune/test split with
positioned sample sizes, 95% bootstrap intervals for mean alpha, and plain
promotion verdicts, the one-change `--paired` mode (depth, rebuttals,
forecast, sentiment, model; shared cache/dates/costs/seed; paired difference
CI) in `app/backtest/experiments.py`, and the extended
`scripts/check_backtest.py`. `backtests/report-holdout.md` is the
committed holdout report (generated offline from the warm cache) and its
verdict honestly reports the sample as too small to promote. Kept below for
the record.

**Problem.** The harness can replay decisions, but current-vintage fundamentals
leak later information into historical runs. It also lacks a fixed comparison
matrix, an untouched test period, and uncertainty around reported metrics. Tuning
debate depth on the same dates used for the headline result would overfit the demo.

**Build.**

- Make the honest default exclude the fundamental analyst from historical replay
  when point-in-time fundamentals are unavailable. Keep current-vintage data only
  behind `--allow-current-fundamentals`, with a large report warning.
- Persist a manifest beside each report: code revision, model/provider, prompt
  version, ticker universe, dates, costs, data snapshot hashes, and random seeds.
- Add simple baselines: all HOLD, buy-and-hold, and the existing deterministic
  discovery momentum score. A multi-agent result must beat a cheap baseline to
  justify its extra cost.
- Add paired experiment mode for exactly one change at a time: depth, rebuttals,
  forecast, sentiment, or model. Reuse the same cached snapshots.
- Split date ranges into tune and untouched test periods. Report sample size and a
  bootstrap interval for mean alpha; avoid promoting a winner when intervals are
  too wide or fewer than 30 positioned decisions exist.
- Move debate-depth tuning here. Do not set `DEBATE_ROUNDS=3` merely because one
  backtest has a higher Sharpe ratio.

**Acceptance.** The same manifest and cache reproduce the same mock report. Default
reports contain no current-vintage fundamentals. Every comparison states the
baseline, holdout dates, sample size, costs, and uncertainty.

### P1.3 Portfolio-level concentration risk

**Status: complete (2026-09-23).** Shipped as the deterministic correlation
helpers and `concentration_check` in `app/risk.py` (Pearson correlation of
daily returns at or above 0.7 over at least 20 overlapping observations; no
risk-agent LLM and no new numerical dependency), the correlated-group cap
`MAX_CORRELATED_PCT` (default 25% of equity), a warning-only flag with
before/after exposure appended to `risk_flags`, the `ConcentrationCheck`
object on `StockAnalysis` (`status` of `ok` / `high` / `unknown`; `None` = not
checked, so pre-P1.3 results render nothing), held-ticker closes fetched once
per run and shared across tickers (`fetch_held_closes` in `app/workflow.py`,
wired in `app/runs.py`), the Concentration warning / Concentration unknown
block beside the risk flags in `static/js/render.js`, and the concentration
tests in `scripts/check_risk.py` plus UI-hook checks in
`scripts/check_trust_ui.py`. Missing price history reports `unknown`, never a
clean pass. The configurable sector-cap brake stays open for a later pass: it
needs a sector data source the app does not have today, and the correlation
warning alone satisfies the acceptance line. Kept below for the record.

**Problem.** Current risk rules cap each ticker, total invested capital, and cash,
but five highly correlated technology positions can pass those limits while still
behaving like one concentrated bet.

**Evidence.** TradingAgents credits its dedicated risk-management team as
"pivotal" for mitigating risk; this project keeps that oversight deterministic
(`app/risk.py`, no risk-agent LLM), so the paper's finding is an argument for
finishing this item before any execution path, not for adding a risk persona.

**Build.**

- Extend the deterministic risk snapshot with sector concentration, largest-name
  concentration, and 60-day return correlation among priced holdings.
- Before a demo buy, calculate and show portfolio exposure before and after the
  proposed position.
- Add two explainable brakes: a configurable sector cap and a correlated-exposure
  warning. Start warnings-only, measure frequency, then enable blocking only if
  tests show sensible behavior.
- Treat missing prices or insufficient history as `unknown`, never zero risk.
- Keep the calculation in `app/risk.py`; no risk-agent LLM and no new numerical
  dependency are needed for the first version.

**Acceptance.** Adding a stock highly correlated with the largest holding produces
an explicit warning and before/after exposure. Missing market data cannot lower the
reported risk. Existing ticker and cash caps remain intact.

Diversification can reduce overall portfolio risk, including concentration within
an asset class ([Investor.gov diversification guide](https://www.investor.gov/additional-resources/general-resources/publications-research/info-sheets/beginners-guide-asset)).

### P1.4 Watchlist and change detection

**Status: complete (2026-09-25).** Shipped as the `watchlist` table in
`app/watchlist.py` (baseline `WatchlistCall` snapshotted from a saved run,
compared against the newest completed reanalysis), the `/watchlist` page with
`Analyze selected` / `Analyze all`, "Save to watchlist" on finished result
cards, and `scripts/check_watchlist.py`. Kept below for the record.

**Build.**

- Let users save a result or discovery candidate to a SQLite-backed watchlist with
  an optional note and preferred outlook/depth.
- Show last call, current call, decision change, evidence-strength change, price
  move since analysis, data age, and unresolved risk flags.
- Provide `Analyze selected` and `Analyze all`, still subject to `MAX_TICKERS`.
- Start with manual refresh. Add scheduled analysis, email, or push notifications
  only after users demonstrate that manual watchlists are useful.

**Acceptance.** A saved ticker survives restart, links to its last comparable run,
and distinguishes `no change` from `not reanalyzed`.

### P1.5 Decision comparison and price context

**Status: complete (2026-09-25).** Shipped as `/compare` with URL-held
selection and keyboard add/remove/reorder (`static/js/compare.js`, subgrid
columns that stack as labeled cards at 320 px), the native-SVG price-context
chart with its text summary (`static/js/price-chart.js`,
`GET /api/price-history/{ticker}`), the deterministic `what_changed` diff
attached at analysis finalize (`app/changes.py`, `PreviousCall` on
`StockAnalysis`), Compare actions on result cards and run-history items, and
`scripts/check_compare.py`; verified at 1440 px and 320 px by
`scripts/check_browser_smoke.py`. Kept below for the record.

**Problem.** Results are easy to inspect one at a time, but users cannot compare
several calls on the same dimensions or see where a decision sits within recent
price movement. That makes differences between candidates and changes between
runs harder to judge than they need to be.

**Build.**

- Add a Compare action to completed result cards and run-history items. Compare up
  to three ticker decisions using the same rows: final and manager call, evidence
  strength, analyst split, price, forecast, data age, risk flags, and suggested
  size.
- Add a compact six-month price-context chart to each expanded result. Mark the
  analysis price and date, current price, and forecast as an estimate. Use native
  SVG and the existing market-history data; do not add a charting dependency.
- For repeat analyses, lead with a `What changed` summary derived from structured
  fields: decision, evidence strength, analyst signals, forecast, data freshness,
  and risk flags. Do not ask an LLM to rediscover these differences.
- Keep comparison state in the URL so a view can be refreshed or shared locally.
  On narrow screens, stack comparison columns as labeled cards rather than
  shrinking text or introducing page-level horizontal scrolling.
- Give the chart a concise text summary and expose every important value outside
  the graphic so color and pointer input are never required.

**Acceptance.** A user can compare three decisions at 1440 px and the same data
remains usable at 320 px. Keyboard users can add, remove, and reorder compared
items. Repeat-run changes are deterministic, and every chart fact is available as
text.

### P1.6 Search, filters, and portable reports

**Status: complete (2026-09-27).** Shipped as the Runs-page filter drawer
(instant search, status/outlook/depth/decision/date filters, sort, removable
chips, Clear filters, no-match state, URL-preserved state, mobile disclosure),
the Portfolio toolbar (ticker search, value/return/ticker/age sort with a
direction toggle, URL state), the `Print brief` action with a grayscale-safe
`@media print` sheet scoped by `body.printing-brief`, JSON and CSV downloads
via browser APIs, `scripts/check_search_export.py` in FAST_CHECKS, and
browser-smoke coverage for no-fetch filtering, keyboard chips, download
contents, print scoping, and 320 px reflow. Kept below for the record.

**Problem.** As run history and portfolio activity grow, scanning cards and wide
tables becomes slow. Users also lack a clean way to keep an offline copy of the
research they reviewed.

**Build.**

- Add instant search plus native filter and sort controls to Runs and Portfolio.
  Runs filter by ticker, status, outlook, depth, date, and decision; Portfolio
  sorts by value, return, ticker, and age.
- Show active filters as removable chips, include a single Clear filters action,
  and distinguish an empty account from a filter with no matches.
- Add a print-friendly decision brief that contains the call, manager-to-risk
  change, evidence, conditions, sources, timestamps, and the investment-advice
  disclaimer while omitting navigation and interactive controls.
- Add downloads for one run as JSON and the visible portfolio table as CSV using
  browser APIs and existing response data. Export only the selected scope and do
  not add a PDF or spreadsheet library.
- Preserve filter state in the URL and ensure the mobile toolbar collapses into a
  labeled disclosure without hiding the current filter count.

**Acceptance.** Filtering 100 saved runs feels immediate and never requires a
server round trip. Printed briefs remain legible in grayscale, downloaded files
match the visible scope, and all controls work at 320 px and with a keyboard.

### P1.7 Deterministic market-regime context

**Problem.** Every decision is made with no stated view of the tape it will trade
into: the same BUY reads the same in a calm uptrend and a high-volatility
drawdown. The paper's analysts consume macro-series tools (for example FRED)
for exactly this context; this project has no macro input at all, and users
cannot tell after the fact which regime their recorded calls were made in.

**Build.**

- Compute one small regime snapshot from data already fetched or nearly free:
  SPY above/below its 200-day average, a VIX band, and market breadth if
  already derivable; no new provider dependency for the first version.
- Print it as a context line beside every result (and in the run header), not
  as an alert and not as an LLM input change in v1.
- Store the regime label with every recorded decision so calibration and
  backtest reports can scope outcomes by regime later; do not pool regimes
  silently, exactly like outlook and depth are scoped today.
- Revisit feeding the regime into the manager dossier only after the paired
  harness can measure it as a single-change dimension.

**Acceptance.** Every new decision records a regime label; the results page
shows it as plain context; old runs parse with `regime unknown`.

**Why now.** Cheap, deterministic, and it makes the track record more honest
(scoped by regime) before P2.1 starts producing the live decision stream that
evaluation will depend on. Momentum payoffs are regime-dependent and crash in
rebound regimes (Daniel & Moskowitz 2016), so an unscoped momentum-flavored
track record is exactly the thing users would over-trust.

### P1.8 Replace the CrewAI layer with direct SDK calls

**Problem.** Every run-path LLM call goes through a CrewAI crew that uses none
of the framework's features: no tools, no delegation, no shared memory. Each
agent is a one-agent, one-task crew fired once and discarded, so the framework
is a wrapper around a single chat call. The measured costs of keeping it are
maintenance costs, not token costs: 56 declared runtime dependencies
(litellm, chromadb, lancedb, boto3, docling, onnxruntime and more) that
roughly double the venv; a coupling to internal APIs
(`crewai.events.stream_context` for per-agent streaming) that can break on any
upgrade; and a hidden second LLM call: CrewAI's output converter re-asks the
full prompt through its own retry when the first response fails validation
before `workflow.py`'s classified retries ever see the failure, so malformed
outputs are double-billed and missing from the run's token accounting. The
evidence-gathering the agents appear to do is already deterministic Python
(`app/tools/`), so the only thing CrewAI contributes is the call itself, which
the `openai` SDK (already installed as a transitive dependency) does directly.

**Build.**

- Replace each agent's `build_agent` / `build_task` crew pair with one direct
  `chat.completions` call against the role's configured `base_url` (the
  Responses API only where the provider implements it; OpenAI-compatible
  endpoints such as GLM and DeepSeek mostly speak `/chat/completions` only).
- Migrate `app/chat.py` and `app/memory.py`'s reflection call in the same pass
  so the `crewai` dependency leaves `pyproject.toml` entirely.
- Native `response_format` JSON replaces `extract_json`'s three fallback parse
  paths; keep the per-role feature-detect fallbacks for providers that reject
  JSON mode or streaming. The silent converter re-ask must not survive the
  migration: a malformed response triggers exactly one visible, logged retry.
- Keep prompts byte-identical to today's (replicate the scaffold the framework
  injects) so outputs stay comparable, and bump `DECISION_POLICY_VERSION` in
  the same commit since prompt plumbing changed.
- Verify with the offline checks, one live run, and one mock backtest replay
  against the pre-migration results.

**Acceptance.** A run produces the same events, results schema, and depth
profiles as before; `grep crewai app/` is empty and the dependency tree is
gone from the venv; a malformed LLM response costs exactly one visible retry;
mock mode, streaming on and off, chat, reflection, and backtest replay all
pass; run durations and token accounting match or improve.

**Why now.** It is a net code deletion that simplifies every later milestone:
P2.2's structured run metrics get clean per-call usage and failure classes
straight from the SDK, and the upgrade risk disappears with the dependency.
Do it after the current paper-trading state is merged and before the P2.2
metrics work starts.

## P2 - Connect safely and operate reliably

### P2.1 Alpaca paper trading

**Status: complete (2026-09-29), live-verified the same day, merged follow-up
(2026-09-30).** Shipped as `app/broker.py` on the official `alpaca-py` SDK with
the paper host hardcoded (no base-url configuration exists), config additions
(`ALPACA_API_KEY_ID` / `ALPACA_API_SECRET_KEY` with common aliases accepted,
`ALPACA_TRADING_ENABLED` kill switch, per-order, daily, and decision-freshness
caps), read endpoints for status/account/positions, the submission contract
(server-side guards before any HTTP call, `pending_submit` row persisted
before the POST, timeout recovery only by `client_order_id` lookup, guard,
duplicate, and cap rejections mapped to honest HTTP errors), the paper view on
the Portfolio page (account summary, SVG equity curve with a text table, open
positions, the order lifecycle with reconcile-on-read and cancel, and
per-order return/alpha-vs-SPY above the labeled "Local backup (demo, not
traded)" ledger), a paper review step on BUY result cards (and SELL when the
paper position exists), replay actions, `scripts/check_paper_trading.py` in
FAST_CHECKS, and browser-smoke coverage for the dormant and connected paths at
320 px. The real-workflow verification against the live paper API caught and
fixed three sell-path bugs (Alpaca's 2-decimal notional limit, an anti-short
haircut on exact-value sells, and closable sub-$1 dust positions) plus
zero-padded equity history on brand-new accounts. Two user decisions shaped
the build: the `alpaca-py` SDK replaced the originally planned raw `httpx`
adapter, the standalone `/trading` page was merged into the Portfolio page
so there is one money page instead of two overlapping ones, and the local demo
portfolio was removed entirely (2026-09-30): the paper account is the only
holdings record, the manager and risk gate read their context from it, and the
replay machinery went with the ledger it migrated.

Alpaca documents partial fills and several simulation limits, including simplified
market impact and liquidity behavior, so the UI must not present paper results as
live-trading proof ([paper trading limitations](https://docs.alpaca.markets/us/docs/paper-trading)).
Alpaca also supports client-assigned order IDs and multiple terminal/non-terminal
order states ([working with orders](https://docs.alpaca.markets/us/docs/working-with-orders)).


### P2.2 Deployment and operational hardening

**Problem.** The current client ID is a browser-generated history filter, not
authentication. Run-detail and portfolio endpoints are appropriate for a local
single-user app but not for a public multi-user deployment.

**Build.**

- State `single-user local app` clearly in configuration and startup logs.
- Before shared deployment, add real authentication and owner checks to run,
  watchlist, portfolio, decision-memory, and order endpoints.
- Add CSRF protection for cookie-authenticated writes, request-size limits, and
  per-user analysis concurrency limits.
- Replace import-time SQLite schema edits with numbered, transactional migrations
  and a documented backup/restore command.
- Emit structured run metrics: duration by stage, failure class, provider fallback,
  cache hit, token use, and estimated model cost. Never log prompts containing
  credentials or imported portfolio rows.
- Add readiness checks for the database and configured providers; keep `/api/health`
  free of secrets.

**Acceptance.** A user cannot read or mutate another user's data. A failed migration
rolls back. Operators can distinguish provider, model, data, and validation failures
without exposing sensitive payloads.

### P2.3 Broker sync and failure hardening

**Problem.** The paper loop trusts the local `broker_orders` view to agree with
Alpaca, but reconciliation today is per order and only runs when a read path
touches the row (`refresh_order`). Order state that moves while nobody is
watching leaves the app silently stale: an order that fills after the page is
closed, a submit timeout parked as `unknown`, a process killed mid-POST, an
order canceled or a position traded directly in Alpaca's own UI, a partial
fill sitting between states. Nothing sweeps non-terminal rows, so
`pending_submit` / `unknown` rows converge only if a user happens to reopen
the page, per-order performance can be graded against an outdated fill, and
two fast SELL reviews can both pass the caps before either order exists
upstream. Read-path failures (429, 5xx, lost connection) surface as one-shot
messages with no backoff, and a refactor can ship callers whose helpers no
longer exist because no offline check exercises every broker path.

**Build.**

- One reconciliation sweep that runs on startup and on a slow interval: walk
  every local row that is not terminal (`pending_submit`, `unknown`,
  partially filled) and settle it by `client_order_id` through the existing
  `refresh_order` path. Every row must end terminal or visibly flagged
  `unresolved`; silent staleness is the failure to eliminate.
- A bulk drift check: compare settled local orders against Alpaca's orders by
  client id and against positions, and render an explicit out-of-sync banner
  when the two disagree (external trades, manual cancels) instead of blending
  the numbers into the performance loop.
- Startup recovery: settle rows left `pending_submit` / `unknown` by the last
  process before new submissions are accepted, so a crash mid-POST can never
  wedge the duplicate guard.
- A partial-fill and concurrency policy: caps and sells read `filled_qty` and
  in-flight orders, so a filled review and a pending review of the same
  ticker cannot both pass the notional and position guards.
- Classified retries on broker read paths: 429/5xx/network get the same
  backoff-and-retry treatment as the LLM calls, with mapped human messages;
  raw SDK errors never reach the UI.
- Keep the paper-only guarantees intact: reconciliation is read-only against
  the paper host, and no new configuration can point the client at live
  trading.
- Extend `scripts/check_paper_trading.py`: timeout leaves `unknown` and the
  sweep settles it; restart sweep clears a wedged guard; drift renders the
  banner; concurrent same-ticker reviews cannot both pass; and a static pass
  asserting every broker symbol called is defined (the P2.1 merge briefly
  shipped exactly that break).

**Acceptance.** Kill the server mid-submit, restart, and the row converges to
its true state with no user action. An order filled in Alpaca's UI while the
app was closed shows the correct status and performance on the next open, and
externally caused drift is flagged, not blended. Two quick SELL reviews on the
same ticker cannot both pass the caps. Every broker failure class renders as a
mapped message. All checks pass with no live calls.

**Why now.** P2.1 made orders possible; this makes the order record
trustworthy before the decision-memory performance loop and any P2.2 metrics
are built on top of it. A paper ledger that can silently disagree with the
broker would poison exactly the evaluation the rest of the roadmap depends
on.

### P2.4 Autopilot expansion: auto-exit rules, bear-market brake, session notifications

**Problem.** The automated paper-trading sessions (`app/automation.py`,
2026-09-30) open and close positions only through the manager's session
decisions, at most once per `AUTOMATION_INTERVAL_MINUTES` while the market is
open. Three gaps follow. Between sessions nothing protects an open position:
a 15% intraday drawdown waits up to four hours for the next session's
judgment. The regime is ignored: a fresh BUY on an intact momentum screen is
just as welcome the day SPY loses its 200-day average as the day it reclaims
it. And sessions are silent: unless the user is watching the Portfolio page,
the autopilot's actions (orders, decisions, skip reasons) leave no trace in
any channel the user actually monitors. These three expansions were picked by
the user on 2026-09-30 as the next automation work.

**Build.**

- Auto-exit rules (no LLM): a price-only check, default every 5 minutes while
  the market is open, evaluates every open paper position against three
  deterministic rules: stop-loss percent below the fill price, take-profit
  percent above it, and a maximum holding age. A triggered rule submits an
  exit through a thin `submit_exit_order` sibling in `app/broker.py` that
  reuses every existing guard (kill switch, caps, anti-short haircut, duplicate
  and daily limits) except the decision-match check, because no analyst
  produced a SELL call for a price-triggered exit; the row records the machine
  reason (`stop_loss` / `take_profit` / `max_hold`) where a decision would sit,
  and the session card and order history render it. Only one exit attempt per
  position and reason per day; repeated trigger-and-reject loops must be
  impossible.
- Bear-market brake: when SPY's latest close is below its 200-day simple
  moving average, scheduled and manual sessions still research and still exit,
  but BUY submissions are skipped and recorded as `braked` with the regime
  reading. Deterministic, no LLM cost. This is the operator-facing slice of
  P1.7; the per-decision regime context block stays a separate item.
- Session notifications: the first slice shipped 2026-10-01 as browser
  notifications (ROADMAP P2.6): an opt-in desktop Notification per finished
  session, fired by the Trades page while it is open. The webhook variant
  below remains open for users who want delivery without a browser tab: one
  plain-text POST per finished session (Discord/Slack/generic incoming-webhook
  URL), carrying orders with statuses, the decision summary, or the skip
  reason. No credentials, no holdings detail beyond what the Portfolio page
  already shows. An unreachable webhook must log a warning and never delay or
  block the loop; fire-and-forget with one short timeout.

**Acceptance.** A synthetic 20% drawdown produces exactly one exit with reason
`stop_loss`, the haircut still applies, and a second trigger the same day is
refused. With SPY below its 200-day average, a session completes with BUYs
marked `braked` and any SELLs still flowing. A dead webhook URL leaves the
next session unaffected. Offline checks fake the price feed and the webhook,
and no check hits the network.

**Why now.** The sessions base manages entries but nothing else; these three
make it safe to leave running unattended, which is the point of running
sessions at all. P2.3's reconciliation sweep pairs naturally with it: an
auto-exit must settle to its true fill state before the next rule check reads
the position.

### P2.5 In-app settings with OS-keychain secrets

**Status: complete (2026-10-01).** The app used to be configurable only
through `.env` (plus the setup wizard), which meant editing files and
restarting, and keys sat in plaintext next to the code. Shipped as
`app/settings_store.py` plus a sidebar `/settings` page:

- `FIELD_GROUPS` is the single spec (44 fields, 9 secrets) behind the API
  payload, validation, and the page form: names, labels, types, clamps,
  choices, examples, and hints. Groups: LLM and per-role models, data
  providers, analysis, risk and sizing, memory, Alpaca, autopilot. Excluded
  on purpose: `DB_PATH` (a runtime DB switch is a footgun) and backtest-cache
  variables (offline tooling).
- Non-secret overrides live in a `user_settings` SQLite table; secrets go to
  the OS credential vault via `keyring` (Windows Credential Manager, macOS
  Keychain, Linux Secret Service) under the `BetterTradingAgents` service.
  Precedence: keychain/DB override over `.env` default; Reset restores `.env`.
- Values apply live: every module reads `settings.X` at call time and the
  broker builds a fresh client per call, so applying an override is a
  `setattr` on the settings object at startup or save time. No restart.
- The API never returns a secret value: GET answers a `configured` flag and a
  source chip (keychain / .env / not set); a blank field on save means
  unchanged; an explicit clear checkbox deletes the stored secret.
- A drive-by guard middleware rejects non-loopback `Host` headers (DNS
  rebinding) and any request whose `Origin` names another site, so a malicious
  page in the user's browser cannot drive the local API or the key-saving
  endpoints. Without an OS keychain, secrets fall back to the local database
  unencrypted, flagged in the UI and the startup log.
- Offline coverage: `scripts/check_settings.py` (32 checks: masking, round-trip,
  clamps, reset, fallback, guard).

### P2.6 Browser notifications for finished autopilot sessions

**Status: complete (2026-10-01).** The user picked browser notifications over
a webhook for the first slice of P2.4's session-notifications item. The Trades
page autopilot card gains an "Enable notifications" control: after the
browser permission is granted, the existing `/api/automation` polling notices
when a session reaches `completed` or `failed` with a `finished_at` newer than
the last notified one and raises a `Notification` with a short summary
(orders, decisions, or the error); a click focuses the tab. Dedupe state and
the preference live in localStorage; enabling stamps what already finished so
old sessions never replay; skipped sessions stay silent. Per-browser by
design: it fires while the Trades page is open. The webhook delivery variant
stays open under P2.4.

### P2.7 Guided first-run onboarding

**Problem.** A fresh clone runs in mock mode and the user has to discover the
Settings page themselves; nothing tells them which of the four key types the
workflow will actually miss (LLM required, Alpaca for paper trading, Finnhub
and friends optional), and the autopilot's gate ladder is invisible until a
session skips itself.

**Build.** A first-run wizard built on P2.5's settings store and sidebar page:
detect unconfigured providers from the settings snapshot, walk through key
entry step by step with the setup wizard's live validation (a one-token LLM
ping, an Alpaca account read), and end with a preflight checklist that mirrors
the autopilot gate ladder (LLM configured, Alpaca keys present, kill switch
state) so the user knows exactly what their first session will do. Keep it
skippable: the banner the user dismisses must never return.

**Acceptance.** With cleared keys the wizard lists exactly the missing
providers; a wrong LLM key shows the provider's error, not a stack trace;
completing it leaves the same state as an equivalent `.env` + keychain setup;
offline checks fake the validation endpoints.

**Why now.** The settings page carries the data model and the UI chrome; the
wizard is mostly a guided walk over P2.5's spec, and it closes the last
"read the README to configure" gap before P2.2 onboarding-to-deploy work.

## Explicitly deferred

- More analyst personas: measure the five current researchers first
  (per-component attribution and cost awareness, arXiv 2603.27539).
- More than two debate rounds: only ship if the paired holdout experiment wins.
- Trader risk personalities (aggressive / neutral / conservative, as in the
  paper's trader variants): do not build as a feature; if ever explored, add
  `personality` as a paired-experiment dimension and let the holdout verdict
  decide.
- Live chain-of-thought UI: the current optional token stream is mostly final JSON
  and should remain off by default.
- Real-money trading or unattended orders: outside this educational project's
  safety boundary.
- Gamified streaks, confetti, leaderboards, and pressure notifications: they do not
  improve decision quality and can encourage activity for its own sake. The SEC
  notes that engagement-oriented trading features can create conflicts between
  platform goals and investor interests
  ([SEC digital engagement statement](https://www.sec.gov/newsroom/speeches-statements/gensler-dep-request-comment)).
- A frontend framework migration: revisit only when vanilla code blocks a measured
  product need.
- TypeSafe Jev integration (researched 2026-09-23, parked before build): Jev is a
  "System One" model, not an LLM ([announcement](https://typesafe.ai/blog/introducing-system-one-models-and-jev),
  [docs](https://docs.typesafe.ai/llms.txt)): structured state plus typed questions
  (Noul / Choice / Score) in, calibrated typed answers out in 70-500 ms at
  $0.042/MTok input with free output, no text generation. The deep read found the
  strongest fit is output verification, not cost saving: one fan-out Choice call
  checking the manager's `summary` and `would_upgrade_if` / `would_downgrade_if`
  against the run's own research (supports / contradicts / says nothing,
  [citation-check pattern](https://docs.typesafe.ai/cookbooks/citation_check.md)),
  rendered as "supported by research" vs "manager assertion" beside the risk
  flags. Second tier: chat intake routing (refuse unanswerable, answer lookup
  questions from the dossier without an LLM call), a graded `probability_beat_spy`
  second opinion scored by the existing P1.1 Brier rig, and sentiment/news
  relevance prefiltering. Parked because at current single-user scale the savings
  are pennies and the verification feature is a nice-to-have. Revisit when chat
  volume or a typed-judgment feature (regime labels per decision, watchlist
  re-scoring) makes per-judgment cost matter, when Jev leaves early access, or
  when the claim-verification trust feature is wanted.

## Release gates

| Release | Must be true |
|---|---|
| Trustworthy research | P0 complete; freshness, coverage, cancellation, keyboard, and mobile checks pass |
| Evidence-based logic | P1.1 and P1.2 complete; a holdout report with baselines and sample sizes exists |
| Paper execution | P1.3, P2.1, and P2.3 complete; duplicate, partial-fill, rejection, cancel, and sync tests pass |
| Shared deployment | P2.2 complete; owner isolation and migration rollback are tested |

## Research anchors

What the TradingAgents paper (arXiv 2412.20138, v7) actually supports, mapped
to this roadmap:

- **Agentic debate, reflection, and risk oversight are the load-bearing parts.**
  The paper's discussion names the reflective agent and the dedicated risk
  team as "pivotal". This project already ships debate with rebuttals and
  graded decision memory; the deterministic risk gate is this project's
  deliberate, testable stand-in for the paper's risk team, and P1.3 extends
  it to concentration before any execution exists.
- **The paper's headline numbers are not a benchmark to chase.** Three months,
  three tickers, cost-limited (11 LLM calls + 20+ tool calls per prediction),
  Sharpe 5.6-8.2 flagged by the authors themselves as window artifacts, and an
  upstream 2026 release fixing look-ahead bugs in macro, sentiment, and memory
  inputs. This is why P1.2 refuses current-vintage fundamentals, demands
  baselines, holdouts, and bootstrap intervals, and why no result here should
  be promoted on a thin sample.
- **Evaluation has moved to live loops.** Community benchmarking now centers
  on real-time agent arenas rather than longer historical replays, which is
  the argument for P2.1 as an evaluation harness, not just a trading feature.
- **The paper's tool breadth includes macro inputs this project lacks.** P1.7
  adds the minimal deterministic version of that context without a new agent.
- **Recent evaluation research confirms the honesty bets.** Profit Mirage
  (arXiv 2510.07920) shows information leakage materially inflates reported
  LLM-agent profits; Look-Ahead-Bench (arXiv 2601.13770) standardizes
  point-in-time testing; Summoning the Oracle (arXiv 2605.24564) documents
  look-ahead living in the weights themselves. That is the argument for
  P1.2's defaults (no current-vintage fundamentals, mock-first replays, the
  `memorization_risk` flag on `--llm`) staying exactly as strict as they are.
- **Evaluation reliability work names coordination primacy and cost
  awareness** (arXiv 2603.27539): multi-agent gains must be attributed per
  component and weighed against token cost. The paired harness and the
  per-run cost estimate are the instruments for that; adding analyst
  personas before per-analyst attribution wins would be exactly the failure
  mode the paper warns about.
- **Live arenas are where agent evaluation now happens.** Agent Market
  Arena (arXiv 2510.11695, also at ACM) runs a lifelong real-time benchmark
  because short replays cannot support the claims. P2.1's paper loop is
  this project's private version of the same instrument.

## Research references

- [FINRA 2026 GenAI guidance](https://www.finra.org/rules-guidance/guidance/reports/2026-finra-annual-regulatory-oversight-report/gen-ai)
- [SEC statement on digital engagement practices](https://www.sec.gov/newsroom/speeches-statements/gensler-dep-request-comment)
- [W3C WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref)
- [scikit-learn probability calibration guide](https://scikit-learn.org/stable/modules/calibration.html)
- [Investor.gov asset allocation and diversification guide](https://www.investor.gov/additional-resources/general-resources/publications-research/info-sheets/beginners-guide-asset)
- [Alpaca paper trading documentation](https://docs.alpaca.markets/us/docs/paper-trading)
- [Alpaca order lifecycle documentation](https://docs.alpaca.markets/us/docs/working-with-orders)
### The foundation

- [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138) -
  the multi-agent design this project improves on; its 2026 upstream releases
  fixed look-ahead issues in macro, sentiment, and memory, evidence for this
  project's stricter replay defaults.

### Subsystem evidence

- [Multiagent Debate (Du et al., ICML 2024)](https://arxiv.org/abs/2305.14325) -
  debate between LLMs improves factuality; the bull/bear structure.
- [Can LLMs Express Their Uncertainty? (Xiong et al., 2023)](https://arxiv.org/abs/2306.13063) -
  elicited LLM confidence is miscalibrated; why P1.1 grades outcomes.
- [Can ChatGPT Forecast Stock Price Movements? (Lopez-Lira & Tang, 2023)](https://arxiv.org/abs/2304.07619) -
  news sentiment carries return predictability; the news and sentiment analysts.
- [Returns to Buying Winners (Jegadeesh & Titman, 1993)](https://ideas.repec.org/r/bla/jfinan/v48y1993i1p65-91.html) -
  formation momentum; the core of discovery's score.
- [Momentum Crashes (Daniel & Moskowitz, 2016)](https://business.columbia.edu/faculty/research/momentum-crashes) -
  momentum payoffs are regime-dependent; P1.7 and volatility scaling.
- [Momentum Has Its Moments (Barroso & Santa-Clara, 2015)](https://ideas.repec.org/a/eee/jfinec/v116y2015i1p111-120.html) -
  volatility-scaled momentum; discovery's risk-managed score.
- [FrugalGPT (Chen et al., 2023)](https://arxiv.org/abs/2305.05176) -
  match model strength to task cost; per-role models and the cost estimate.

Component-level citations for the discovery score (path smoothness, 52-week
high) live on the Architecture page.

### Evaluation honesty (2025-2026)

- [When Agents Trade / Agent Market Arena](https://arxiv.org/abs/2510.11695) -
  the first lifelong live benchmark for trading agents; P2.1 is this project's
  private version.
- [Reliable Evaluation of Financial Multi-Agent Systems](https://arxiv.org/abs/2603.27539) -
  coordination primacy and cost awareness; the paired harness and the
  measure-before-personas rule.
- [Profit Mirage](https://arxiv.org/abs/2510.07920) -
  information leakage inflates reported agent profits; P1.2's defaults (see
  also arXiv 2601.13770 for standardized point-in-time testing and arXiv
  2605.24564 for bias inside the weights, the reason `--llm` replays carry
  `memorization_risk: high`).
