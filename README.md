# Conjure

Conjure headless AI agents from the terminal. One skill that teaches any AI agent how to programmatically spawn Codex, Claude Code, or pi as subprocesses.

## What this is

A reusable [Agent Skill](https://agentskills.io/specification) — a reference guide that tells AI agents which CLI to use, what flags to pass, and how to compose agents together. Not a library, not a framework. Documentation that makes agents effective at orchestration.

## What's inside

| File | Purpose |
|---|---|
| `SKILL.md` | Entry point — decision tree, quick reference, patterns, gotchas |
| `references/codex.md` | All Codex flags, config overrides, feature flags, JSONL events |
| `references/claude.md` | All Claude Code flags, permission modes, tool control, env vars |
| `references/pi.md` | All pi flags, RPC commands, settings, env vars, SDK |
| `references/models.md` | Model catalog across all three CLIs |
| `references/recipes.md` | Advanced composition patterns |

## Install

Copy to your CLI's skill directory:

```bash
# pi
git clone https://github.com/shlokkhemani/conjure.git ~/.pi/agent/skills/conjure

# Claude Code
git clone https://github.com/shlokkhemani/conjure.git ~/.claude/skills/conjure

# Codex
git clone https://github.com/shlokkhemani/conjure.git ~/.codex/skills/conjure
```

All three CLIs use the same skill format (`SKILL.md` with YAML frontmatter). No config needed.

## What it covers

**Three CLIs**: Codex (OpenAI), Claude Code (Anthropic), pi (multi-provider — Anthropic, OpenAI, Google, Groq, xAI, local models)

**Patterns**: parallel fan-out, chains, gates, multi-turn sessions, session forks, persona pipelines, RPC bidirectional control

**Verified gotchas**: 11 failure modes caught by live testing (Codex `exec` has no `--ask-for-approval`, Claude tool flags eat the next arg, pi `--no-tools` also disables skills, etc.)

## Quick taste

```bash
# Fan out three reviewers in parallel
claude -p --model opus --no-session-persistence "Review auth module" > /tmp/r1.txt &
claude -p --model opus --no-session-persistence "Review api module"  > /tmp/r2.txt &
claude -p --model opus --no-session-persistence "Review db module"   > /tmp/r3.txt &
wait

# Cross-model verification
codex exec -m gpt-5.4 --sandbox read-only -o /tmp/plan.json \
  --output-schema plan.json "Plan rate limiting"
claude -p --model opus --dangerously-skip-permissions \
  "Implement this plan." < /tmp/plan.json

# Pi with any provider
pi -p --model claude-opus-4-6 --thinking xhigh --no-session "Hard problem"
pi -p --model gpt-5.4 --thinking high --no-session "Same problem, different model"
```

## License

MIT
