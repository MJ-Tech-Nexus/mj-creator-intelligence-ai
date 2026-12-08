# Signature intelligence components

There are ten named components. Each one is a method that runs across modules, not an extra module. Everything a component needs is written below, so any host can apply it with ordinary reasoning plus a calculator. When local tools are present, use them to measure; when they are absent, compute by hand and show your working.

| Component | Modules | Produces |
|---|---|---|
| MJ Creator DNA | creator-dna | `creator-passport.json` |
| Opportunity Matrix | opportunity, strategy | `opportunity-matrix.md` |
| Audience Prism | audience | `audience-prism.md` |
| Creative Genome | narrative, repurposing | `script.md`, `content-genome.json` |
| Decision Cortex | all (routing), strategy | the decision record in each report |
| Cultural Compass | localization, community | `localization.md` |
| Resource Optimizer | production, quality, finance | the option plan in `production-report.md` and `qa-report.md` |
| Trust Ledger | governance, assets, publishing | `trust-ledger.md`, `asset-ledger.json` |
| Value Engine | finance | `finance-report.md` |
| Evolution Loop | analytics, strategy | `analytics-report.md` and the learning log |

## 1. MJ Creator DNA
A portable, consent-based profile of who the creator is and how they work.
- It stores only what the creator confirmed, or what is visible in their own material.
- Preferences fall into two kinds:
  - **observed**: with evidence
  - **inferred**: with a confidence of low, medium or high
- Inferred preferences never silently become facts.
- **Drift check.** Compare the last N pieces against the pillars and tone descriptors. Report each mismatch with the piece and the attribute involved.
- The creator owns the file: they can export it at any time, and delete it on request.

## 2. Opportunity Matrix
An idea × criteria grid backed by dated evidence.
- **Criteria:** demand evidence, fit, differentiation, freshness, effort (lower is better), risk (lower is better).
- **Normalisation:** across the candidates, x' = (x − min) / (max − min). If all values are equal, x' = 0.5. For lower-is-better criteria, use 1 − x'.
- **Score:** 100 × Σ wᵢ·x'ᵢ / Σ wᵢ. Disclose the weights. The scores rank ideas within this list only and do not predict performance.
- **Labels:**
  - SUPPORTED: two or more independent dated sources
  - HYPOTHESIS: one source, or only indirect signals
  - REJECTED: risk or fit fails

## 3. Audience Prism
Views one draft through two to four needs-based segments.
- **Segment attributes:** goal, prior knowledge, language and register, viewing context, objections. Each attribute is tagged *from data* (with its source) or *assumed*.
- **Walkthrough:** promise clarity → jargon → pacing → references → accessibility → objections.
- **Output:** a fit rating of strong, partial or weak per segment, citing the exact line or timestamp, plus one validation method per assumption.
- It is a simulation, never a claim about real viewer behaviour.

## 4. Creative Genome
The reusable DNA of one piece of content:
- promise
- hook variants
- timed beats, each with evidence
- key moments (start and end, with a reason)
- quotable lines
- data points with their sources
- the call to action

Versions for other formats are derived from the genome, not copied from the source. Each version records:
- which genome elements it uses
- what it changes (hook, length or composition) and why
- its lineage: the source hash and output hash

## 5. Decision Cortex
How the skill decides what to do, and records why.
1. **Route.** Match the request to module `triggers` and `goal` in `registry.json`. Keep the strongest matches, usually one or two modules.
2. **Expand.** Add any `depends_on` module whose output is missing. Ask the user before adding modules that bring only minor value.
3. **Order.** Run modules in dependency order.
4. **Gate.** List every action needing approval before starting. Use the capabilities marked `approval: required` in `capabilities.json`.
5. **Decide under trade-offs.** Write a decision record covering:
   - the options considered
   - the criteria and weights
   - the chosen option
   - the reason
   - the reversibility (easy, costly or irreversible)

   Irreversible options always need explicit approval.
6. **Stop rules.** When a required input, tool or approval is missing, mark the step BLOCKED and deliver the plan. Never guess past a gate.

