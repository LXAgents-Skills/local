---
name: task-tracking
description: Track every local task as its own file in {UserPath}/.agents/tasks/ and {UserPath}/.agents/progress/, with a center.md hub for each - create on assignment, update at each step, close on completion, resume after an interruption, and clean up only on the user's confirmation. Use this skill whenever the user assigns a task in the multi-org workspace, a tracked task's step finishes, a session resumes after a crash or interruption, or every tracked task is done.
---

# Task Tracking

Each task gets two files, one per concern, so a task's state survives a crash and can be
read without the conversation that produced it.

| File | Concern |
|---|---|
| `tasks/center.md` | Hub: counts, priority queue, one row per task linking both files |
| `tasks/TASK-NNN-{slug}.md` | One task's definition: scope, priority, description, acceptance criteria, dependencies |
| `progress/center.md` | Hub: current session, active task, one row per task with its current step |
| `progress/TASK-NNN-{slug}.md` | One task's progress: status, steps done with timestamps, blockers, next actions |

All four live under `{UserPath}/.agents/`. Exact formats: [references/file-formats.md](references/file-formats.md).

## What this does not replace

- **The run's handover.** While an autonomous run is in flight, the `state-manager` skill's
  handover is the exact resume point: branch, HEAD, retry counters. The progress file keeps
  the task-level view (which steps are done, what is next) and names the repository whose
  handover to read. Never copy the handover into it.
- **A repository's plan and record.** Work inside a repository is still planned with the
  `plan-creator` skill and recorded in that repository's `.agents/` as `agents-memory`
  directs. The task file says which repositories the task touched, nothing more.

## Naming

- ID `TASK-NNN`: zero-padded, sequential, never reused.
- Slug: kebab-case, at most 50 characters. The task file and its progress file share it.
- Scope: `workspace`, `org:{Org}`, or `repo:{Org}/{Repo}`.
- Every task file links its progress file and every progress file links its task file. Both
  hubs link both.

## Lifecycle

1. **Assigned.** Create the task file and the progress file (status `pending`). Add a row to
   both hubs.
2. **Each step.** In the progress file, set status `in_progress`, log the finished step with
   a timestamp, note blockers, and rewrite Next Actions. Tick the acceptance criteria the
   step met in the task file. Update both hubs.
3. **Done.** Set `done` with a completion timestamp in both files. Update both hubs.
4. **Resume after an interruption.** Read `progress/center.md`, then the active task's
   progress file. If a run was in flight, read its handover with `state-manager` and trust
   the repository over both. Continue from Next Actions; do not restart.

## Cleanup (only on confirmation)

When every task in both hubs is `done`:

1. Ask the user: "All tasks are done. Delete the `progress/TASK-*.md` files? Task files and
   hubs are kept."
2. Only after the user confirms, delete the `progress/TASK-*.md` files.
3. Never delete `tasks/TASK-*.md` files. They are the permanent task history.
4. Never delete either `center.md`. Reset `progress/center.md` to its header with zero
   counts, and keep the rows in `tasks/center.md`, with their progress links removed.
