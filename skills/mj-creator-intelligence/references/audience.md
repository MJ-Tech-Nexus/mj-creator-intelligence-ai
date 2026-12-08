# Evaluate audience fit

## Use when
Testing whether an idea, script, thumbnail or title will land with the intended viewers, or defining personas.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `needs-segments` | Needs-based segments | Define two to four segments by goal, context and expertise | reasoning | none |
| `job-statements` | Job-to-be-done statements | Write what each segment is trying to achieve | reasoning | none |
| `knowledge-level` | Prior knowledge mapping | Map what each segment already knows to avoid confusion or boredom | reasoning | none |
| `viewing-context` | Viewing context | Account for mobile, muted, TV or background viewing | reasoning | none |
| `hook-walkthrough` | Hook walkthrough | Test the opening from each segment's point of view | reasoning | none |
| `jargon-audit` | Jargon audit | Find undefined terms for each segment | reasoning | none |
| `objection-map` | Objection map | List reasons a viewer may distrust or leave | reasoning | none |
| `pacing-review` | Pacing review | Find slow or rushed sections relative to segment needs | reasoning | none |
| `reference-check` | Cultural reference check | Check references, humour and examples land for each segment | reasoning | none |
| `accessibility-review` | Accessibility review | Check captions, contrast and audio-only comprehension needs | reasoning | none |
| `fit-rating` | Segment fit rating | Rate strong, partial or weak fit with evidence from the draft | reasoning | none |
| `revision-priority` | Revision priority | Order suggested changes by expected impact | reasoning | none |
| `data-persona` | Data-backed persona | Build a persona only from supplied aggregate data with sources | reasoning | none |
| `aggregate-demographics` | Aggregate demographics reading | Interpret aggregate age, region and device data without individual data | reasoning | none |
| `audience-feedback-plan` | Audience feedback plan | Plan polls, comment prompts or small viewer tests | reasoning | none |
| `cross-platform-overlap` | Cross-platform overlap | Compare audience aggregates across platforms | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Audience segments as the creator describes them, or as aggregated analytics show them
- The draft or idea under review
- Locale

## Procedure
1. Define two to four segments. For each, give:
   - its goal or job-to-be-done
   - its prior knowledge level
   - its language and register
   - its viewing context (for example a phone on mute, or long-form at home)
   - its likely objections
   Each attribute is marked either `from data` (with the source) or `assumed`.
2. Walk through the draft from each segment's perspective, in this order:
   - first three seconds or first line: is the promise clear?
   - jargon: is anything undefined for this segment?
   - pacing
   - cultural references
   - accessibility: captions, contrast and audio-only comprehension
   - objections: what would make them leave or distrust the content?
3. Give a fit rating of `strong`, `partial` or `weak` per segment, with specific evidence from the draft, such as the timestamp or line.
4. Propose concrete revisions, ordered by expected impact.
5. Propose one validation method per key assumption, for example a poll, a comment prompt, an A/B title test where the platform supports it, or five-person feedback.

## Decision rules
- This is a structured simulation, not audience research. Never write "viewers will" or "the audience prefers" unless the claim comes from supplied data. Use "a viewer in this segment may".
- Do not build segments on protected characteristics. Segment by need, context and expertise.
- Do not invent demographic percentages.

## Output contract
Write `audience-prism.md`. It contains:
- a segment table, with each attribute marked as data or assumed
- per-segment walkthrough findings with draft references
- fit ratings
- prioritized revisions
- validation experiments

## Acceptance
- Every finding points to a specific part of the draft.
- Every segment attribute is labelled with its source.
- At least one validation method is given per assumption that drives a revision.

## Failure handling
| Situation | Action |
|---|---|
| No draft supplied | Produce personas and a checklist for the future draft, marked PLANNED for the walkthrough. |
