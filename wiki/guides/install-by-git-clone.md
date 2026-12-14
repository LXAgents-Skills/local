# Install

`lxagents-local` is a Claude Code plugin, and this repository is also its marketplace. There is
nothing to build or run.

## From the marketplace

```text
/plugin install lxagents-local --marketplace LXAgents-Skills/local
```

## From a clone

```bash
git clone https://github.com/LXAgents-Skills/local
claude --plugin-dir ./local
```

PowerShell is the same two commands. To update, `git pull` in the clone and start a new
session. Claude Code loads plugins when a session starts, so a plugin added mid-session is
absent until the next one.

## Companion plugins

The skills defer to `lxagents-memory`, `lxagents-agentic`, and `lxagents-shared-instruction`.
Install them the same way.

## Other Agent Skills clients

Each folder in `skills/` is a standard Agent Skill (`SKILL.md` with `name` and `description`).
A client that reads Agent Skills can load those folders directly.

## First run

The first session in a new workspace creates `{UserPath}/.agents/` and its hubs, as the
`multi-org-workspace` skill describes, and builds `{UserPath}/.agents/SKILLS.md` with the
`skills-index` skill.
