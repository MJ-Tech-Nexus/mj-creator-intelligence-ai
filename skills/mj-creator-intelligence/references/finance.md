# Calculate creator economics

## Use when
Budgeting, pricing sponsorships, calculating ROI or cost per piece, or tracking project profitability.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `currency-validation` | Currency validation | Require ISO currency codes and avoid mixing currencies | reasoning | none |
| `contribution` | Contribution | Calculate revenue minus direct costs | local-tool | none |
| `cost-per-output` | Cost per output | Divide costs by number of outputs | local-tool | none |
| `roi` | Return on investment | Calculate ROI and report undefined when cost is zero | local-tool | none |
| `margin` | Margin | Calculate margin and report undefined when revenue is zero | local-tool | none |
| `cost-classes` | Cost classes | Separate one-off and recurring costs | reasoning | none |
| `cash-status` | Cash status | Separate received cash from pending or promised revenue | reasoning | none |
| `time-value` | Creator time value | Show the creator's time at a stated hourly value | local-tool | none |
| `sponsor-floor` | Sponsor price floor | Compute the minimum sponsorship price from costs and time | local-tool | none |
| `sensitivity` | Sensitivity analysis | Show results under revenue and cost changes | local-tool | none |
| `break-even` | Break-even | Compute break-even revenue or output count | local-tool | none |
| `fx-documentation` | Exchange rate documentation | Convert currencies only with a stated rate, source and date | reasoning | none |
| `budget-variance` | Budget variance | Compare planned with actual spending | local-tool | none |
| `revenue-mix` | Revenue mix | Show revenue shares by source and concentration | local-tool | none |
| `finance-exclusions` | Finance exclusions | Disclose taxes, fees and other excluded items | reasoning | none |
| `option-optimizer` | Resource option optimizer | Choose execution options that maximise quality within budget and time | local-tool | none |
<!-- capabilities:end -->

## Inputs
- Currency, as an ISO 4217 code
- Revenue items, each with its source and period
- Cost items, each with category, period and whether it is one-off or recurring
- Number of outputs produced
- Exchange rates with their source and date, if more than one currency is involved

## Procedure
1. Validate the inputs. Every amount must be finite and non-negative, the output count must be greater than zero, and the periods must align.
2. Never mix currencies. Convert using a stated rate, giving its source and date, or report each currency separately.
3. Calculate:
   - **contribution** = revenue − direct costs
   - **cost per output** = costs ÷ outputs
   - **ROI %** = (revenue − cost) ÷ cost × 100. Undefined when cost is 0; report "n/a", not infinity.
   - **margin %** = (revenue − cost) ÷ revenue × 100. Undefined when revenue is 0.
4. Separate:
   - one-off from recurring costs
   - cash received from revenue that is pending or promised
   - the creator's own time, which is shown separately at the creator's stated hourly value, if one was given
5. **Sponsorship pricing support.** Show the cost floor (production cost plus a time value) and any rate benchmarks only from cited, dated sources. Present a range, not a guarantee.
6. **Sensitivity.** Show how ROI changes when revenue moves ±20% and when costs move +20%.
7. List exclusions: taxes, platform fees not supplied, payment delays and currency risk.

## Decision rules
- Not tax or investment advice. Recommend a qualified accountant for tax treatment.
- Never project income as certain. Label forecasts as scenarios with stated assumptions.
- Keep figures reproducible. Show every formula and input.

## Output contract
Write `finance-report.md`. It contains:
- the currency
- the input tables for revenue and costs, with sources and periods
- the calculations with their formulas
- results for contribution, cost per output, ROI and margin
- the sensitivity table
- exclusions
- assumptions
- the status

## Acceptance
- Recomputing from the inputs gives the same figures.
- Only one currency appears per table unless conversion is documented.
- Undefined ratios are shown as n/a.

## Failure handling
| Situation | Action |
|---|---|
| Missing period or currency | Ask the user. Do not assume. Mark BLOCKED until supplied. |
