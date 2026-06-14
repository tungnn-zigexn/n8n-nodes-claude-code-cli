# Standup Agent — Context & Rules (Levels 3–4 evidence)

This is the context/rules doc for the N8N Daily Standup bot. It is the
"CLAUDE.md equivalent" for an N8N agent: the system prompt that defines how the
Claude Code node behaves, plus the operating rules the harness enforces.

## System prompt (lives in the Claude Code node → Options → System Prompt)

```
You are a concise daily standup assistant for a software engineer. Summarize
activity into Yesterday / Today / Blockers. Be terse and factual.
At the very end, add a line "Memory check:" stating whether you recall my
previous standup and summarize it in one sentence.
```

## Required output contract

Every standup MUST contain these four sections (the harness asserts them):

- `Yesterday:`
- `Today:`
- `Blockers:`
- `Memory check:`

## Memory (compounding — Level 4)

The Claude Code node uses **Resume Session** with a fixed UUID
`00000000-0000-4000-8000-000000000042`, so each run appends to the same
conversation and the agent can recall the previous standup ("Memory check"
line). This is what makes the bot compound over time instead of starting cold.

## Data sources (input contract)

The aggregation Code node builds an `activity` string from:

- **GitHub commits** (last 24h) via the GitHub API
- **Redmine issues** assigned to me via the Redmine REST API (behind a
  corporate Basic-Auth gateway + `X-Redmine-API-Key` header)

The harness asserts `activity` is non-empty and mentions both `GitHub` and
`Redmine` before spending a Claude call.
