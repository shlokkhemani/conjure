# Pi CLI — Full Reference

## Contents

- [Command Structure](#command-structure)
- [Print Mode Flags](#print-mode-flags-headless)
- [Input Flags](#input-flags)
- [Resource Flags](#resource-flags)
- [Output Modes](#output-modes) — text, JSON event stream, RPC
- [RPC Commands](#rpc-mode-bidirectional) — 20+ commands for bidirectional control
- [Session Management](#session-management)
- [Settings (settings.json)](#settings-settingsjson) — model, compaction, retry, resources, shell, display
- [Environment Variables](#environment-variables) — API keys, Azure, Bedrock, Vertex, pi config
- [Custom Providers (models.json)](#custom-providers-modelsjson)
- [SDK (TypeScript)](#sdk-typescript)

Pi is a multi-provider coding agent harness. It supports Anthropic, OpenAI (via Codex subscription), Google, Groq, xAI, OpenRouter, Azure, Bedrock, Vertex, and custom providers. It has three output modes: text (default), JSON event stream, and RPC (bidirectional JSON protocol over stdin/stdout).

## Command Structure

```
pi [options] [@files...] [messages...]         # interactive or print mode
pi --mode json [options] "prompt"              # JSONL event stream
pi --mode rpc [options]                        # bidirectional JSON protocol
pi install <source> [-l]                       # install package
pi remove <source> [-l]                        # remove package
pi update [source]                             # update packages
pi list                                        # list installed packages
pi config                                      # TUI for enabling/disabling resources
pi --export <session.jsonl> [output.html]      # export session to HTML
pi --list-models [search]                      # list available models
```

## Print Mode Flags (Headless)

| Flag | Values | Notes |
|---|---|---|
| `-p, --print` | — | **Required for headless.** Process prompt and exit |
| `--provider <name>` | `anthropic`, `openai`, `openai-codex`, `google`, `groq`, `xai`, `openrouter`, `amazon-bedrock`, `google-vertex`, custom | Default from settings |
| `--model <pattern>` | Model ID, `provider/id`, or `model:thinking` | Supports fuzzy match. e.g. `claude-opus-4-6`, `openai-codex/gpt-5.4`, `sonnet:high` |
| `--thinking <level>` | `off`, `minimal`, `low`, `medium`, `high`, `xhigh` | `xhigh` only for codex-max models |
| `--api-key <key>` | API key string | Override env/auth.json |
| `--mode <mode>` | `text`, `json`, `rpc` | Default: `text` |
| `--no-session` | — | Don't persist session |
| `--session <path>` | Session JSONL path | Resume specific session |
| `--session-dir <dir>` | Directory path | Custom session storage |
| `-c, --continue` | — | Resume most recent session (same cwd) |
| `-r, --resume` | — | Interactive session picker |
| `--system-prompt <text>` | Full prompt | Replace default system prompt |
| `--append-system-prompt <text>` | Text or file path | Append to default prompt |
| `--no-tools` | — | Disable ALL tools |
| `--tools <list>` | Comma-separated | `read,bash,edit,write,grep,find,ls`. Default: `read,bash,edit,write` |
| `--verbose` | — | Force verbose startup |
| `--offline` | — | Skip network at startup |

## Input Flags

| Flag | Notes |
|---|---|
| `@file.txt` | Inline file contents into the prompt |
| `@image.png` | Attach image (jpg, png, gif, webp) |
| Multiple messages | `pi -p "msg1" "msg2"` — processed sequentially in one session |

## Resource Flags

| Flag | Notes |
|---|---|
| `-e, --extension <path>` | Load extension file (repeatable) |
| `-ne, --no-extensions` | Disable extension discovery |
| `--skill <path>` | Load skill file or directory (repeatable) |
| `-ns, --no-skills` | Disable skill discovery |
| `--prompt-template <path>` | Load prompt template (repeatable) |
| `-np, --no-prompt-templates` | Disable prompt template discovery |
| `--theme <path>` | Load theme (repeatable) |
| `--no-themes` | Disable theme discovery |
| `--models <patterns>` | Comma-separated model patterns for Ctrl+P cycling. Supports globs: `anthropic/*`, `*sonnet*`. Supports thinking: `sonnet:high,haiku:low` |

## Output Modes

### Text Mode (default)

```bash
pi -p "prompt"                          # prints final text to stdout
```

### JSON Event Stream

```bash
pi --mode json -p "prompt" 2>/dev/null  # JSONL events to stdout
```

Key event types:

| Event | Description |
|---|---|
| `session` | First line: session header with `id`, `version`, `cwd` |
| `agent_start` | Agent begins processing |
| `turn_start` / `turn_end` | One LLM call + tool executions |
| `message_start` / `message_end` | User or assistant message lifecycle |
| `message_update` | Streaming deltas: `text_delta`, `thinking_delta`, `toolcall_delta` |
| `tool_execution_start` / `tool_execution_update` / `tool_execution_end` | Tool lifecycle |
| `auto_compaction_start` / `auto_compaction_end` | Context compaction |
| `auto_retry_start` / `auto_retry_end` | Transient error retry |
| `agent_end` | Agent completes. `messages` array contains all generated messages |

Extract text from stream:
```bash
pi --mode json -p "prompt" 2>/dev/null | \
  jq -r 'select(.type == "message_update") | .assistantMessageEvent | select(.type == "text_delta") | .delta' | \
  tr -d '\n'
```

Extract session ID:
```bash
pi --mode json -p "prompt" 2>/dev/null | head -1 | jq -r '.id'
```

### RPC Mode (Bidirectional)

Long-lived process. Send JSON commands on stdin, receive events on stdout.

```bash
# Start the RPC agent
(echo '{"type":"prompt","message":"Hello"}'; sleep 30) | pi --mode rpc --no-session 2>/dev/null
```

#### RPC Commands (stdin → agent)

| Command | Purpose |
|---|---|
| `{"type":"prompt","message":"text"}` | Send prompt. Returns `{"type":"response","command":"prompt","success":true}` |
| `{"type":"steer","message":"text"}` | Interrupt mid-run, deliver after current tool |
| `{"type":"follow_up","message":"text"}` | Queue for after agent finishes |
| `{"type":"abort"}` | Abort current operation |
| `{"type":"new_session"}` | Start fresh session |
| `{"type":"get_state"}` | Get model, thinking level, streaming status, session info |
| `{"type":"get_messages"}` | Get all conversation messages |
| `{"type":"set_model","provider":"anthropic","modelId":"claude-opus-4-6"}` | Switch model |
| `{"type":"cycle_model"}` | Cycle to next model |
| `{"type":"set_thinking_level","level":"high"}` | Set thinking level |
| `{"type":"compact"}` | Manual compaction |
| `{"type":"set_auto_compaction","enabled":true}` | Toggle auto-compaction |
| `{"type":"set_auto_retry","enabled":true}` | Toggle auto-retry |
| `{"type":"bash","command":"ls -la"}` | Execute shell command, add to context |
| `{"type":"get_session_stats"}` | Token usage and cost |
| `{"type":"export_html"}` | Export to HTML |
| `{"type":"fork","entryId":"abc123"}` | Fork from a previous message |
| `{"type":"get_fork_messages"}` | List messages available for forking |
| `{"type":"get_last_assistant_text"}` | Get last response text |
| `{"type":"set_session_name","name":"my-task"}` | Name the session |
| `{"type":"switch_session","sessionPath":"..."}` | Switch to different session |
| `{"type":"get_commands"}` | List available commands (extensions, skills, prompts) |
| `{"type":"get_available_models"}` | List all configured models |

**Streaming behavior:** If agent is already streaming, `prompt` requires `"streamingBehavior": "steer"` or `"followUp"`. Use `steer` or `follow_up` commands directly as shortcuts.

**Images:** Add `"images": [{"type":"image","data":"base64...","mimeType":"image/png"}]` to `prompt`, `steer`, or `follow_up`.

## Session Management

| Path | Content |
|---|---|
| `~/.pi/agent/sessions/--<encoded-cwd>--/<timestamp>_<uuid>.jsonl` | Session files |
| `~/.pi/agent/settings.json` | Global settings |
| `.pi/settings.json` | Project settings |
| `~/.pi/agent/auth.json` | Credentials |
| `~/.pi/agent/models.json` | Custom providers & models |
| `AGENTS.md` | Context files (walked up from cwd) |

Session JSONL format: each line is a typed entry (`session`, `message`, `compaction`, `model_change`, `thinking_level_change`, `branch_summary`, `custom`, `custom_message`, `label`, `session_info`). Entries form a tree via `id`/`parentId`.

## Settings (settings.json)

### Model & Thinking

| Key | Type | Default |
|---|---|---|
| `defaultProvider` | string | — |
| `defaultModel` | string | — |
| `defaultThinkingLevel` | string | — |
| `hideThinkingBlock` | bool | `false` |
| `thinkingBudgets` | object | `{minimal:1024, low:4096, medium:10240, high:32768}` |
| `enabledModels` | string[] | all |

### Compaction

| Key | Type | Default |
|---|---|---|
| `compaction.enabled` | bool | `true` |
| `compaction.reserveTokens` | number | `16384` |
| `compaction.keepRecentTokens` | number | `20000` |

### Retry

| Key | Type | Default |
|---|---|---|
| `retry.enabled` | bool | `true` |
| `retry.maxRetries` | number | `3` |
| `retry.baseDelayMs` | number | `2000` |
| `retry.maxDelayMs` | number | `60000` |

### Resources

| Key | Type | Notes |
|---|---|---|
| `packages` | array | npm/git packages to load resources from |
| `extensions` | string[] | Extra extension paths |
| `skills` | string[] | Extra skill paths |
| `prompts` | string[] | Extra prompt template paths |
| `themes` | string[] | Extra theme paths |
| `enableSkillCommands` | bool | Register skills as `/skill:name` commands |

### Shell

| Key | Notes |
|---|---|
| `shellPath` | Custom shell binary |
| `shellCommandPrefix` | Prefix for every bash invocation |

### Display

| Key | Type | Default |
|---|---|---|
| `theme` | string | `"dark"` |
| `quietStartup` | bool | `false` |
| `steeringMode` | string | `"one-at-a-time"` |
| `followUpMode` | string | `"one-at-a-time"` |
| `transport` | string | `"sse"` |

## Environment Variables

### API Keys

| Var | Provider |
|---|---|
| `ANTHROPIC_API_KEY` | Anthropic |
| `ANTHROPIC_OAUTH_TOKEN` | Anthropic (OAuth) |
| `OPENAI_API_KEY` | OpenAI |
| `GEMINI_API_KEY` | Google Gemini |
| `GROQ_API_KEY` | Groq |
| `CEREBRAS_API_KEY` | Cerebras |
| `XAI_API_KEY` | xAI Grok |
| `OPENROUTER_API_KEY` | OpenRouter |
| `AI_GATEWAY_API_KEY` | Vercel AI Gateway |
| `ZAI_API_KEY` | ZAI |
| `MISTRAL_API_KEY` | Mistral |
| `MINIMAX_API_KEY` | MiniMax |
| `OPENCODE_API_KEY` | OpenCode |
| `KIMI_API_KEY` | Kimi |
| `HF_TOKEN` | Hugging Face |

### Azure OpenAI

| Var | Notes |
|---|---|
| `AZURE_OPENAI_API_KEY` | API key |
| `AZURE_OPENAI_BASE_URL` | `https://{resource}.openai.azure.com/openai/v1` |
| `AZURE_OPENAI_RESOURCE_NAME` | Alternative to base URL |
| `AZURE_OPENAI_API_VERSION` | Default: `v1` |
| `AZURE_OPENAI_DEPLOYMENT_NAME_MAP` | `model=deployment,model=deployment` |

### Amazon Bedrock

| Var | Notes |
|---|---|
| `AWS_PROFILE` | AWS profile |
| `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` | IAM keys |
| `AWS_BEARER_TOKEN_BEDROCK` | Bearer token |
| `AWS_REGION` | e.g. `us-east-1` |
| `AWS_ENDPOINT_URL_BEDROCK_RUNTIME` | Proxy URL |
| `AWS_BEDROCK_SKIP_AUTH` | Skip auth (proxy) |
| `AWS_BEDROCK_FORCE_HTTP1` | Force HTTP/1.1 |

### Google Vertex

| Var | Notes |
|---|---|
| `GOOGLE_CLOUD_PROJECT` | GCP project |
| `GOOGLE_CLOUD_LOCATION` | e.g. `us-central1` |
| `GOOGLE_APPLICATION_CREDENTIALS` | Service account key path |

### Pi Config

| Var | Notes |
|---|---|
| `PI_CODING_AGENT_DIR` | Session storage dir (default: `~/.pi/agent`) |
| `PI_PACKAGE_DIR` | Override package dir (Nix/Guix) |
| `PI_OFFLINE` | `1`/`true`/`yes` — disable startup network |
| `PI_SHARE_VIEWER_URL` | Base URL for `/share` command |

### Auth Resolution Order

1. `--api-key` CLI flag
2. `auth.json` entry (API key or OAuth token)
3. Environment variable
4. Custom provider key from `models.json`

## Custom Providers (models.json)

Add local or proxy providers in `~/.pi/agent/models.json`:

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

Supported APIs: `openai-completions`, `openai-responses`, `anthropic-messages`, `google-generative-ai`.

Provider `apiKey` supports: literal value, env var name, `!shell-command`.

## SDK (TypeScript)

For Node.js/TypeScript apps, import directly instead of spawning a subprocess:

```typescript
import { createAgentSession, SessionManager, AuthStorage, ModelRegistry } from "@mariozechner/pi-coding-agent";

const authStorage = AuthStorage.create();
const modelRegistry = new ModelRegistry(authStorage);

const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
  authStorage,
  modelRegistry,
});

session.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

await session.prompt("Your prompt here");
session.dispose();
```

Key APIs: `session.prompt()`, `session.steer()`, `session.followUp()`, `session.abort()`, `session.subscribe()`, `session.setModel()`, `session.compact()`, `session.fork()`, `session.newSession()`, `session.dispose()`.

Install: `npm install @mariozechner/pi-coding-agent`

## Available Built-in Models

Use `pi --list-models` to see current list. Models with `thinking: yes` support `--thinking` levels.

Providers with built-in models: `anthropic`, `openai-codex`, `google`, `groq`, `cerebras`, `xai`, `openrouter`, `amazon-bedrock`, `azure-openai-responses`, `huggingface`, `minimax`, `kimi-coding`, etc.
