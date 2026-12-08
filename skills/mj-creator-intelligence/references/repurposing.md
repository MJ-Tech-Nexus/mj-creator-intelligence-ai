# Create distinct platform versions

## Use when
Turning one source piece into shorts, vertical clips, square posts, audiograms, threads, newsletters or carousels.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `genome-extraction` | Content genome extraction | Extract core message, moments, quotes and data points | reasoning | none |
| `moment-selection` | Moment selection | Pick self-contained moments with reasons | reasoning | none |
| `native-version` | Native version design | Redesign hook, length and composition for each target format | reasoning | none |
| `pad-reframe` | Letterbox reframe | Fit video into a new aspect ratio with padding | local-tool | none |
| `crop-reframe` | Fill reframe | Fill a new aspect ratio by cropping | local-tool | none |
| `crop-safety` | Crop safety check | Check the subject stays inside the crop window | local-tool | none |
| `clip-cut` | Clip cutting | Cut short clips from the source with validated bounds | local-tool | none |
| `version-lineage` | Version lineage | Record source hashes for every version | local-tool | none |
| `distinctness-check` | Distinctness check | Ensure versions differ in hook, length or composition for a reason | reasoning | none |
| `reuse-rights` | Reuse rights check | Confirm licences allow modification and other platforms | reasoning | none |
| `text-derivatives` | Text derivatives | Turn a script into a thread, newsletter or article | reasoning | none |
| `carousel-plan` | Carousel plan | Plan slide-by-slide carousels from key points | reasoning | none |
| `quote-cards` | Quote cards | Specify quote images from memorable lines | reasoning | none |
| `audio-extraction` | Audio-only extraction | Extract audio from video for podcast feeds | local-tool | none |
| `burned-captions` | Burned-in captions | Render captions into the picture for muted autoplay | local-tool | none |
| `version-matrix` | Version matrix | Tabulate every version by platform, format, duration and status | reasoning | none |
<!-- capabilities:end -->

## Inputs
- The source piece and its rights status, from the asset ledger
- Target platforms, with their constraints from the platform registry: aspect ratio, maximum duration and caption support
- The core message

## Procedure
1. Extract the **content genome**:
   - core message
   - key moments, with timestamps
   - quotable lines
   - visuals
   - data points with their sources
   - call to action
2. For each target, design a **native version**, not a copy. Set:
   - a new hook suited to the format
   - a length within the recorded maximum
   - the composition
   - caption style
   - the call to action
   Each version must stand alone without the original.
3. Reframe video to the target aspect ratio and write to a new file:
   - **pad** (letterbox): `ffmpeg -n -i src.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2,setsar=1" -c:v libx264 -c:a aac out.mp4`
   - **crop** (fill): `ffmpeg -n -i src.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1" -c:v libx264 -c:a aac out.mp4`
   Use crop only when the subject stays inside the crop window. Check sample frames.
4. Trim clips through the editing module's validation rules: bounds within the source, new outputs only.
5. Probe every output for dimensions, duration and audio, and record its lineage (`derived_from` hash) in the genome and the asset ledger.

## Decision rules
- Don't produce near-duplicates across platforms. Each version changes hook, length or composition for a reason recorded in the genome.
- Use only rights-cleared segments. Licences that forbid modification or that apply to one platform block repurposing.
- When a platform constraint is not in the registry, mark that version REVIEW rather than guessing.

## Output contract
Write `content-genome.json`:
```json
{"source":{"path":"","sha256":""},"core_message":"","moments":[{"start":0,"end":0,"why":""}],
 "versions":[{"platform":"","format":"9:16","hook":"","duration":0,"file":"","sha256":"","derived_from":[""],
 "constraint_source":"","status":"PASS"}]}
```

## Acceptance
- Every version file exists, with measured dimensions that equal the target and a duration within the recorded maximum.
- Lineage is recorded.
- Each version has a distinct hook.

## Failure handling
| Situation | Action |
|---|---|
| Subject cut off by crop | Switch to pad or a different window. Mark REVIEW if neither works. |
