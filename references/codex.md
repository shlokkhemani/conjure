# Codex CLI — Full Reference

## Contents

- [Command Structure](#command-structure)
- [exec Flags](#exec-flags)
- [exec resume Flags](#exec-resume-flags)
- [review Flags](#review-flags)
- [Config Overrides (`-c`)](#config-overrides--c) — model, sandbox, shell, approval, custom providers, profiles
- [Feature Flags](#feature-flags)
- [JSONL Event Types](#jsonl-event-types---json)
- [MCP Servers](#mcp-servers)
- [Paths](#paths)

## Command Structure

```
codex exec [OPTIONS] "prompt"          # one-shot headless
codex exec resume [SESSION_ID] "prompt" # resume headlessly
codex review [OPTIONS] "prompt"        # code review
codex resume / fork                    # interactive session management
```

## exec Flags

| Flag | Values | Notes |
|---|---|---|
| `-m, --model` | See models.md | |
| `-s, --sandbox` | `read-only`, `workspace-write`, `danger-full-access` | |
| `--full-auto` | — | Shorthand for on-request approval + workspace-write |
| `--dangerously-bypass-approvals-and-sandbox` | — | Nuclear option |
| `--skip-git-repo-check` | — | Required outside git repos |
| `--json` | — | JSONL event stream to stdout |
| `-o, --output-last-message <FILE>` | path | Write final answer to file |
| `--output-schema <FILE>` | JSON Schema path | **Strictly enforced** structured output |
| `--ephemeral` | — | Don't persist session |
| `-C, --cd <DIR>` | path | Working directory |
| `--add-dir <DIR>` | path | Additional writable directory |
| `-i, --image <FILE>` | path(s) | Attach images |
| `--color` | `always`, `never`, `auto` | |
| `-p, --profile <NAME>` | profile name | From config.toml |
| `--enable <FEATURE>` | feature name | Enable feature flag |
| `--disable <FEATURE>` | feature name | Disable feature flag |
| `-c <key=value>` | TOML value | Config override (see below) |
| `--search` | — | Enable web search tool |
| `--oss` | — | Use local OSS provider |
| `--local-provider` | `lmstudio`, `ollama` | Which local provider |

**exec does NOT have:** `-a/--ask-for-approval` (use `--full-auto` instead)

## exec resume Flags

Same as exec, plus:

| Flag | Purpose |
|---|---|
| `--last` | Resume most recent session |
| `--all` | Show all sessions (not just cwd) |

## review Flags

| Flag | Purpose |
|---|---|
| `--uncommitted` | Review all uncommitted changes |
| `--base <BRANCH>` | Diff against a branch |
| `--commit <SHA>` | Review a specific commit |
| `--title <TITLE>` | PR/commit title for context |

## Interactive-Only Flags (resume/fork, not exec)

| Flag | Values |
|---|---|
| `-a, --ask-for-approval` | `untrusted`, `on-request`, `never` |
| `--no-alt-screen` | Inline TUI mode |

## Config Overrides (`-c`)

### Model

| Key | Values |
|---|---|
| `model` | Model slug |
| `model_reasoning_effort` | `minimal`, `low`, `medium`, `high`, `xhigh` |
| `model_reasoning_summary` | `auto`, `concise`, `detailed`, `none` |
| `model_supports_reasoning_summaries` | `true`, `false` |
| `model_context_window` | Integer |
| `model_auto_compact_token_limit` | Integer |
| `model_verbosity` | `low`, `medium`, `high` |
| `review_model` | Model for codex review |
| `plan_mode_reasoning_effort` | Effort override for plan mode |
| `personality` | `none`, `friendly`, `pragmatic` |
| `service_tier` | `flex`, `fast` |

### Sandbox

| Key | Values |
|---|---|
| `sandbox_workspace_write.network_access` | Boolean |
| `sandbox_workspace_write.writable_roots` | Array of paths |
| `sandbox_workspace_write.exclude_tmpdir_env_var` | Boolean |
| `sandbox_workspace_write.exclude_slash_tmp` | Boolean |

### Shell Environment

| Key | Values |
|---|---|
| `shell_environment_policy.inherit` | `all`, `core`, `none` |
| `shell_environment_policy.exclude` | Array of var names |
| `shell_environment_policy.include_only` | Array of var names |
| `shell_environment_policy.set` | Key-value map |
| `shell_environment_policy.ignore_default_excludes` | Boolean |
| `shell_environment_policy.experimental_use_profile` | Boolean |

### Approval Policy (config.toml only)

| Key | Values |
|---|---|
| `approval_policy` | `untrusted`, `on-request`, `never` |

### Custom Providers

```toml
[model_providers.my_provider]
name = "My Provider"
base_url = "https://api.example.com/v1"
env_key = "MY_API_KEY"
wire_api = "responses"
http_headers = { "X-Custom" = "value" }
request_max_retries = 3
stream_max_retries = 3
stream_idle_timeout_ms = 30000
```

### Config Profiles

```toml
[profiles.deep]
model = "gpt-5.4"
model_reasoning_effort = "xhigh"

[profiles.fast]
model = "gpt-5.4-mini"
model_reasoning_effort = "low"
service_tier = "flex"
```

## Feature Flags

| Flag | Stage |
|---|---|
| `shell_snapshot` | stable |
| `shell_tool` | stable |
| `unified_exec` | stable |
| `steer` | stable |
| `collaboration_modes` | stable |
| `personality` | stable |
| `enable_request_compression` | stable |
| `multi_agent` | experimental |
| `apps` | experimental |
| `prevent_idle_sleep` | experimental |
| `memory_tool` | under development |
| `js_repl` | under development |
| `sqlite` | under development |
| `codex_git_commit` | under development |

## JSONL Event Types (--json)

| Type | Payload |
|---|---|
| `thread.started` | `thread_id` (UUID) |
| `turn.started` | — |
| `item.completed` (reasoning) | `item.type="reasoning"`, `item.text` |
| `item.completed` (message) | `item.type="agent_message"`, `item.text` |
| `turn.completed` | `usage.input_tokens`, `usage.cached_input_tokens`, `usage.output_tokens` |
| `error` | `message` |
| `turn.failed` | `error.message` |

## MCP Servers

```toml
[mcp_servers.name]
command = "node"
args = ["/path/to/server.js"]
tool_timeout_sec = 1800

[mcp_servers.name.env]
API_KEY = "xxx"
```

## Paths

| Path | Purpose |
|---|---|
| `~/.codex/config.toml` | Global config |
| `~/.codex/session_index.jsonl` | Session index |
| `~/.codex/sessions/` | Persisted sessions |
| `.codex/` in project | Project-level config |
