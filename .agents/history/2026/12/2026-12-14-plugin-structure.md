---
name: Align the Repository with the Other Plugin Repositories
description: Change record for adding the hook, maintenance procedures, wiki, and SKILLS.md validation that the sibling plugin repositories already have.
tags:
  - agents/history
updated: 2026-12-14
---

# Align the Repository with the Other Plugin Repositories

## Summary

The owner asked to restructure the repository after the other plugin repositories and the `skill-creator` skill. Compared with `shared-instruction`, `agentic`, and `memory`, this repository lacked an always-on hook, maintenance procedures, and a wiki.

## Changes

- Added `hooks/hooks.json` and `hooks/session-start.md` ([[0002-always-on-session-start-hook]]).
- Added [Add a Skill](../../../skills/add-a-skill/SKILL.md), [Validate the Plugin](../../../skills/validate-plugin/SKILL.md), and [Cut a Release](../../../skills/cut-a-release/SKILL.md) under `.agents/skills/`.
- Added `wiki/information/overview.md`, `wiki/information/architecture.md`, `wiki/guides/install-by-git-clone.md`, `wiki/guides/add-a-skill.md`.
- `scripts/validate.sh` now fails when `SKILLS.md` misses a skill or names a missing path.
- Updated `AGENTS.md`, [[plugin-layout]], [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md), [[project-status]], [[known-issues]], and `README.md`.
- No skill's text changed; the five skills already follow the `skill-creator` shape.

## Verification

- `scripts/validate.sh`: pass, and fails as expected on a broken `SKILLS.md` path.
- `claude plugin validate .`: pass with the three accepted warnings.
