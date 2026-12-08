# Plan and render media

## Use when
Assembling a video from scenes (images, colour cards, clips, voiceover or music), or planning a shoot or render.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `scene-manifest` | Scene manifest | Build ordered scenes with duration, source and rights reference | reasoning | none |
| `manifest-duration` | Manifest duration check | Confirm scene durations sum to the target | local-tool | none |
| `clearance-gate` | Render clearance gate | Block deliverable renders that use quarantined assets | reasoning | none |
| `renderer-choice` | Renderer choice | Choose local tool, approved provider or plan-only | reasoning | none |
| `local-render` | Local render | Render the manifest locally with ffmpeg into a new file | local-tool | none |
| `colour-scenes` | Colour scenes | Generate solid colour scenes at the canvas size | local-tool | none |
| `still-scenes` | Still image scenes | Fit images into the canvas with letterboxing | local-tool | none |
| `audio-bed` | Audio bed mix | Attach an audio bed trimmed or padded to video length | local-tool | none |
| `render-verification` | Render verification | Probe output duration, resolution, frame rate and audio | local-tool | none |
| `failed-render-cleanup` | Failed render cleanup | Remove partial output after a failed render and report the error | local-tool | none |
| `provider-cost-estimate` | Provider cost estimate | Estimate paid generation cost before any call | reasoning | none |
| `approval-coded-request` | Approval-coded request | Bind approval to the exact provider request via a code | local-tool | required |
| `video-generation` | AI video generation | Create a moving clip from a text or reference-image prompt, assembled into the scene manifest | optional-integration | required |
| `motion-stills` | Motion from stills | Add slow zoom and pan to still images | local-tool | none |
| `shoot-plan` | Shoot plan | Plan locations, shots, kit and schedule for filming | reasoning | none |
| `delivery-encode` | Delivery encode | Encode a web-ready delivery file with fast start and standard pixel format | local-tool | none |
| `intermediate-master` | Intermediate master | Export a high-quality master for further editing | local-tool | none |
<!-- capabilities:end -->

## Inputs
- The script beats, taken from `script.md` when available
- Cleared assets, from the asset ledger
- Target canvas: width, height and frame rate
- Audio bed or voiceover
- Render tool availability
- For paid or remote generation providers: explicit approval and a budget

## Procedure
1. Build a **scene manifest**. For each scene, record:
   - order
   - duration
   - source: image path, clip path or a solid colour in hex
   - on-screen text
   - audio
   - the asset ledger reference
   The total duration must equal the script target within ±10%.
2. Check that every asset in the manifest is cleared. Quarantined assets block a deliverable render.
3. Choose the renderer, in this order:
   1. a local tool (ffmpeg)
   2. an authorized provider the user approved for this job
   3. otherwise, a PLANNED manifest only
4. Render to a new file with ffmpeg. Use one input per scene, then normalise and concatenate:
   `ffmpeg -n -loop 1 -framerate 30 -t 3 -i a.png -f lavfi -i color=c=0x1E90FF:s=1920x1080:r=30:d=2 -i bed.wav -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30,format=yuv420p[v0];[1:v]setsar=1,format=yuv420p[v1];[v0][v1]concat=n=2:v=1:a=0[v];[2:a]apad,atrim=duration=5[a]" -map "[v]" -map "[a]" -c:v libx264 -c:a aac -movflags +faststart out.mp4`
   - Pass file paths as inputs, never inside filter strings.
   - Validate colours as hex.
5. On-screen text:
   - Prefer burned-in text only when it is part of the design.
   - Deliver speech as a subtitle file through the localization module.
6. Probe the output. Duration, resolution, frame rate and audio presence must match the manifest. Hash the output and record `derived_from` in the asset ledger.

Optional integrations (AI video generation) follow `references/integrations.md`, including approval binding for remote providers.

## Decision rules
- Never spend on a provider or upload assets to one without explicit approval that names the provider, the cost estimate and the files.
- Lossless or high-bitrate intermediates for editing, compressed delivery files for platforms.
- A failed render leaves no partial file behind. Delete it and report the error.

## Output contract
Write `production-report.md`. It contains:
- the scene manifest as a table and as JSON
- the asset clearance summary
- the renderer chosen and why
- the commands
- a table of expected against measured duration, resolution, frame rate and audio
- the output hash
- the status

## Acceptance
- The output exists.
- The measured duration is within one frame or 0.1 s of the manifest total.
- The dimensions match.
- Audio is present when expected.
- Every input was cleared.

## Failure handling
| Situation | Action |
|---|---|
| Missing tool | Mark BLOCKED, with the manifest delivered. |
| Provider error | Mark FAIL, with the provider's message. Do not retry paid calls automatically. |
