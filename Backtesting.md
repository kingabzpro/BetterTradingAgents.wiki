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

## Reproducible walk-forward example

Run this in a fresh checkout with Python 3.12 or later and [uv](https://docs.astral.sh/uv/getting-started/installation/). Dependency installation needs internet access. The checks use local fixtures and require no market-data, LLM, or Alpaca credentials.

```bash
git clone https://github.com/kingabzpro/BetterTradingAgents.git
cd BetterTradingAgents
git checkout --detach 288f4d33fa8ba2f46941f8a8f719d12cc682c82f
uv sync --locked
uv run --locked test backtest broker_sync
```

- **Dataset.** The mock pipeline replays three decision dates for NVDA and AMD, 21 calendar days apart, with a 21-day grading horizon. The check generates weekday price and volume data for the two tickers and a synthetic SPY close series. It also supplies dated news fixtures and verifies that future news is excluded. The date grid is relative to the day the check runs. [Dataset generator and replay check](https://github.com/kingabzpro/BetterTradingAgents/blob/288f4d33fa8ba2f46941f8a8f719d12cc682c82f/scripts/check_backtest.py#L285-L435)
- **Baselines.** Buy and hold measures the return from owning shares across the replay. The deterministic momentum rule sees the same snapshots and uses the same grading and costs as the mock pipeline. The fixture report shows gross buy-and-hold returns and compares each positioned decision's net return with gross SPY over the same window. [Report calculations](https://github.com/kingabzpro/BetterTradingAgents/blob/288f4d33fa8ba2f46941f8a8f719d12cc682c82f/app/backtest/run.py#L224-L269)
- **Costs.** Each positioned decision pays 5 basis points per side, or 0.10 percentage points round trip. For example, the fixture checks that a BUY from 100 to 110 earns 9.90% net and 9.40 percentage points above SPY's 0.50% return. HOLD and long-only SELL score zero. The model uses closing prices and a flat cost, with no separate spread, slippage, borrow, or liquidity model. [Grading code](https://github.com/kingabzpro/BetterTradingAgents/blob/288f4d33fa8ba2f46941f8a8f719d12cc682c82f/app/backtest/grade.py#L45-L101)
- **Expected result.** The smoke test checks six graded decisions, the baseline calculations, and the snapshot hashes in the manifest. It runs the same replay again from its temporary cache and verifies identical results and manifest contents apart from the generation timestamp. This fixture demonstrates the mechanics of the replay.

For a historical-market run, use the quickstart above. It fetches daily Yahoo Finance data through yfinance for NVDA, AMD, META, and SPY, plus historical headlines when Finnhub is configured. Keep the report, manifest, and cache together to preserve the inputs for a rerun.

### Live GLM-5.4 results

I ran `zai-org/GLM-5.4` through Modal's live API on December 5, 2026 UTC. The endpoint returned 54 successful responses for the Fast pipeline's technical, forecast, and manager agents. All 18 decisions were graded.


#### What if you just held the stocks?

Put a third of $10,000 into each of NVDA, AMD and META at the first execution close. Keep those shares through July 6, with no rebalancing. On the full run that basket gained **58.92% after costs**, ahead of GLM-5.4's **44.31%**. The rule-based agents finished at **61.45%**. Starting over on May 4, GLM gained **23.21%** and the basket gained **19.45%**.

| Strategy | Full net return | Full ending value | Full max drawdown | Later net return | Later max drawdown |
|---|---:|---:|---:|---:|---:|
| GLM-5.4 | +44.31% | $14,430.60 | 8.50% | +23.21% | 7.19% |
| Rule-based agents | +61.45% | $16,144.82 | 10.79% | +22.84% | 9.12% |
| Momentum | -1.06% | $9,893.99 | 7.67% | -3.76% | 7.37% |
| Buy and hold · NVDA, AMD, META | +58.92% | $15,892.40 | 12.56% | +19.45% | 11.38% |
| Buy and hold · SPY | +9.93% | $10,992.71 | 7.72% | +4.80% | 4.49% |

The full run goes from the March 2 close to the July 6 close. The later run starts fresh at the May 4 close and ends July 6. Each strategy starts with $10,000 and pays 5 basis points each time it buys or sells, including liquidation at the end. The stock strategies start with one-third of the capital allocated to each ticker. SPY uses the entire amount. The portfolios use fractional shares, with no leverage or transfers between tickers.

For the three signal strategies, a BUY invests that ticker's allocation from the first trading close on or after the signal. A consecutive BUY keeps the position in place. Under the original replay's long-only scoring, SELL and HOLD mean no position for the coming window, so the funded version exits any existing position on either signal. Once a position is closed, the proceeds stay with that ticker for its next BUY. We mark the portfolios to market at each daily close to calculate drawdown. These are hypothetical fills at closing prices using the saved live-run decisions, with no new model calls or broker orders.

#### Decision-level diagnostics

The app's original report grades windows individually. In the later slice, GLM took four positions and all four were profitable. AMD accounted for three of those positions and about 89% of the summed net returns. Four positions fall well short of the project's 30-position minimum for evaluating an edge.

The replay uses daily Yahoo Finance prices via yfinance for NVDA, AMD, META and SPY. It reuses the 18 historical snapshots from the quickstart, including dated Finnhub headlines, and grades both pipelines on the same entry and exit prices. Six decision dates run from March 1 to June 14 at 21-day intervals. The nominal horizon is 21 calendar days, with exits at the first available close on or after the target date. The May 1 cutoff splits the dates for reporting. This historical comparison cannot rule out model memorization or test the effect of prompt tuning. Fundamentals are excluded, and positioned trades pay 10 basis points round trip. Cash scores zero.

**Later dates · May 3 to June 14**

| Strategy | Graded | Buy / Sell / Hold | Positions | Hit rate | Mean net | Mean alpha (pp) | 95% alpha interval (pp) | Compounded score | Sharpe | Max drawdown |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| GLM-5.4 | 9 | 4 / 3 / 2 | 4 | 100.0% | +8.07% | +15.38 | +5.14 to +28.20 | +90.49% | 2.69 | 0.00% |
| Momentum | 9 | 4 / 0 / 5 | 4 | 25.0% | -0.12% | -1.65 | -5.39 to +3.70 | -1.52% | -0.15 | 4.80% |
| Mock agents | 9 | 5 / 1 / 3 | 5 | 80.0% | +7.92% | +11.79 | +1.84 to +23.94 | +87.98% | 2.62 | 1.32% |

**All dates · March 1 to June 14**

| Strategy | Graded | Buy / Sell / Hold | Positions | Hit rate | Mean net | Mean alpha (pp) | 95% alpha interval (pp) | Compounded score | Sharpe | Max drawdown |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| GLM-5.4 | 18 | 7 / 7 / 4 | 7 | 85.7% | +6.32% | +12.25 | +1.35 to +23.79 | +170.00% | 2.10 | 3.19% |
| Momentum | 18 | 7 / 0 / 11 | 7 | 42.9% | +0.79% | +0.19 | -2.93 to +3.24 | +14.06% | 0.95 | 4.80% |
| Mock agents | 18 | 8 / 4 / 6 | 8 | 87.5% | +7.68% | +13.59 | +4.88 to +23.52 | +237.14% | 2.48 | 1.32% |

<details>
<summary>Earlier dates and per-ticker results</summary>

**Earlier dates · March 1 to April 12**

| Strategy | Graded | Buy / Sell / Hold | Positions | Hit rate | Mean net | Mean alpha (pp) | 95% alpha interval (pp) | Compounded score | Sharpe | Max drawdown |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| GLM-5.4 | 9 | 3 / 4 / 2 | 3 | 66.7% | +4.58% | +8.07 | -8.86 to +33.61 | +41.74% | 1.54 | 3.19% |
| Momentum | 9 | 3 / 0 / 6 | 3 | 66.7% | +1.70% | +2.65 | +1.00 to +3.73 | +15.81% | 2.02 | 0.97% |
| Mock agents | 9 | 3 / 3 / 3 | 3 | 100.0% | +7.43% | +16.59 | -0.55 to +33.61 | +79.35% | 2.34 | 0.00% |

**Live GLM-5.4 by ticker · full grid**

| Ticker | Graded | Buy / Sell / Hold | Hit rate | Mean net | Mean alpha (pp) | Compounded score | Sharpe | Max drawdown | Gross buy and hold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| NVDA | 6 | 2 / 2 / 2 | 100.0% | +2.21% | +1.73 | +13.71% | 2.84 | 0.00% | +10.50% |
| AMD | 6 | 4 / 1 / 1 | 100.0% | +17.29% | +22.78 | +145.28% | 4.32 | 0.00% | +175.74% |
| META | 6 | 1 / 4 / 1 | 0.0% | -0.53% | -8.86 | -3.19% | -1.86 | 3.19% | -7.22% |

Gross SPY buy and hold for the full span was **+10.10%**.

</details>

Mean net includes cash windows. Hit rate and mean alpha use positioned windows only, with alpha measured against gross SPY over the matching window. The 95% interval resamples individual decisions, which can move together. The compounded score, Sharpe and drawdown describe the sequence of decisions. For example, the +170.00% score compounds overlapping windows at full weight. The Sunday signals also use the preceding close as entry even though an order placed after the signal couldn't get that fill. Use the funded portfolio table above to compare strategies on the same starting capital.

<details>
<summary>All 18 decisions and matched momentum calls</summary>

| Signal date | Ticker | GLM call | Confidence | Entry close | Exit close | GLM net | SPY | GLM alpha (pp) | Momentum call | Momentum net |
|---|---|---|---:|---:|---:|---:|---:|---:|---|---:|
| 2026-03-01 | AMD | SELL | 0.62 | 200.21 | 202.68 | 0.00% | -4.20% | — | HOLD | 0.00% |
| 2026-03-01 | META | HOLD | 0.50 | 646.52 | 603.02 | 0.00% | -4.20% | — | HOLD | 0.00% |
| 2026-03-01 | NVDA | SELL | 0.60 | 176.49 | 174.96 | 0.00% | -4.20% | — | BUY | -0.97% |
| 2026-03-22 | AMD | HOLD | 0.60 | 201.33 | 246.83 | 0.00% | +5.79% | — | HOLD | 0.00% |
| 2026-03-22 | META | SELL | 0.60 | 592.64 | 633.44 | 0.00% | +5.79% | — | BUY | +6.78% |
| 2026-03-22 | NVDA | SELL | 0.58 | 172.03 | 188.58 | 0.00% | +5.79% | — | BUY | +9.52% |
| 2026-04-12 | AMD | BUY | 0.58 | 245.04 | 341.54 | +39.28% | +5.67% | +33.61 | HOLD | 0.00% |
| 2026-04-12 | META | BUY | 0.55 | 628.78 | 609.36 | -3.19% | +5.67% | -8.86 | HOLD | 0.00% |
| 2026-04-12 | NVDA | BUY | 0.55 | 187.90 | 197.71 | +5.12% | +5.67% | -0.55 | HOLD | 0.00% |
| 2026-05-03 | AMD | BUY | 0.55 | 360.54 | 503.89 | +39.66% | +4.15% | +35.51 | HOLD | 0.00% |
| 2026-05-03 | META | SELL | 0.62 | 607.71 | 611.29 | 0.00% | +4.15% | — | HOLD | 0.00% |
| 2026-05-03 | NVDA | BUY | 0.55 | 197.68 | 214.03 | +8.17% | +4.15% | +4.01 | HOLD | 0.00% |
| 2026-05-24 | AMD | BUY | 0.55 | 467.51 | 547.26 | +16.96% | +1.23% | +15.73 | HOLD | 0.00% |
| 2026-05-24 | META | SELL | 0.60 | 609.21 | 593.01 | 0.00% | +1.23% | — | BUY | -2.76% |
| 2026-05-24 | NVDA | HOLD | 0.55 | 214.50 | 211.87 | 0.00% | +1.23% | — | BUY | -1.32% |
| 2026-06-14 | AMD | BUY | 0.58 | 511.57 | 552.05 | +7.81% | +1.55% | +6.27 | BUY | +7.81% |
| 2026-06-14 | META | SELL | 0.60 | 566.01 | 599.82 | 0.00% | +1.55% | — | HOLD | 0.00% |
| 2026-06-14 | NVDA | HOLD | 0.50 | 204.63 | 195.02 | 0.00% | +1.55% | — | BUY | -4.80% |

</details>

**Run the live example**

Use the pinned checkout above and set `MODAL_BASE_URL` to the OpenAI-compatible `/v1` URL for your deployment. Keep `MODAL_API_KEY` in your environment. Run from a fresh checkout without per-agent model overrides.

```bash
: "${MODAL_BASE_URL:?Set your Modal /v1 URL}" "${MODAL_API_KEY:?Set your Modal API key}"
PYTHON_DOTENV_DISABLED=1 LLM_BASE_URL="$MODAL_BASE_URL" LLM_API_KEY="$MODAL_API_KEY" \
LLM_MODEL="zai-org/GLM-5.4" LLM_TEMPERATURE=0 LLM_TIMEOUT_SECONDS=180 LLM_CONCURRENCY=3 \
uv run --locked python -m app.backtest --tickers NVDA,AMD,META --start 2026-03-01 \
  --end 2026-06-30 --step 21 --horizon 21 --depth fast --holdout 2026-05-01 \
  --seed 7 --llm --name glm54 --out backtests/glm54
```

The CLI asks before sending paid requests. It writes the Markdown report, decision JSON and a manifest with the code revision and 18 snapshot fingerprints. The live and mock manifests for the run above have matching fingerprints. Keep the cache with the manifest for a same-data rerun. Historical feeds can be revised and live responses can vary between runs. The replay sends zero broker orders.


### How paper orders are tracked

The historical replay writes reports and a manifest. It sends zero orders. When the app submits an Alpaca paper order, it first inserts a row in the local SQLite `broker_orders` table. The row records the client order ID, research run ID, ticker, side, quantity, and decision details. The app reconciles by client order ID and saves Alpaca's order ID, status, filled quantity, and average fill price. The Trades page and the local `GET /api/broker/orders` endpoint show those records. The offline `broker_sync` check uses a fake broker to demonstrate recovery of pending orders, partial-fill updates, and drift detection. [Trades walkthrough](https://github.com/kingabzpro/BetterTradingAgents/wiki/Usage#paper-trading-with-alpaca-optional) · [Broker reconciliation check](https://github.com/kingabzpro/BetterTradingAgents/blob/288f4d33fa8ba2f46941f8a8f719d12cc682c82f/scripts/check_broker_sync.py)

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

Reports include all-HOLD and momentum baselines. Momentum uses the same costs as the pipeline. Buy-and-hold and SPY comparison returns are gross. Ungraded decisions (no entry or completed exit yet) and failed snapshots are skipped with a warning; compare the graded count against `tickers × grid dates` and investigate shortfalls.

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
