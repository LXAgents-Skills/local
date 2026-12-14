---
name: Add the Local Workspace Skills
description: Change record for turning the empty repository into the lxagents-local plugin with five skills and a SKILLS.md index.
tags:
  - agents/history
updated: 2026-12-14
---

# Add the Local Workspace Skills

## Summary

The owner supplied a multi-org `AGENTS.md` and an example `SKILLS.md` for local work. Parts of them repeated or contradicted skills in other plugins, so the content was rewritten into five single-subject skills that defer to those plugins ([[0001-split-into-five-skills]]).

## Changes

- Added `.claude-plugin/plugin.json` and `marketplace.json` for `lxagents-local`, without a version.
- Added `skills/multi-org-workspace/`, `skills/org-isolation/`, `skills/escalation-reports/`, `skills/task-tracking/` (with `references/file-formats.md`), and `skills/skills-index/`.
- Added `SKILLS.md`, `README.md`, `AGENTS.md`, `.claude/CLAUDE.md`, `.gitignore`, `.gitattributes`, `scripts/validate.sh`, and the `.agents/` docs.

## Verification

- `scripts/validate.sh`: pass.
