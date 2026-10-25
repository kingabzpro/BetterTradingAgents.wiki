Use the walk-forward harness to replay stock decisions at past dates, grade them against SPY after trading costs, and compare the pipeline with simple baselines. **Mock mode is free and deterministic.** Add `--llm` to use your configured LLM provider; the CLI asks you to confirm the estimated usage first. No paper account is required, and replays do not submit orders.

## Run your first backtest

Run these commands from the main BetterTradingAgents checkout after `uv sync`:

```bash
uv run python -m app.backtest --tickers NVDA,AMD,META --start 2026-03-01 --end 2026-06-30 --step 21 --horizon 21 --holdout 2026-05-01 --name quickstart
```

This runs Fast-depth mock agents with short-term outlook. You get three files in `backtests/`:

- `report-quickstart.md`: settings, data warnings, metrics, baselines, tune/test split, and individual decisions.
- `report-quickstart.json`: the same results in machine-readable form, including ungraded decisions.
- `manifest-quickstart.json`: code revision, policy version, configuration, snapshot hashes, and seeds.

The first run fetches historical data over the network. Mock mode makes no LLM calls and disables hosted forecasts. A small example checks the workflow; it will rarely provide enough positioned decisions to support a conclusion.

### Choose the experiment

| Option | Default | Meaning |
|---|---|---|
| `--tickers` | Required | Comma-separated ticker symbols |
| `--start`, `--end` | Required | Inclusive bounds for decision dates, in `YYYY-MM-DD` form |
| `--step` | `21` | Calendar days between decisions |
| `--horizon` | `21` | Calendar days from a decision to its target exit |
| `--depth` | `fast` | `fast`, `pro`, or `max`; legacy `medium`/`expert` aliases map to Pro/Max |
| `--outlook` | `short_term` | Agent signal profile: `day_trade`, `short_term`, or `long_term`; separate from the grading horizon |
| `--holdout` | None | Dates before this belong to tune; dates on/after it belong to test |
| `--seed` | `7` | Bootstrap seed; does not make LLM sampling deterministic |
| `--out` | `backtests/` | Output directory |
| `--name` | `mock` or `llm` | Report and manifest suffix; reuse overwrites those files |
| `--llm` | Off | Real LLM agents after an interactive usage confirmation |
| `--short` | Off | Score SELL as an inverse-return short simulation |
| `--sec-edgar-fundamentals` | Off | US fundamentals filed on or before each decision date |
| `--allow-current-fundamentals` | Off | Current fundamentals with a look-ahead warning; unsuitable for performance claims |
| `--paired DIM=A:B` | None | Comparison that changes one dimension |

The fundamentals flags are mutually exclusive. Run `uv run python -m app.backtest --help` for complete CLI help. See [Configuration](Configuration) for provider and cache settings; API keys belong in the OS keychain.

## Data available at a replay date

For each ticker/date pair, the harness builds a snapshot, runs the selected agents, then grades their decision using later prices. The replay has less context than a live analysis:

| Input | Replay behavior |
|---|---|
| Prices | About six months of OHLCV ending at the decision date |
| News | Requests the preceding 14 days from Finnhub; drops items with unknown dates or publication dates after the decision. Coverage can be thin or empty |
| Fundamentals | Excluded by default, along with the fundamental analyst; opt in to SEC EDGAR as-filed data for US tickers |
| Social sentiment | Empty social input; no historical posts |
| Market regime | Market analyst excluded because its live index data would leak later information |
| Forecast | Hosted forecasts disabled; local model uses historical closes |
| Account and memory | Live portfolio context and decision memory disabled |

Fast, Pro, and Max name the app's depth profiles, whose normal rosters contain 3, 7, and 10 agents. Historical exclusions reduce those rosters: Pro excludes market, and Max excludes market plus fundamentals by default. SEC data can restore Max's fundamental analyst, though missing coverage can still leave it without usable fundamentals.

Date filters prevent later articles from entering a replay; they do not reconstruct a complete archive of what traders knew. Historical LLM runs also carry **memorization risk**: the model may know how a price window resolved from its training data. A date holdout does not remove that risk.

## Read the metrics

Entry is the last available close on or before the decision date. Exit is the first close on or after the decision date plus `--horizon` calendar days. Weekends and holidays can shift those closes.

