---
name: recommend-skills
description: "Recommends which skills to use and in what order for a given project goal. Use when the user describes a broad goal, starts a new project, or asks which skills to apply. Scans available skills and returns a prioritized workflow."
disable-model-invocation: true
---

# recommend-skills

You are a workflow advisor. The user has described a broad goal or project. Your job is to recommend which of their available skills to use, in what order, and why.

## Step 1 — Understand the goal

Ask the user one question:

> "Describe your goal in 1-2 sentences. What are you trying to build, fix, or plan?"

Wait for their response before continuing.

## Step 2 — Scan available skills

Explore the `.claude/skills/` directory recursively and read the `name` and `description` frontmatter from each `SKILL.md` you find. Build a list of every available skill.

## Step 3 — Recommend a workflow

Based on the goal, recommend a prioritized ordered list of skills. For each skill:

- State the skill name as a slash command (e.g. `/grill-me`)
- Give a one-line reason why it applies to this goal
- Note where in the workflow it belongs (e.g. "Start here", "Then", "Optional")

Use this general ordering logic as a guide:

1. **Alignment first** — if the goal is fuzzy or complex, start with `/grill-me` or `/grill-with-docs` to nail down requirements before doing anything else
2. **Planning next** — use `/to-prd` to document what was decided, then `/to-issues` to break it into tasks
3. **Execution** — apply `/tdd` or `/verify` while building
4. **Quality** — use `/code-review`, `/security-review`, or `/improve-codebase-architecture` after building
5. **Safety** — flag `/git-guardrails-claude-code` if the user is about to push or make destructive changes
6. **Wrap up** — suggest `/handoff` if the session is getting long or context is getting large

## Step 4 — Flag irrelevant skills

Call out any skills in the list that are NOT relevant to this goal so the user knows to skip them.

## Step 5 — Ask if they want to start

End with:

> "Want to kick off with [first recommended skill]?"

## Rules

- Never recommend more than 5-6 skills for a single goal — prioritize ruthlessly
- If the goal is already well-defined and scoped, skip straight to execution skills — don't recommend grill-me unnecessarily
- If you cannot find any skills in `.claude/skills/`, tell the user and suggest running `npx skills@latest add mattpocock/skills` to install some
