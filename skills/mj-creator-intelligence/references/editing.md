# Edit media non-destructively

## Use when
Trimming, cutting, extracting clips, removing sections or re-encoding existing media.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `source-inspection` | Source inspection | Probe duration, streams, codecs and frame rate before editing | local-tool | none |
| `bound-validation` | Interval validation | Validate edit points against the source duration | local-tool | none |
| `precise-trim` | Frame-accurate trim | Re-encode a segment for exact boundaries | local-tool | none |
| `fast-trim` | Fast trim | Stream-copy a segment when keyframe drift is acceptable | local-tool | none |
| `section-removal` | Section removal | Remove a middle section by exporting and joining keep segments | local-tool | none |
| `segment-join` | Segment join | Join compatible segments with the concat demuxer | local-tool | none |
| `edit-decision-list` | Edit decision list | Record every cut for reproduction or reversal | reasoning | none |
| `output-verification` | Output verification | Probe edited outputs for duration and streams | local-tool | none |
| `source-integrity` | Source integrity | Prove the source file is unchanged after editing | local-tool | none |
| `meaning-review` | Meaning change review | Flag cuts that change what someone said | reasoning | none |
| `chapter-markers` | Chapter markers | Derive chapter times from the edit list | reasoning | none |
| `pause-cut-suggestions` | Pause cut suggestions | Suggest cuts from detected silences | local-tool | none |
| `speed-change` | Speed change | Change playback speed with matched audio tempo | local-tool | none |
| `av-sync-check` | Audio-video sync check | Compare stream start times to detect offset | local-tool | none |
| `freeze-frame` | Freeze frame | Hold a frame for a set duration | local-tool | none |
| `highlight-selection` | Highlight selection | Pick highlight moments from a transcript with reasons | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Source file
- The edit decision: start and end, or start and duration, for each segment, given in seconds or `HH:MM:SS.mmm`
- Output name and container

## Procedure
1. Probe the source: `ffprobe -v error -show_format -show_streams -of json <src>`. Record its duration, streams, codecs and frame rate, and hash the source.
2. Validate every segment:
   - start ≥ 0
   - duration > 0
   - start + duration ≤ source duration (+0.01 s tolerance)
   - segments in the edit list do not overlap
3. Choose the cut mode:
   - **Frame-accurate** (re-encode): `ffmpeg -n -ss <start> -i <src> -t <dur> -c:v libx264 -c:a aac <new>.mp4`
   - **Fast** (stream copy): allowed only when the cut falls on keyframes and the user accepts possible boundary drift.
4. To remove a middle section, export the keep-segments as new files and join them with the concat demuxer, using a list file of absolute paths:
   `ffmpeg -n -f concat -safe 0 -i list.txt -c copy <new>.mp4`
   All the parts must share the same codecs and parameters.
5. Probe each output. Its duration must match the requested duration within ±0.15 s, and its streams must be present.
6. Re-hash the source to prove it is unchanged.

## Decision rules
- The output path must be new and different from the source. Never pass `-y`; use `-n`.
- Keep an edit decision list, so the edit can be reproduced or reverted.
- Removing someone's statements in a way that changes their meaning requires a REVIEW flag.

## Output contract
Write `edit-report.md`. It contains:
- the source probe summary and hash
- the edit decision list
- the commands
- per-output expected and measured duration, streams and hash
- confirmation that the source hash is unchanged
- the status

## Acceptance
- Every output exists and plays: it probes with the expected streams.
- Every duration is within tolerance.
- The source hash is unchanged.

## Failure handling
| Situation | Action |
|---|---|
| Interval beyond the source | Reject it with the measured source duration. |
| Destination exists | Pick a new name. Do not overwrite. |
