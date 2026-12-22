---
name: signup-pipeline-review
description: >
  This skill should be used when a BoxStat administrator asks to "review the signup
  funnel", "check new leads", "who needs a follow-up", "why aren't signups
  converting", "work the pipeline", or wants to turn new family signups into tryouts
  and enrollments.
metadata:
  version: "0.1.0"
---

# Signup pipeline review

Show an administrator where new families drop off between signing up and enrolling, and help them act on the leads that need attention.

## Read the funnel

1. Call `boxstat_context`.
2. Call `boxstat_get_signup_funnel` (default: last 90 days). It returns counts and rates only: signed up, tryout booked, tryout completed, enrolled, with weekly cohorts, sources and conversion by recommended team.
3. Name the biggest drop between two steps, with both numbers and the range. Compare the most recent weeks with the earlier ones only when the cohort sizes are large enough to mean something; say when they are too small.
4. Say what the funnel leaves out: test signups are excluded, and recent cohorts have had less time to convert.

For money, use `boxstat_get_revenue_payment_analytics`. The funnel never contains payment totals.

## Read the leads

Call `boxstat_list_crm_pipeline` for leads and conversation health. It carries no contact details or message bodies. Before saying whether BoxStat is already following up with someone, read `boxstat_get_people_automation_status`; before a manual touch on one family, read `boxstat_get_boxy_follow_up_activity`.

Sort what needs the administrator into three short lists:

- **No next step:** leads with nothing scheduled.
- **Stalled:** signed up or booked a tryout some time ago with no progress.
- **Ready:** tryout completed and not yet enrolled.

## Act, when asked

Offer these only for the leads the administrator picks, using the tools the connection offers:

- `boxstat_prepare_set_lead_next_step` to set a next step and a due date.
- `boxstat_prepare_update_lead_stage` to move a lead between New, Try Out and Lost. "Enrolled" follows a real enrollment and is never set by hand. Moving a lead to Lost stops BoxStat's automatic follow-ups for it, so confirm that is intended.
- `boxstat_prepare_send_lead_follow_up` to send one short, warm follow-up. Draft it in the club's voice, show it to the administrator before preparing it, and send it once. Text messages go only to families with documented consent. A follow-up that is queued is "queued", not "sent".

Report each change from its receipt. Consent settings stay in the BoxStat dashboard. Enrolling a family, taking a payment or offering a discount is not part of this skill: point to the program's page or the family's page in BoxStat.
