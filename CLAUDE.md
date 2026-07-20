---
tags: [frontline-ai, hub, memory]
aliases: [FrontlineAI hub]
---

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

## Using these in another project (and Obsidian)

Pick whichever fits — auto-loading requires the plugin or a `.claude/` copy; an
uploaded/vault file only gives a single chat *awareness* of the skills.

- **Install the plugin (auto-loads, recommended):**
  ```
  /plugin marketplace add stevenzap98-svg/frontline-ai
  /plugin install frontline-ai@frontline-ai
  ```
- **Copy** `.claude/skills/` and `.claude/agents/` into the other project.
- **Upload / Obsidian:** `dist/frontline-ai-skills-bundle.md` is a single
  self-contained copy of every skill + agent. Attach it in a chat as context, or
  drop it into an Obsidian vault (its frontmatter tags make it searchable). To
  keep a vault in sync with this repo, open the repo as a vault or point the
  Obsidian **Git** plugin at a clone.

The bundle is **generated** — never edit it by hand. Edit the source skills/agents,
then rebuild:

```
scripts/build-bundle.sh
```

## Knowledge graph (Obsidian)

Wikilinks so this hub shows its connections in Obsidian's **graph view**. Obsidian
ignores dot-folders, so the real skills/agents in `.claude/` can't be graphed
directly — the visible notes under `notes/` stand in for them and carry the links.

Skills:

- [[Think Before Coding]]
- [[Simplicity First]]
- [[Surgical Changes]]
- [[Goal-Driven Execution]]

Agents (each wired to the skills it operationalizes):

- [[Planner]]
- [[Implementer]]
- [[Reviewer]]

The `notes/` files are **generated** — never edit them by hand. Edit the source
skill/agent, then rebuild:

```
scripts/build-obsidian-notes.sh
```

To see the graph: open this repo as an Obsidian vault (or point the Obsidian **Git**
plugin at a clone), then open **Graph view** — `CLAUDE` sits at the center, wired to
each skill and agent.

## Project Memory

The durable, reusable memory area for future projects lives in `.claude/memory/`.
Record decisions (and *why*), conventions, and gotchas there — one file per
project/topic, based on `.claude/memory/TEMPLATE.md` — then link it below.

- `.claude/memory/README.md` — how the memory area works.

<!-- Add memory files here as projects accumulate, e.g. -->
<!-- - `.claude/memory/<project>.md` — <one-line summary> -->
