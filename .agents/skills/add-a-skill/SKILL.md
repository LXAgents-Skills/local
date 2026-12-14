---
name: add-a-skill
description: Add, rename, change, or remove a skill under skills/ and keep SKILLS.md and the docs in step. Use it for any change to skills/.
metadata:
  tags: agents/skill area/plugin
  updated: "2026-12-14"
---

# Add a Skill

Adds or changes one skill in `skills/` so it validates, triggers, and stays indexed.

## When to Use

- Adding a skill folder, or renaming, changing, or removing one under `skills/`.

## Steps

1. Pick the name: lowercase kebab-case, at most 64 characters, unique in `skills/`. Create `skills/{skill-name}/SKILL.md`.
2. Write the frontmatter, exactly `name` and `description`, each on one line. The description says what the skill owns and when to use it; no angle brackets.
3. Write the body: one subject, complete on its own. Name a neighbouring subject's owner (a skill of this plugin or of another plugin) instead of restating it ([[skill-set]]). Put long formats in `skills/{skill-name}/references/`.
4. Add or update the skill's row in `SKILLS.md`, sorted by name, and the Skills count in its Plugins table.
5. Update [[skill-set]], `README.md`, `wiki/information/architecture.md`, and `hooks/session-start.md` if the skill should be named at session start.
6. Add a history entry ([Maintain Agent Docs](../maintain-agent-docs/SKILL.md)).

## Changing, Renaming, Removing

| Change | Also change in the same commit |
|--------|--------------------------------|
| Edit the body | Nothing else, unless a fact in [[skill-set]] changed |
| Edit the description | The skill's `SKILLS.md` row |
| Rename or remove the folder | `SKILLS.md`, [[skill-set]], `AGENTS.md`, `README.md`, `wiki/`, `hooks/session-start.md`, and the next changelog. A rename breaks every caller of `lxagents-local:{old-name}`, so it needs the owner's approval. |

## Verification

- [Validate the Plugin](../validate-plugin/SKILL.md) passes.