## 6. Cultural Compass
Adapts content for a locale without stereotyping.
- **Formats.** Use `locales.json` for:
  - decimal and group separators, including Indian lakh/crore grouping
  - date order
  - currency symbol, its position and its ISO 4217 minor units
  - text direction

  Locales marked `formats: null` need native review.
- **Review dimensions.** `locales.json` → `cultural_review_dimensions` lists colour meaning, gestures, holidays, imagery, humour, maps, formality, advertising norms and accessibility.
- **Rules:**
  - Describe needs and contexts, never national character.
  - Keep claims and numbers identical across languages.
  - Sensitive topics need a native reviewer before publication.

## 7. Resource Optimizer
Chooses how to execute within budget, time and quality.
- **Model:** for each task, list options with cost, hours, a quality score from 0 to 10, availability and whether approval is needed.
- **Selection:** pick exactly one available option per task. Maximise Σ quality subject to Σ cost ≤ budget and Σ hours ≤ time.
  - Small problems: enumerate every combination.
  - Larger ones: keep only combinations that no other combination beats on cost, hours and quality at once.
  - Ties go to the cheaper, then the faster option.
- A task with no available option is BLOCKED. Report the cheapest way to unblock it.
- **Bias:** prefer local tools to paid providers at equal quality. Never call a paid provider without approval tied to that exact request.

## 8. Trust Ledger
One table of every trust issue across rights, privacy, claims, disclosure, security and regional rules.
- **Columns:** severity (critical, high, medium or low), location, finding, required action, owner, status.
- **Decision:**
  - **BLOCK** while any critical issue is open, or any high issue on rights or personal data.
  - **CLEAR WITH CONDITIONS** when only lower-severity issues remain and each has an owner.
  - **CLEAR** otherwise.
- Secrets are reported by type and location only. Their values are never shown.
- It flags risk and does not give legal advice.

## 9. Value Engine
Creator economics with every formula shown.
- **Core formulas:**
  - contribution = revenue − cost
  - cost per output = cost ÷ outputs
  - ROI % = (revenue − cost) ÷ cost × 100, or n/a when cost is 0
  - margin % = (revenue − cost) ÷ revenue × 100, or n/a when revenue is 0
- **Cash:** split received revenue from pending revenue.
- **Costs:** split one-off from recurring.
- **Revenue concentration (HHI)** = Σ shareᵢ². It ranges from 1/n (even across n sources) to 1 (a single source). Values above about 0.5 mean heavy dependence on one source.
- **Break-even outputs** for a one-off investment I = ⌈I ÷ ((revenue − recurring cost) ÷ outputs)⌉.
- **Sponsor floor per output** = cost ÷ outputs + (hours ÷ outputs) × hourly value.
- **Sensitivity:** revenue −20% and +20%, cost +20%, and the combined case of revenue −20% with cost +20%.
- Use one currency per table. Convert only with a stated rate, its source and its date.

## 10. Evolution Loop
Learn from actual results, one controlled change at a time.
1. **Measure.** Use pooled rates: Σ numerators ÷ Σ denominators, with n shown. Compare against the creator's own median, at the same age since publish.
2. **Flag outliers.** Q1 and Q3 by linear interpolation. Fences are Q1 − 1.5·IQR and Q3 + 1.5·IQR.
3. **Hypothesise.** Each hypothesis states one variable and one success metric.
4. **Size the test.** Per group, n = (z₁₋α/₂·√(2p̄(1−p̄)) + z₁₋β·√(p₁(1−p₁)+p₂(1−p₂)))² ÷ (p₂−p₁)², where p̄ = (p₁+p₂)/2.
   - For α = 0.05 and power 0.8: z = 1.95996 and 0.84162.
5. **Test** with a two-proportion z-test:
   - z = (p_B − p_A) ÷ √(p̂(1−p̂)(1/n_A + 1/n_B)), where p̂ is the pooled rate
   - p = 2·(1 − Φ(|z|))
   - report the 95% CI of the difference using unpooled standard errors
   - with fewer than 5 successes or failures in a group, call the result unreliable
6. **Decide and log.** Record the decision, the evidence and the next experiment. Significance proves cause only with random assignment.
