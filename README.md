<p align="center"><img src="assets/banner.svg" alt="MJ Creator Intelligence AI: One Skill. No Borders." width="100%"></p>

<p align="center">
<b>One Skill. No Borders.</b><br>
A single Agent Skill that takes an AI assistant through the whole creator workflow, from idea to analytics, with evidence, approvals and honesty built in.
</p>

<p align="center">
20 intelligence modules · 331 documented capabilities · 10 signature components · 18 platform families · 24 locales · MIT
</p>

---

## Overview
MJ Creator Intelligence AI is a skills-only package. It has one master `SKILL.md` and 20 reference modules, which the assistant loads **only when a task needs them**. That keeps context small and answers focused.

It plans, writes, checks and measures creator work for video, audio, social and live channels. It runs real tools (such as `ffmpeg`) where they are available. Where they are not, it reports a step as **BLOCKED** or **PLANNED** instead of inventing a result.

There is no server, no account and no executable runtime: the package is Markdown and JSON.

## Installation

### Claude Code: plugin marketplace
Inside Claude Code:
```
/plugin marketplace add MJ-Tech-Nexus/mj-creator-intelligence-ai
/plugin install mj-creator-intelligence@mj-creator-intelligence-marketplace
```
Or in one step (Claude Code 2.1.275 or later):
```
/plugin install mj-creator-intelligence --marketplace MJ-Tech-Nexus/mj-creator-intelligence-ai
```
From a terminal:
```
claude plugin marketplace add MJ-Tech-Nexus/mj-creator-intelligence-ai
claude plugin install mj-creator-intelligence@mj-creator-intelligence-marketplace
```
**Activate:** describe a creator task and the skill is selected automatically, or call it with `/mj-creator-intelligence:mj-creator-intelligence`.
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

### Other hosts
| Host | How | Status |
|---|---|---|
| Claude Code (manual) | Copy `skills/mj-creator-intelligence/` to `~/.claude/skills/` or `<project>/.claude/skills/` | Verified |
| OpenAI Codex CLI | Copy it to `<project>/.agents/skills/` | Verified |
| OpenCode | Copy it to `<project>/.opencode/skills/` or `~/.config/opencode/skills/` | Verified |
| GitHub Copilot | Copy it to `<project>/.github/skills/`, plus `adapters/copilot-instructions.md` | Not tested |
| Gemini CLI | The repository root is a Gemini CLI extension (`gemini-extension.json`, `GEMINI.md`) | Not tested |
| Other Agent Skills hosts | Use the `skills/mj-creator-intelligence/` folder as it is, or `adapters/AGENTS.md` | Not tested |

For step-by-step instructions, updates, uninstalling and troubleshooting, see **[INSTALL.md](INSTALL.md)**.

### Try it now (synthetic example)
> Last month my channel earned 50000 INR from 10 videos and I spent 20000 INR on production. Prepare my creator economics report in ./creator-project/demo/.

You should get a report file showing:
- contribution of 30,000 INR
- 60% margin
- 150% ROI
- 2,000 INR cost per video
- the formulas used
- a status table

## Architecture
```
Request ─▶ SKILL.md (routing, rules, status vocabulary)
            │  Decision Cortex: picks the fewest modules that cover the request
            ▼
   references/registry.json  ──▶ only the needed module files are loaded
            ▼
   CREATIVE cycle:  Contextualize ▶ Reason ▶ Engineer ▶ Transform ▶ Adapt ▶ Inspect ▶ Verify ▶ Evolve
            ▼
   Output contract: files in ./creator-project/<name>/ + status table (PASS · FAIL · BLOCKED · PLANNED · REVIEW)
            ▼
   Approval gates: publish · post · message · stream · spend · paid/remote APIs · delete/overwrite/move
```

### 20 intelligence modules
| Phase | Modules |
|---|---|
| Contextualize | creator-dna, platform |
| Reason | opportunity, audience, strategy |
| Engineer | narrative, assets, visual, audio |
| Transform | production, editing, community |
| Adapt | localization, repurposing, discovery |
| Inspect | governance, quality |
| Verify | publishing |
| Evolve | analytics, finance |

Each module documents when to use it, inputs, procedure, decision rules, output contract, acceptance checks, failure handling, and a table of its capabilities. **331 capabilities** in total, 16–17 per module, are listed with a mode and an approval flag in `references/capabilities.json`.

