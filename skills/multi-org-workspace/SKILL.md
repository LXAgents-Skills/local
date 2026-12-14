---
name: multi-org-workspace
description: The layout of the global agent workspace at {UserPath}/.agents/ for local work across several organizations - its three documentation levels (workspace, org, repo), which level a change is written to, how to resolve {UserPath} on each shell, and how to bootstrap the workspace and org levels. Use this skill at the start of every local session that works across organizations or repositories kept under {UserPath}/.agents/, and whenever you decide where a workspace-level or org-level agent file goes.
---

# Multi-Org Workspace

One folder, `{UserPath}/.agents/`, is the single source of truth for state that is larger
than one repository: cross-org state, the organization registry, task tracking, and
escalation reports. It is a plain folder, **not a git repository**, and it never contains a
repository clone.

## Who owns what

This skill owns the workspace and org levels only. Everything else has an owner already;
use that skill and do not restate it here or in any file you write.

| Subject | Owner |
|---|---|
| A repository's `AGENTS.md` and `.agents/` (layout, frontmatter, state, history, decisions, bootstrap) | `agents-memory` skill (plugin `lxagents-memory`) |
| In-flight run state: decision log, handover, escalation notes | `workspace` and `state-manager` skills (plugin `lxagents-agentic`) |
| Declaring the org, the org registry, isolation | `org-isolation` skill (this plugin) |
| Tasks and progress | `task-tracking` skill (this plugin) |
| Cross-org or cross-repo escalation | `escalation-reports` skill (this plugin) |
| Which skill to read, and when | `SKILLS.md`, built by the `skills-index` skill (this plugin) |

## Layout

```text
{UserPath}/.agents/                 global workspace, not a git repository
  AGENTS.md                         workspace entry point
  SKILLS.md                         skill index (skills-index skill)
  plugins/                          plugin sources, one copy for every org and repo
  state/                            project-status.md, open-work.md, known-issues.md
  history/                          history-index.md, {YYYY}/{MM}/
  decisions/                        decisions-index.md, {NNNN}-{slug}.md
  tasks/  progress/                 task-tracking skill
  orgs/                             org-isolation skill
  reports/                          escalation-reports skill
  {Org-Name}/                       one folder per organization
    AGENTS.md                       org entry point
    .agents/                        state/, history/, decisions/, skills/ (optional)
```

- Each `AGENTS.md` sits beside the `.agents/` folder it indexes, as at repository level.
  The workspace `AGENTS.md` sits in `{UserPath}/.agents/` itself, beside `state/`.
- Repositories are cloned wherever the org file's `Path` says, never inside
  `{UserPath}/.agents/`. A repository's identity is its remote, not its location.
- Never put a `.git` in `{UserPath}/.agents/` or any folder under it. Keeping it outside
  every work tree is what lets the agentic `workspace` skill accept it as a candidate.

## Three levels, one writer each

| Change affects | Write to | Example |
|---|---|---|
| More than one org | `{UserPath}/.agents/` | Cross-org decision, workspace task |
| More than one repository in one org | `{UserPath}/.agents/{Org-Name}/.agents/` | Org-wide release, org policy |
| One repository | `{Repo-Root}/.agents/`, as `agents-memory` directs | Code change, repo decision |

- Write each fact at the one level that owns it. Never copy it to another level; a higher
  level names the lower one in plain text.
- The workspace and org levels use the same file shapes as repository level (state files,
  history entries, decision records, frontmatter). Take those shapes from `agents-memory`.
- Before a task is reported done, update the state and history of every level it affected.

## Resolve {UserPath}

`~` does not expand the same way on every shell. In scripts and configuration, write the
explicit path.

| Shell | `{UserPath}/.agents/` |
|---|---|
| Git Bash on Windows, PowerShell 7+, macOS, Linux | `~/.agents/` |
| PowerShell 5.1 | `$env:USERPROFILE/.agents` (it does not expand `~`) |
| cmd.exe | `%USERPROFILE%\.agents` (it does not expand `~`) |
| WSL, for the Windows folder | `/mnt/c/Users/{USER}/.agents/` (WSL `~` is the Linux home, a different folder) |

On Windows, prefer Git Bash so `~` matches macOS and Linux.

## Bootstrap the workspace or an org

Before writing at the workspace or org level, check that its folder has:

- `AGENTS.md`;
- `state/project-status.md`, `state/open-work.md`, `state/known-issues.md`;
- `history/history-index.md`;
- `decisions/decisions-index.md`;
- at workspace level also `orgs/center.md`, `reports/center.md`, `tasks/center.md`,
  `progress/center.md`, and `SKILLS.md`.

Create what is missing, in the shapes the owning skill gives. Leave compliant files alone.

## Never

- Write about one org in another org's folder, or link between two orgs' `.agents/`.
- Create one `AGENTS.md` or `.agents/` shared by several orgs.
- Put repo-level content in an org folder, or org-level content in a repository.
- Write run state (decision log, handover) into a repository; the agentic `workspace` skill
  says where it goes.
- Copy the content of an MCP server, plugin, or skill into any repository. Read it where it
  is installed.
