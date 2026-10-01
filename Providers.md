# Where to get keys

Short version: you need **one LLM key** to make the agents smart. Everything else is optional, and each optional provider has a free tier plus a built-in fallback, so missing keys never break the app.

No key at all? The app still runs in **mock mode**: the whole workflow works on live market data with rule-based agents, clearly labeled so you know what you're looking at. Great for a first look.

## The one key you need: an LLM

Click a link, create the account, copy the API key it hands you, paste it in. That's it.

| Provider | Click here to sign up and grab your key | Why pick it |
|---|---|---|
| [Z.AI (GLM)](https://z.ai/manage-apikey/apikey-list) | opens the Z.AI API key page | Cheap and fast. GLM-5.3-Flash is a great everyday default |
| [DeepSeek](https://platform.deepseek.com/api_keys) | opens the DeepSeek API key page | Solid reasoning at low prices |
| [OpenRouter](https://openrouter.ai/keys) | opens the OpenRouter key page | One key, hundreds of models to swap between |
| [Alibaba Qwen](https://modelstudio.console.alibabacloud.com/) | opens Model Studio, where the DashScope key lives | Fast models with big context windows |
| [OpenAI](https://platform.openai.com/api-keys) | opens the OpenAI API key page | The classic; usually the priciest option |

Every one of those pages walks you through creating an account first if you don't have one; the key is a string like `sk-...` on the same screen. Recommended starters: GLM-5.3-Flash, DeepSeek V4 Flash, or Qwen3.8 Flash. A typical analysis costs a few cents.

## Optional extras (free tiers, nice to have)

| Key | Click here to sign up | What it adds |
|---|---|---|
| [Finnhub](https://finnhub.io/register) | straight to the free registration | Company fundamentals and news (falls back to yfinance without it) |
| [Olostep](https://www.olostep.com/) | homepage, then **Sign up** | Reddit and StockTwits sentiment, plus a news-search fallback |
| [Nixtla TimeGPT](https://dashboard.nixtla.io/) | straight to the dashboard login/signup, free credits included | A 5-day AI price forecast (falls back to a local trend model) |
| [Alpaca paper](https://app.alpaca.markets/signup) | straight to the free account signup | Turns decisions into simulated orders and makes the Trades page live. Your API keys are in the **paper trading** section of the dashboard |

## Pasting the keys in

Two ways, both fine:

1. Run `uv run setup`: the wizard asks for everything, hides your key while you type, and can test it with one real request.
2. Launch the app and open **Settings**: keys saved there are stored in your OS keychain (Windows Credential Manager and friends), not in a file.

Skipped an optional key? No drama. The app tells you which provider answered what, and thin or missing data reads as "not a signal" instead of being invented.
