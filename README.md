# AHR V2

**45 modular skills and global rules for AI coding agents** (Antigravity, Claude Code, Cursor, Codex).

- **Source of Truth & Catalog:** [ahr21.pages.dev/skills](https://ahr21.pages.dev/skills/)
- **Portfolio:** [ahr21.pages.dev](https://ahr21.pages.dev/)

## Install via Agent

Copy and paste this prompt into your coding agent:

```text
Install AHR v2.0.0 from https://github.com/hemanth17r/ahr-workflow into my active coding agent. Fetch rules/GEMINI.md (or plugin/rules/AGENTS.md) and skills/ (plus optional-moss/ only if MOSS CLI is installed). Save skills into my agent's native global skills directory (~/.gemini/config/skills/, ~/.claude/skills/, ~/.cursor/skills/, ~/.codex/skills/, or ~/.agents/skills/), adapt and save the global rules under my agent's native instruction file (GEMINI.md for Antigravity/Gemini CLI, CLAUDE.md for Claude Code, AGENTS.md for Codex, or User Rules for Cursor), and verify everything loads.
```

## Agent Map

- `rules/GEMINI.md` — Global safety, UI, DB, and verification rules
- `skills/` — `43` universal domain skills (progressive disclosure via `SKILL.md`)
- `optional-moss/` — `2` optional memory skills for local MOSS CLI users
- `plugin/` — Plugin bundle mirror (`plugin.json`, `rules/AGENTS.md`, `skills/`)
- `templates/universal-ci.yml` — Reusable CI gate template

MIT License · Catalog & releases at [ahr21.pages.dev/skills](https://ahr21.pages.dev/skills/)
