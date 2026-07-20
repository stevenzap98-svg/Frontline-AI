# FrontlineAI

This is the **main hub** for FrontlineAI: it links the agents, plugins, skills, and
memory that carry this team's engineering practice across projects.

## Engineering principles

Apply these on every task in this repo:

1. **Think Before Coding** (`.claude/skills/think-before-coding`) — state assumptions, surface tradeoffs, ask when unclear instead of guessing.
2. **Simplicity First** (`.claude/skills/simplicity-first`) — minimum code that solves the problem, no speculative features or abstractions.
3. **Surgical Changes** (`.claude/skills/surgical-changes`) — touch only what the task requires; don't refactor or clean up unrelated code.
4. **Goal-Driven Execution** (`.claude/skills/goal-driven-execution`) — turn tasks into verifiable success criteria and a short step-by-step plan before executing.

## Agents

Subagents in `.claude/agents/` that operationalize the principles above:

- **planner** (`.claude/agents/planner.md`) — think-before-coding + goal-driven-execution: assumptions, tradeoffs, success criteria, and a short plan. No code.
- **implementer** (`.claude/agents/implementer.md`) — simplicity-first + surgical-changes: executes a scoped change with the minimum code.
- **reviewer** (`.claude/agents/reviewer.md`) — read-only check of a change against all four principles before commit.

## Plugins

This repo is also a distributable Claude Code plugin **and** marketplace, so future
projects can reuse the agents and skills instead of copying them:

- `.claude-plugin/plugin.json` — bundles the agents + the four skills as the `frontline-ai` plugin.
- `.claude-plugin/marketplace.json` — lists `frontline-ai` so it can be added elsewhere.

Reuse in another project:

```
/plugin marketplace add stevenzap98-svg/frontline-ai
/plugin install frontline-ai@frontline-ai
```

## Skills

Reusable skills in `.claude/skills/` (also shipped by the plugin above):

- `.claude/skills/think-before-coding`
- `.claude/skills/simplicity-first`
- `.claude/skills/surgical-changes`
- `.claude/skills/goal-driven-execution`

## Project Memory

The durable, reusable memory area for future projects lives in `.claude/memory/`.
Record decisions (and *why*), conventions, and gotchas there — one file per
project/topic, based on `.claude/memory/TEMPLATE.md` — then link it below.

- `.claude/memory/README.md` — how the memory area works.

<!-- Add memory files here as projects accumulate, e.g. -->
<!-- - `.claude/memory/<project>.md` — <one-line summary> -->
