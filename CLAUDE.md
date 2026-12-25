# Working notes for Claude

## Skills: always look for the best one
- Before starting any non-trivial task, use the find-skills skill (`.claude/skills/find-skills`) to check skills.sh for a skill that fits it.
- In cloud sessions run searches as `NODE_USE_ENV_PROXY=1 npx skills find <query>` (Node's fetch ignores the proxy otherwise).
- Prefer skills with 1K+ installs from known sources; read the SKILL.md before installing.
- Tell the user which skill you found and why, and install it (project scope) after they agree.
