Walk-forward backtesting replays the agent pipeline at past dates, grades each decision against SPY after trading costs, and compares against simple baselines. Mock mode is free and deterministic; add `--llm` to use your configured provider (the CLI asks you to confirm estimated usage first). Replays never submit orders and need no paper account.

## Your first backtest

Run from the main checkout after `uv sync`:

```bash
uv run python -m app.backtest --tickers NVDA,AMD,META --start 2026-03-01 --end 2026-06-30 --step 21 --horizon 21 --holdout 2026-05-01 --name quickstart
```

Each run writes three files to `backtests/`: `report-<name>.md` (settings, data warnings, metrics, baselines, decisions), `report-<name>.json` (machine-readable, includes ungraded decisions), and `manifest-<name>.json` (code revision, config, seeds). The first run fetches prices over the network; mock mode makes no LLM calls. A small grid rarely produces enough positioned decisions to support a conclusion.

Key options (run `--help` for the full list):

| Option | Default | Meaning |
|---|---|---|
| `--tickers`, `--start`, `--end` | Required | Tickers and inclusive decision-date bounds (`YYYY-MM-DD`) |
| `--step`, `--horizon` | 21, 21 | Days between decisions; days from a decision to its graded exit |
| `--depth` | `fast` | `fast`, `pro`, or `max` |
| `--outlook` | `short_term` | `day_trade`, `short_term`, or `long_term` signal profile |
| `--holdout` | None | Dates on/after this are test; earlier dates are tune |
| `--llm` | Off | Real LLM agents after an interactive usage confirmation |
| `--paired DIM=A:B` | None | Two-arm comparison that changes one dimension |
| `--sec-edgar-fundamentals` | Off | US fundamentals filed on or before each decision date |

Advanced: `--short` scores SELL as an inverse-return short simulation; `--allow-current-fundamentals` uses current fundamentals with a look-ahead warning and is unsuitable for performance claims; `--seed` fixes the bootstrap only; `--name`/`--out` set the report suffix and directory. The two fundamentals flags are mutually exclusive. Provider and cache settings live in [Configuration](Configuration); API keys belong in the OS keychain.

## What a replay date can see

Each ticker/date gets a snapshot with roughly six months of OHLCV and the preceding 14 days of Finnhub news (later-dated items dropped). Fundamentals, social sentiment, market regime, live portfolio context, and decision memory are excluded: no historical source exists for them, or they would leak the future. Hosted forecasts are off. Rosters shrink accordingly: Pro drops the market analyst, Max drops market plus fundamentals (SEC EDGAR can restore the fundamental analyst for US tickers).

News date filters prevent later articles from entering a replay; they do not reconstruct everything a trader actually knew. The remaining caveats are collected under Warnings and limitations below.

## Reading the metrics

Entry is the last close on or before the decision date; exit is the first close on or after decision date plus `--horizon` days. Net scores: BUY is the stock return minus a 10 basis point round-trip cost; HOLD and default long-only SELL score zero; `--short` SELL is the negated return minus the same cost (no borrowing or margin modeled).

- **Hit rate:** positive net returns over positioned decisions (HOLD and long-only SELL excluded).
- **Mean alpha:** net return minus SPY's return over the same window.
- **Cumulative / max drawdown / Sharpe:** compound every graded decision's net return, then read drawdown and annualized Sharpe off that curve.

> [!IMPORTANT]
> The cumulative curve is a synthetic decision sequence, not a funded portfolio: overlapping windows each get full weight. Compare arms on the same scope and prefer per-window alpha and paired differences.

Reports include all-HOLD, buy-and-hold, and momentum baselines graded with the same costs. Ungraded decisions (no entry or completed exit yet) and failed snapshots are skipped with a warning; compare the graded count against `tickers × grid dates` and investigate shortfalls.

## Holdout discipline and paired runs

Choose the universe, horizon, holdout date, and candidate change before looking at test results. `--holdout` only labels dates; it cannot stop holding windows from crossing the split, and tuning again after seeing a test result means that period is spent. Each period reports a positioned count and a 95% bootstrap interval for mean alpha; the standalone promotion gate needs 30+ positioned decisions with a positive lower bound, and it is a minimum evidence rule, not proof.

Pair two arms on identical dates, cache, costs, and seed:

```bash
uv run python -m app.backtest --tickers NVDA,AMD,META,MSFT,AAPL,TSLA --start 2025-06-02 --end 2026-09-14 --step 21 --horizon 21 --holdout 2026-02-15 --paired depth=fast:max --out backtests/depth-comparison
```

