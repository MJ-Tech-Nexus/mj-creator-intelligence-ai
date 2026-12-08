# Manage creative provenance

## Use when
Media, music, fonts, images, footage or likenesses enter a project, or before any render or publish.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `file-hashing` | File inventory and hashing | List every asset with size and SHA-256 | local-tool | none |
| `licence-capture` | Licence capture | Record licence and source for each asset | reasoning | none |
| `licence-terms` | Licence key terms | Extract commercial use, attribution, modification and territory terms | reasoning | none |
| `release-tracking` | Release tracking | Track model, location and property releases | reasoning | none |
| `clearance-status` | Clearance status | Mark each asset cleared or quarantined with reasons | local-tool | none |
| `quarantine-gate` | Quarantine gate | Keep unknown-rights assets out of publishable deliverables | reasoning | none |
| `derivative-lineage` | Derivative lineage | Record which inputs each output was made from | local-tool | none |
| `original-integrity` | Original integrity check | Re-hash originals to prove they were not modified | local-tool | none |
| `attribution-text` | Attribution text | Compile required credits for the description | reasoning | none |
| `ai-asset-provenance` | AI asset provenance | Record generator, terms and commercial permission for AI-made assets | reasoning | none |
| `duplicate-files` | Duplicate file detection | Find identical files by hash | local-tool | none |
| `licence-expiry` | Licence expiry tracking | Track licence terms and expiry dates | reasoning | none |
| `orphan-rights` | Orphan rights entries | Find rights records with no matching file | local-tool | none |
| `naming-convention` | Naming convention | Define folder structure and file naming | reasoning | none |
| `music-cue-sheet` | Music cue sheet | List each music use with timing and licence | reasoning | none |
| `font-licence` | Font licence check | Check font licences for embedding and commercial use | reasoning | none |
<!-- capabilities:end -->

## Inputs
- The project assets folder
- Each asset's licence or terms, its source (URL, purchase record or "own capture"), and its consent records for identifiable people, locations or brands

## Procedure
1. Inventory every file. Skip hidden and system files. Record for each:
   - relative path
   - size in bytes
   - SHA-256 hash, for example `certutil -hashfile <file> SHA256` on Windows or `sha256sum <file>` elsewhere
2. Record a `license` and a `source` for each asset, and the licence's key terms:
   - commercial use allowed or not
   - attribution required or not
   - modification allowed or not
   - territory and term
3. Record consent for identifiable people as one of:
   - `true`, with the reference to the release
   - `"not-required"`, with a reason
   - `false` or unknown
4. Set the status:
   - **cleared**: a licence, a source, and consent of `true` or `"not-required"`
   - **quarantined**: anything else, with the reasons listed
5. Track derivatives. Every rendered or edited output records `derived_from`, the hashes of its inputs, so the rights of the inputs carry through.
6. Re-hash the originals at the end of production to prove they were not modified.

## Decision rules
- Unknown rights mean quarantine. Quarantined assets may be used in private drafts but never in deliverables marked for publication.
- "Found on the internet", "free wallpaper" and "no copyright music" without a licence text all count as unknown.
- AI-generated assets record the tool and its terms of use, and whether the output may be used commercially.
- Attribution obligations are copied into the publishing metadata checklist.

## Output contract
Write `asset-ledger.json`:
```json
{"generated_utc":"","assets":[{"path":"","bytes":0,"sha256":"","license":"","source":"","consent":true,
 "terms":{"commercial":true,"attribution":"","modification":true},"derived_from":[],"status":"cleared","reasons":[]}],
 "cleared":0,"quarantined":0}
```

## Acceptance
- Every file in the project assets folder appears exactly once.
- Every hash is 64 hexadecimal characters.
- Every quarantined item lists reasons.
- The originals' hashes are unchanged after production.

## Failure handling
| Situation | Action |
|---|---|
| Hash mismatch on an original | Mark FAIL. Stop and report it immediately. |
| Missing licence for a needed asset | Mark BLOCKED. Suggest licensed or original alternatives. |
