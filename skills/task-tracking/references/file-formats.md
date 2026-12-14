# Task Tracking File Formats

Paths are relative to `{UserPath}/.agents/`. Replace every `{…}`; keep headings as shown.

## tasks/center.md

```markdown
# Task Hub

## Overview
- **Total:** {n} | **Active:** {n} | **Pending:** {n} | **Done:** {n} | **Blocked:** {n}
- **Last Updated:** {YYYY-MM-DD HH:MM}

## Priority Queue

| ID | Title | Scope | Priority | Status | Task | Progress | Created |
|----|-------|-------|----------|--------|------|----------|---------|
| TASK-001 | {title} | repo:{Org}/{Repo} | high | in_progress | [task](TASK-001-{slug}.md) | [progress](../progress/TASK-001-{slug}.md) | {YYYY-MM-DD} |

## Next Up
- {TASK-NNN, and what it waits for}
```

## tasks/TASK-NNN-{slug}.md

```markdown
# TASK-NNN: {Title}

## Metadata
- **ID:** TASK-NNN
- **Scope:** workspace | org:{Org} | repo:{Org}/{Repo}
- **Priority:** high | medium | low
- **Status:** pending | in_progress | blocked | done
- **Created:** {YYYY-MM-DD HH:MM}
- **Progress File:** ../progress/TASK-NNN-{slug}.md

## Description
{what and why}

## Acceptance Criteria
- [ ] {checkable result}

## Dependencies
- {TASK-NNN or none}

## Repositories Touched
- {Org}/{Repo}
```

## progress/center.md

```markdown
# Progress Hub

## Current Session
- **Started:** {YYYY-MM-DD HH:MM}
- **Active Task:** TASK-NNN ({title})
- **Completed This Session:** {IDs or none}
- **Blocked:** {IDs or none}

## Tasks

| ID | Title | Status | Current Step | Last Updated |
|----|-------|--------|--------------|--------------|
| TASK-001 | {title} | in_progress | Step 3/5: {step} | {YYYY-MM-DD HH:MM} |

## Resume
Read this file, then the active task's progress file, then continue from its Next Actions.
```

## progress/TASK-NNN-{slug}.md

```markdown
# Progress: TASK-NNN — {Title}

## Status
- **Current:** pending | in_progress | blocked | done
- **Started:** {YYYY-MM-DD HH:MM}
- **Last Updated:** {YYYY-MM-DD HH:MM}
- **Task File:** ../tasks/TASK-NNN-{slug}.md
- **Run Handover:** {org}/{repo} in the agentic workspace, or none

## Steps
### Step 1: {step} ✓
- **Completed:** {YYYY-MM-DD HH:MM}
- **Notes:** {evidence: commit, PR, command and result}

### Step 2: {step} (current)
- **Started:** {YYYY-MM-DD HH:MM}

## Blockers
- {blocker or none}

## Next Actions
1. {executable next action}

## Session History
- {YYYY-MM-DD}: {steps done}
```
