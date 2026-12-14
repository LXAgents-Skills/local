The lxagents-local plugin is active. Its skills apply whenever this session does local work in the multi-org workspace at {UserPath}/.agents/, whether or not the user mentions them.

- Read {UserPath}/.agents/SKILLS.md to choose which skills to read, instead of listing every installed skill. If it is missing or stale, rebuild it with skills-index.
- Before touching any org or repository, use org-isolation: the user declares the org, and the session stays inside it.
- Place workspace-level and org-level files with multi-org-workspace. Track assigned tasks with task-tracking.
- Before work crosses an org or repository boundary, write a report with escalation-reports and wait for the user.
