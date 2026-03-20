# Claude Code CLI — Full Reference

## Contents

- [Command Structure](#command-structure)
- [Print Mode Flags](#print-mode-flags)
- [Session Flags](#session-flags)
- [Permission & Autonomy Flags](#permission--autonomy-flags)
- [Tool Control Flags](#tool-control-flags)
- [Prompt & Agent Flags](#prompt--agent-flags)
- [Working Directory & File Flags](#working-directory--file-flags)
- [MCP Flags](#mcp-flags)
- [Debug Flags](#debug-flags)
- [Environment Variables](#environment-variables) — model, timeouts, feature toggles, auth, SDK
- [JSON Output Shape](#json-output-shape---output-format-json)
- [Paths](#paths)

## Command Structure

```
claude -p "prompt"                     # one-shot headless (print mode)
claude -p --resume ID "prompt"         # resume session headlessly
claude -p --continue "prompt"          # resume most recent (same cwd)
claude [interactive]                   # interactive TUI
```

## Print Mode Flags

| Flag | Values | Notes |
|---|---|---|
| `--model` | alias or full name | `opus`, `sonnet`, `haiku`, or full like `claude-opus-4-6` |
| `--effort` | `low`, `medium`, `high`, `max` | `max` is opus-only |
| `--output-format` | `text`, `json`, `stream-json` | `stream-json` **requires `--verbose`** |
| `--fallback-model` | model name | Auto-fallback on overload |
| `--max-budget-usd` | decimal | Hard dollar cap |
| `--json-schema` | JSON string | Weak enforcement — model may ignore |
| `--include-partial-messages` | — | Stream partial chunks (stream-json only) |
| `--replay-user-messages` | — | Echo user msgs back (stream-json bidirectional) |
| `--input-format` | `text`, `stream-json` | Multi-turn stdin |
| `--no-session-persistence` | — | Don't save session |

## Session Flags

| Flag | Purpose |
|---|---|
| `-c, --continue` | Resume most recent (same cwd) |
| `-r, --resume <ID>` | Resume by UUID |
| `-r, --resume "term"` | Picker with search |
| `--session-id <UUID>` | Bind specific UUID |
| `--fork-session` | Branch session (new ID, with --resume or --continue) |
| `--from-pr [num\|URL]` | Resume PR-linked session |

## Permission & Autonomy Flags

| Flag | Values | Notes |
|---|---|---|
| `--permission-mode` | `default`, `plan`, `acceptEdits`, `dontAsk`, `bypassPermissions` | `auto` exists but may fail |
| `--dangerously-skip-permissions` | — | Skip ALL checks |
| `--allow-dangerously-skip-permissions` | — | Make bypass available, not default |

## Tool Control Flags

> **These consume the next positional arg. Always use `--` before the prompt.**

| Flag | Purpose |
|---|---|
| `--allowedTools "Read" "Bash(git:*)"` | Whitelist tools |
| `--disallowedTools "Write" "Edit"` | Blacklist tools |
| `--tools "Read,Bash,Grep"` | Explicit set (`""` = none, `"default"` = all) |

## Prompt & Agent Flags

| Flag | Purpose |
|---|---|
| `--system-prompt "..."` | Replace entire system prompt |
| `--append-system-prompt "..."` | Append to default |
| `--agents '{"name":{...}}'` | Define inline agents |
| `--agent <name>` | Use a named agent |
| `--brief` | Enable SendUserMessage tool |

## Working Directory & File Flags

| Flag | Purpose |
|---|---|
| `--add-dir <dir>` | Additional tool access directories |
| `--file <id:path>` | Download file resources at startup |
| `-w, --worktree [name]` | Create git worktree |
| `--tmux` | Create tmux session for worktree |

## MCP Flags

| Flag | Purpose |
|---|---|
| `--mcp-config <file\|json>` | Load MCP servers |
| `--strict-mcp-config` | Only use servers from --mcp-config |

## Debug Flags

| Flag | Purpose |
|---|---|
| `-d, --debug [filter]` | Debug mode (`"api,hooks"` or `"!1p"`) |
| `--debug-file <path>` | Write debug logs to file |
| `--verbose` | Verbose output (required for stream-json) |
| `--setting-sources` | `user`, `project`, `local` (comma-separated) |
| `--settings <file\|json>` | Load additional settings |

## Environment Variables

### Model & Output

| Var | Purpose |
|---|---|
| `ANTHROPIC_MODEL` | Override model |
| `CLAUDE_CODE_EFFORT_LEVEL` | `low`, `medium`, `high`, `max`, `auto` |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Cap output tokens |
| `MAX_THINKING_TOKENS` | Cap thinking budget |
| `CLAUDE_CODE_SUBAGENT_MODEL` | Model for subagents |
| `CLAUDE_CODE_MAX_RETRIES` | Max retries (default 10) |
| `ANTHROPIC_SMALL_FAST_MODEL` | Override haiku model |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Override opus model |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Override sonnet model |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Override haiku model |

### Timeouts

| Var | Purpose |
|---|---|
| `API_TIMEOUT_MS` | API call timeout |
| `MCP_TIMEOUT` | MCP connection timeout |
| `MCP_TOOL_TIMEOUT` | MCP tool timeout |
| `MAX_MCP_OUTPUT_TOKENS` | Cap MCP output |
| `BASH_MAX_OUTPUT_LENGTH` | Cap bash output |
| `TASK_MAX_OUTPUT_LENGTH` | Cap task output |
| `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` | Parallel tool calls |

### Feature Toggles

| Var | Effect |
|---|---|
| `DISABLE_AUTO_COMPACT` | No auto-compaction |
| `DISABLE_COMPACT` | No compaction at all |
| `DISABLE_PROMPT_CACHING` | No prompt caching |
| `DISABLE_PROMPT_CACHING_OPUS` | Per-model caching |
| `DISABLE_PROMPT_CACHING_SONNET` | Per-model caching |
| `DISABLE_PROMPT_CACHING_HAIKU` | Per-model caching |
| `DISABLE_INTERLEAVED_THINKING` | No interleaved thinking |
| `DISABLE_TELEMETRY` | No telemetry |
| `CLAUDE_CODE_DISABLE_THINKING` | No thinking |
| `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` | No adaptive thinking |
| `CLAUDE_CODE_DISABLE_FAST_MODE` | No fast mode |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | No background tasks |
| `CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING` | No checkpoints |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | No auto memory |
| `CLAUDE_CODE_DISABLE_CLAUDE_MDS` | Ignore CLAUDE.md files |
| `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS` | No git instructions |
| `CLAUDE_CODE_ENABLE_TASKS` | Enable tasks |
| `FALLBACK_FOR_ALL_PRIMARY_MODELS` | Enable fallback for all |

### Auth & Provider

| Var | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | API key |
| `ANTHROPIC_AUTH_TOKEN` | Auth token |
| `ANTHROPIC_BASE_URL` | Custom API endpoint |
| `CLAUDE_CODE_API_BASE_URL` | Alternative base URL |
| `CLAUDE_CODE_USE_BEDROCK` | AWS Bedrock |
| `CLAUDE_CODE_USE_VERTEX` | Google Vertex |
| `CLAUDE_CODE_USE_FOUNDRY` | Anthropic Foundry |
| `ANTHROPIC_BEDROCK_BASE_URL` | Bedrock endpoint |
| `ANTHROPIC_FOUNDRY_BASE_URL` | Foundry endpoint |
| `ANTHROPIC_FOUNDRY_API_KEY` | Foundry API key |
| `CLAUDE_CONFIG_DIR` | Override config dir |

### SDK & Pipeline

| Var | Purpose |
|---|---|
| `CLAUDE_CODE_EXTRA_BODY` | Extra JSON body for API |
| `ANTHROPIC_BETAS` | Beta headers |
| `ANTHROPIC_CUSTOM_HEADERS` | Custom API headers |
| `CLAUDE_CODE_TAGS` | Session tags |

## JSON Output Shape (--output-format json)

```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "duration_ms": 4268,
  "duration_api_ms": 2288,
  "num_turns": 1,
  "result": "the agent's response text",
  "stop_reason": "end_turn",
  "session_id": "uuid",
  "total_cost_usd": 0.013,
  "usage": { "input_tokens": 3, "output_tokens": 7, ... },
  "modelUsage": { "claude-opus-4-6": { ... } }
}
```

## Stream-JSON Input Message Format

```json
{"type":"user","message":{"role":"user","content":"Your prompt text"}}
```

## Paths

| Path | Purpose |
|---|---|
| `~/.claude/settings.json` | Global settings |
| `~/.claude/` | Config directory |
| `.claude/settings.json` in project | Project settings |
| `CLAUDE.md` in project root | Project instructions |
