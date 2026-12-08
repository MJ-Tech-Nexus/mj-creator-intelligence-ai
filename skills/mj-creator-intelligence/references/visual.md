# Design consistent visuals

## Use when
Creating or reviewing thumbnails, covers, title cards, lower thirds, slides or brand visual systems.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `visual-message` | Visual message | Define one focal subject and a short text for an image | reasoning | none |
| `thumbnail-layout` | Thumbnail layout | Specify canvas, grid, focal point and text position | reasoning | none |
| `safe-area` | Safe area specification | Keep critical content clear of edges and recorded overlays | reasoning | none |
| `typography` | Typography specification | Choose typefaces, weights and sizes for small-display legibility | reasoning | none |
| `contrast-check` | Contrast check | Compute WCAG contrast ratios for text and background pairs | local-tool | none |
| `accessible-palette` | Accessible palette variants | Derive nearest brand shades that pass contrast thresholds | local-tool | none |
| `alt-text` | Alt text | Write concise alternative text describing meaning | reasoning | none |
| `frame-extraction` | Frame extraction | Extract a still frame from video as a thumbnail source | local-tool | none |
| `image-resize` | Image resize | Resize images to exact dimensions without distortion | local-tool | none |
| `multi-size-export` | Multi-size export | Export the same visual for several platform sizes | local-tool | none |
| `dimension-verification` | Dimension verification | Probe rendered images to confirm exact dimensions | local-tool | none |
| `series-visual-system` | Series visual system | Define consistent colours and layouts across a series | reasoning | none |
| `lower-third` | Lower third specification | Specify name and title bars with timing and position | reasoning | none |
| `title-card` | Title card | Render a solid colour card scene for titles or transitions | local-tool | none |
| `honest-imagery` | Honest imagery check | Flag visuals that show things not in the content | reasoning | none |
| `ai-image-generation` | AI image generation | Create a still picture from a text prompt for thumbnails, covers or backgrounds | optional-integration | required |
| `small-size-legibility` | Small-size legibility | Check legibility at about 160 pixels wide | local-tool | none |
<!-- capabilities:end -->

## Inputs
- Brand palette, as hex values
- Fonts and logo, from the creator passport or asset ledger. Only cleared assets may be used.
- Target platforms, with the aspect ratios and sizes recorded in the platform registry
- The script promise

## Procedure
1. Define the visual message: one focal subject and three to five words at most. The visual must be truthful to the content.
2. Specify the layout:
   - canvas size and aspect ratio
   - safe area, keeping critical text clear of edges and of known UI overlays recorded for the platform
   - grid
   - focal point
3. Typography:
   - Use one or two typefaces.
   - Make headline text legible at small display size. Test at 160 px wide.
   - Avoid thin weights over busy backgrounds.
4. Contrast:
   - Text against its background must reach a WCAG contrast ratio of at least 4.5:1, or 3:1 for large bold text.
   - Compute the ratio from relative luminance. Don't estimate it by eye.
5. Write alt text of up to 125 characters describing the image's meaning.
6. Render with available tools:
   - Extract candidate frames from footage: `ffmpeg -n -ss <seconds> -i <video> -frames:v 1 <new>.png`
   - Resize: `ffmpeg -n -i <in>.png -vf scale=<w>:-2 <new>.png`
   - Compose in an image editor if one is available. Otherwise deliver a precise layout spec.
7. Export the variants each platform needs, then verify the dimensions with `ffprobe -v error -show_entries stream=width,height -of json <file>`.

Optional integrations (AI image generation) follow `references/integrations.md`, including approval binding for remote providers.

## Decision rules
- No misleading imagery. Don't show events, results or people that are not in the content.
- Don't imply endorsement by brands or people without permission.
- Keep colour meaning consistent across a series, for example one colour per pillar.

## Output contract
Write `visual-brief.md`. It contains:
- message and focal subject
- canvas specs per platform
- palette with hex values and measured contrast ratios
- typography
- safe-area notes
- alt text
- the rendered file list with measured dimensions and hashes, or PLANNED where no rendering tool was available

## Acceptance
- Every text and background pair meets its contrast threshold.
- Rendered dimensions match the specs exactly.
- Only cleared assets are used.
- Alt text is present.

## Failure handling
| Situation | Action |
|---|---|
| Brand palette fails contrast | Propose the nearest compliant shade and mark REVIEW. |
| No graphics tool | Deliver the spec, marked PLANNED. |
