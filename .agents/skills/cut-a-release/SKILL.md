---
name: cut-a-release
description: Set the plugin version and write the release changelog. Use it only when the owner has approved a release.
metadata:
  tags: agents/skill area/release
  updated: "2026-12-14"
---

# Cut a Release

## When to Use

- The owner approved a release and its version. Never write a version otherwise: `version` in `.claude-plugin/plugin.json`, a `release/{x.y.z}` branch, and a new `wiki/logs/` folder are all version claims.

## Steps

1. Use the approved version; propose a patch bump unless the owner asks for more. The first release has no previous version, so it needs an explicit number from the owner.
2. Set `version` in `.claude-plugin/plugin.json`. It is the only place the version is written.
3. Write `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md`: `# {x.y.z}`, a bold release line with the date, `## Added`, `## Changed`, `## Removed`, and what a reader has to do.
4. Set the version in the `SKILLS.md` Plugins table.
5. Update [[project-status]], remove the release item from [[open-work]], and add a history entry ([Maintain Agent Docs](../maintain-agent-docs/SKILL.md)).
6. Work on branch `release/{x.y.z}`. No git tag.

## Verification

- [Validate the Plugin](../validate-plugin/SKILL.md) passes.
