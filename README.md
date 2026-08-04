# AI SpendOps

**LLM cost tracking and FinOps for AI teams.** One low-latency edge proxy in front of 15+ providers, so every token is attributed to a team, feature, or customer, and every budget is enforced before the bill arrives.

[![Website](https://img.shields.io/badge/website-aispendops.com-0b5fff)](https://www.aispendops.com)
[![Docs](https://img.shields.io/badge/docs-aispendops.com-blue)](https://docs.aispendops.com)

## What it does

You keep your own provider API keys and you keep using the official SDKs. Point the SDK's `base_url` at the AI SpendOps proxy, add one header, and every request is captured with prompt, completion, cache, reasoning, and modality token breakdowns, priced per model, and rolled up into a single dashboard.

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-...",                                       # your own key, unchanged
    base_url="https://proxy.aispendops.com/v1/openai/v1",   # 1. point at the proxy
    default_headers={"X-ASO-API-Key": "aso_k_xxx.yyy"},     # 2. add your AI SpendOps key
)
```

No SDK wrapper, no code rewrite, no vendor lock-in.

## Repositories

| Repo | What it is |
|---|---|
| **[examples](https://github.com/AI-SpendOps/examples)** | Runnable Python, TypeScript and .NET 8 integration examples for OpenAI, Anthropic, Google Gemini, Groq and more |

## Supported providers

OpenAI, Anthropic, Google Gemini, Groq, OpenRouter, xAI, DeepSeek, Cerebras, Mistral, DeepInfra, Fireworks, Nebius, Novita, Perplexity, z.ai.

## Why teams use it

- **Per-key spend limits** with hard caps and soft alerts across every provider
- **Cost attribution** by team, app, environment, feature, or end customer
- **Cache and reasoning token breakdowns** so the dashboard matches the invoice
- **Model and provider allow-lists** enforced at the edge
- **FOCUS-compatible exports** for existing FinOps tooling
- **UK and EU data residency**

## Links

- Product and pricing: **[www.aispendops.com](https://www.aispendops.com)**
- Documentation: **[docs.aispendops.com](https://docs.aispendops.com)**
- Migrating from Helicone: [www.aispendops.com/helicone-alternative](https://www.aispendops.com/helicone-alternative)

AI SpendOps Ltd, United Kingdom.
