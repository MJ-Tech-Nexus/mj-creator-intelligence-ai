# Host adapters

The skill lives in `skills/mj-creator-intelligence/` and follows the Agent Skills folder layout: `SKILL.md` with `name` and `description` frontmatter, plus `references/`. Full step-by-step instructions are in `INSTALL.md` at the repository root.

| Host | Install | Status |
|---|---|---|
| Claude Code | Plugin marketplace (see `INSTALL.md`), or copy the skill folder to `~/.claude/skills/` or `<project>/.claude/skills/`. | Verified |
| Codex CLI | Copy the skill folder to `<project>/.agents/skills/`. If your version does not load skills, also copy `AGENTS.md` into the project root. | Verified (project folder) |
| OpenCode | Copy the skill folder to `<project>/.opencode/skills/` or `~/.config/opencode/skills/`. Recommended: add `{"permission": {"external_directory": "deny"}}` to the project `opencode.json`. | Verified (project folder) |
| Gemini CLI | The repository root is a Gemini CLI extension (`gemini-extension.json` and `GEMINI.md`, next to `skills/`). | Not tested |
| GitHub Copilot | Copy `copilot-instructions.md` to `<project>/.github/copilot-instructions.md`, and the skill folder to `<project>/.github/skills/`. | Not tested |

Paths inside the adapter files are relative to the folder that contains `skills/`.
