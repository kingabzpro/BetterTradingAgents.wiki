Short version: **one LLM key** makes the agents smart, and **four free provider keys** unlock the full experience: sentiment, fundamentals, forecasts, and paper trading. They are not nice-to-haves, grab all of them; the whole set takes about ten minutes.

No key at all? The app still runs in **mock mode**: the whole workflow works on live market data with rule-based agents, clearly labeled so you know what you're looking at. Great for a first look.

## The one key you need: an LLM

Click a link, create the account, copy the API key it hands you, paste it in. That's it.

| Provider | Click here to sign up and grab your key | Why pick it |
|---|---|---|
| [Z.AI (GLM)](https://z.ai/manage-apikey/apikey-list) | opens the Z.AI API key page | Cheap and fast. GLM-5.3-Flash is a great everyday default |
| [DeepSeek](https://platform.deepseek.com/api_keys) | opens the DeepSeek API key page | Solid reasoning at low prices |
| [OpenRouter](https://openrouter.ai/keys) | opens the OpenRouter key page | One key, hundreds of models to swap between |
| [Alibaba Qwen](https://modelstudio.console.alibabacloud.com/) | opens Model Studio, where the DashScope key lives | Fast models with big context windows |
| [Fireworks AI](https://fireworks.ai/account/api-keys) | opens the Fireworks API key page | Hosted open models (Llama 4, DeepSeek, Qwen, Kimi) at pay-per-token rates; new accounts get $1 in free credits. Model IDs use the full form `accounts/fireworks/models/<model>` |
| [OpenAI](https://platform.openai.com/api-keys) | opens the OpenAI API key page | The classic; usually the priciest option |

Every one of those pages walks you through creating an account first if you don't have one; the key is a string like `sk-...` on the same screen.

## Which model? (our recommendations)

Two jobs, two tastes:

**For fast agent work** (the researchers and the debate), we recommend one of:

- OpenAI GPT-6 Luna (`gpt-6-luna`)
- GLM-5.3-Flash (`glm-5.3-flash`)
- DeepSeek 4.1 Flash (`deepseek-4.1-flash`)

**For reasoning and coming up with a good report** (the manager's final call), we recommend one of:

- GPT-6.1 Sol (`gpt-6.1-sol`)
- GLM-5.3 (`glm-5.3`)
- MiniMax v2.6 Pro (`minimax-v2.6-pro`)

Put the fast one in `LLM_MODEL` and the strong one in `LLM_MODEL_MANAGER` (Settings page or `.env`), so the crew runs cheap and the judgment runs deep. Model ids shift over time: copy the exact id from your provider's console. A typical analysis costs a few cents.

## The data and paper-trading keys (required)

These are not nice-to-haves: Finnhub, Olostep, and Nixtla feed the analysts, and Alpaca is what turns decisions into simulated trades. All four are free to start.

| Key | Click here to sign up | What it unlocks |
|---|---|---|
| [Finnhub](https://finnhub.io/register) | straight to the free registration | Company fundamentals and news (falls back to yfinance without it) |
| [Olostep](https://www.olostep.com/) | homepage, then **Sign up**; free credits to start | Reddit and StockTwits sentiment, plus a news-search fallback |
| [Nixtla TimeGPT](https://dashboard.nixtla.io/) | straight to the dashboard login/signup, free credits included | A 5-day AI price forecast (falls back to a local trend model) |
| [TSFM.ai](https://tsfm.ai) | homepage, then **Sign up** and mint a key under Account, API Keys | Hosted Chronos-2 time-series forecast; used when TimeGPT is unavailable. Free credits on signup |
| [Alpaca paper](https://app.alpaca.markets/signup) | straight to the free account signup | Turns decisions into simulated orders and makes the Trades page live. Your API keys are in the **paper trading** section of the dashboard |

## Pasting the keys in

Two ways, both fine:

1. Run `uv run setup`: the wizard asks for everything, hides your key while you type, and can test it with one real request.
2. Launch the app and open **Settings**: keys saved there are stored in your OS keychain (Windows Credential Manager and friends), not in a file.

Missing one key while you set up? No drama: the app falls back gracefully and tells you which provider answered what, and thin or missing data reads as "not a signal" instead of being invented. But for the real experience, get all of them.
