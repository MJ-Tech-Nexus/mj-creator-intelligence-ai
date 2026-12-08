# Identify evidence-backed opportunities

## Use when
The creator asks what to make next, which niche or trend to pursue, or how to fill gaps in a series.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `evidence-collection` | Dated evidence collection | Collect public or supplied signals with source, date and region | web-verified | none |
| `search-suggestion-capture` | Search suggestion capture | Record observed search suggestions with the date and region seen | web-verified | none |
| `comment-mining` | Comment demand mining | Extract recurring questions and requests from supplied comments | reasoning | none |
| `gap-analysis` | Content gap analysis | Compare demand evidence with existing coverage to find gaps | reasoning | none |
| `own-catalogue-audit` | Own catalogue audit | Identify the creator's strongest topics from their own analytics export | local-tool | none |
| `seasonality-map` | Seasonality map | Map recurring events and festivals relevant to the locale | reasoning | none |
| `trend-recency` | Trend recency test | Label interest as trending only with observations from the last 30 days | web-verified | none |
| `differentiation-angle` | Differentiation angle | State what the creator adds through access, expertise or format | reasoning | none |
| `weighted-scoring` | Weighted opportunity scoring | Rank ideas with disclosed weights and min-max normalised criteria | local-tool | none |
| `risk-screen` | Opportunity risk screen | Screen ideas for rights, safety and reputation risk | reasoning | none |
| `effort-estimate` | Effort estimate | Estimate production hours per idea from the capacity profile | reasoning | none |
| `evidence-labelling` | Evidence labelling | Label each idea supported, hypothesis or rejected | reasoning | none |
| `demand-test` | Demand validation test | Design a cheap test that confirms demand before full production | reasoning | none |
| `series-potential` | Series potential | Judge whether an idea can sustain several episodes | reasoning | none |
| `shelf-life` | Shelf-life classification | Classify ideas as evergreen or timely with stated decay assumptions | reasoning | none |
| `collaboration-fit` | Collaboration fit | Identify complementary creators from supplied lists with fit reasons | reasoning | none |
| `sponsor-category-fit` | Sponsor category fit | Identify sponsor categories aligned with pillars and the avoid list | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Creator pillars and constraints, taken from `creator-passport.json` when it exists
- Region and language
- Supplied evidence: own analytics exports, comments, search console data, competitor lists
- Permission to search the web

## Procedure
1. Collect evidence items. Each item records:
   - source, which is a URL or a file name
   - date observed
   - what it shows
   - region
   Discard anything without a date.
2. Group the evidence into candidate opportunities. Each opportunity gets a one-line audience need: who wants what, and why now.
3. Score each opportunity from 1 to 5 on the criteria below, and explain each score in one short clause:

   | Criterion | What it measures | Direction |
   |---|---|---|
   | demand evidence | Strength and recency of the evidence | Higher is better |
   | fit | Match with the creator's pillars and skills | Higher is better |
   | differentiation | What the creator can add that existing content lacks | Higher is better |
   | freshness | Time sensitivity | Higher is better |
   | effort | Production cost | Lower is better |
   | risk | Rights, safety and reputation exposure | Lower is better |

4. Compute a weighted score:
   - Use the creator's weights if given.
   - Otherwise use demand 3, fit 3, differentiation 2, freshness 1, effort 2 (inverted), risk 2 (inverted).
   - Min-max normalise each criterion across the candidates, so scores are relative to this list.
5. Rank the opportunities, then label each one:
   - **SUPPORTED**: two or more independent dated sources
   - **HYPOTHESIS**: one source, or only indirect signals
   - **REJECTED**: risk too high, or no fit

## Decision rules
- Never state search volumes, view counts or growth rates that you did not observe in a cited source.
- "Trending" requires a dated observation from the last 30 days. Otherwise call it "recurring interest".
- Prefer opportunities where the creator has first-hand experience or access.

## Output contract
Write `opportunity-matrix.md`. It contains:
- an evidence table with columns id, source, date, region and finding
- a scoring table with each criterion score, the weights, the weighted score, the rank and the label
- the top three opportunities, each with a validation experiment (for example "publish one short and compare saves per view against your median")

## Acceptance
- Every SUPPORTED item cites at least two dated sources.
- The weights are disclosed.
- No numbers lack a source.
- At least one experiment is proposed for each HYPOTHESIS that is kept.

## Failure handling
| Situation | Action |
|---|---|
| No web access and no supplied data | Produce a brainstorm explicitly labelled HYPOTHESIS. Name the evidence that would confirm each idea. |
