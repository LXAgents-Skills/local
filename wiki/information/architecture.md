# Architecture

This repository is a Claude Code plugin made of markdown. Nothing is compiled, served or run.

## Layout

| Path | What it is |
|---|---|
| `.claude-plugin/plugin.json` | The plugin: name `lxagents-local`, description, author, licence. No version until the first release. |
| `.claude-plugin/marketplace.json` | A marketplace with one plugin, this repository (`source: "./"`) |
| `skills/{skill}/SKILL.md` | One skill each; `task-tracking` keeps its file formats in `references/` |
| `SKILLS.md` | Index of this plugin's skills: path, when to read, when not to |
| `hooks/` | A SessionStart hook that prints `hooks/session-start.md` |
| `scripts/validate.sh` | Checks the manifests, every skill's frontmatter, `SKILLS.md`, and the agent docs |
| `AGENTS.md`, `.agents/` | Docs for AI agents working on this repository |
| `wiki/` | These pages |

## The workspace the skills describe

```text
{UserPath}/.agents/        not a git repository; never holds a clone
  AGENTS.md  SKILLS.md
  state/  history/  decisions/
  orgs/  reports/  tasks/  progress/  plugins/
  {Org-Name}/AGENTS.md  {Org-Name}/.agents/
```

Repositories are cloned wherever their org file says. Each keeps its own `AGENTS.md` and
`.agents/`, maintained by the `agents-memory` skill.

## How a skill is chosen

Each skill's `description` names its own trigger, so a client loads it when the conversation
matches. Two things make that cheaper and more reliable:

- `SKILLS.md` lists every available skill with its trigger, so an agent reads one file instead
  of listing every installed skill. The `skills-index` skill says how to build and refresh it.
- The SessionStart hook reminds every session to read `SKILLS.md` and to declare the org first.

## One subject per skill

Each skill owns one subject and names the skill that owns each neighbouring subject instead of
restating it. A rule another plugin owns is changed in that plugin.

## The version

`version` in `.claude-plugin/plugin.json` is the only place it is written. Release notes go in
`wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md`.
