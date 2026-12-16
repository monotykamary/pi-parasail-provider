<div align="center">

# 🪂 pi-parasail-provider

**30+ models via [Parasail](https://parasail.io/)**

_DeepSeek, Qwen, GLM, Kimi, Llama, Gemma, Mistral — serverless with live pricing for [pi](https://github.com/earendil-works/pi-coding-agent)._

[![pi extension](https://img.shields.io/badge/pi-extension-blueviolet)](https://github.com/earendil-works/pi-coding-agent)
[![license](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

</div>

---

## Features

- **Wide Model Selection** — 30+ models from DeepSeek, Qwen, GLM, Kimi, Llama, Gemma, Mistral, MiniMax, and more
- **Reasoning Models** — DeepSeek V4, Qwen3, GLM 5, Kimi K2.5/K2.6, Trinity, MiniMax with thinking mode
- **Vision Support** — Qwen3-VL, Gemma 4, Qwen2.5-VL accept image + text input
- **Unified API** — OpenAI-compatible completions endpoint
- **Long Context** — DeepSeek V4 (1M), Llama 4 Maverick (1M), MiniMax M2.5 (1M)
- **Quiet live model sync** — Models and pricing refresh from the Parasail API in the background, at most hourly and by one pi process at a time ([details](#model-sync))

## Installation

### Option 1: Using `pi install` (Recommended)

Install directly from GitHub:

```bash
pi install https://github.com/monotykamary/pi-parasail-provider
```

Then set your API key and run pi:
```bash
# Recommended: add to auth.json
# See Authentication section below

# Or set as environment variable
export PARASAIL_API_KEY=your-api-key-here

pi
```

Get your API key at [parasail.io](https://parasail.io/).

### Option 2: Manual Clone

1. Clone this repository:
   ```bash
   git clone https://github.com/monotykamary/pi-parasail-provider.git
   cd pi-parasail-provider
   ```

2. Set your Parasail API key:
   ```bash
   # Recommended: add to auth.json
   # See Authentication section below

   # Or set as environment variable
   export PARASAIL_API_KEY=your-api-key-here
   ```

3. Run pi with the extension:
   ```bash
   pi -e /path/to/pi-parasail-provider
   ```

## Available Models

| Model | Context | Reasoning | Input | Max Output | Input $/M | Output $/M | Cache $/M |
|-------|---------|-----------|-------|------------|-----------|------------|-----------|
| Deepseek V4 Pro 0813 | 1M | ❌ | Text | 16K | $1.32 | $3.96 | $0.04 |
| Deepseek V41 Flash 1017 | 1M | ❌ | Text | 16K | $0.30 | $1.20 | $0.01 |
| Deepseek V41 Flash 1214 | 1M | ❌ | Text | 16K | $0.15 | $0.60 | $0.00 |
| Glm 53 Flash | 1M | ❌ | Text | 16K | $0.15 | $0.50 | $0.03 |
| Kimi K2.6 | 262K | ✅ | Text + Image | 16K | $0.75 | $3.50 | $0.16 |
| Kimi K3 | 1M | ✅ | Text + Image | 16K | $3.00 | $15.00 | $0.30 |
| Kimi K31 Pro | 1M | ❌ | Text | 16K | $2.00 | $10.00 | $0.20 |
| Minimax M31 Flash | 1M | ❌ | Text | 16K | $0.15 | $0.60 | $0.01 |
| Qwen3p6 35b A3b | 262K | ❌ | Text + Image | 16K | $0.10 | $0.90 | $0.03 |

*Pricing fetched live from [Parasail's pricing API](https://www.saas.parasail.io/api/v1/prices/serverlessEndpoints). Prices are per million tokens and subject to change.*

## Usage

After loading the extension, use the `/model` command in pi to select your preferred model:

```
/model parasail parasail-deepseek-v4-pro
```

Or start pi directly with a Parasail model:

```bash
pi --provider parasail --model parasail-deepseek-v4-pro
```

### Thinking Mode

Reasoning models (DeepSeek V4, Qwen3, GLM, Kimi) support both thinking and non-thinking modes. In pi, reasoning models automatically use the appropriate thinking format:

- **DeepSeek V4** — `openai` thinking format (`thinking: {type: "enabled"}`)
- **Qwen3/Qwen3.5** — `qwen` thinking format
- **GLM** — `zai` thinking format

## Authentication

The Parasail API key can be configured in multiple ways (resolved in this order):

1. **`auth.json`** (recommended) — Add to `~/.pi/agent/auth.json`:
   ```json
   { "parasail": { "type": "api_key", "key": "your-api-key" } }
   ```
   The `key` field supports literal values, env var names, and shell commands (prefix with `!`). See [pi's auth file docs](https://github.com/badlogic/pi-mono) for details.
2. **Runtime override** — Use the `--api-key` CLI flag
3. **Environment variable** — Set `PARASAIL_API_KEY`

Get your API key at [parasail.io](https://parasail.io/).

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `PARASAIL_API_KEY` | No | Your Parasail API key (fallback if not in auth.json) |
| `PI_PROVIDER_SYNC_TTL_MS` | No | Model sync freshness window in ms (default `3600000`; `0` = revalidate every session start) |

## Configuration

Add to your pi configuration for automatic loading:

```json
{
  "extensions": [
    "/path/to/pi-parasail-provider"
  ]
}
```

### Compat Settings

Parasail's API uses OpenAI-compatible settings:

- **`thinkingFormat`** — Set per-model family: `"openai"` (DeepSeek V4), `"qwen"` (Qwen3), `"zai"` (GLM)
- **`maxTokensField: "max_completion_tokens"`** — All models use `max_completion_tokens`
- **`supportsDeveloperRole: false`** — All models use `system` role, not `developer`
- **`supportsStore: false`** — All models don't support the `store` parameter

### Patch Overrides

The `patch.json` file contains overrides that are applied on top of `models.json` data at runtime. This is useful for:
- Correcting API-derived values (e.g., marking a model as reasoning-capable)
- Adding compat settings that the API doesn't provide
- Overriding pricing/context window when specs change

## Model sync

Startup never waits on the network. pi starts with the cached catalog (`~/.pi/agent/cache/parasail-models.json`,
falling back to the bundled `models.json`) and revalidates against `/v1/models` and the public pricing endpoint in the
background — only when:

- a Parasail API key is configured (no key, no request — not even to the public pricing endpoint),
- the cache is older than 1 hour, missing, or was fetched with a different API key, and
- no other pi process is already refreshing it (a `parasail-models.lock` file next to the cache).

So `/new`, `/reload`, `pi -p` and fan-out child agents share one cache instead of each calling the API; a
session that skips the fetch still picks up a cache another process refreshed. The cache is only rewritten when the
model list succeeds (pricing is a best-effort enrichment). A failed refresh is retried after 5 minutes at the earliest.
`PI_PROVIDER_SYNC_TTL_MS` changes the window (`0` revalidates on every session start). Only a hash fingerprint of the
key is stored (`parasail-models.sync.json`), never the key itself.

## Updating Models

Run the update script to fetch the latest models from Parasail's API:

```bash
export PARASAIL_API_KEY=your-api-key
node scripts/update-models.js
```

This will:
1. Fetch models from `https://api.parasail.io/v1/models`
2. Preserve pricing, compat, and metadata from existing `models.json`
3. Apply overrides from `patch.json` at runtime
4. Update `models.json` and the README model table

A GitHub Actions workflow runs this daily and creates a PR if models have changed.

## License

MIT
