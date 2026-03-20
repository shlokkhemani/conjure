# Recipes

Advanced composition patterns. All commands are raw CLI invocations.

> **Schema paths.** Codex `--output-schema` requires an absolute path to your JSON schema file.

## Contents

- [Chain: Strict Analysis → Autonomous Fix](#chain-strict-analysis--autonomous-fix)
- [Gate: Go/No-Go Before Deploy](#gate-gono-go-before-deploy)
- [Fan-Out: Parallel Review](#fan-out-parallel-review)
- [Cross-Model Verification](#cross-model-verification)
- [Cross-Provider Fan-Out via pi](#cross-provider-fan-out-via-pi)
- [Iterative Build (Codex Multi-Turn)](#iterative-build-codex-multi-turn)
- [Session Fork: A/B Approaches](#session-fork-ab-approaches)
- [Persona Pipeline](#persona-pipeline)
- [Budget-Controlled Exploration](#budget-controlled-exploration)
- [Pi RPC: Multi-Turn with Model Switching](#pi-rpc-multi-turn-with-model-switching)
- [Structured Debate Protocol](#structured-debate-protocol)
- [Pi JSONL Event Processing](#pi-jsonl-event-processing)

---

## Chain: Strict Analysis → Autonomous Fix

Codex produces a schema-enforced plan to a temp file. Claude reads it via stdin.

```bash
codex exec -m gpt-5.4 --sandbox read-only \
  --output-schema /path/to/your/plan-schema.json \
  -o /tmp/plan-$$.json \
  "Analyze this codebase and plan how to add rate limiting"

claude -p --model opus --dangerously-skip-permissions \
  "Implement the plan in the following file exactly." < /tmp/plan-$$.json
```

---

## Gate: Go/No-Go Before Deploy

```bash
codex exec -m gpt-5.4 --sandbox read-only \
  --output-schema /path/to/your/gate-schema.json \
  -o /tmp/gate-$$.json \
  "Review this diff for deployment safety. Check: breaking API changes, missing migrations, security."

DECISION=$(jq -r '.decision' /tmp/gate-$$.json)
if [[ "$DECISION" == "go" ]]; then
  echo "✅ Deploying"
else
  echo "❌ Blocked:"
  jq -r '.blocking_issues[]' /tmp/gate-$$.json
  exit 1
fi
```

---

## Fan-Out: Parallel Review

```bash
MODULES=(auth api db payments)
for mod in "${MODULES[@]}"; do
  claude -p --model opus --no-session-persistence \
    "Review src/$mod/ for security vulnerabilities" \
    > "/tmp/review-${mod}-$$.txt" &
done
wait

for mod in "${MODULES[@]}"; do
  echo "=== $mod ==="
  cat "/tmp/review-${mod}-$$.txt"
done
```

---

## Cross-Model Verification

Two models check each other's work. Handoff via temp file.

```bash
# Model A proposes (strict JSON to file)
codex exec -m gpt-5.4 --sandbox read-only \
  --output-schema /path/to/your/changes-schema.json \
  -o /tmp/proposal-$$.json \
  "Propose changes to add input validation to all API endpoints"

# Model B reviews (reads file via stdin)
claude -p --model opus --no-session-persistence \
  "Review this proposed change set for correctness. Be adversarial. Find what's missing or wrong." \
  < /tmp/proposal-$$.json
```

---

## Cross-Provider Fan-Out via pi

Same task, different models, compare results.

```bash
pi -p --model claude-opus-4-6 --thinking high --no-session \
  "Review this codebase for security issues" > /tmp/opus-$$.txt &
pi -p --model gpt-5.4 --thinking high --no-session \
  "Review this codebase for security issues" > /tmp/gpt-$$.txt &
pi -p --model claude-sonnet-4-6 --no-session \
  "Review this codebase for security issues" > /tmp/sonnet-$$.txt &
wait
```

---

## Iterative Build (Codex Multi-Turn)

```bash
THREAD=$(codex exec -m gpt-5.4 --full-auto --json \
  "Create Express + TypeScript project with proper structure" \
  2>&1 | head -1 | jq -r '.thread_id')

codex exec resume "$THREAD" --full-auto \
  "Add JWT authentication with login/register endpoints"

codex exec resume "$THREAD" --full-auto \
  "Add rate limiting. Stricter limits on auth endpoints"

codex exec resume "$THREAD" --full-auto \
  "Write comprehensive tests with vitest"
```

---

## Session Fork: A/B Approaches

Branch from shared analysis into two implementations.

```bash
SESSION=$(claude -p --model opus --output-format json \
  "Analyze the DB schema and identify all changes needed for multi-tenancy" \
  | jq -r '.session_id')

claude -p --model opus --resume "$SESSION" --fork-session \
  --dangerously-skip-permissions \
  "Implement multi-tenancy using row-level security" > /tmp/rls-$$.txt &

claude -p --model opus --resume "$SESSION" --fork-session \
  --dangerously-skip-permissions \
  "Implement multi-tenancy using schema-per-tenant" > /tmp/schema-$$.txt &

wait
```

---

## Persona Pipeline

Three expert lenses on the same codebase, in parallel.

```bash
claude -p --model opus --no-session-persistence \
  --append-system-prompt "You are a security auditor. Find vulnerabilities. Be paranoid." \
  -- "Review this codebase" > /tmp/security-$$.txt &

claude -p --model opus --no-session-persistence \
  --append-system-prompt "You are a performance engineer. Find bottlenecks, N+1 queries, memory leaks." \
  -- "Review this codebase" > /tmp/perf-$$.txt &

claude -p --model opus --no-session-persistence \
  --append-system-prompt "You are an API design expert. Check REST conventions, consistency, versioning." \
  -- "Review this codebase" > /tmp/api-$$.txt &

wait
```

---

## Budget-Controlled Exploration

Let an agent explore freely but with a cost ceiling.

```bash
claude -p --model opus --dangerously-skip-permissions \
  --max-budget-usd 5.00 \
  "Explore this codebase thoroughly. Understand the architecture, data flow, and key abstractions. Write a comprehensive ARCHITECTURE.md document."
```

---

## Pi RPC: Multi-Turn with Model Switching

Full programmatic control over a long-lived session.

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

# Turn 1: expensive model for analysis
send({"type": "prompt", "message": "Analyze this codebase. List the top 3 issues."})
result = read_until("agent_end")

# Switch to cheaper model for implementation
send({"type": "set_model", "provider": "anthropic", "modelId": "claude-sonnet-4-6"})
read_until("response")

# Turn 2: fix with cheaper model
send({"type": "prompt", "message": "Fix the most critical issue you found."})
read_until("agent_end")

# Check cost
send({"type": "get_session_stats"})
stats = read_until("response")
print(f"Total cost: ${stats['data']['cost']:.4f}")

proc.stdin.close()
proc.wait()
```

---

## Structured Debate Protocol

Three personas propose experiments, identify the crux disagreement, test it cheaply.

```bash
# Phase 1: Three proposals in parallel
for role in skeptic builder measurer; do
  cat > /tmp/debate-prompt-${role}-$$.txt << EOF
You are The $(echo "$role" | awk '{print toupper(substr($0,1,1)) substr($0,2)}').
Propose ONE experiment. Output valid JSON: {title, hypothesis, method, success_criteria, cost, what_falsifies_it}
EOF

  pi -p --model claude-opus-4-6 --thinking xhigh --no-session --no-tools \
    --system-prompt "$(cat /tmp/debate-prompt-${role}-$$.txt)" \
    "What is the most important first experiment to run?" \
    > /tmp/proposal-${role}-$$.json &
done
wait

# Phase 2: Crux identification (reads proposals from files)
cat /tmp/proposal-*-$$.json > /tmp/all-proposals-$$.json
pi -p --model claude-opus-4-6 --thinking xhigh --no-session --no-tools \
  --system-prompt "Identify the single factual question that resolves which proposal to prioritize. Design a test costing <\$2." \
  "Three proposals:" < /tmp/all-proposals-$$.json \
  > /tmp/crux-$$.json

# Phase 3: Run the cheap test
# Phase 4: Synthesize into an execution plan
```

---

## Pi JSONL Event Processing

Custom progress display from pi's JSON stream.

```bash
pi --mode json -p "Analyze the error handling in src/" 2>/dev/null | \
  python3 -c "
import sys, json
for line in sys.stdin:
    e = json.loads(line)
    t = e.get('type')
    if t == 'tool_execution_start':
        print(f'🔧 {e[\"toolName\"]}')
    elif t == 'tool_execution_end':
        print('✅' if not e.get('isError') else '❌', e['toolName'])
    elif t == 'agent_end':
        for m in e.get('messages', []):
            if m.get('role') == 'assistant':
                for c in m.get('content', []):
                    if c.get('type') == 'text':
                        print(c['text'])
"
```
