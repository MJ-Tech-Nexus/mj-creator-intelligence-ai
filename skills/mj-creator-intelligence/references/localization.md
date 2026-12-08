# Adapt content across cultures

## Use when
Translating scripts, titles or descriptions; creating or checking subtitles and captions; planning dubbing; or adapting examples for a new market.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `glossary` | Glossary | Decide which terms to keep, transliterate or translate | reasoning | none |
| `locale-formats` | Locale formats | Apply number, date, currency and unit conventions per locale | local-tool | none |
| `meaning-translation` | Meaning-first translation | Translate meaning and adapt idioms and examples | reasoning | none |
| `claim-preservation` | Claim preservation | Keep numbers, claims and disclaimers identical across languages | reasoning | none |
| `subtitle-validation` | Subtitle validation | Check SRT indices, timings and overlaps | local-tool | none |
| `reading-speed` | Reading speed check | Flag cues exceeding characters-per-second and line limits | local-tool | none |
| `subtitle-retiming` | Subtitle retiming | Re-time cues after translation changes line lengths | reasoning | none |
| `vtt-conversion` | WebVTT conversion | Convert SRT to WebVTT | local-tool | none |
| `soft-subtitles` | Soft subtitle track | Add a language-tagged subtitle track to a video | local-tool | none |
| `sdh-captions` | SDH captions | Add speaker labels and meaningful sound cues | reasoning | none |
| `transcription` | Transcription | Transcribe speech with a local or authorized model | optional-integration | none |
| `draft-translation` | Machine translation draft | Produce a draft translation with a local or authorized model | optional-integration | none |
| `dubbing` | Dubbing | Produce a dubbed audio track timed to translated cues | optional-integration | none |
| `rtl-font-coverage` | Script direction and font coverage | Check right-to-left handling and glyph coverage | reasoning | none |
| `native-review` | Native review | Route sensitive translations to native reviewers | reasoning | none |
| `market-metadata` | Market metadata | Localize titles and descriptions per market | reasoning | none |
| `cultural-compass` | Cultural compass check | Review colours, gestures, holidays and taboos for a market | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Source text or subtitle file
- Target locales as BCP 47 tags
- Register: formal, neutral or colloquial
- Glossary of brand terms not to translate
- Sensitive topics
- Whether a native reviewer is available

## Procedure
1. Build a **glossary** of terms to keep, transliterate or translate, plus units, currency and date formats for each locale.
2. Translate **meaning, not words**:
   - Adapt idioms, humour, examples, measurements and currency to the locale.
   - Keep claims, numbers and disclaimers semantically identical. Flag any unavoidable change.
3. Subtitles (SRT):
   - Use sequential indices.
   - Use the `HH:MM:SS,mmm --> HH:MM:SS,mmm` format, with end after start and no overlapping cues.
   - Use at most 2 lines and about 42 characters per line.
   - Keep reading speed to about 17–20 characters per second, adjusted for the script. CJK and Indic scripts need lower counts.
   - Re-time the subtitles after translation if line lengths change.
4. Convert or attach the subtitles:
   - For WebVTT, add a `WEBVTT` header and change the millisecond separator to `.`.
   - Soft-subtitle MP4: `ffmpeg -n -i video.mp4 -i subs.srt -map 0 -map 1 -c copy -c:s mov_text -metadata:s:s:0 language=<iso639-2> out.mp4`
   - Verify the track with ffprobe.
5. **Accessibility.** Captions for deaf and hard-of-hearing viewers also include speaker labels and meaningful sounds, such as `[music]` and `[door slams]`.
6. **Dubbing or synthetic voice.** Requires consent for any voice likeness and a disclosure where the platform requires one. Plan lip-sync tolerance and per-line timing.
7. **Native review.** Required for sensitive, legal, medical, financial or religious content, and recommended for everything published.

Optional integrations (transcription, draft translation and dubbing) follow `references/integrations.md`, including approval binding for remote providers.

## Decision rules
- Machine translation output is a draft until it is reviewed. Mark it REVIEW when no native reviewer is available.
- Never translate brand names, legal entity names or quoted speech without noting it.
- Respect script direction (RTL) and font coverage. Check that rendered subtitles display every character.

## Output contract
Write `localization.md`. It contains:
- the locales and register
- the glossary
- the translated assets list
- subtitle validation results (cue count, errors, reading-speed warnings)
- adaptation notes
- native-review status per locale
- output file hashes

## Acceptance
- Subtitle files pass the structural checks: indices, timing and no overlaps.
- Embedded tracks show the correct language tag.
- Claims are preserved.
- The review status is recorded for each locale.

## Failure handling
| Situation | Action |
|---|---|
| Overlapping or invalid cues | Mark FAIL. Fix them before conversion or muxing. |
| Font cannot render the script | Mark BLOCKED. Name the needed font coverage. |
