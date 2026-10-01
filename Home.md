BetterTradingAgents is a real-time, multi-agent AI stock research and paper-trading app powered by CrewAI: an improved and streamlined version of the [TradingAgents](https://github.com/TauricResearch/TradingAgents) concept with a faster parallel workflow, live progress, explainable decisions, risk controls, scheduled paper-trading sessions (autopilot), and in-app settings with OS-keychain secret storage.

This wiki holds the deep documentation. The [README](https://github.com/kingabzpro/BetterTradingAgents) stays short on purpose: install, run, and a tour of the app. Everything else lives here.

![Home screen](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/home.png)

## Quick start

```bash
git clone https://github.com/kingabzpro/BetterTradingAgents.git
cd BetterTradingAgents
uv sync        # install dependencies
uv run setup   # interactive wizard: pick a provider, paste keys, done
uv run app     # start the app on http://127.0.0.1:8000
uv run test    # fast offline check suite
```

No LLM key? The complete workflow runs in clearly labeled rule-based mock mode on live market data.

## Pages

| Page | What it covers |
|---|---|
| [Usage](Usage) | Screen-by-screen walkthrough: analysis, results, chat, discovery, paper trading, autopilot, notifications, settings |
| [Configuration](Configuration) | The Settings page, every environment variable, the setup wizard, recommended models, per-role model splits |
| [API](API) | REST endpoints, the full result schema, SSE events |
| [Architecture](Architecture) | The pipeline, module layout, and how each subsystem works (forecast, sentiment, memory, risk gate, paper trading, autopilot, settings and secrets, drive-by guard, notifications, discovery, cost estimate) |
| [Backtesting](Backtesting) | Walk-forward replay, point-in-time rules, grading, baselines, holdout and paired experiments |
| [Testing](Testing) | The offline check catalog and how to run each group |
| [Roadmap](Roadmap) | The research-backed development plan and what has shipped |
| [Accessibility](Accessibility) | The verification protocol: automated browser smoke test plus the manual screen-reader pass |

## Research backing

- [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138) -
  the multi-agent design this project improves on: parallel research, bull/bear
  debate, risk oversight, and reflection.
- [Jegadeesh & Titman (1993)](https://ideas.repec.org/r/bla/jfinan/v48y1993i1p65-91.html) and
  [Barroso & Santa-Clara (2015)](https://ideas.repec.org/a/eee/jfinec/v116y2015i1p111-120.html) -
  the formation momentum and volatility scaling behind the discovery score.

The curated list, and how each finding shapes the plan, is on the
[Roadmap](Roadmap) (subsystem evidence, evaluation honesty, and the paper's
limits); component-level discovery citations live on the
[Architecture](Architecture) page.

## The short version

Enter up to five stock tickers. Five researchers (technical, fundamental, news, social sentiment, forecast) work in parallel, bull and bear debate with a rebuttal round, and a risk-gated **BUY / HOLD / SELL** decision comes back with a suggested position size and the full reasoning trail. Every completed call is remembered and graded against what the market actually did, so the Portfolio Manager brings a track record to the next decision.

> [!WARNING]
> BetterTradingAgents is an educational project, not investment advice. The portfolio is simulated; nothing in this project executes real trades.
