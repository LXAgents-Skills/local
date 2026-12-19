---
name: Skill Set
description: The four skills of lxagents-local and its auto index, and the subject each owns.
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

| Skill | Owns |
|-------|------|
| `auto` | The index of every skill: title, id, description, trigger, untrigger; printed at session start |
| `multi-org-workspace` | `{UserPath}/.agents/` layout, the workspace, org, and repo levels, `{UserPath}` per shell, workspace and org bootstrap |
| `org-isolation` | Declaring the org, `orgs/` registry, org and repo isolation, identity from the remote |
| `escalation-reports` | `reports/` hub and files, report-and-wait flow, cleanup |
| `task-tracking` | `tasks/` and `progress/` hubs and files, lifecycle, resume, cleanup |

## Invariants

- A skill never names another skill, in this plugin or another. Only `skills/auto/SKILL.md` lists skills together, and `scripts/validate.sh` fails when another skill names one.
- Repositories are never cloned inside `{UserPath}/.agents/`; it stays outside every git work tree.
