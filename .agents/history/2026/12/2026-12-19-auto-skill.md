---
name: Add the auto Skill and Make Skills Independent
description: Change record for the auto index skill printed at session start, skills that no longer name other skills, and the removal of skills-index and SKILLS.md.
tags:
  - agents/history
updated: 2026-12-19
---

# Add the auto Skill and Make Skills Independent

## Summary

The owner asked for an `auto` skill in every skill repository that lists every skill with title, id, description, trigger, and untrigger; for the session hook to print it; for every skill to stand alone; and for the `skills-index` skill to go.

## Plan

| # | Title | Branch | PR |
|---|-------|--------|----|
| 1 | Add `auto`, print it at session start, make skills independent, remove `skills-index` | `feat/auto-skill` | |

## Changes

- Added `skills/auto/SKILL.md` ([[0003-auto-skill-and-independent-skills]]); `hooks/hooks.json` now prints it, and `hooks/session-start.md` is gone.
- Removed the `skills-index` skill and the root `SKILLS.md`, which `auto` replaces.
- `multi-org-workspace`, `org-isolation`, `escalation-reports`, `task-tracking` no longer name another skill; each states the fact it needs.
- `scripts/validate.sh` checks that `auto` lists every skill with its own id and description, and that no other skill names a skill.
- Updated `AGENTS.md`, [[plugin-layout]], [[skill-set]], [[project-status]], `README.md`, and `wiki/`. No version change.
