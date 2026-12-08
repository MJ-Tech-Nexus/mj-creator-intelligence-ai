# Maintain verified platform knowledge

## Use when
Any module needs a platform fact, such as:
- character limits and allowed file formats
- aspect ratios and maximum durations
- caption formats
- disclosure, sponsorship and monetization rules
- scheduling features

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `fact-verify` | Official fact verification | Verify one platform fact against official documentation with URL and date | web-verified | none |
| `staleness-audit` | Staleness audit | Flag recorded platform facts older than the freshness threshold | local-tool | none |
| `limit-capture` | Limit capture | Record machine-checkable field limits as constraints for later checks | web-verified | none |
| `format-spec` | Upload format specification | Record accepted containers, codecs, resolutions and frame rates | web-verified | none |
| `surface-duration-rules` | Surface aspect and duration rules | Record aspect ratios and duration limits per surface such as feed, short or story | web-verified | none |
| `caption-support` | Caption format support | Record accepted caption formats and language tagging per platform | web-verified | none |
| `disclosure-rules` | Disclosure rules | Record paid partnership and synthetic media disclosure requirements | web-verified | none |
| `monetization-eligibility` | Monetization eligibility | Record official partner programme eligibility criteria | web-verified | none |
| `policy-summary` | Community guideline summary | Summarize official policy categories relevant to the plan | web-verified | none |
| `regional-variance` | Regional variance | Record where platform rules differ by country or region | web-verified | none |
| `ui-overlay-zones` | UI overlay zones | Record where official guidance says interface elements cover content | web-verified | none |
| `native-scheduling` | Native scheduling features | Record whether native scheduling or premieres are officially supported | web-verified | none |
| `api-capability-map` | API capability map | Record official API publishing and analytics capabilities and auth needs | web-verified | none |
| `family-catalog` | Platform family catalog | Map a platform to its family and official documentation entry points | reasoning | none |
| `source-conflict` | Source conflict resolution | Resolve disagreeing sources by officialness and recency while recording both | web-verified | none |
| `platform-change-log` | Platform change log | Record what changed between verifications | web-verified | none |
| `child-directed-rules` | Child-directed content rules | Record made-for-kids designation requirements per platform | web-verified | none |
<!-- capabilities:end -->

## Inputs
- Platform names and regions in scope
- The specific facts the current task needs
- Any existing `platform-registry.json`

## Procedure
1. Load the existing registry. For each entry the task needs, compute its age from `verified_on`. Entries older than 90 days, or older than the user's stated threshold, are **STALE**.
2. For missing or stale facts, consult the platform's **official** sources: help centre, developer documentation, policy pages or official creator blog.
   - If web access is unavailable, mark the fact BLOCKED. Do not fill it from memory.
3. Record one entry per platform and region. Each entry contains:
   - the exact HTTPS source URL
   - the verification date
   - `constraints`, holding machine-checkable limits with field-based keys such as `title_max_chars`, `description_max_chars`, `tags_max_items`, `tags_item_max_chars`, `max_duration_seconds` and `aspect_ratios`
   - `notes`, holding policy text summarized in your own words
4. When sources disagree, keep the most recent official one, and note the conflict in `notes`.
5. Never infer ranking weights or private algorithm behaviour. Describe only what the platform publishes.

## Decision rules
- Third-party blogs can suggest what to verify. They are never the recorded source.
- A limit recorded without a source URL and date does not exist for checking purposes. Treat such checks as UNVERIFIED.
- Region matters: record `global` only when the source says the rule applies everywhere.

## Output contract
Write `platform-registry.json`:
```json
{"entries":[{"platform":"","region":"global","source_url":"https://","verified_on":"YYYY-MM-DD",
  "constraints":{"title_max_chars":0},"notes":""}]}
```
Discovery, repurposing and publishing read these entries. A metadata field passes a check only if its limit appears in `constraints`.

## Acceptance
- Every entry has a platform, a region, an HTTPS official URL and a valid past date.
- Every stale entry is either re-verified or explicitly flagged as stale in the report.
- No fact is presented without its source.

## Failure handling
| Situation | Action |
|---|---|
| The official page cannot be reached | Mark BLOCKED. Keep the previous entry flagged STALE. |
| Facts are ambiguous | Mark REVIEW and quote the relevant sentence, with the URL. |