The output directory gets both arm reports plus `report-paired-depth.md`, which measures A minus B net return on matched decisions (HOLD and long-only SELL count as zero, so disagreements about whether to buy still register). Other dimensions: `rebuttals`, `forecast`, `sentiment`, and `model` (with `--llm`). `uv run python scripts/backtest_sweep.py` runs the six-arm mock sweep used below.

## Recorded results

Both experiments: NVDA, AMD, META, MSFT, AAPL, TSLA, 23 dates on a 2025-06-02 to 2026-09-14 grid, 21-day steps and horizons, seed 7, holdout 2026-02-15, fundamentals excluded. Each arm has 138 graded decisions (78 tune, 60 test). Test slice only, honest metrics only.

### Mock agents

Reproduce (free, deterministic):

```bash
uv run python scripts/backtest_sweep.py
```

Source: [sweep report](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/report-sweep.md).

| Depth | Test cumulative | Test mean alpha | Test max drawdown |
|---|---:|---:|---:|
| Fast | -9.19% | -0.71% | 44.62% |
| Pro | +45.04% | +0.37% | 46.94% |
| Max | +94.87% | +1.80% | 24.50% |

No arm clears the 30-positioned-decision gate; these figures characterize the rule-based pipeline, not LLM performance.

### Real LLMs: DeepSeek-V4.1-Flash, 2026-10-25

Reproduce (paid; LLM sampling varies):

```bash
uv run python -m app.backtest --tickers NVDA,AMD,META,MSFT,AAPL,TSLA --start 2025-06-02 --end 2026-09-14 --step 21 --horizon 21 --holdout 2026-02-15 --depth fast --llm --name llm --out backtests/live-sweep/fast
```

Swap in `--depth pro --out backtests/live-sweep/pro` and `--depth max --out backtests/live-sweep/max` for the other arms. Saved reports: [Fast](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/live-sweep/fast/report-llm.md), [Pro](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/live-sweep/pro/report-llm.md), [Max](https://github.com/kingabzpro/BetterTradingAgents/blob/main/backtests/live-sweep/max/report-llm.md).

| Depth | Test cumulative | Test mean alpha | Test max drawdown |
|---|---:|---:|---:|
| Fast | +34.41% | +2.06% | 40.26% |
| Pro | +23.63% | +1.07% | 40.63% |
| Max | -9.31% | -2.01% | 29.57% |

No arm reaches the sample minimum and all test alpha intervals include zero; the momentum baseline (+132.16% full grid) essentially ties Fast (+132.21%), so these runs show no edge over cheap momentum. Reports record simulated trading costs, not provider billing.

## Warnings and limitations

- **LLM memorization risk:** agents may know from training data how a historical price window resolved. A date holdout does not remove that; treat historical LLM results as directional and settle depth choices with forward paper trading.
- **Correlated, small samples:** the bootstrap resamples decisions independently and ignores correlation between tickers and overlapping windows, so intervals are optimistic. The 30-decision gate is a floor, not significance.
- **Long-only grading flatters hit rate:** HOLD and long-only SELL score zero and stay out of the denominator, so a pipeline that rarely buys can post a high hit rate with no returns. Read mean alpha first.
- **Simplified costs:** a flat 10 basis point round trip. No slippage, spread, borrow, margin, or liquidity modeling; provider API spend is separate and never deducted.
- **Thin replay context:** Finnhub news coverage can be sparse or empty, and SEC EDGAR gaps can leave the fundamental analyst without usable data. Social sentiment and the market analyst are always absent.
- **Rough Sharpe:** annualizes with `365 / step_days` periods per year, which assumes independent, evenly spaced decisions. Treat it as a coarse risk signal.
- **Narrow scope:** the recorded runs cover six US large caps on one 2025-2026 grid with one seed. Do not generalize to other tickers, periods, or regimes.

## Reproduce

Keep the report, manifest, and `backtests/cache.db` (snapshots plus grading prices) together with the matching code revision. Mock reruns reproduce with the same data and settings; LLM sampling stays variable, and the archived LLM manifests record `code.dirty: true`, so they support recalculation, not exact reruns. `BACKTEST_CACHE` selects another cache (useful when comparing fundamentals vintages); grading-price keys embed tomorrow's UTC date, so a cache warmed on an earlier day can miss. `BACKTEST_OFFLINE=1` reuses a warm cache without market-data fetches; LLM calls still fire with `--llm`. `uv run test backtest` checks the whole harness offline and free; see [Testing](Testing).
