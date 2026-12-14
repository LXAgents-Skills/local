---
name: org-isolation
description: Declaring the organization a local session works in, validating it against the org registry in {UserPath}/.agents/orgs/, and keeping the session strictly inside that org and repository, including related or child orgs. Use this skill at the start of every local session or task in the multi-org workspace, before reading or changing any org or repository, and whenever work seems to need another org or another repository.
---

# Org Isolation

## Declare the org first

1. The user declares the organization at the start of every task or session. If no org is
   declared, ask for one before reading or changing any org or repository. This is the one
   question the run waits for, because every later path depends on it.
2. Read `{UserPath}/.agents/orgs/center.md` and confirm the declared org is listed.
3. Read `{UserPath}/.agents/orgs/{org-name}.md` for its `Path` and repository table.
4. Read the org's `AGENTS.md` and `.agents/state/`, then the target repository's agent docs
   as the `agents-memory` skill directs.

If the org is not in the registry, do not guess it from a folder name. Add it only when the
user confirms its name, path, and repositories.

## The registry

`{UserPath}/.agents/orgs/` holds one file per organization plus a hub.

| File | Holds |
|---|---|
| `center.md` | Hub: one row per org with its name, status, and a link to its file |
| `{org-name}.md` | One org: Name, Description, Path, Status, and a repositories table |

Org file repositories table:

```markdown
| Repository | Remote | Host | Local path | Status |
|------------|--------|------|------------|--------|
| repo-one | git@github.com:OrgA/repo-one.git | GitHub | {Path}/repo-one | active |
```

- `Path` is the folder on disk where the org's repositories are cloned. It can be anywhere
  except inside `{UserPath}/.agents/`.
- The repositories table is the only list of an org's repositories. There is no separate
  `REPOS.md`.
- Update the org file and `center.md` in the same step when an org or repository is added,
  renamed, or retired.

## Repository identity

- A repository is identified by `git remote get-url origin`, read as `{org}/{repo}`. Its
  folder name and location prove nothing.
- An org can mix GitHub and GitLab repositories. Take the host from the remote, never from a
  path or a default.

## Isolation (strict)

- Once the org is declared, work only in that org's folder under `{UserPath}/.agents/` and
  in that org's repositories.
- Related orgs are separate orgs. `OrgA`, `OrgA-Agents`, and `OrgA-Playground` never share
  files, links, or a session.
- Once the repository is identified, stay in it. Repository-level isolation rules are the
  `agents-memory` skill's; follow them.
- Another org may be named only at the contract level: an API endpoint, a package name, an
  environment variable name. Never link into its `.agents/`.
- A decision that affects several orgs is recorded in each affected org, from that org's
  point of view.

## When the work needs to leave

Leaving the declared org, or the identified repository, needs the user's explicit
re-declaration. Do not decide it yourself, even in an autonomous run: write a report with
the `escalation-reports` skill and stop that part of the work until the user answers.
