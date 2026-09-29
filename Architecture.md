# Architecture

How the system is built and how each subsystem works. The [README](https://github.com/kingabzpro/BetterTradingAgents) covers what a user sees; this page covers why it is built that way.

## The pipeline

```mermaid
flowchart LR
    T["📈 Tickers<br/>up to five per run"] --> D["📡 Market data<br/>yfinance · Finnhub · Olostep · TimeGPT"]

    subgraph RESEARCH["🔬 Research: five analysts in parallel"]
        direction TB
        TA["Technical<br/>SMA · RSI · MACD · volume"]
        FA["Fundamentals<br/>growth · margins · valuation"]
        NA["News<br/>headlines · catalysts"]
        SA["Sentiment<br/>Reddit · StockTwits chatter"]
        FC["Forecast<br/>TimeGPT vs own noise band"]
        TA ~~~ FA ~~~ NA ~~~ SA ~~~ FC
    end

    subgraph DEBATE["⚔️ Debate: bull vs bear"]
        direction TB
        BULL["🐂 Bull researcher<br/>strongest case to buy"]
        RB["Rebuttal round<br/>each side answers the other"]
        BEAR["🐻 Bear researcher<br/>risks and downsides"]
        BULL --- RB --- BEAR
    end

    D --> RESEARCH
    RESEARCH --> DEBATE
    DEBATE --> PM["👔 Portfolio Manager<br/>weighs debate, holdings, track record"]
    TRACK["📜 Track record<br/>decision memory + walk-forward backtests<br/>calls graded vs SPY after costs"] --> PM
    PM --> RISK["🛡️ Risk gate<br/>vol-scaled size · exposure caps · forecast check"]
    RISK --> RESULT["✅ BUY · HOLD · SELL<br/>confidence + size + reasoning trail"]
    RESULT --> CHAT["💬 Chat with the manager<br/>grounded in this run, you decide"]
    RESULT --> ORDER["🧾 Paper order<br/>review step, explicit confirm"]
    ORDER --> BROKER["🛡️ Alpaca paper adapter<br/>server-side guards · client_order_id idempotency"]
    BROKER --> PAPER["🟢 Alpaca paper account<br/>simulated fills, never live"]
    PAPER --> PORT["📊 Portfolio page<br/>equity curve · order lifecycle<br/>return + alpha vs SPY"]
```

The research, data-fetch, and debate stages run concurrently with `asyncio.gather`; every agent is a single-agent CrewAI crew, so one agent failing never kills a run (its slot becomes None and downstream agents are told the input is missing). Multiple tickers run side by side, with one portfolio snapshot shared across the run. LLM failures get one classified retry each: 429/5xx waits and retries (1s, then 4s), a rejected `response_format` disables JSON mode for the role, a rejected stream disables streaming, and malformed output is retried once with the validation error fed back.

## Module layout

```
app/
  main.py        FastAPI routes, SSE stream
  cli.py         console entry points: uv run app / uv run test
  workflow.py    3-stage pipeline (research -> debate -> manager) + usage tracking
  chat.py        follow-up Q&A with the manager persona, grounded in a finished run
  risk.py        deterministic sizing + exposure caps
  cost.py        per-role model cost estimate against a dated list-price table
  quality.py     data-quality metadata: freshness, coverage, provider fallbacks
  backtest/      walk-forward harness (point-in-time data, grading, reports)
  agents/        one module per agent (prompt, schema, mock fallback)
  tools/         market data (Finnhub/Olostep/yfinance), indicators
  runs.py        active run coordination and event fan-out
  run_history.py SQLite persistence for completed/interrupted runs
  memory.py      decision log + realized-return/SPY-alpha reflection
  calibration.py confidence buckets, reliability table, Brier loss
  broker.py      Alpaca paper adapter: account/position reads, guarded
                 submissions, order lifecycle, performance. The paper account
                 IS the portfolio; there is no local ledger
static/          vanilla HTML + ES-module JS + per-page CSS, no build step
  js/            one module per concern: app entry, run lifecycle, SSE events,
                 rendering, chat, portfolio page; shared via native ES imports
  css/           base.css (tokens, chrome, shared components) plus one sheet
                 per page: analysis, history, portfolio, watchlist, compare
                 (the paper trading view lives in portfolio.css/js)
scripts/         offline checks + the setup wizard (uv run test / uv run setup)
backtests/       generated backtest reports, manifests, and the snapshot cache
static/          app assets; README screenshots live in static/screenshots
```

## TimeGPT forecasting

Each analysis includes a five-trading-day price forecast. The app sends up to 512 historical daily closes from yfinance to Nixtla's pretrained `timegpt-1` model, then reports the fifth predicted close and its percentage change from today's price. A dedicated Forecast Analyst interprets that projection by weighing it against implied volatility and the local trend fit, so the debate gets an interpreted view, not just raw numbers.

TimeGPT is optional and resilient by design:

- With `NIXTLA_API_KEY`, the app uses Nixtla's hosted zero-shot forecasting API.
- Without a key, or when TimeGPT is unavailable, a local 60-day log-linear trend provides the same output fields so an analysis can still finish.
- The live-analysis card and completed summary identify Nixtla TimeGPT when it produced the forecast; otherwise they identify the local model. Projections are supporting evidence, never a guaranteed target or probability of profit.

## Social sentiment

A Sentiment Analyst joins the research stage at Medium and Expert depth. Olostep runs a site-restricted search (`{ticker} stock (site:reddit.com OR site:stocktwits.com)`) and the agent reads the crowd's mood for the bull/bear debate, weighing hype skeptically rather than mistaking bravado for conviction. Honesty about thin data is built in: fewer than three posts reads as **neutral with low confidence** ("social volume too thin to mean anything"), never as a signal, and the results card shows the reading with links to the underlying threads. Without an `OLOSTEP_API_KEY` the same thin-volume neutral applies. Backtest replays have no point-in-time social archive, so they run with an empty set and the honest neutral reading rather than leaking present-day chatter into past dates.

## Decision memory

The app keeps a decision log in SQLite and learns from realized outcomes, the mechanism TradingAgents credits for much of its edge:

- Every completed run records its call (ticker, decision, confidence, price, both cases) plus calibration provenance (outlook, depth, manager model, policy version).
- Past decisions are graded once their evaluation window closes (`MEMORY_HORIZON_DAYS`, default 21 days) on realized return and alpha vs SPY from yfinance closes. Younger decisions get an honest partial-window grade while their window is still open.
- On the next run of the same ticker, the Portfolio Manager sees the three most recent graded calls plus two cross-ticker lessons, each with a one-line verdict such as "the bullish call beat the market" or "standing aside missed a 4.9% gain". The manager is instructed to treat them as weak evidence: one or two outcomes never outweigh current research.
- Lessons are deterministic sentences by default. Set `MEMORY_REFLECT_WITH_LLM=1` to have the LLM write a two-sentence lesson per matured decision instead.

## Live execution

Server-Sent Events update the interface as every agent moves from waiting to running, complete, or failed, with progress bars per ticker. One polite live-region announcement happens per finished ticker, not per agent step.

An opt-in live reasoning stream exists (`STREAM_REASONING=1`): each agent's tokens fill a collapsible pane under its row while it works. It is **off by default**: in practice the stream is mostly the model's final JSON blob, which reads as noise next to the result card. Token events are live-only (reconnects and run history replay results, never thousands of cosmetic chunks), a provider that rejects streaming is auto-detected and dropped, and mock mode streams deterministic text so the path stays testable.

## Risk gate

Deterministic code owns money and limits; LLMs summarize evidence. Every BUY is sized by volatility, then capped by `MAX_POSITION_PCT` (one ticker), `MAX_INVESTED_PCT` (total exposure), and `MIN_CASH_PCT` (cash buffer). A 5-day forecast beyond the stock's own ±1σ noise band downgrades the trade, and one past half the band halves its size. Downgrades are flagged in `risk_flags` and rendered as `Manager: BUY -> Final: HOLD`, never silent.

## Alpaca paper trading

`app/broker.py` is the only module that talks to Alpaca. The SDK client is
constructed with `paper=True` hardcoded and there is no base-url override, so
no configuration can reach the live broker. The Alpaca account, positions,
orders, and equity curve are the source of truth and are fetched fresh on
every read; a local `broker_orders` table records only the orders this app
placed plus their decision linkage, which Alpaca does not store.

Submissions are deterministic code, never the LLM: server-side guards run in
order before any HTTP call (kill switch, ticker, decision match and freshness,
account state, SELL position check with an anti-short haircut, duplicate
guard, per-order and daily caps). The order row is persisted with its
`client_order_id` before the POST, so a timeout leaves state `unknown` whose
only recovery is a lookup by client id, never a blind second submission.
Replay migrates open local positions into paper orders with deterministic
The Portfolio page carries the whole paper view (summary, equity curve,
positions, order lifecycle, per-order performance vs SPY, and a CSV download
of the open positions); `/trading` redirects there. The former demo portfolio
was removed: the paper account is the only holdings record, and the manager
and risk gate read their context from it.

## Discovery: I Am Feeling Lucky

The backend screens U.S.-listed companies (market cap $1B-$50B, at least $100M trailing revenue with 10% growth, over 500,000 average daily shares traded), then ranks them with a score grounded in the published cross-sectional momentum literature:

- **3-6 month formation momentum, skipping the most recent month** (Jegadeesh & Titman 1993; Jegadeesh 1990): stocks that grinded higher over months keep working; a fresh blow-off month is excluded from the signal and penalized, because last-month returns tend to revert.
- **Path smoothness** (Da, Gurun & Warachka 2014, "frog in the pan"): steady climbs with many up days carry more persistent momentum than jumpy spikes with the same total return.
- **52-week-high proximity** (George & Hwang 2004): nearness to the yearly high predicts returns better than raw momentum and does not revert long-term.
- **Volatility scaling** (Barroso & Santa-Clara 2015): the momentum term is divided by realized volatility, the crash-reducing construction from the momentum-timing literature.

The selected outlook changes the formation-window weights. The five highest-ranked candidates go through the normal analyst, debate, manager, and risk workflows. The expensive screen is cached in memory for 3,600 seconds under a lock (no duplicate provider refreshes), failed snapshots are never cached, and the ranking is a research starting point, not a promise.

## Cost estimation

Every result carries a `cost_estimate` computed by `app/cost.py` from per-role token usage (manager / analysts / debate each price against their own model). Prices are public list rates in a dated table (checked 2026-09-10: GLM-5.3 $1.40/$4.40, GLM-5.3-Flash $0.15/$0.50, gpt-5.6-luna $0.20/$1.20 per 1M input/output, plus common OpenAI rates). `LLM_PRICE_IN`/`LLM_PRICE_OUT` override the table for custom endpoints. An unpriced model is reported as unpriced: the UI shows a floor (`at least $x`) or `cost unknown`, never a confident wrong number. Mock mode records no tokens and shows nothing.
