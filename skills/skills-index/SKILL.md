---
name: skills-index
description: Create and maintain SKILLS.md, the index of available skills with their plugin, path, trigger, and when not to use each, so agents read one file instead of listing every skill each session; also how to detect and refresh a stale index. Use this skill whenever SKILLS.md is missing, a plugin is installed, updated, or removed, a skill is added, renamed, or removed, an index entry points to a file that does not exist, or the owner gives a standing rule about when to read a skill.
---

# Skills Index

`SKILLS.md` answers one question: **which skill do I read now?** It is an index. It holds
pointers and one-line triggers, never a skill's instructions.

## Where it lives

| Index | Lists |
|---|---|
| `{UserPath}/.agents/SKILLS.md` | Every skill of every plugin in `{UserPath}/.agents/plugins/`, plus the owner's standing rules |
| `{Repo-Root}/SKILLS.md`, in a skill repository | Only that repository's own `skills/`, which are its product |

Never list another plugin's skills in a repository's `SKILLS.md`. A repository may not carry
external skill content (the `agents-memory` skill's rule), and an index of it drifts.

## Shape

```markdown
---
name: Skill Index
description: Which skill to read, and when, for {scope}
updated: {YYYY-MM-DD}
---

# Skill Index

> Read a skill from its path when its trigger fires. Do not copy skill content anywhere.

## Standing Rules
- {the owner's own rule, in the owner's words, with the date it was given}

## Plugins

| Plugin | Path | Version or commit | Skills |
|--------|------|-------------------|--------|
| {plugin.json name} | {path to the plugin root} | {version, or short HEAD sha} | {count} |

## {plugin name}

| Skill | Path | Read when | Do not read when |
|-------|------|-----------|------------------|
| {name} | {path to SKILL.md} | {trigger, one line} | {exclusion, one line, or —} |
```

- One section per plugin, one row per skill, sorted by name. A skill appears once.
- **Read when** is the trigger from the skill's `description`, shortened to one line. It
  says when, not what the skill instructs.
- **Do not read when** comes only from the skill's own description or from a rule the owner
  gave. Write `—` rather than invent one.
- **Standing Rules** hold only rules the owner stated, such as "always read
  commit-conventions before working". A rule a skill already states is not repeated here.

## Build it

1. Find every installed `SKILL.md`. Build the index from files that exist, never from memory
   or from another index:

   ```bash
   ROOT="$HOME/.agents/plugins"   # resolve {UserPath} as the multi-org-workspace skill says
   for f in "$ROOT"/*/skills/*/SKILL.md; do
     plugin_root=${f%/skills/*}
     awk -v p="${plugin_root##*/}" -v f="$f" '
       NR==1 { next } /^---$/ { exit }
       /^name:/ { sub(/^name: */, ""); n = $0 }
       /^description:/ { sub(/^description: */, ""); d = $0 }
       END { print p " | " n " | " f " | " d }' "$f"
   done
   ```

2. Take each plugin's name and version from its `.claude-plugin/plugin.json`. If it has no
   version, record `git -C {plugin root} rev-parse --short HEAD`.
3. Write one row per output line, shortening the description into **Read when** and
   **Do not read when**.
4. Check every **Path** in the index exists. Remove or fix any that does not.

## Keep it current

The index is stale, and must be rebuilt before it is trusted, when any of these is true:

- a plugin's version or commit differs from the **Version or commit** column;
- the number of `SKILL.md` files under a plugin differs from its **Skills** count;
- a **Path** in the index does not exist;
- the owner gave a new standing rule, which goes in **Standing Rules** the same day.

Check the first two at the start of a session; they cost one command each. After a rebuild,
set `updated` to today. In a skill repository, update `SKILLS.md` in the same commit that
adds, renames, or removes a skill or changes its description.
