# AI model API prices

Standard API prices for 41 AI models from 15 labs, in US dollars per million tokens, checked against each company's official pricing page. Last verified **December 24, 2026**.

Maintained by [compareaibots.com](https://compareaibots.com/), where you'll also find a [cost calculator](https://compareaibots.com/ai-cost-calculator/), [price change log](https://compareaibots.com/ai-price-changes/) ([RSS](https://compareaibots.com/ai-price-changes/feed.xml)) and per-model pricing pages.

## Files

- [`data/ai-model-prices.csv`](data/ai-model-prices.csv) and [`data/ai-model-prices.json`](data/ai-model-prices.json): one row per model.
- [`CHANGELOG.md`](CHANGELOG.md): every dated price change and new model.
- Always-current copies: `https://compareaibots.com/data/ai-model-prices.csv` and `.json` (CORS enabled).

Columns: model, company, region, released, context_tokens, input and output price per million tokens, open_weights, cached input price, batch discount, long-prompt pricing, off-peak pricing, source_url and last_verified.

## Prices (cheapest output first)

| Model | Company | Input $/1M | Output $/1M | Context | Open weights |
|---|---|---|---|---|---|
| Hy4.1 Flash | Tencent | $0.07 | $0.281 | 1.05M | Yes |
| Hy4 Flash | Tencent | $0.07 | $0.281 | 1.05M | Yes |
| Mistral 5 Nano | Mistral | $0.105 | $0.30 | 1M | Yes |
| Muse Ember 1.1 | Meta | $0.07 | $0.35 | 1M | No |
| Qwen4-35B-A3B | Alibaba | $0.06 | $0.36 | 1M | Yes |
| GPT-6 Luna | OpenAI | $0.10 | $0.50 | 1.05M | No |
| Claude Haiku 5.5 | Anthropic | $0.10 | $0.50 | 1M | No |
| Muse Ember 1.0 | Meta | $0.10 | $0.50 | 1M | No |
| Hy3 | Tencent | $0.132 | $0.528 | 256K | Yes |
| Mistral 5 Flash | Mistral | $0.21 | $0.60 | 1M | Yes |
| MiMo-v2.6 Pro | Xiaomi | $0.435 | $0.87 | 1M | Yes |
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
| Gemini Helium | Google | $1.50 | $7.50 | 1.05M | No |
| Gemini 4 Hydrogen | Google | $1.50 | $7.50 | 1.05M | No |
| Mistral Medium 3.5 | Mistral | $1.50 | $7.50 | 256K | Yes |
| GPT-6.2 Sol | OpenAI | $2.00 | $10.00 | 1.05M | No |
| Claude Sonnet 5.6 | Anthropic | $2.00 | $10.00 | 1M | No |
| Claude Sonnet 5.5 | Anthropic | $2.00 | $10.00 | 1M | No |
| Kimi K3.1 Pro | Moonshot | $2.00 | $10.00 | 1M | Yes |
| Gemini 4 Neon | Google | $3.00 | $15.00 | 1.05M | No |
| Claude Opus 5.6 | Anthropic | $4.00 | $20.00 | 1M | No |
| Claude Opus 5.5 | Anthropic | $4.00 | $20.00 | 1M | No |
| Gemini 4 Carbon | Google | $4.00 | $20.00 | 1.05M | No |
| Gemini 4 Argon | Google | $4.00 | $20.00 | 1.05M | No |
| Muse Wonder | Meta | $4.00 | $20.00 | 1M | No |
| GPT-6.3 Astra | OpenAI | $8.00 | $40.00 | 1.05M | No |
| GPT-6.2 Astra | OpenAI | $8.00 | $40.00 | 1.05M | No |
| Claude Fable 5.2 | Anthropic | $8.00 | $40.00 | 1M | No |

Standard rates only. Caching, batch, off-peak and long-prompt rates are in the data files. Always confirm on the company's own page before you commit to a price.

## Fields

| Field | What it means |
|---|---|
| `model` | Model name |
| `company` | The lab that makes it |
| `region` | US, China or Europe |
| `released` | Release date, as YYYY-MM-DD where known |
| `context_tokens` | Context window in tokens |
| `input_usd_per_million` | Standard input price |
| `output_usd_per_million` | Standard output price |
| `open_weights` | true if the weights are published |
| `cached_input_usd_per_million` | Price for cached input, where the lab publishes one |
| `batch_discount` | Batch API discount, where offered |
| `long_prompt_pricing` | Higher rate for long prompts, where one applies |
| `off_peak` | Off-peak discount, where one applies |
| `source_url` | The page we check the price against: the lab’s own, or OpenRouter for Kimi |
| `last_verified` | The date we last checked the price |

## Load it in code

Python (pandas):

```python
import pandas as pd
prices = pd.read_csv("https://compareaibots.com/data/ai-model-prices.csv")
print(prices.sort_values("output_usd_per_million").head())
```

JavaScript:

```js
const res = await fetch("https://compareaibots.com/data/ai-model-prices.json");
const { models } = await res.json();
```

## Sources and updates

Every row has a `source_url`: the company's own pricing page, or OpenRouter for Moonshot. Prices are checked daily and updated when a company announces a change; `last_verified` shows the date of the last check.

| Company | Pricing page |
|---|---|
| Alibaba | https://www.alibabacloud.com/help/en/model-studio/model-pricing |
| Amazon | https://aws.amazon.com/ergo/pricing/ |
| Anthropic | https://claude.com/pricing |
| ByteDance | https://docs.byteplus.com/docs/en/modelark/model-pricing.md |
| DeepSeek | https://api-docs.deepseek.com/quick_start/pricing |
| Google | https://aistudio.google.com/docs/pricing |
| Meta | https://dev.meta.ai/docs/pricing-rate-limits |
| MiniMax | https://platform.minimax.io/docs/guides/pricing |
| Mistral | https://docs.mistral.ai/inference/pricing |
| Moonshot | https://openrouter.ai/moonshotai/kimi-k3.1-pro |
| OpenAI | https://developers.openai.com/api/docs/pricing |
| Tencent | https://openrouter.ai/tencent/hy4.1-flash |
| Xiaomi | https://mimo.mi.com/docs/en-US/price/pay-as-you-go |
| Zhipu | https://docs.z.ai/guides/overview/pricing |
| xAI | https://docs.grok.com/developers/pricing |

Spotted a wrong or outdated price? [Open an issue](https://github.com/tiennelabs/ai-model-prices/issues) with a link to the official page.

## Using the data

The prices are facts taken from the companies' own pricing pages. They're free to use, including commercially; a link back to [compareaibots.com](https://compareaibots.com/) is appreciated. To cite it: "AI model API prices, compareaibots.com, December 24, 2026."
