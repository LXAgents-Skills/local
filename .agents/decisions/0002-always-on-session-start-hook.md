---
name: Point Every Session at SKILLS.md Through a SessionStart Hook
description: Why lxagents-local ships a SessionStart hook, and what its text may contain.
tags:
  - agents/decision
related:
  - "[[plugin-layout]]"
updated: 2026-12-14
---

# 0002: Point Every Session at SKILLS.md Through a SessionStart Hook

## Context

The owner wants agents to stop listing every skill each session. A skill description loads only when the model matches it, and the first step of local work (declare the org, read `SKILLS.md`) is needed before any task wording names it. The sibling plugin repositories use a SessionStart hook for the same reason.

## Decision

`hooks/hooks.json` runs `cat "${CLAUDE_PLUGIN_ROOT}/hooks/session-start.md"` at session start. The text tells a session doing local multi-org work to read `{UserPath}/.agents/SKILLS.md`, declare the org with `org-isolation`, and name the other three skills' triggers.

## Consequences

- A few lines of context in every session.
- The text stays a pointer. It must not grow into a copy of any skill.

## Evidence

- `hooks/hooks.json`, `hooks/session-start.md`
