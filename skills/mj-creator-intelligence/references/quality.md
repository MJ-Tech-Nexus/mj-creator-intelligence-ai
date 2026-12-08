# Validate outputs and resource use

## Use when
Verifying deliverables before handoff or publishing, resuming an interrupted project, or auditing whether earlier PASS claims hold.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `deliverables-manifest` | Deliverables manifest | List expected outputs with checks per kind | reasoning | none |
| `existence-size` | Existence and size check | Confirm each output exists and meets minimum size | local-tool | none |
| `json-validation` | JSON validation | Confirm JSON outputs parse and include required keys | local-tool | none |
| `text-completeness` | Text completeness | Confirm required sections and no unfinished markers | local-tool | none |
| `media-verification` | Media verification | Confirm durations, streams and dimensions of media outputs | local-tool | none |
| `hash-recording` | Hash recording | Record SHA-256 for every deliverable | local-tool | none |
| `original-cross-check` | Originals cross-check | Compare ledger hashes of originals with current files | local-tool | none |
| `subtitle-span-check` | Subtitle span check | Confirm subtitles do not run past media duration | local-tool | none |
| `chapter-span-check` | Chapter span check | Confirm chapter times fall within the media | local-tool | none |
| `quarantine-absence` | Quarantine absence | Confirm no quarantined asset is in deliverables | local-tool | none |
| `resource-accounting` | Resource accounting | Record time, file sizes and paid calls | reasoning | none |
| `resume-reconciliation` | Resume reconciliation | Reconcile the project log with files to resume safely | local-tool | none |
| `status-aggregation` | Status aggregation | Aggregate item results into one overall status | local-tool | none |
| `decode-integrity` | Decode integrity | Decode every stream fully to catch corruption | local-tool | none |
| `loudness-spec` | Loudness specification check | Check deliverable loudness against the agreed target | local-tool | none |
| `evidence-freshness` | Evidence freshness | Accept PASS only with evidence observed in this session | reasoning | none |
<!-- capabilities:end -->

## Inputs
- The objective and acceptance criteria from each module run
- The project folder
- `project-log.md`
- The tools available

## Procedure
1. Build a **deliverables manifest**. For each expected output, record:
   - path, relative to the project folder; the path must stay inside the folder
   - kind: json, text, media or file
   - minimum bytes
   - required JSON keys or required text
   - for media: duration bounds and expected video or audio streams
2. Check each deliverable:
   - **exists** and meets the minimum size
   - **json**: parses as an object and has the required keys
   - **text**: contains the required sections, and has no unfinished-work markers (to-do notes, "to be decided" markers or filler text)
   - **media**: `ffprobe` succeeds; duration, streams and dimensions match the specs
   - record the SHA-256 of each file
3. **Cross-checks:**
   - The originals' hashes in the asset ledger are unchanged.
   - Subtitle durations do not exceed the media duration.
   - Chapter timestamps fall within the media duration.
   - Every quarantined asset is absent from deliverables.
4. **Resource use.** Where measurable, record wall-clock time, output sizes, and paid API calls or spend. Paid calls should be zero unless approved.
5. **Resume.** Compare `project-log.md` with the actual files. Steps whose outputs verify keep PASS. Steps whose outputs are missing or changed revert to PLANNED and are re-run.

## Decision rules
- PASS requires evidence observed in this session: a probe, a hash, a parse or a measurement. Earlier claims are not evidence.
- When a tool needed for a check is absent, that item is BLOCKED, never PASS.
- The overall result is FAIL if any item fails, BLOCKED if any item is blocked, and PASS only if every item passes.

## Output contract
Write `qa-report.md`. It contains:
- the manifest
- per-deliverable results, with measured values and hashes
- cross-check results
- resource use
- resume decisions
- the overall status

## Acceptance
- Every expected deliverable appears with a status.
- Every PASS has evidence.
- The overall status follows the aggregation rule.

## Failure handling
| Situation | Action |
|---|---|
| Path escapes the project folder | Mark the item FAIL. Do not read it. |
| Corrupt media | Mark FAIL, with the probe error. |