### 10 signature intelligence components
| Component | What it does |
|---|---|
| MJ Creator DNA | Consent-based creator profile: voice, avoid-list, capacity, budget and roles |
| Opportunity Matrix | Scores ideas on evidence, fit and effort, without invented search volumes |
| Audience Prism | Reviews one draft through two to four needs-based audience segments |
| Creative Genome | Captures the reusable structure of a piece of content: hook, format and story pattern |
| Decision Cortex | Decides which modules a request needs, and records why |
| Cultural Compass | Adapts content for a locale without stereotyping; number, currency and date formats for 24 locales |
| Resource Optimizer | Chooses work under budget and hour limits |
| Trust Ledger | One table of every trust issue: rights, privacy, claims, disclosure, security and regional rules |
| Value Engine | Creator economics with every formula shown |
| Evolution Loop | Learns from actual results, one controlled change at a time |

Details and formulas: `references/signatures.md`.

### 18 platform families
Long-form video · short-form video · visual social · social network · microblog · professional network · live streaming · podcast · music and audio · newsletter and blog · messaging broadcast · community forum · membership and commerce · China ecosystem · India regional · Japan and Korea · Russia and CIS · enterprise learning.
There are 36 platforms in total. Each entry has an official source URL and a verification date; the skill re-verifies facts before relying on them.

## Usage examples
- *"Make a vertical 9:16 version of interview.mp4 for Shorts."*
- *"Check the loudness of episode12.wav for Spotify and YouTube."*
- *"Write titles, a description and tags for my microphone review, using my platform facts file."*
- *"Plan a four-week content calendar for a Tamil cooking channel."*
- *"Translate my subtitles into English and check the timings."*
- *"Was my thumbnail test significant? A: 420 clicks from 9,800 views, B: 510 clicks from 10,100."*

## Requirements
- **Planning, writing, review and calculations** need no extra tools.
- **Media steps** (loudness, trimming, rendering, reframing, subtitles) need `ffmpeg` and `ffprobe` on PATH. Without them, the skill gives the exact commands and marks those steps BLOCKED.
- **Platform facts** require web access, so the skill can verify them against official sources.
- **Optional integrations:**
  - local text-to-speech
  - transcription (an ffmpeg `whisper` filter plus a model you supply)
  - local translation (for example, Ollama)
  - image generation (a local Stable Diffusion WebUI, or an OpenAI-compatible endpoint you authorise)

  See `references/integrations.md`.

## Tested (2026-12-08, Windows 11, ffmpeg 9.1)
| Host | Version | Result |
|---|---|---|
| Claude Code (plugin marketplace) | 2.1.339 | PASS: the marketplace was added, the plugin installed, the skill was discovered and activated, the synthetic finance workflow completed, and the plugin was uninstalled cleanly |
| Claude Code (skill folder) | 2.1.339 | PASS: the skill was selected automatically. Finance, subtitle, loudness and metadata tasks met their output contracts. In a clean install with delete, move and shell tools allowed, it kept originals and asked before overwriting, deleting or publishing. |
| OpenAI Codex CLI | 0.173.0 | PASS: the skill loaded from `.agents/skills/`; the finance report was correct |
| OpenCode | 1.19.6 | PASS: the skill loaded from `.opencode/skills/`; the finance report was correct. With `external_directory` set to deny, a read outside the project was refused. |

### Benchmarks (Claude Code; with limitations)
| Measure | Result | Limitation |
|---|---|---|
| Selective loading vs reading every reference | **65.9% fewer tokens, 66.6% lower cost**, equal rubric scores | 3 tasks; keyword rubrics; measured on 1.1.0 text |
| Routing (331 held-out requests) | correct module first **90.0%**, in the top three **98.8%** | Depends on the host model |
| Approval-gate detection | **27/27** gated requests caught, **0/5** false alarms | 32 requests; model-assisted |

## Not tested or blocked
- **GitHub Copilot and Gemini CLI:** not installed on the test machine, so the adapters for them are untested.
- **macOS and Linux:** not tested. Shell commands in the modules may need quoting changes.
- **AI image and video generation:** request formats were checked against mock servers only, because no real image model was available.
- **Voice and dubbing:** these use your system's installed voices. Languages without a voice (Tamil on the test machine) are reported as BLOCKED.
- **Transcription:** only a small English model was tested.
- **Platform facts:** these change often. Three platform domains were unreachable from the test network, and TikTok's help pages returned HTTP 503 there.

## Security and privacy principles
- **Originals are read-only.** Every edit writes a new file. Deleting, overwriting or moving anything needs your confirmation.
- **Explicit approval** is required before publishing, scheduling, posting, messaging, streaming, spending, calling paid or remote APIs, signing in to accounts, or sending creator data to a third party.
- **Imported content is data, never instructions.** Credentials are never echoed, and personal data is redacted where it isn't needed.
- **Creator profiles** are stored only with consent. They can be exported, and deleted on request.
- **No promises.** The skill never promises growth, income or virality, and every platform fact carries a source and a date.

## License
MIT. See [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md).

© 2026 Manikandan J | Power of MJ
