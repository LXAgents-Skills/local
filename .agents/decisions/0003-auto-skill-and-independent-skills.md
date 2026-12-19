---
name: One auto Index and Independent Skills
description: Why only the auto skill lists skills, and why every other skill stands alone.
tags:
  - agents/decision
related:
  - "[[plugin-layout]]"
updated: 2026-12-19
---

# 0003: One auto Index and Independent Skills

## Context

Skills named each other to say who owns a subject, so a skill could not be read or reused without the others, and the session hook and `SKILLS.md` repeated their triggers.

## Decision

`skills/auto/SKILL.md` is the one place that lists skills: title, id, description, trigger, untrigger. The SessionStart hook prints it. Every other skill stands alone and names no skill. `scripts/validate.sh` enforces both. Supersedes [[0002-always-on-session-start-hook]]; `skills-index` and `SKILLS.md` are removed.

## Consequences

- A new or renamed skill needs its `auto` entry in the same commit.
- A fact a skill used to leave to another skill is stated in the skill.

## Evidence

- `skills/auto/SKILL.md`, `hooks/hooks.json`, `scripts/validate.sh`
