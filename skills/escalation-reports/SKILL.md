---
name: escalation-reports
description: The report-and-wait flow for local work that would cross an organization or repository boundary - one report file per escalation in {UserPath}/.agents/reports/, a hub index, the stop until the user decides, resolution, and cleanup on confirmation. Use this skill whenever a task in the multi-org workspace needs work in another org, in more than one repository, or outside the declared repository, before doing any of that work.
---

# Escalation Reports

Crossing an org or repository boundary is never decided autonomously. It is the one kind of
question that waits for the user, so it is written down where the user will find it.

This flow replaces asking in chat for this kind of decision only. Every other ambiguity is
resolved with the agentic `decision-maker` skill, without waiting. The run's own escalation
note still goes in the agentic workspace as the `state-manager` skill directs; the report
here is the durable record the user reads.

## Files

| File | Holds |
|---|---|
| `{UserPath}/.agents/reports/center.md` | Hub: one row per report with its file, status, created date, and resolved date |
| `{UserPath}/.agents/reports/{report-name}.md` | One escalation. `{report-name}` is descriptive kebab-case, for example `cross-org-api-contract.md` |

Report file sections:

```markdown
# {Title}

- **Status:** open | approved | rejected | resolved
- **Declared org / repo:** {org}/{repo}
- **Needs:** {the other org or repositories, and what would change there}
- **Created:** {YYYY-MM-DD}

## Why
{what in the task needs the crossing}

## Options
1. {option} — {consequence}
2. {option} — {consequence}
Recommended: {n}, because {reason}

## Decision
{the user's answer, quoted, with date; empty until then}
```

## Flow

1. Write the report file, with every fact the user needs to decide without asking back.
2. Add its row to `center.md`.
3. Stop the work that depends on the crossing. Continue any work that does not.
4. Tell the user where the report is.
5. Proceed only after the user's explicit approval, and only in the scope it names. If the
   user re-declares another org, start again with the `org-isolation` skill.
6. On resolution, set the report's status and decision, and update its row in `center.md`.

## Cleanup

When every report in `center.md` is resolved, ask the user before deleting anything. Only
after the user confirms, delete the report files. Keep `center.md`, emptied to its header.
