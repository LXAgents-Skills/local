---
name: Plugin Layout
description: The manifests, skill folders, naming rules, and validation of the lxagents-local plugin.
tags:
  - agents/domain
  - area/plugin
updated: 2026-12-14
source-paths:
  - .claude-plugin/
  - skills/
  - scripts/validate.sh
---

# Plugin Layout

- `.claude-plugin/plugin.json` names the plugin `lxagents-local`. It has no `version` field yet; adding one needs the owner's approval ([[0001-split-into-five-skills]] records why the plugin starts unversioned).
- `.claude-plugin/marketplace.json` is a one-plugin marketplace with `source` `./`.
- `skills/{skill-name}/SKILL.md`: the folder name equals the frontmatter `name`, lowercase kebab-case, at most 64 characters. `description` is one line, at most 1024 characters, and carries the skill's trigger.
- A skill may keep long material in `skills/{skill-name}/references/`, linked from its `SKILL.md`. Only `task-tracking` does.
- `SKILLS.md` at the root lists every skill in `skills/` with its path and trigger, in the shape the `skills-index` skill defines.
- `scripts/validate.sh` checks the manifests parse, every `SKILL.md` frontmatter, agent-doc frontmatter, and unique `.agents/` file names. Run it before every commit.
