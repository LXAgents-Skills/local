---
name: Split the Local Workspace Instructions into Five Deferring Skills
description: Why the owner's multi-org AGENTS.md became five single-subject skills, and how its contradictions were resolved.
tags:
  - agents/decision
updated: 2026-12-14
---

# 0001: Split the Local Workspace Instructions into Five Deferring Skills

## Context

The owner's multi-org `AGENTS.md` mixed the workspace layout, org isolation, escalation, task tracking, and a skill index. Its repository-level rules, run-state rules, and "read skill X before Y" rules repeated skills that other plugins already own. The owner asked for SRP, several skills if needed, and a `SKILLS.md`.

## Decision

- Five skills, one subject each: `multi-org-workspace`, `org-isolation`, `escalation-reports`, `task-tracking`, `skills-index`. Each names the external skill that owns a neighbouring subject instead of restating it.
- Task cleanup keeps every `tasks/TASK-*.md` and deletes only `progress/TASK-*.md`, after the owner confirms. The source said both "delete the current task file" and "never delete task files"; the permanent-history rule won.
- Each `AGENTS.md` sits beside its `.agents/`. The workspace `AGENTS.md` and `SKILLS.md` sit in `{UserPath}/.agents/`.
- Repositories are never cloned inside `{UserPath}/.agents/`, so it stays outside every git work tree.
- A repository's `SKILLS.md` lists only its own skills; the workspace index lists every installed plugin.
- The plugin starts without a `version`, because a version needs the owner's approval.

## Consequences

- Changing a rule owned by another plugin is done in that plugin, not here.
- Adding a version is a separate release task.
