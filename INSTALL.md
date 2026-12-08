# Installing MJ Creator Intelligence AI

Identifiers used throughout:

| Item | Name |
|---|---|
| Marketplace | `mj-creator-intelligence-marketplace` |
| Plugin | `mj-creator-intelligence` |
| Skill | `mj-creator-intelligence` |
| Repository | `MJ-Tech-Nexus/mj-creator-intelligence-ai` |

## 1. Claude Code: plugin marketplace (recommended)

Inside Claude Code:
```
/plugin marketplace add MJ-Tech-Nexus/mj-creator-intelligence-ai
/plugin install mj-creator-intelligence@mj-creator-intelligence-marketplace
```
Claude Code 2.1.275 or later can do the same in one step:
```
/plugin install mj-creator-intelligence --marketplace MJ-Tech-Nexus/mj-creator-intelligence-ai
```
From a terminal:
```
claude plugin marketplace add MJ-Tech-Nexus/mj-creator-intelligence-ai
claude plugin install mj-creator-intelligence@mj-creator-intelligence-marketplace
```
To install for one project only, add `--scope project` to both commands and run them from the project folder.

**Activate.** Describe a creator task in plain language and the skill is selected automatically. To call it explicitly:
```
/mj-creator-intelligence:mj-creator-intelligence
```

**Update:**
```
claude plugin marketplace update mj-creator-intelligence-marketplace
claude plugin update mj-creator-intelligence@mj-creator-intelligence-marketplace
```
**Uninstall:**
```
claude plugin uninstall mj-creator-intelligence@mj-creator-intelligence-marketplace
claude plugin marketplace remove mj-creator-intelligence-marketplace
```
If you installed with `--scope project`, add the same `--scope project` to `uninstall`.

Restart Claude Code, or start a new session, after you install, update or uninstall.

## 2. Claude Code: manual skill installation

Download `mj-creator-intelligence-<version>.zip` from the GitHub release, and check its SHA-256 against `SHA256SUMS.txt`. Then copy `skills/mj-creator-intelligence/` to one of:
- `~/.claude/skills/mj-creator-intelligence/` (all projects)
- `<project>/.claude/skills/mj-creator-intelligence/` (one project)

Activate it by describing a creator task, or with `/mj-creator-intelligence`.
To update, replace the folder with the newer release. To uninstall, delete the folder.

## 3. OpenAI Codex CLI (verified with project skills)
Copy `skills/mj-creator-intelligence/` to `<project>/.agents/skills/mj-creator-intelligence/`. Codex discovers it there and uses it for matching requests. If your Codex version does not load skills, also copy `adapters/AGENTS.md` into the project root.
To update or uninstall, replace or delete the folder.

## 4. OpenCode (verified with project skills)
Copy `skills/mj-creator-intelligence/` to `<project>/.opencode/skills/mj-creator-intelligence/`, or to `~/.config/opencode/skills/mj-creator-intelligence/` for all projects.

Recommended project `opencode.json`, which keeps the assistant inside your project:
```json
{ "$schema": "https://opencode.ai/config.json", "permission": { "external_directory": "deny" } }
```
To update or uninstall, replace or delete the folder.

## 5. GitHub Copilot (not tested)
Copy `skills/mj-creator-intelligence/` to `<project>/.github/skills/mj-creator-intelligence/`, and `adapters/copilot-instructions.md` to `<project>/.github/copilot-instructions.md`.

## 6. Gemini CLI (not tested)
The repository root is laid out as a Gemini CLI extension, with `gemini-extension.json` and `GEMINI.md` next to `skills/`. Install it with your Gemini CLI's extension-install command, pointing it at this repository. Alternatively, copy `GEMINI.md` and the `skills/` folder into your project.

## 7. Other Agent Skills hosts
Any host that loads the Agent Skills layout can use `skills/mj-creator-intelligence/` as it is. That layout is a folder with `SKILL.md` (with `name` and `description` frontmatter) and `references/`. Hosts without skill support can follow `adapters/AGENTS.md`.

## Try it immediately (synthetic example, no files needed)
Ask:
> Last month my channel earned 50000 INR from 10 videos and I spent 20000 INR on production. Prepare my creator economics report in ./creator-project/demo/.

Expected result: a report file showing:
- contribution of 30,000 INR
- 60% contribution margin
- 150% ROI
- 2,000 INR cost per video
- the formulas used
- a status table (PASS, BLOCKED or PLANNED)

Optional media check (needs ffmpeg). Save this as `sample.srt`:
```
1
00:00:00,000 --> 00:00:02,000
Welcome back

2
00:00:01,500 --> 00:00:03,000
Today we test microphones
```
Then ask: *"Check sample.srt before I upload it."* Expected result: FAIL, because cue 2 overlaps cue 1.

## Troubleshooting
| Symptom | Fix |
|---|---|
| `/plugin` is not recognised | Update Claude Code (`claude update`), then try again. |
| Marketplace add fails | Check the repository name, your network, and that `git` is installed. |
| Plugin not found after adding the marketplace | Run `claude plugin marketplace update mj-creator-intelligence-marketplace`. |
| Skill never activates | Start a new session; check `claude plugin list`; or call it by name. |
| Media steps reported as BLOCKED | Install `ffmpeg` and `ffprobe` and make sure they are on PATH. This is by design: the skill never claims results it could not produce. |
| Publishing or messaging is PLANNED, not done | By design: these actions need your explicit approval. |
