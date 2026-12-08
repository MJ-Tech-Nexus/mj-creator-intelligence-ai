# Optimize discoverability

## Use when
Drafting titles, descriptions, chapters, tags, hashtags, keywords or search-oriented metadata.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `topic-intent` | Topic intent | State the searcher's problem in their words | reasoning | none |
| `term-sourcing` | Term sourcing | Collect terms only from supplied data, observed suggestions or the script | reasoning | none |
| `title-variants` | Title variants | Write titles on outcome, curiosity and specificity principles | reasoning | none |
| `description-structure` | Description structure | Write value summary, chapters, credits, disclosures and links | reasoning | none |
| `chapter-list` | Chapter list | Create timestamped chapters within content duration | reasoning | none |
| `tags-hashtags` | Tags and hashtags | Choose few relevant tags and hashtags | reasoning | none |
| `metadata-limits` | Metadata limit check | Check field lengths against recorded platform limits | local-tool | none |
| `stale-limit-flag` | Stale limit flag | Mark checks based on outdated platform facts for review | local-tool | none |
| `credits-section` | Credits section | Include required attributions in metadata | reasoning | none |
| `disclosure-placement` | Disclosure placement | Place sponsor and synthetic media disclosures in metadata | reasoning | none |
| `snippet-preview` | Snippet preview | Check what the first lines show before truncation | reasoning | none |
| `thumbnail-title-pairing` | Thumbnail and title pairing | Make title and thumbnail complement rather than repeat | reasoning | none |
| `playlist-structure` | Playlist structure | Organise videos into playlists or collections | reasoning | none |
| `next-watch-path` | Next-watch path | Plan end screens and next-video links | reasoning | none |
| `clickbait-check` | Clickbait check | Verify the title promise is fulfilled by the content | reasoning | none |
| `accessible-metadata` | Accessible metadata | Make chapter titles descriptive and link labels clear | reasoning | none |
| `title-overlap` | Title overlap check | Find own titles competing for the same intent | reasoning | none |
<!-- capabilities:end -->

## Inputs
- The script or summary
- Target platform and region
- Current constraints from `platform-registry.json`
- Supplied search data, if any: the creator's search console, platform search suggestions they observed, or analytics

## Procedure
1. State the **topic intent**: the problem or desire a searcher has, in their words, in the target language.
2. Collect terms only from:
   - supplied data
   - observed platform suggestions, with date and region
   - the script itself
   Record where each term came from.
3. Draft three title variants, each built on a different principle:
   - outcome
   - curiosity, without deception
   - specificity, using numbers or names
   Every title must be delivered by the content.
4. Write the description:
   - The first two lines summarise the value.
   - Then chapters, with timestamps that match the script or edit.
   - Then sources and credits, including attributions from the asset ledger.
   - Then disclosures for sponsors and AI use, where required.
   - Then the call to action and links.
5. Tags and hashtags: few and relevant. No unrelated trending tags.
6. Check limits:
   - Compare every field's length against the platform registry's `constraints`, using `title_max_chars`, `description_max_chars`, `tags_max_items` and so on.
   - Where the registry has no limit, mark the field UNVERIFIED rather than assuming one.
   - Where the registry entry is stale, mark it REVIEW.
7. Accessibility: chapter titles are descriptive, and links have clear labels.

## Decision rules
- Never invent search volumes, competition scores or ranking factors. When no data exists, say "no volume data available".
- No clickbait the content doesn't fulfil, no keyword stuffing, and no misleading use of other creators' names or brands.
- Character counts are Unicode code points. Note that platforms may count emoji or combining marks differently.

## Output contract
Write `discovery.md`. It contains:
- topic intent
- a term sources table
- title variants with rationale
- the description
- chapters
- tags and hashtags
- a limit-check table with columns field, length, limit, source date and result
- the status

## Acceptance
- Every term has a recorded source.
- All length checks show PASS, or state UNVERIFIED or REVIEW explicitly.
- Chapter timestamps fall within the content's duration.

## Failure handling
| Situation | Action |
|---|---|
| Platform limits not recorded | Request a platform module run, and mark the affected checks BLOCKED or UNVERIFIED. |
