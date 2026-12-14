---
name: Validate the Plugin
description: Checks the plugin manifests, the skill frontmatter, SKILLS.md paths, and the agent docs. Use it before every commit that touches skills/, SKILLS.md, .claude-plugin/, hooks/, AGENTS.md, or .agents/.
tags:
  - agents/skill
  - area/plugin
related:
  - "[[plugin-layout]]"
updated: 2026-12-14
---

# Validate the Plugin

## Prerequisites

- `bash`, plus `python3` or `node` for the JSON check.
- The `claude` CLI for step 2.

## Steps

1. From the repository root:
   ```bash
   ./scripts/validate.sh
   ```
2. Then:
   ```bash
   claude plugin validate .
   ```

## Verification

- Step 1 prints `OK: {n} skill(s) valid` and exits 0. It also fails when a `SKILLS.md` path does not exist or a skill has no `SKILLS.md` row.
- Step 2 prints `Validation passed` or `Validation passed with warnings`. Accepted warnings are listed in [[known-issues]].
