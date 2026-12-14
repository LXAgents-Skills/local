# Add a Skill

1. Create `skills/{skill-name}/SKILL.md`. The folder name is the skill's name: lowercase
   kebab-case, at most 64 characters.
2. Give it frontmatter with `name` and a one-line `description` that says what the skill owns
   and when to use it.
3. Keep it to one subject. Where a neighbouring subject already has a skill, here or in another
   plugin, name that skill instead of repeating it.
4. Add a row for it to `SKILLS.md`.
5. Run `./scripts/validate.sh` and `claude plugin validate .`.

Renaming or removing a skill breaks anyone who calls `lxagents-local:{old-name}`, so treat it
as a breaking change.
