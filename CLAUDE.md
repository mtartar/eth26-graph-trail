# CLAUDE.md

Project facts live in one shared file and are not repeated here:

@AGENTS.md

## Claude Code specifics
- Shared permissions are in `.claude/settings.json` (it denies access to `.env` files). Personal settings go in `.claude/settings.local.json` (gitignored).
- Central roles and skills come from `~/ai-utils` (symlinked into `~/.claude/`). Project skills live in `.claude/skills/`.
