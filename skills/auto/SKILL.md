---
name: auto
description: The index of every skill in the lxagents-local plugin - title, id, description, trigger and untrigger - read at the start of every session so each skill is read only when its trigger is true and its untrigger is false. Use this skill at the start of every session, before choosing which skill to read, and whenever a skill in this plugin is added, renamed, redescribed or removed.
---

# Auto

This plugin covers local work across several organizations, kept in a global `{UserPath}/.agents/` workspace. It is active in every session.

Every skill in this plugin stands alone and never names another. This index is the one place
that lists them together. Read a skill from where it is installed when its trigger is true
and its untrigger is false, and never copy its content anywhere.

## Skills

### Escalation Reports

- **Id:** `lxagents-local:escalation-reports`
- **Description:** The report-and-wait flow for local work that would cross an organization or repository boundary - one report file per escalation in {UserPath}/.agents/reports/, a hub index, the stop until the user decides, resolution, and cleanup on confirmation. Use this skill whenever a task in the multi-org workspace needs work in another org, in more than one repository, or outside the declared repository, before doing any of that work.
- **Trigger:** Work in the multi-org workspace needs another org, more than one repository, or anything outside the declared repository, before any of that work starts.
- **Untrigger:** The work stays inside the declared org and repository.

### Multi-Org Workspace

- **Id:** `lxagents-local:multi-org-workspace`
- **Description:** The layout of the global agent workspace at {UserPath}/.agents/ for local work across several organizations - its three documentation levels (workspace, org, repo), which level a change is written to, how to resolve {UserPath} on each shell, and how to bootstrap the workspace and org levels. Use this skill at the start of every local session that works across organizations or repositories kept under {UserPath}/.agents/, and whenever you decide where a workspace-level or org-level agent file goes.
- **Trigger:** A local session starts in the multi-org workspace, or you decide where a workspace-level or org-level file goes.
- **Untrigger:** The work is inside one repository and touches no workspace-level or org-level file.

### Org Isolation

- **Id:** `lxagents-local:org-isolation`
- **Description:** Declaring the organization a local session works in, validating it against the org registry in {UserPath}/.agents/orgs/, and keeping the session strictly inside that org and repository, including related or child orgs. Use this skill at the start of every local session or task in the multi-org workspace, before reading or changing any org or repository, and whenever work seems to need another org or another repository.
- **Trigger:** A local session or task starts, before reading or changing any org or repository, or work seems to need another org or repository.
- **Untrigger:** The org is already declared and validated for this session and the work stays inside it.

### Task Tracking

- **Id:** `lxagents-local:task-tracking`
- **Description:** Track every local task as its own file in {UserPath}/.agents/tasks/ and {UserPath}/.agents/progress/, with a center.md hub for each - create on assignment, update at each step, close on completion, resume after an interruption, and clean up only on the user's confirmation. Use this skill whenever the user assigns a task in the multi-org workspace, a tracked task's step finishes, a session resumes after a crash or interruption, or every tracked task is done.
- **Trigger:** The user assigns a task in the multi-org workspace, a tracked step finishes, a session resumes after an interruption, or every tracked task is done.
- **Untrigger:** The work is a single untracked question or an edit the user did not assign as a task.
