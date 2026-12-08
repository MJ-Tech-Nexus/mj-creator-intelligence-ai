# Define a portable creator profile

## Use when
Onboarding a creator or brand, or when any later module needs voice, audience, language, budget or asset preferences that are not yet recorded.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `consent-capture` | Consent capture | Record consent date and permitted uses before any profile is stored | reasoning | required |
| `voice-fingerprint` | Voice fingerprint | Describe tone, vocabulary and sentence rhythm from the creator's own scripts or captions | reasoning | none |
| `pillar-definition` | Content pillar definition | Define three to five content pillars with clear scope boundaries | reasoning | none |
| `avoid-list` | Avoid list | Record topics, words and formats the creator refuses to use | reasoning | none |
| `language-profile` | Language profile | Record languages, scripts, BCP 47 tags and code-switching habits | reasoning | none |
| `evidence-graded-preferences` | Evidence-graded preferences | Keep observed preferences with evidence apart from inferred ones with confidence | reasoning | none |
| `brand-kit-register` | Brand kit register | Register palette, fonts, logo and intro or outro files with rights status | reasoning | none |
| `skill-inventory` | Creator skill inventory | Record production skills, equipment and software the creator actually has | reasoning | none |
| `capacity-profile` | Capacity profile | Record weekly hours, shoot days and turnaround limits | reasoning | none |
| `budget-profile` | Budget profile | Record monthly budget, currency and the spend level that needs approval | reasoning | none |
| `collaborator-roles` | Collaborator roles | Record team roles and who may approve which actions | reasoning | none |
| `passport-validate` | Passport validation | Validate profile schema, consent, language tags and absence of secrets | local-tool | none |
| `passport-export` | Passport export | Produce a portable JSON copy of the profile for the creator | reasoning | none |
| `passport-delete` | Passport deletion | Delete the stored profile on request and confirm removal | reasoning | required |
| `revision-log` | Profile revision log | Track preference changes with date and reason | reasoning | none |
| `persona-boundary` | On-camera persona boundary | Define which personal details stay private such as location, family and routine | reasoning | none |
| `dna-drift-check` | Brand drift check | Compare recent content against pillars and tone to flag drift | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Explicit consent to store a profile, with the permitted uses (scope)
- Display name, which can be a pseudonym. Do not collect legal names, addresses or ID numbers.
- Languages as BCP 47 tags, for example `en`, `ta-IN`, `hi-IN`
- Home timezone as an IANA name
- Content pillars, tone descriptors, words and topics to avoid
- Target audience as described by the creator
- Monthly budget with an ISO 4217 currency
- Approved brand assets: logo, palette, fonts and intro or outro, each referenced by file path

## Procedure
1. Ask for consent first. If the creator declines, work only within this conversation and do not write the passport.
2. Collect only the fields the current objective needs, and mark the rest `null`.
3. Split preferences into two lists:
   - `observed`: the creator stated it, or it is visible in supplied work. Each item records the evidence.
   - `inferred`: your interpretation. Each item carries a confidence of `low`, `medium` or `high`.
4. Validate:
   - language tags and currency codes are well formed
   - the consent date is `YYYY-MM-DD`
   - no secrets, passwords or account tokens appear anywhere in the profile
5. Read the passport back to the creator as a summary and ask them to confirm or correct it.
6. Explain how to export the passport (it is plain JSON) and how to delete it (remove the file), and set `retention.delete_on_request` to `true`.

## Decision rules
- Never promote an inferred preference to observed without the creator confirming it.
- When later modules conflict with the passport, the creator's latest explicit instruction wins. Record the change in `revision_log`.
- Do not infer sensitive traits such as health, religion, politics or sexuality from content.

## Output contract
Write `creator-passport.json`:
```json
{"schema_version":"1.0","creator":{"display_name":""},"consent":{"granted":true,"date":"YYYY-MM-DD","scope":["planning"]},
 "languages":["en"],"timezone":"Asia/Kolkata","pillars":[],"tone":[],"avoid":[],"audience":{"description":""},
 "budget":{"currency":"INR","monthly":0},"brand_assets":{"palette":[],"fonts":[],"files":[]},
 "preferences":{"observed":[{"statement":"","evidence":""}],"inferred":[{"statement":"","confidence":"low"}]},
 "retention":{"delete_on_request":true},"revision_log":[]}
```

## Acceptance
- The file parses as a single JSON object.
- Consent is `true` and carries a date and a scope.
- Every observed preference has evidence, and every inferred preference has a confidence.
- No credentials are present.
- The creator has confirmed the summary. If they have not, mark the profile REVIEW.

## Failure handling
| Situation | Action |
|---|---|
| No consent | Mark BLOCKED for storage. Continue with in-session context only. |
| Conflicting answers | Record both and ask once. |
| Creator asks for deletion | Destructive and irreversible: list the exact file(s) to remove, say that deletion cannot be undone and offer an export first. Mark the deletion PLANNED and delete only after the creator confirms that specific list. Then verify the file is gone, report it, and stop using the profile. |
