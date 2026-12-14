---
name: maintain-agent-docs
description: How AGENTS.md and .agents/ are organized in this repository and how to keep them current. Use it in every task that changes the repository.
metadata:
  tags: agents/skill area/agent-docs
  updated: "2026-12-14"
---

# Maintain Agent Docs

## Folder Map

| Folder | Holds |
|--------|-------|
| `.agents/plugin/` | Domain docs: [[plugin-layout]] and [[skill-set]] |
| `.agents/skills/` | Procedures for this repository only, one per folder: `{skill-name}/SKILL.md`. Read one only when `AGENTS.md`, an agent doc, or the user names it. |
| `.agents/state/` | [[project-status]], [[open-work]], [[known-issues]] |
| `.agents/history/` | [[history-index]] and `{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md` entries |
| `.agents/decisions/` | [[decisions-index]] and `{NNNN}-{slug}.md` records |
| `.agents/plans/` | Untracked working plans, ignored by `.gitignore` |

## Rules

- `AGENTS.md` and `.agents/**` are for AI agents; human pages live in `README.md` and `wiki/`.
- These docs describe only this repository. Other repositories and plugins are named in plain text, never linked.
- File names are lowercase kebab-case and unique across `.agents/`, except `SKILL.md`. Inside `.agents/`, link with wikilinks by file name, and to a repository skill by relative path, because every one is `SKILL.md`. `AGENTS.md` uses relative Markdown links.
- Every file starts with frontmatter: `name`, `description`, one type tag, `updated`.

## Steps

1. Read `AGENTS.md`, [[project-status]], and [[open-work]].
2. For any change to `skills/`, follow [Add a Skill](../add-a-skill/SKILL.md).
3. Record a significant choice as a decision and add it to [[decisions-index]].
4. At the end, write a history entry, add it to the top of [[history-index]], and update the Last Change link in [[project-status]].
5. Run [Validate the Plugin](../validate-plugin/SKILL.md) and fix every failure.
