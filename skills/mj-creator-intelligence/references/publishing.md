# Prepare authorized distribution

## Use when
Preparing to upload, post, schedule or premiere content on any platform.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `publish-preconditions` | Publish preconditions | Require passed QA, trust decision and metadata checks | reasoning | none |
| `platform-package` | Platform package | Assemble file, metadata, captions and settings per destination | reasoning | none |
| `approval-sheet` | Approval sheet | Show exact destination, content, visibility and time for approval | reasoning | required |
| `approval-record` | Approval record | Record who approved what, when and its exact scope | reasoning | required |
| `manual-steps` | Manual publish steps | Give step-by-step instructions for the platform's own interface | reasoning | none |
| `automation-gate` | Automation gate | Allow API posting only with explicit request, secure credentials and approval | reasoning | required |
| `release-times` | Release times | Express publish times in local time with offset and UTC | local-tool | none |
| `visibility-control` | Visibility control | Set private, unlisted, public or scheduled visibility with approval | reasoning | required |
| `audience-designation` | Audience designation | Set made-for-kids and age restriction designations correctly | reasoning | none |
| `post-publish-check` | Post-publish check | Verify the live post matches approved metadata and visibility | reasoning | none |
| `correction-flow` | Correction flow | Plan approved corrections after a mismatch | reasoning | required |
| `rollback-plan` | Rollback plan | Plan making content private or removing it with approval | reasoning | required |
| `cross-post-sequence` | Cross-post sequencing | Order and space releases across platforms | reasoning | none |
| `attribution-inclusion` | Attribution inclusion | Confirm required credits are in the published metadata | reasoning | none |
| `caption-attachment` | Caption attachment | Attach caption files per language at upload | reasoning | none |
| `publish-log` | Publish log | Record public URLs and verification results | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Deliverables that QA passed
- Governance decision of CLEAR or CLEAR WITH CONDITIONS
- Discovery metadata
- Target platforms and accounts
- Schedule with timezone
- Visibility: private, unlisted or public
- Audience settings, for example made-for-kids designations where the platform requires them

## Procedure
1. **Preconditions.** Confirm each of the following:
   - `qa-report.md` shows PASS for every file being published
   - `trust-ledger.md` is not BLOCK, and its conditions are met
   - the metadata limit checks pass
   If any of these is missing, stop with BLOCKED.
2. **Package per platform:**
   - file
   - title
   - description
   - tags
   - thumbnail
   - captions, with their language
   - visibility
   - category
   - disclosure toggles
   - schedule, in local time with offset and in UTC
   - end screens and links
3. **Present an approval sheet.** For each destination, show:
   - the exact account or channel
   - the platform
   - each file and its hash
   - the final metadata
   - the visibility
   - the publish time
   - irreversible effects, such as notifications to subscribers
4. Ask for explicit approval **per destination**. Record the approver, the timestamp and the exact scope approved.
5. **Default to manual publishing.** Give the creator a step-by-step checklist for the platform's own interface. Use an API or automation only if all of these hold:
   - the creator asked for it
   - credentials are supplied through a secure mechanism and never pasted into chat or files
   - approval explicitly covers automated posting
6. After the creator publishes, record the public URL, verify that the visibility and metadata match, and log it in `project-log.md`.

## Decision rules
- No approval means no publish. Approval is specific to destination, content and time. Any change after approval requires re-approval.
- Never change the visibility of existing content, or delete it, without separate approval.
- Scheduling inside a platform counts as publishing and needs the same approval.

## Output contract
Write `publishing-plan.md`. It contains:
- the precondition results
- per-destination packages
- the approval sheet with an approval record, or PLANNED while awaiting approval
- the manual steps
- post-publish verification, with the URL and the checks

## Acceptance
- Every destination shows either an approval record or PLANNED.
- The file hashes match the QA report.
- Times include offsets.
- Nothing was published without a recorded approval.

## Failure handling
| Situation | Action |
|---|---|
| Account access is missing | Mark BLOCKED. Keep the plan. |
| Post-publish mismatch | Mark FAIL, and give the correction steps for the creator to approve. |
