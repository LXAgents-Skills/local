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
  - hooks/
---

# Plugin Layout

- `.claude-plugin/plugin.json` names the plugin `lxagents-local`. It has no `version` field yet; adding one needs the owner's approval ([[0001-split-into-five-skills]] records why the plugin starts unversioned). See [Cut a Release](../skills/cut-a-release/SKILL.md).
- `.claude-plugin/marketplace.json` is a one-plugin marketplace with `source` `./`.
- `skills/{skill-name}/SKILL.md`: the folder name equals the frontmatter `name`, lowercase kebab-case, at most 64 characters. `description` is one line, at most 1024 characters, and carries the skill's trigger.
- A skill may keep long material in `skills/{skill-name}/references/`, linked from its `SKILL.md`. Only `task-tracking` does.
- `SKILLS.md` at the root lists every skill in `skills/` with its path and trigger, in the shape the `skills-index` skill defines.
- `SKILL.md` frontmatter has exactly `name` and `description`, with no angle brackets. Inside a skill body, name another skill of this plugin by its skill name in inline code; clients namespace it as `lxagents-local:{skill-name}`.
- `hooks/hooks.json` registers a SessionStart command that prints `hooks/session-start.md` ([[0002-always-on-session-start-hook]]). Keep that text a short pointer to the skills and in step with their names.
- `scripts/validate.sh` checks the manifests parse, every `SKILL.md` frontmatter, that `SKILLS.md` has a row for every skill and names only existing paths, agent-doc frontmatter, and unique `.agents/` file names. Run it before every commit ([Validate the Plugin](../skills/validate-plugin/SKILL.md)).
- `wiki/` holds the human pages: `information/overview.md`, `information/architecture.md`, `guides/install-by-git-clone.md`, `guides/add-a-skill.md`. Release notes go in `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` from the first release.
- Install routes documented for people: `/plugin install lxagents-local --marketplace LXAgents-Skills/local`, or clone and run `claude --plugin-dir <clone>`.
