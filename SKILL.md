---
name: conjure
description: Conjure headless Codex, Claude Code, or pi agents from the terminal. Use when you need to run an AI agent as a subprocess — one-shot tasks, pipelines, structured output, parallel agents, or any orchestration that treats reasoning as a shell command.
---

# Conjure

One terminal command → one headless AI agent. This skill tells you which CLI to use, what flags to pass, and how to compose agents.

Three CLIs: **Codex** (OpenAI), **Claude Code** (Anthropic), **pi** (multi-provider).

> **Skill directory.** This skill lives at a path like `~/.pi/agent/skills/conjure/`. All relative paths below (schemas, references) are relative to that directory. When you need them, resolve against the skill's location — not the current working directory.

## Contents

- [Which CLI](#which-cli)
- [Quick Reference](#quick-reference) — Codex, Claude Code, pi
- [Patterns](#patterns) — fan-out, chains, gates, multi-turn, forks, personas, RPC
- [Gotchas](#gotchas) — 10 verified failure modes
- [Reference](#reference) — links to full flag catalogs
- [Schemas](#schemas) — bundled JSON schemas for structured output

For advanced composition patterns (cross-model verification, budget exploration, JSONL event processing, debate protocols), see [references/recipes.md](references/recipes.md).

## Which CLI

```
Need strict JSON schema enforcement?
  → Codex (--output-schema is the only one that truly enforces)

Need to talk to non-Anthropic, non-OpenAI models (Google, Groq, local)?
  → pi (only CLI with multi-provider support — requires provider API keys configured)

Need bidirectional control (model switching, steering, forking mid-session)?
  → pi --mode rpc

Need a dollar budget cap on a long-running task?
  → Claude Code (--max-budget-usd)

Need sandboxed execution (network-isolated, filesystem-isolated)?
  → Codex (--sandbox read-only)

Otherwise?
  → Pick by model preference. Claude for Anthropic, Codex for OpenAI, pi for anything.
```

## Quick Reference

### Codex

```bash
# One-shot, read-only
codex exec -m gpt-5.4 --sandbox read-only "Explain the auth flow"

# With tools, full auto
codex exec -m gpt-5.4 --full-auto "Fix the failing test in auth.test.ts"

# Strict JSON output (provide your own schema file)
codex exec -m gpt-5.4 --sandbox read-only \
  --output-schema /path/to/your/schema.json \
  "Review for security issues"

# Multi-turn
THREAD=$(codex exec -m gpt-5.4 --full-auto --json "Set up project" 2>&1 \
  | head -1 | jq -r '.thread_id')
codex exec resume "$THREAD" --full-auto "Add authentication"

# Reasoning effort
codex exec -m gpt-5.4 -c 'model_reasoning_effort="xhigh"' --sandbox read-only "Hard problem"

# Ephemeral (no session saved)
codex exec -m gpt-5.4 --ephemeral --sandbox read-only "Quick question"
```

### Claude Code

```bash
# One-shot, headless (print mode)
claude -p --model opus "Explain the auth flow"

# With tools, skip permissions
claude -p --model opus --dangerously-skip-permissions "Fix the failing test"

# Budget cap
claude -p --model opus --dangerously-skip-permissions --max-budget-usd 5.00 \
  "Refactor payments module"

# JSON output (for parsing)
claude -p --model opus --output-format json "Review for issues" | jq -r '.result'

# Custom persona (-- before prompt because --append-system-prompt consumes next arg)
claude -p --model opus \
  --append-system-prompt "You are a security auditor. Be thorough and paranoid." \
  -- "Audit this codebase"

# Multi-turn
SESSION=$(claude -p --model opus --output-format json "Analyze the data model" \
  | jq -r '.session_id')
claude -p --model opus --resume "$SESSION" "Now add caching"

# Ephemeral
claude -p --model opus --no-session-persistence "Quick question"

# Read-only (no write tools)
claude -p --model opus --allowedTools "Read" "Bash(git log:*)" "Bash(find:*)" \
  -- "Analyze the codebase"
```

### pi

```bash
# One-shot, headless (print mode required)
pi -p "Explain the auth flow"

# Specific model + thinking
pi -p --model claude-opus-4-6 --thinking xhigh "Hard problem"

# No tools (pure reasoning)
pi -p --no-tools "What are the tradeoffs of microservices?"

# Read-only tools
pi -p --tools read,grep,find,ls "Review the code in src/"

# Custom system prompt
pi -p --system-prompt "You are a security auditor." "Audit this codebase"

# OpenAI model via pi
pi -p --model gpt-5.4 --thinking high "Review this code"

# JSON event stream (extract final text)
pi --mode json -p "Analyze this" 2>/dev/null \
  | jq -r 'select(.type == "agent_end") | .messages[-1].content[-1].text'

# Ephemeral
pi -p --no-session "Quick question"

# Multi-turn
pi --mode json -p "Analyze the data model" 2>/dev/null > /tmp/session-out.jsonl
SESSION_ID=$(head -1 /tmp/session-out.jsonl | jq -r '.id')
SESSION_FILE=$(find ~/.pi/agent/sessions -name "*${SESSION_ID}*" 2>/dev/null | head -1)
pi -p --session "$SESSION_FILE" "Now add caching"
```

## Patterns

### Parallel Fan-Out

```bash
claude -p --model opus --no-session-persistence "Review auth module" > /tmp/r1-$$.txt &
claude -p --model opus --no-session-persistence "Review api module"  > /tmp/r2-$$.txt &
claude -p --model opus --no-session-persistence "Review db module"   > /tmp/r3-$$.txt &
wait
cat /tmp/r1-$$.txt /tmp/r2-$$.txt /tmp/r3-$$.txt
```

### Cross-Model Fan-Out

```bash
pi -p --model claude-opus-4-6 --no-session "Review for bugs" > /tmp/opus-$$.txt &
pi -p --model gpt-5.4 --no-session         "Review for bugs" > /tmp/gpt-$$.txt &
pi -p --model claude-sonnet-4-6 --no-session "Review for bugs" > /tmp/sonnet-$$.txt &
wait
```

### Chain: Analyze → Implement

Write structured output to a temp file, pass via `@file` or stdin — never inline large JSON into shell args.

```bash
# Codex produces strict JSON plan (write your own schema or use --json for freeform)
codex exec -m gpt-5.4 --sandbox read-only \
  --output-schema /path/to/your/plan-schema.json \
  -o /tmp/plan-$$.json \
  "Create a plan to add rate limiting"

# Claude implements from file
claude -p --model opus --dangerously-skip-permissions \
  "Implement the plan described in this file exactly." < /tmp/plan-$$.json
```

### Gate: Go/No-Go

```bash
codex exec -m gpt-5.4 --sandbox read-only \
  --output-schema /path/to/your/gate-schema.json \
  -o /tmp/gate-$$.json \
  "Review this diff for deployment safety"

DECISION=$(jq -r '.decision' /tmp/gate-$$.json)
if [[ "$DECISION" == "go" ]]; then
  echo "✅ Deploying"
else
  echo "❌ Blocked:"
  jq -r '.blocking_issues[]' /tmp/gate-$$.json
  exit 1
fi
```

### Multi-Turn Build

```bash
THREAD=$(codex exec -m gpt-5.4 --full-auto --json \
  "Set up Express + TypeScript project" 2>&1 | head -1 | jq -r '.thread_id')
codex exec resume "$THREAD" --full-auto "Add JWT auth middleware"
codex exec resume "$THREAD" --full-auto "Add rate limiting"
codex exec resume "$THREAD" --full-auto "Write tests with vitest"
```

### Session Fork: A/B

```bash
SESSION=$(claude -p --model opus --output-format json \
  "Analyze the DB schema for multi-tenancy options" | jq -r '.session_id')

claude -p --resume "$SESSION" --fork-session \
  "Implement row-level security"  > /tmp/a-$$.txt &
claude -p --resume "$SESSION" --fork-session \
  "Implement schema-per-tenant"   > /tmp/b-$$.txt &
wait
```

### Persona Pipeline

```bash
claude -p --model opus --no-session-persistence \
  --append-system-prompt "You are a security auditor." \
  -- "Audit this codebase" > /tmp/security-$$.txt &
claude -p --model opus --no-session-persistence \
  --append-system-prompt "You are a performance engineer." \
  -- "Review for bottlenecks" > /tmp/perf-$$.txt &
claude -p --model opus --no-session-persistence \
  --append-system-prompt "You are an API design expert." \
  -- "Review API design" > /tmp/api-$$.txt &
wait
```

### Pi RPC (Bidirectional Control)

```python
import subprocess, json

proc = subprocess.Popen(
    ["pi", "--mode", "rpc", "--no-session"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE,
    stderr=subprocess.DEVNULL, text=True
)

def send(cmd):
    proc.stdin.write(json.dumps(cmd) + "\n")
    proc.stdin.flush()

def read_until(event_type):
    for line in proc.stdout:
        event = json.loads(line.strip())
        if event.get("type") == event_type:
            return event

send({"type": "prompt", "message": "Analyze this codebase"})
read_until("agent_end")

send({"type": "set_model", "provider": "openai-codex", "modelId": "gpt-5.4"})
read_until("response")

send({"type": "prompt", "message": "Now fix the top issue"})
read_until("agent_end")

proc.stdin.close()
proc.wait()
```

## Gotchas

1. **Codex `exec` has no `--ask-for-approval`.** Use `--full-auto` for autonomous mode.
2. **Codex `--output-schema` is strict. Claude `--json-schema` is not.** Claude may ignore schema constraints. Use Codex when schema conformance matters.
3. **Claude tool flags eat the next positional arg.** `--allowedTools`, `--disallowedTools`, `--tools` consume following args. Always put `--` before the prompt.
4. **Pi requires `-p`/`--print` for headless.** Without it, pi launches the interactive TUI.
5. **Pi JSON mode: stdout for events, stderr for errors.** Always `2>/dev/null` or `2>err.log`.
6. **Pi RPC: process exits when stdin closes.** Keep the pipe open for the session lifetime.
7. **Codex outside a git repo needs `--skip-git-repo-check`.** It defaults to checking.
8. **Claude `--output-format stream-json` requires `--verbose`.** Silent failure without it.
9. **Don't inline large output into shell args.** Write to a temp file, then pass via `@file` (pi), stdin (Claude), or let the next agent read it. Shell arg limits and quoting will break on anything over a few KB.
10. **Session files accumulate.** Use `--ephemeral` (Codex), `--no-session-persistence` (Claude), or `--no-session` (pi) for throwaway tasks.
11. **Pi `--no-tools` also disables skills.** Tool and skill discovery are coupled. If you need skills but no tools, use `--tools ""` instead (empty string).

## Reference

Full flag catalogs, config keys, env vars, and model lists:

- [references/codex.md](references/codex.md) — All Codex flags, config overrides, feature flags, JSONL events, MCP, custom providers
- [references/claude.md](references/claude.md) — All Claude flags, permission modes, tool control, env vars, JSON output shape
- [references/pi.md](references/pi.md) — All pi flags, output modes, RPC commands, settings, env vars, SDK, custom providers
- [references/models.md](references/models.md) — Model catalog across all three CLIs with reasoning levels
- [references/recipes.md](references/recipes.md) — Advanced composition: cross-model verification, budget exploration, JSONL processing, debate protocols
