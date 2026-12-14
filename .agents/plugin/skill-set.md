---
name: Skill Set
description: The five skills of lxagents-local, the subject each owns, and the external skills each defers to instead of repeating.
tags:
  - agents/domain
  - area/plugin
updated: 2026-12-14
source-paths:
  - skills/
related:
  - "[[plugin-layout]]"
---

# Skill Set

| Skill | Owns | Defers to |
|-------|------|-----------|
| `multi-org-workspace` | `{UserPath}/.agents/` layout, the workspace, org, and repo levels, `{UserPath}` per shell, workspace and org bootstrap | `agents-memory` (repo level, file shapes), agentic `workspace` (run state) |
| `org-isolation` | Declaring the org, `orgs/` registry, org and repo isolation, identity from the remote | `agents-memory` (repo isolation), `escalation-reports` (leaving the org) |
| `escalation-reports` | `reports/` hub and files, report-and-wait flow, cleanup | agentic `decision-maker` (every other question), `state-manager` (run escalation note) |
| `task-tracking` | `tasks/` and `progress/` hubs and files, lifecycle, resume, cleanup | `state-manager` (run handover), `plan-creator` and `agents-memory` (repository plan and record) |
| `skills-index` | `SKILLS.md`: shape, build, staleness checks | `agents-memory` (no external skill content in a repository) |

## Invariants

- A skill names an external skill by name and plugin; it never restates its rules.
- Rules for planning, branches, commits, pull requests, and versions come from the shared-instruction skills, routed through `SKILLS.md`, not from these skills.
- Repositories are never cloned inside `{UserPath}/.agents/`; it stays outside every git work tree.
