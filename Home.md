# 👋 Welcome

BetterTradingAgents is a crew of AI agents that researches stocks for you. Five analysts dig into technicals, fundamentals, news, Reddit vibes, and a price forecast, a bull and a bear argue about it, and a manager makes the final **BUY / HOLD / SELL** call with the full reasoning attached. Connect a free Alpaca paper account and the calls turn into simulated orders, with an optional autopilot that runs whole sessions on a schedule.

> [!WARNING]
> Educational project, not investment advice. Everything trades on a paper account; nothing here touches real money.

## Start here (about 5 minutes)

1. Install [Python 3.12+](https://www.python.org/) and [uv](https://docs.astral.sh/uv/).
2. Grab the code and dependencies:
   ```bash
   git clone https://github.com/kingabzpro/BetterTradingAgents.git
   cd BetterTradingAgents
   uv sync
   ```
3. Get **one LLM key** (pick whichever looks easiest on [Providers](Providers)). No key yet? Skip this: the app runs in clearly labeled mock mode without one. When you're ready for the full experience, grab the free data keys on the same page.
4. `uv run setup` answers a few questions and writes your `.env`. Then `uv run app`.
5. Open http://127.0.0.1:8000, click a quick-add chip like `NVDA, AMD, META`, hit **Analyze Stocks**, and watch the agents work.

From there: read the [Usage](Usage) walkthrough, make the calls yours in the per-ticker manager chat, and poke around [Configuration](Configuration) when you want to tune things. Everything can also be changed later in the app's Settings page, no file editing and no restarts.

![Home screen](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/home.png)

## Pages

| Page | What it covers |
|---|---|
| [Providers](Providers) | Where to get every key, with sign-up links and what's optional |
| [Usage](Usage) | Screen-by-screen walkthrough: analysis, results, chat, paper trading, autopilot, notifications |
| [Configuration](Configuration) | Every environment variable, recommended models, per-role model splits |
| [API](API) | REST endpoints, the full result schema, SSE events |
| [Architecture](Architecture) | How each subsystem works, module by module |
| [Backtesting](Backtesting) | Replay the pipeline at past dates and grade it honestly |
| [Testing](Testing) | The offline check catalog |
| [Roadmap](Roadmap) | What shipped and what's next |
| [Accessibility](Accessibility) | The verification protocol |

## Why trust the design?

You shouldn't, until you've seen the receipts. The multi-agent shape improves on the [TradingAgents paper](https://arxiv.org/abs/2412.20138), the discovery screen's momentum score follows the published literature, and every call the app makes is graded against what the market actually did 21 days later. The curated reading list lives on the [Roadmap](Roadmap).
