# Produce intelligible audio

## Use when
Checking or fixing loudness, preparing voiceover or podcast audio, choosing a music bed, or diagnosing audio problems.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `voice-consent` | Voice rights and consent | Confirm consent for every voice and licence for every track | reasoning | none |
| `audio-probe` | Audio inspection | Inspect codec, sample rate, channels and duration | local-tool | none |
| `loudness-measure` | Loudness measurement | Measure integrated loudness, true peak and loudness range | local-tool | none |
| `loudness-normalize` | Loudness normalization | Two-pass normalize to a target into a new file | local-tool | none |
| `normalize-verify` | Normalization verification | Re-measure output against target tolerance | local-tool | none |
| `music-ducking` | Music ducking | Keep music below speech with ducking or fixed level offset | local-tool | none |
| `audio-fades` | Fades | Apply fade in and out to audio | local-tool | none |
| `noise-assessment` | Noise assessment | Identify hum, hiss and background noise sections | local-tool | none |
| `noise-reduction` | Noise reduction | Reduce steady background noise into a new file | local-tool | none |
| `channel-repair` | Channel repair | Fix one-sided or phase-cancelled microphone recordings | local-tool | none |
| `silence-detection` | Silence detection | Find leading, trailing and long internal silences | local-tool | none |
| `voice-synthesis` | Voice synthesis | Synthesize speech with a local or authorized voice engine | optional-integration | none |
| `podcast-master` | Podcast master | Export a podcast master with consistent format and loudness | local-tool | none |
| `audiogram` | Audiogram | Render a waveform video from audio for social sharing | local-tool | none |
| `pronunciation-guide` | Pronunciation guide | List names and terms with phonetic guidance | reasoning | none |
| `listening-plan` | Listening check plan | Specify sections to listen to for clipping and artefacts | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Source audio or video
- Target integrated loudness and true-peak ceiling:
  - Use the platform registry value when one is recorded.
  - Otherwise use the defaults: −16 LUFS integrated for spoken content, −1.5 dBTP true peak, 11 LU loudness range. These are labelled as defaults, not platform requirements.
- Music licence, from the asset ledger

## Procedure
1. Check rights:
   - Every voice needs consent.
   - Every music track must be cleared in the asset ledger.
   - Voice cloning or synthetic speech of a real person requires documented consent from that person.
2. Inspect the source with `ffprobe -v error -show_streams -of json <file>`: codec, sample rate, channels and duration. Confirm an audio stream exists.
3. Measure. Record the input integrated loudness (`input_i`), true peak (`input_tp`), loudness range (`input_lra`) and threshold:
   `ffmpeg -nostdin -i <src> -vn -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null -`
4. Normalize with two passes, feeding the measured values back in and writing to a **new** file:
   `ffmpeg -nostdin -n -i <src> -af loudnorm=I=-16:TP=-1.5:LRA=11:measured_I=<i>:measured_TP=<tp>:measured_LRA=<lra>:measured_thresh=<th>:offset=<off>:linear=true -ar 48000 -c:v copy -c:a aac <new>.mp4`
   For audio-only output, replace `-c:v copy` with `-vn` and pick a codec to match the container, such as `pcm_s16le` for `.wav`.
5. Re-measure the output. It passes when the integrated loudness is within ±1 LU of the target and the true peak is no more than 0.5 dB above the ceiling.
6. Music bed under speech: keep the music around 15–20 LU below the voice, or use sidechain ducking if it is available. Fade in and out over at least 0.5 s.
7. Listen-check, or ask the creator to listen to, the first 10 s, the loudest section and the end, for clipping, pumping or noise.

Optional integrations (voice synthesis) follow `references/integrations.md`, including approval binding for remote providers.

## Decision rules
- Never overwrite the source. Output names add a suffix such as `-norm`.
- Silence is better than unlicensed music.
- Don't remove or alter a guest's words without their approval.

## Output contract
Write `audio-report.md`. It contains:
- the source probe summary
- before and after measurements: integrated LUFS, true peak dBTP and LRA, each against the target
- the commands used
- the output file with its hash
- the rights checks
- the listening notes
- the status

## Acceptance
- The after-measurements meet the tolerance.
- The output exists and probes with an audio stream.
- The source hash is unchanged.
- The rights checks are complete.

## Failure handling
| Situation | Action |
|---|---|
| ffmpeg missing | Mark BLOCKED. Deliver the exact commands. |
| Measurement outside tolerance after one pass | Mark FAIL. Report both measurements. Suggest checking clipping or very short duration. |
