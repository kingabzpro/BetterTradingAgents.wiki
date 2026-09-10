# Backtesting

The walk-forward harness answers "is the pipeline better than buy-and-hold?" It replays the full analysis at each grid date using only data known at that date.

```bash
uv run python -m app.backtest --tickers NVDA,AMD,META --start 2026-03-01 --end 2026-06-30 --step 21
```

## Point-in-time data

Six months of OHLCV ending at each decision date and company news filtered to `published <= date` (anti-look-ahead, enforced in code). Fundamentals have no point-in-time source, so replays exclude the fundamental analyst by default; `--allow-current-fundamentals` opts back into current-vintage data and the report carries a large look-ahead warning. Social posts have no point-in-time archive either, so the Sentiment Analyst replays with an empty set (thin-volume neutral) instead of leaking present-day chatter. Portfolio context and decision memory are disabled during replay so nothing leaks from after the date.

## Grading with costs

BUY earns the window's return minus a 2×5bp round-trip cost, SELL scores 0 by default (long-only; `--short` grades shorts), HOLD scores 0, each compared with SPY over the same window. Aggregates: hit rate, cumulative return, Sharpe, max drawdown, and a buy-and-hold baseline.

## Baselines and honest experiments

- **Baselines**: every report includes an all-HOLD baseline, per-ticker buy-and-hold, and a deterministic momentum baseline under the same costs.
- **Holdout** (`--holdout YYYY-MM-DD`): dates before the holdout form the tune period and dates on/after it an untouched test period, each with its positioned sample size, a 95% bootstrap CI for mean alpha, and a plain verdict that refuses to promote results on thin or inconclusive samples.
- **Paired experiments** (`--paired depth=fast:expert`; also `rebuttals`, `forecast`, `sentiment`, `model`): two backtests that differ in exactly that one dimension, sharing the same snapshot cache, dates, costs, and seed, reporting the paired alpha difference with its own bootstrap interval. Tune debate depth here, not by eyeballing one report.

## Reproducibility

Each report is written with a manifest (`manifest-<name>.json`) recording the code revision, decision policy version, configuration, a hash of every snapshot consumed, and the random seeds; the same manifest plus cache reproduces the same mock report.

## Mock mode and costs

Mock mode is the default: free and deterministic. `--llm` runs the real agents after printing a cost estimate, and flags the result `memorization_risk: high` because the model's training data already contains historical outcomes.

## Reports and cache

Reports land in [`docs/backtests/`](https://github.com/kingabzpro/BetterTradingAgents/tree/main/docs/backtests) as JSON + markdown; snapshots are cached in SQLite (`BACKTEST_CACHE`, and `BACKTEST_OFFLINE=1` makes cache misses fail instead of hitting the network), so re-runs with a warm cache make zero network calls. `uv run python scripts/backtest_smoke.py` regenerates the 3-ticker baseline report.

The committed holdout report is [`docs/backtests/report-holdout.md`](https://github.com/kingabzpro/BetterTradingAgents/blob/main/docs/backtests/report-holdout.md); its verdict honestly reports the sample as too small to promote.
