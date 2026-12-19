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
- `skills/auto/SKILL.md` lists every skill: title, id, description (copied from the skill), trigger, untrigger. `scripts/validate.sh` checks it.
- `SKILL.md` frontmatter has exactly `name` and `description`, with no angle brackets. A skill body never names another skill; clients namespace each as `lxagents-local:{skill-name}`.
- `hooks/hooks.json` registers a SessionStart command that prints `skills/auto/SKILL.md` ([[0003-auto-skill-and-independent-skills]]), so every session reads the index.
- `scripts/validate.sh` checks the manifests parse, every `SKILL.md` frontmatter, that `skills/auto` lists every skill with its own id and description, that no other skill names a skill, agent-doc frontmatter, and unique `.agents/` file names. Run it before every commit ([Validate the Plugin](../skills/validate-plugin/SKILL.md)).
- `wiki/` holds the human pages: `information/overview.md`, `information/architecture.md`, `guides/install-by-git-clone.md`, `guides/add-a-skill.md`. Release notes go in `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` from the first release.
- Install routes documented for people: `/plugin install lxagents-local --marketplace LXAgents-Skills/local`, or clone and run `claude --plugin-dir <clone>`.
