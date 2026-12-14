---
name: Skill Index
description: Which skill of the lxagents-local plugin to read, and when. Built and maintained as the skills-index skill describes.
updated: 2026-12-14
---

# Skill Index

> Read a skill from its path when its trigger fires. Do not copy skill content anywhere.
> This index lists only this repository's own skills. Other plugins' skills belong in the
> workspace index, `{UserPath}/.agents/SKILLS.md`.

## Standing Rules

- None recorded for this repository.

## Plugins

| Plugin | Path | Version or commit | Skills |
|--------|------|-------------------|--------|
| lxagents-local | `./` | unversioned | 5 |

## lxagents-local

| Skill | Path | Read when | Do not read when |
|-------|------|-----------|------------------|
| escalation-reports | `skills/escalation-reports/SKILL.md` | Work needs another org, several repositories, or anything outside the declared repository | The work stays inside the declared org and repository |
| multi-org-workspace | `skills/multi-org-workspace/SKILL.md` | A local session starts in the multi-org workspace, or you place a workspace-level or org-level file | Work inside one repository only; that is the agents-memory skill's |
| org-isolation | `skills/org-isolation/SKILL.md` | A local session or task starts, before touching any org or repository | — |
| skills-index | `skills/skills-index/SKILL.md` | SKILLS.md is missing or stale, a plugin or skill changed, or the owner gives a standing rule about a skill | — |
| task-tracking | `skills/task-tracking/SKILL.md` | A task is assigned, a tracked step finishes, a session resumes after an interruption, or every task is done | Resuming a run's exact branch and retry state; that is the state-manager handover |