| Decision | Net score |
|---|---|
| BUY | Stock return minus **0.10 percentage points** round-trip cost (10 basis points) |
| SELL, default long-only mode | Zero |
| SELL with `--short` | Negative of the stock return minus the same cost |
| HOLD | Zero |

The short score does not model borrowing costs or margin. API spend is separate from simulated trading costs and is not deducted from returns.

- **Hit rate:** percentage of positioned decisions with positive net return. HOLD and default long-only SELL do not enter the denominator.
- **Mean alpha:** average net return minus SPY's return over each matching window, for positioned decisions with SPY prices. HOLD and long-only SELL have no alpha.
- **Cumulative:** compounds every graded decision's net return, including across tickers.
- **Max drawdown:** largest peak-to-trough fall in that compounded decision curve.
- **Sharpe:** annualizes per-decision returns using `365 / step_days` periods per year.

> [!IMPORTANT]
> The cumulative curve is a synthetic sequence of decisions. It does not allocate capital among simultaneous positions or model a funded account. Cross-ticker windows can overlap; cumulative return, drawdown, and Sharpe therefore do not describe a portfolio equity curve. Compare arms on the same scope and inspect per-window alpha and paired differences.

The report includes all-HOLD, per-ticker buy-and-hold, and deterministic momentum baselines. Momentum uses the same decision grading costs. JSON also includes SPY buy-and-hold over the full graded span. That span differs from individual decision windows and from a holdout-only slice.

Decisions without an entry or a completed exit window appear as ungraded and do not enter aggregates. Snapshot or analysis failures produce log warnings and skip that ticker/date. Compare the graded count with `tickers × grid dates`; investigate any shortfall.

## Holdout and paired comparisons

Choose the ticker universe, horizon, holdout date, and candidate change before inspecting test results. `--holdout` labels date slices; it cannot enforce that you left the test period untouched or prevent holding windows from crossing the split. If you tune again after seeing a test result, use a new test period.

Each period includes a positioned sample count and a 95% percentile bootstrap interval for mean alpha (2,000 resamples). The standalone promotion rule requires at least **30 positioned decisions with alpha** and a positive lower interval bound. This is a minimum evidence rule. Resampling individual decisions does not account for correlation between tickers or overlapping windows.

Compare Fast and Max on identical dates, cache, costs, and seed:

```bash
uv run python -m app.backtest --tickers NVDA,AMD,META,MSFT,AAPL,TSLA --start 2025-06-02 --end 2026-09-14 --step 21 --horizon 21 --holdout 2026-02-15 --paired depth=fast:max --out backtests/depth-comparison
```

The output directory gets both arm reports and manifests, plus `report-paired-depth.md`. The comparison uses the holdout when set, otherwise the whole grid. It measures **A minus B net return** for matched ticker/date decisions, including HOLD and long-only SELL at zero. Matching only positioned alphas would discard disagreements about whether to buy.

Supported dimensions are `depth`, `rebuttals` (1–3 debate rounds), `forecast` (0/1), `sentiment` (0/1), and `model` (requires `--llm`). Choose a depth that runs the agent or debate you are testing. The paired verdict uses the matched graded count and interval; read each arm's standalone alpha verdict too, since a pair can separate even when an arm has fewer than 30 positioned decisions.

For the six-arm mock sweep (Fast baseline, Pro, Max, day-trade outlook, long-term outlook, and no forecast):

```bash
uv run python scripts/backtest_sweep.py
```

Defaults match the historical scope below. The script writes `report-sweep.md` and each arm's report and manifest to `backtests/`. Select changes on tune, check them on test, and avoid stacking winners chosen from the same test set.

## Recorded results

Both experiments below used NVDA, AMD, META, MSFT, AAPL, and TSLA, with 23 dates on a 2025-06-02 to 2026-09-14 grid, 21-day steps and holding windows, seed 7, and a 2026-02-15 holdout. Each arm has **138 graded decisions: 78 tune and 60 test**. Fundamentals were excluded.

### Mock sweep: holdout only

Source: [sweep report](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/report-sweep.md) and [Fast vs Max paired report](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/report-paired-depth.md).

