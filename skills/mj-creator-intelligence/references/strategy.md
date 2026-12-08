# Plan a content portfolio

## Use when
The creator needs a content strategy, a series plan, a posting cadence or a calendar.

<!-- capabilities:begin (generated) -->
## Capabilities
| ID | Capability | What it does | Mode | Approval |
|---|---|---|---|---|
| `goal-metrics` | Goal to metric mapping | Turn goals into metrics with definitions and denominators | reasoning | none |
| `north-star` | North-star metric | Select one primary metric that reflects creator value | reasoning | none |
| `portfolio-roles` | Portfolio roles | Balance anchor, timely, derivative and community pieces | reasoning | none |
| `backlog-priority` | Backlog prioritization | Order the idea backlog by value against effort | local-tool | none |
| `capacity-math` | Capacity math | Compare planned hours with available hours | reasoning | none |
| `timezone-calendar` | Timezone calendar | Assign backlog items to slots in an IANA timezone with UTC offsets | local-tool | none |
| `dst-flagging` | Daylight-saving flagging | Flag slots in a daylight-saving gap or overlap | local-tool | none |
| `blackout-dates` | Blackout dates | Keep holidays and personal dates free of scheduled work | local-tool | none |
| `buffer-allocation` | Buffer allocation | Reserve unscheduled capacity for reshoots and approvals | reasoning | none |
| `series-architecture` | Series architecture | Sequence episodes with arcs and dependencies | reasoning | none |
| `platform-mix` | Platform mix | Decide which platforms get which content and why | reasoning | none |
| `cadence-hypothesis` | Cadence hypothesis | Propose a posting rhythm as a testable hypothesis with review date | reasoning | none |
| `exit-criteria` | Exit criteria | Define results that continue, change or stop a series | reasoning | none |
| `quarterly-review` | Quarterly strategy review | Review results against metrics and update the plan | reasoning | none |
| `output-scenarios` | Output scenarios | Plan best, base and worst cases under capacity changes | reasoning | none |
| `milestone-roadmap` | Milestone roadmap | Lay out milestones with dependencies and dates | reasoning | none |
| `strategy-risks` | Strategy risk register | Record risks such as burnout or dependence on one platform | reasoning | none |
<!-- capabilities:end -->

## Inputs
- Goals. Convert each into a measurable outcome, for example "returning viewers share" rather than "grow".
- Ranked opportunities from `opportunity-matrix.md`, when available
- Production capacity: hours per week and pieces per week
- Platforms
- Timezone, as an IANA name
- Blackout dates
- Budget

## Procedure
1. Map each goal to:
   - one primary metric, with its exact definition and denominator
   - one or more leading indicators
   - a review date
2. Classify candidate pieces by role:
   - **anchor**: deep, evergreen
   - **pulse**: timely
   - **bridge**: repurposed or derivative
   - **community**: interactive
   Choose a mix that fits capacity. When capacity is unclear, start with one anchor per cycle and derivatives drawn from it.
3. Prioritize by value against effort. Use the opportunity scores when they exist. When they don't, apply the same criteria and disclose the weights.
4. Build the calendar:
   - Never schedule more pieces per week than capacity allows.
   - Skip blackout dates.
   - Express every slot in local time with its UTC offset, as ISO 8601 `YYYY-MM-DDTHH:MM+05:30`.
   - Flag slots that fall in a daylight-saving gap or overlap.
5. Add a buffer: by default, 20% of capacity is left unscheduled for reshoots and approvals.
6. State exit criteria: what result at the review date continues, changes or stops each series.

## Decision rules
- Every posting time is a hypothesis unless the creator's own analytics support it. Say which applies.
- Don't schedule publishing actions. The calendar is a plan. Publishing happens only through the publishing module, with approval.
- Capacity overrides ambition. If the goals require more output than capacity allows, show the gap and offer options.

## Output contract
Write `strategy.md`. It contains:
- a goals-to-metrics table
- a portfolio mix with rationale
- a prioritized backlog
- a calendar table with columns id, title, role, platform, local time and UTC time
- capacity math: planned hours against available hours
- review dates and exit criteria

## Acceptance
- No week exceeds capacity.
- All times carry an offset.
- Every metric has a definition and a denominator.
- Blackout dates are respected.

## Failure handling
| Situation | Action |
|---|---|
| Timezone unknown | Ask once. Otherwise mark the calendar BLOCKED and deliver only the backlog. |
