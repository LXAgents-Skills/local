# LXAgents-Skills/local

A Claude Code plugin of Agent Skills for **local work across several organizations**, kept
in one global workspace folder, `{UserPath}/.agents/`. Every folder in `skills/` is one
skill; the repository is also its own one-plugin marketplace.

- **Plugin:** `lxagents-local`
- **Skills:** namespaced as `lxagents-local:{skill-name}`; see [skills/auto/SKILL.md](skills/auto/SKILL.md)

| Skill | Covers |
|-------|--------|
| `multi-org-workspace` | The `{UserPath}/.agents/` layout and its workspace, org, and repo levels |
| `org-isolation` | Declaring the org, the org registry, and staying inside one org and repository |
| `escalation-reports` | Reporting and waiting before work crosses an org or repository boundary |
| `task-tracking` | One task file and one progress file per task, with hubs |
| `auto` | Index of every skill with trigger and untrigger, printed at session start |

Each skill stands alone and names no other skill.

## Install

In Claude Code:

```text
/plugin install lxagents-local --marketplace LXAgents-Skills/local
```

Or from a clone: `claude --plugin-dir <clone>`. See
[Install](wiki/guides/install-by-git-clone.md).

## Documentation

- [Overview](wiki/information/overview.md)
- [Architecture](wiki/information/architecture.md)
- [Add a skill](wiki/guides/add-a-skill.md)

## Validate

```bash
scripts/validate.sh
```

## License

MIT