| Depth | Test cumulative | Test mean alpha | Test max drawdown | Positioned test decisions |
|---|---:|---:|---:|---:|
| Fast | -9.19% | -0.71% | 44.62% | 25 |
| Pro | +45.04% | +0.37% | 46.94% | 38 |
| Max | +94.87% | +1.80% | 24.50% | 27 |

Max minus Fast has a mean paired improvement of +1.28 percentage points per test decision; the sweep's 95% interval is [+0.05%, +2.75%], over 60 matched decisions. The separate paired report uses Fast minus Max and reports [-2.75%, -0.04%]. The opposite sign and rounding reflect the comparison direction.

Max has fewer than 30 positioned test decisions, and Pro's alpha interval crosses zero. None of these three arms clears the standalone alpha gate. The other sweep arms also fail their standalone gate. These results characterize the rule-based pipeline; they do not establish LLM performance.

### Real-LLM replay: full grid and holdout

One run per depth on **2026-10-25**, using `deepseek-ai/DeepSeek-V4.1-Flash`. Read the saved reports for [Fast](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/live-sweep/fast/report-llm.md), [Pro](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/live-sweep/pro/report-llm.md), and [Max](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/live-sweep/max/report-llm.md); each has JSON results and a manifest beside it. Full-grid figures include tune and test dates:

| Depth | Full-grid cumulative | Full-grid hit rate | Full-grid max drawdown |
|---|---:|---:|---:|
| Fast | +132.21% | 54.9% | 43.58% |
| Pro | +55.94% | 53.5% | 40.63% |
| Max | +82.29% | 53.8% | 29.57% |

The standard reports record simulated trading costs, not provider billing totals. Check your provider's usage records for actual API spend.

Use the holdout slice for comparison with the mock table:

| Depth | Test cumulative | Test mean alpha | Test max drawdown | Positioned test decisions |
|---|---:|---:|---:|---:|
| Fast | +34.41% | +2.06% | 40.26% | 14 |
| Pro | +23.63% | +1.07% | 40.63% | 14 |
| Max | -9.31% | -2.01% | 29.57% | 8 |

No LLM arm reaches the sample minimum; all three test alpha intervals include zero. The full-grid momentum baseline compounds to +132.16%, close to Fast's +132.21%, so these figures also do not show a clear benefit over cheap momentum. Max has the lowest drawdown among the three depths in these recorded comparisons, but that observation does not establish a repeatable risk advantage. Use fresh forward paper-trading observations to evaluate depth with live context.

## Reproduce and troubleshoot

Keep the report, manifest, **snapshot cache including grading price series**, and matching code revision together. The manifest records hashes and configuration, not the underlying data. Mock reruns can reproduce decisions and metrics with the same data and settings; timestamps and output paths can differ. LLM sampling remains variable even with the same bootstrap seed.

The archived LLM manifests record `code.dirty: true`, so their revision alone does not capture the full working tree used for those runs. The saved decisions support recalculating the reported metrics; they do not guarantee an exact rerun of the original LLM outputs.

Snapshots and grading prices live in `backtests/cache.db`. Set `BACKTEST_CACHE` in the process environment to select another cache; `--out` changes only report storage. Use a separate cache when comparing fundamentals vintages so snapshot upgrades do not alter your reference data.

After a normal run warms the cache, test offline reuse in PowerShell:

```powershell
$env:BACKTEST_OFFLINE = "1"
try {
    uv run python -m app.backtest --tickers NVDA,AMD,META --start 2026-03-01 --end 2026-06-30 --step 21 --horizon 21 --holdout 2026-05-01 --name quickstart-offline
} finally {
    Remove-Item Env:BACKTEST_OFFLINE
}
```

Offline mode prevents market-data fetches; it does not disable LLM calls if you add `--llm`. Inspect warnings and graded counts because missing snapshots can skip decisions. Grading-series cache keys include the requested end date, which the harness sets to tomorrow in UTC. A cache warmed on a previous day can therefore miss even with identical CLI arguments. Rerun online to populate the required series. Warm the selected fundamentals vintage online before attempting offline reuse too.

To check the harness without paid APIs or live data:

```bash
uv run test backtest
```

This checks grading, replay isolation, fundamentals vintages, depth aliases, holdout/paired output, and deterministic mock results. It does not run a paid LLM experiment. See [Testing](Testing) for the broader suite.
