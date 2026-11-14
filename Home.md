BetterTradingAgents is a crew of AI agents that researches stocks for you. Five analysts dig into technicals, fundamentals, news, Reddit vibes, and a price forecast, a bull and a bear argue about it, and a manager makes the final **BUY / HOLD / SELL** call with the full reasoning attached. Connect a free Alpaca paper account and the calls turn into simulated orders, with an optional autopilot that runs whole sessions on a schedule.

> [!WARNING]
> Educational project, not investment advice. Everything trades on a paper account; nothing here touches real money.

## Portable binaries (Python included)

Download and extract a desktop archive from [GitHub Releases](https://github.com/kingabzpro/BetterTradingAgents/releases/latest):

- **Windows x64:** `bettertradingagents-desktop-windows-x64.zip` — double-click `bettertradingagents.exe`.
- **Linux x64:** `bettertradingagents-desktop-linux-x64.tar.gz` — run `./bettertradingagents`.

The app opens in its own window and includes Python. Keep `_internal` beside the executable. Add your provider URL, model, and API key in **Settings**; without a key, the app uses mock mode. Values in a `.env` file beside the executable or in system environment variables take priority and require a restart when changed.

Windows requires Microsoft Edge WebView2. Linux requires a graphical desktop and Qt libraries; on Ubuntu, install them with:

```bash
sudo apt install libxcb-cursor0 libxkbcommon-x11-0 libxcb-xinerama0 libxcb-icccm4 libxcb-keysyms1 libxcb-render-util0 libxcb-xkb1 libxcb-shape0 libegl1
```

The terminal-based downloads remain available:

Download `bettertradingagents-windows-x64.zip` or `bettertradingagents-linux-x64.tar.gz` from [GitHub Releases](https://github.com/kingabzpro/BetterTradingAgents/releases/latest). Extract the archive and run the matching command from the `bettertradingagents` folder.

- **Windows x64** `.\bettertradingagents.exe`
- **Linux x64 (Ubuntu 22.04 or newer)** `./bettertradingagents`

On Windows, you can also double-click `bettertradingagents.exe` to start the server in a terminal, then click the URL it prints. Keep the terminal open while using the app.

Keep `_internal` beside the executable. Open the URL printed in the terminal (usually `http://127.0.0.1:8000`) and add provider keys in **Settings**.

## Run from source

1. Install [Python 3.12+](https://www.python.org/) and [uv](https://docs.astral.sh/uv/).
2. Grab the code and dependencies:
   ```bash
   git clone https://github.com/kingabzpro/BetterTradingAgents.git
   cd BetterTradingAgents
   uv sync
   ```
3. Get **one LLM key** (pick whichever looks easiest on [Providers](Providers)). No key yet? Skip this: the app runs in clearly labeled mock mode without one. When you're ready for the full experience, grab the free data keys on the same page.
4. `uv run setup` sets up your provider keys. Then `uv run app`.
5. Open http://127.0.0.1:8000, click a quick-add chip like `NVDA, AMD, META`, hit **Analyze Stocks**, and watch the agents work.

From there: read the [Usage](Usage) walkthrough, make the calls yours in the per-ticker manager chat, and poke around [Configuration](Configuration) when you want to tune things. Everything can also be changed later in the app's Settings page, no file editing and no restarts.

![Home screen](https://raw.githubusercontent.com/kingabzpro/BetterTradingAgents/main/static/screenshots/home.png)

## Pages

| Page | What it covers |
|---|---|
| [Providers](Providers) | Where to get every key, with sign-up links and what's optional |
| [Usage](Usage) | Screen-by-screen walkthrough with screenshots: analysis, results, manager chat, incognito mode, history, paper trading, autopilot, notifications, experimental features |
| [Configuration](Configuration) | Every environment variable, recommended models, per-role model splits |
| [API](API) | REST endpoints, the full result schema, SSE events |
| [Architecture](Architecture) | How each subsystem works, module by module |
| [Backtesting](Backtesting) | Replay the pipeline at past dates and grade it honestly |
| [Testing](Testing) | The offline check catalog |
| [Roadmap](Roadmap) | What shipped and what's next |

## Why trust the design?

You shouldn't, until you've seen the receipts. The multi-agent shape improves on the [TradingAgents paper](https://arxiv.org/abs/2412.20138), the discovery screen's momentum score follows the published literature, and every call the app makes is graded against what the market actually did 21 days later. The curated reading list lives on the [Roadmap](Roadmap).
