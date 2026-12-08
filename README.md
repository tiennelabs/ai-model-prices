# AI model API prices

Standard API prices for 34 AI models from 15 labs, in US dollars per million tokens, checked against each company's official pricing page. Last verified **December 8, 2026**.

Maintained by [compareaibots.com](https://compareaibots.com/), where you'll also find a [cost calculator](https://compareaibots.com/ai-cost-calculator/), [price change log](https://compareaibots.com/ai-price-changes/) ([RSS](https://compareaibots.com/ai-price-changes/feed.xml)) and per-model pricing pages.

## Files

- [`data/ai-model-prices.csv`](data/ai-model-prices.csv) and [`data/ai-model-prices.json`](data/ai-model-prices.json): one row per model.
- [`CHANGELOG.md`](CHANGELOG.md): every dated price change and new model.
- Always-current copies: `https://compareaibots.com/data/ai-model-prices.csv` and `.json` (CORS enabled).

Columns: model, company, region, released, context_tokens, input and output price per million tokens, open_weights, cached input price, batch discount, long-prompt pricing, off-peak pricing, source_url and last_verified.

## Prices (cheapest output first)

| Model | Company | Input $/1M | Output $/1M | Context | Open weights |
|---|---|---|---|---|---|
| Hy4 Flash | Tencent | $0.07 | $0.281 | 1.05M | Yes |
| Muse Ember 1.1 | Meta | $0.07 | $0.35 | 1M | No |
| Qwen4-35B-A3B | Alibaba | $0.06 | $0.36 | 1M | Yes |
| GPT-6 Luna | OpenAI | $0.10 | $0.50 | 1.05M | No |
| Claude Haiku 5.5 | Anthropic | $0.10 | $0.50 | 1M | No |
| Muse Ember 1.0 | Meta | $0.10 | $0.50 | 1M | No |
| Hy3 | Tencent | $0.132 | $0.528 | 256K | Yes |
| MiMo-v2.6 Pro | Xiaomi | $0.435 | $0.87 | 1M | No |
| DeepSeek V4.1 Flash | DeepSeek | $0.30 | $1.20 | 1M | Yes |
| MiniMax M3 | MiniMax | $0.30 | $1.20 | 1M | Yes |
| Mistral Large 4 | Mistral | $0.70 | $2.10 | 1M | Yes |
| Hy4 | Tencent | $0.834 | $2.501 | 1.05M | Yes |
| Doubao Seed 2.0 Pro | ByteDance | $0.50 | $3.00 | 256K | No |
| Amazon Ergo | Amazon | $1.00 | $3.00 | 1M | Yes |
| MiniMax M4 | MiniMax | $0.80 | $3.10 | 1M | No |
| DeepSeek V4 Pro | DeepSeek | $1.32 | $3.96 | 1M | Yes |
| Muse Spark 1.3 | Meta | $1.25 | $4.25 | 1M | No |
| GLM-5.4 | Zhipu | $1.40 | $4.40 | 1M | No |
| GLM-5.3 | Zhipu | $1.40 | $4.40 | 1M | Yes |
| Qwen4 Max | Alibaba | $1.50 | $4.50 | 1M | No |
| GPT-6.1 Terra | OpenAI | $1.00 | $5.00 | 1.05M | No |
| Grok 4.7 | xAI | $2.00 | $6.00 | 500K | No |
| Gemini 4 Hydrogen | Google | $1.50 | $7.50 | 1.05M | No |
| Mistral Medium 3.5 | Mistral | $1.50 | $7.50 | 256K | Yes |
| GPT-6.2 Sol | OpenAI | $2.00 | $10.00 | 1.05M | No |
| Claude Sonnet 5.5 | Anthropic | $2.00 | $10.00 | 1M | No |
| Kimi K3.1 Pro | Moonshot | $2.00 | $10.00 | 1M | Yes |
| Gemini 4 Neon | Google | $3.00 | $15.00 | 1.05M | No |
| Claude Opus 5.5 | Anthropic | $4.00 | $20.00 | 1M | No |
| Gemini 4 Carbon | Google | $4.00 | $20.00 | 1.05M | No |
| Gemini 4 Argon | Google | $4.00 | $20.00 | 1.05M | No |
| Muse Wonder | Meta | $4.00 | $20.00 | 1M | No |
| GPT-6.2 Astra | OpenAI | $8.00 | $40.00 | 1.05M | No |
| Claude Fable 5.2 | Anthropic | $8.00 | $40.00 | 1M | No |

Standard rates only. Caching, batch, off-peak and long-prompt rates are in the data files. Always confirm on the company's own page before you commit to a price.

## Using the data

The prices are facts taken from the companies' own pricing pages (OpenRouter for Tencent and Moonshot). They're free to use, including commercially; a link back to [compareaibots.com](https://compareaibots.com/) is appreciated.
