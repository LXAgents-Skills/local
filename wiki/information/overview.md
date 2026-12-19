# Overview

`LXAgents-Skills/local` is the Claude Code plugin `lxagents-local`. It ships five Agent Skills
for **local work across several organizations**, kept in one global folder,
`{UserPath}/.agents/`:

| Skill | Covers |
|-------|--------|
| `multi-org-workspace` | The workspace layout and its three levels: workspace, org, and repository |
| `org-isolation` | Declaring the org, the org registry, and staying inside one org and repository |
| `escalation-reports` | Writing a report and waiting before work crosses an org or repository boundary |
| `task-tracking` | One task file and one progress file per task, each set with a hub |
| `auto` | The index of every skill: title, id, description, trigger, untrigger; read at session start |

Each skill stands alone: none names another skill, here or in another plugin. See [Architecture](architecture.md).

Install: `/plugin install lxagents-local --marketplace LXAgents-Skills/local`, or clone and run
`claude --plugin-dir <clone>`. See [Install](../guides/install-by-git-clone.md).
