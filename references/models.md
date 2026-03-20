# Available Models

## Contents

- [Codex Models](#codex-models)
- [Claude Code Models](#claude-code-models)
- [Pi Models](#pi-models) — built-in Anthropic, built-in OpenAI, thinking levels, custom models

## Codex Models

Set with `-m <model>` and `-c model_reasoning_effort="<level>"`.
Codex also has `service_tier`: `flex` (cheaper, queued) or `fast` (priority).

| Model | Reasoning Levels | Notes |
|---|---|---|
| `gpt-5.4` | low, medium, high, xhigh | Latest frontier |
| `gpt-5.4-mini` | low, medium, high, xhigh | Smaller, cheaper |
| `gpt-5.3-codex` | low, medium, high, xhigh | Codex-optimized |
| `gpt-5.3-codex-spark` | low, medium, high, xhigh | Ultra-fast |
| `gpt-5.2-codex` | low, medium, high, xhigh | Previous gen |
| `gpt-5.2` | low, medium, high, xhigh | General |
| `gpt-5.1-codex-max` | low, medium, high, xhigh | Deep reasoning |
| `gpt-5.1-codex` | low, medium, high | |
| `gpt-5.1` | low, medium, high | |
| `gpt-5-codex` | low, medium, high | |
| `gpt-5` | minimal, low, medium, high | |
| `gpt-5.1-codex-mini` | medium, high | Budget |
| `gpt-5-codex-mini` | medium, high | Budget |

## Claude Code Models

Set with `--model <alias-or-full-name>`.
Effort levels: `low`, `medium`, `high`, `max` (max is opus-only). Set via `--effort` flag or `CLAUDE_CODE_EFFORT_LEVEL` env var.

| Alias | Full Name | Notes |
|---|---|---|
| `opus` | `claude-opus-4-6` | Strongest reasoning, most expensive |
| `sonnet` | `claude-sonnet-4-6` | Balanced |
| — | `claude-sonnet-4-5-20250929` | Previous sonnet |
| `haiku` | `claude-haiku-4-5-20251001` | Fastest, cheapest |

## Pi Models

Pi supports all models from all configured providers. Use `pi --list-models` for the current list.
Set with `--model <id>` or `--model "provider/id"` or `--model "model:thinking"`.

### Built-in Anthropic Models (via pi)

| Model | Context | Max Output | Thinking | Images |
|---|---|---|---|---|
| `claude-opus-4-6` | 200K | 128K | yes | yes |
| `claude-opus-4-5-20251101` | 200K | 64K | yes | yes |
| `claude-opus-4-1-20250805` | 200K | 32K | yes | yes |
| `claude-opus-4-20250514` | 200K | 32K | yes | yes |
| `claude-sonnet-4-6` | 200K | 64K | yes | yes |
| `claude-sonnet-4-5-20250929` | 200K | 64K | yes | yes |
| `claude-sonnet-4-20250514` | 200K | 64K | yes | yes |
| `claude-haiku-4-5-20251001` | 200K | 64K | yes | yes |

### Built-in OpenAI Models (via pi, requires Codex subscription)

| Model | Context | Max Output | Thinking | Images |
|---|---|---|---|---|
| `gpt-5.4` | 272K | 128K | yes | yes |
| `gpt-5.3-codex` | 272K | 128K | yes | yes |
| `gpt-5.3-codex-spark` | 128K | 128K | yes | no |
| `gpt-5.2-codex` | 272K | 128K | yes | yes |
| `gpt-5.2` | 272K | 128K | yes | yes |
| `gpt-5.1-codex-max` | 272K | 128K | yes | yes |
| `gpt-5.1-codex-mini` | 272K | 128K | yes | yes |
| `gpt-5.1` | 272K | 128K | yes | yes |

### Pi Thinking Levels

| Level | Behavior |
|---|---|
| `off` | No thinking/reasoning |
| `minimal` | Minimal thinking budget |
| `low` | Low thinking budget |
| `medium` | Medium (default for most models) |
| `high` | High thinking budget |
| `xhigh` | Extended (codex-max models only) |

Set with `--thinking <level>` or `--model "model:level"` shorthand.

### Adding Custom Models

Add providers and models in `~/.pi/agent/models.json`:
```json
{
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        { "id": "llama3.1:8b", "name": "Llama 3.1 8B" }
      ]
    }
  }
}
```
