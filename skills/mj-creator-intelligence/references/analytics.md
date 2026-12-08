# Measure and learn from actual data

## Use when
Interpreting performance exports, comparing content, explaining changes, or designing experiments.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `data-validation` | Data validation | Check date ranges, duplicates, missing values and partial periods | local-tool | none |
| `metric-definitions` | Metric definitions | Define each metric with numerator and denominator | reasoning | none |
| `pooled-rates` | Pooled rates | Aggregate rates as summed numerators over summed denominators | local-tool | none |
| `baseline-median` | Baseline median | Compare items against the creator's own median | local-tool | none |
| `like-for-like` | Like-for-like comparison | Compare at the same age, format and platform | reasoning | none |
| `observed-vs-hypothesis` | Observed versus hypothesis | Separate observed results from explanations | reasoning | none |
| `experiment-design` | Experiment design | Define variable, metric, sample, stopping rule and decision | reasoning | none |
| `significance-test` | Significance test | Test the difference between two proportions | local-tool | none |
| `sample-size` | Sample size | Estimate the sample needed to detect a given lift | local-tool | none |
| `retention-reading` | Retention reading | Interpret retention curves from exported data | reasoning | none |
| `traffic-mix` | Traffic source mix | Break down views by traffic source with shares | local-tool | none |
| `age-cohorts` | Age-matched cohorts | Compare content at the same number of days since publish | local-tool | none |
| `outlier-flag` | Outlier flag | Flag unusual results using interquartile range | local-tool | none |
| `dashboard-spec` | Dashboard specification | Specify KPI dashboards with definitions and refresh cadence | reasoning | none |
| `learning-log` | Learning log | Record decisions and learnings from each experiment | reasoning | none |
| `aggregate-privacy` | Aggregate privacy | Report only aggregates and never individual viewer data | reasoning | none |
| `experiment-readout` | Experiment readout | Report experiment results with a clear decision | local-tool | none |
<!-- capabilities:end -->

## Inputs
- Analytics exports (CSV or screenshots) with the date range, timezone and platform
- Metric definitions as the platform defines them
- The question being asked

## Procedure
1. **Validate the data:**
   - date range and timezone
   - duplicate rows
   - missing values
   - totals against the platform summary, where available
   - partial periods, such as content published mid-range
   Record every exclusion with its reason.
2. **Define metrics with denominators.** For example:
   - click-through = clicks ÷ impressions
   - engagement rate = engagements ÷ views, stating which engagements count
   - average view percentage = watch time ÷ (views × duration)
3. **Aggregate correctly.** Use pooled rates: sum of numerators ÷ sum of denominators. Never average percentages across items with different denominators. Report n for every figure.
4. **Compare like with like:** the same age window since publish, the same format and the same platform. Show the creator's own median as the baseline.
5. **Interpret cautiously:**
   - Distinguish **observed** results ("A had 2.1% CTR against a 1.4% median, n=12 videos") from **hypotheses** ("the thumbnail change may have contributed").
   - Small samples get wide caveats.
   - Correlation is not causation.
6. **Experiments.** For each hypothesis, design a test with:
   - one variable changed
   - the success metric and the minimum sample or duration
   - a stopping rule
   - what result would change the decision
   Use platform-native A/B tools only where the registry confirms they exist.

## Decision rules
- Never fabricate or extrapolate numbers that are not in the data. If a metric is unavailable, say so.
- Never claim to know platform ranking causes.
- Protect privacy: report aggregates only, with no individual viewer data.

## Output contract
Write `analytics-report.md`. It contains:
- the data sources and validation log
- metric definitions
- a results table with numerator, denominator, rate and n
- comparisons against the baseline
- observed findings and hypotheses, kept separate
- the experiment designs
- the limitations

## Acceptance
- Every rate shows its numerator and denominator.
- Exclusions are logged.
- Findings and hypotheses are separated.
- Each recommended change has an experiment or is explicitly low-risk.

## Failure handling
| Situation | Action |
|---|---|
| Data too sparse (fewer than 5 items in a comparison) | Report descriptively, mark conclusions REVIEW, and propose data collection. |
