---
name: Agent Entry File
description: Entry point for AI agents working in LXAgents-Skills/local. Summarizes the repository and links to detailed docs, skills, current state, and history.
tags:
  - agents/entry
updated: 2026-12-14
---

# Agent Entry File

> [!info] Audience
> This file and everything under `.agents/` are written for AI agents working in this repository. Human-facing documentation lives in `README.md` and `wiki/`.

This repository is `LXAgents-Skills/local`. Its product is the Agent Skills under `skills/`, shipped as the Claude Code plugin `lxagents-local`, which is also its own one-plugin marketplace. Each skill is installed as `lxagents-local:{skill-name}`. The skills cover local work across several organizations, kept in a global `{UserPath}/.agents/` workspace. There is no server and no build step.

## Tech Stack

- Markdown skills (`SKILL.md` with YAML frontmatter) and Claude Code plugin manifests in JSON.
- Bash for `scripts/validate.sh`, which uses `python3` or `node` for its JSON check.

## Repository Map

| Path | Purpose |
|------|---------|
| `skills/{skill-name}/SKILL.md` | The product: one Agent Skill per folder, one subject each |
| `skills/auto/SKILL.md` | Index of every skill: title, id, description, trigger, untrigger; printed at session start |
| `.claude-plugin/` | `plugin.json` and `marketplace.json` |
| `hooks/` | SessionStart hook printing `skills/auto/SKILL.md` |
| `scripts/validate.sh` | Validates manifests, skills, `skills/auto`, and agent docs |
| `README.md`, `wiki/` | Human documentation; release notes will go in `wiki/logs/{Major}/{Minor}/{Patch}/` |
| `.claude/CLAUDE.md` | Imports this file for Claude Code |

## Key Boundaries

- Each skill owns one subject and stands alone: it never names another skill. Only `skills/auto/SKILL.md` lists skills together. See [Skill Set](.agents/plugin/skill-set.md).
- Adding, renaming, removing, or redescribing a skill updates `skills/auto/SKILL.md` in the same commit.

## Documentation

- [Plugin Layout](.agents/plugin/plugin-layout.md): manifests, skill folders, hook, naming, and validation
- [Skill Set](.agents/plugin/skill-set.md): the four skills plus `auto`, and what each owns

## Skills

- [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md): how this repository's agent docs are organized and kept current
- [Add a Skill](.agents/skills/add-a-skill/SKILL.md): add, rename, change, or remove a skill under `skills/`
- [Validate the Plugin](.agents/skills/validate-plugin/SKILL.md): check manifests, skills, `skills/auto`, and agent docs before committing
- [Cut a Release](.agents/skills/cut-a-release/SKILL.md): set the version and write the changelog, only with the owner's approval

## State and History

- [Project Status](.agents/state/project-status.md): current state of the repository
- [Open Work](.agents/state/open-work.md): in-progress and planned work
- [Known Issues](.agents/state/known-issues.md): known bugs and limitations
- [History Index](.agents/history/history-index.md): chronological record of changes
- [Decisions Index](.agents/decisions/decisions-index.md): significant technical decisions

## Working Rules

- Before starting a task, read Project Status and Open Work.
- After changing the repository, update the affected `.agents/` files and add a history entry, as described in [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md).
- Never write the content of MCP servers, plugins, or external skills into this repository. This repository's own `skills/` are the only exception, because they are the product.
- Never add or change `version` in `.claude-plugin/plugin.json` without the owner's approval.
- Never write a link or identifier for an assistant or tool session into a file, commit, branch, tag, or pull request.
