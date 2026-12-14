---
name: Maintain Agent Docs
description: How AGENTS.md and .agents/ are organized in this repository and how to keep them current. Use it in every task that changes the repository.
tags:
  - agents/skill
  - area/agent-docs
updated: 2026-12-14
---

# Maintain Agent Docs

## Folder Map

| Folder | Holds |
|--------|-------|
| `.agents/plugin/` | Domain docs: [[plugin-layout]] and [[skill-set]] |
| `.agents/skills/` | Procedures for this repository |
| `.agents/state/` | [[project-status]], [[open-work]], [[known-issues]] |
| `.agents/history/` | [[history-index]] and `{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md` entries |
| `.agents/decisions/` | [[decisions-index]] and `{NNNN}-{slug}.md` records |
| `.agents/plans/` | Untracked working plans, ignored by `.gitignore` |

## Rules

- These docs describe only this repository. Other repositories and plugins are named in plain text, never linked.
- File names are lowercase kebab-case and unique across `.agents/`. Inside `.agents/`, link with wikilinks by file name. `AGENTS.md` uses relative Markdown links.
- Every file starts with frontmatter: `name`, `description`, one type tag, `updated`.

## Steps

1. Read `AGENTS.md`, [[project-status]], and [[open-work]].
2. When a skill is added, renamed, removed, or its description changes, update `SKILLS.md`, [[skill-set]], and [[project-status]] in the same commit.
3. Record a significant choice as a decision and add it to [[decisions-index]].
4. At the end, write a history entry, add it to the top of [[history-index]], and update the Last Change link in [[project-status]].
5. Run `scripts/validate.sh` and fix every failure.
