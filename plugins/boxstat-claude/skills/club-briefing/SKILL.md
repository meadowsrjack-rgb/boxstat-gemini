---
name: club-briefing
description: >
  This skill should be used when a BoxStat administrator asks for a "club briefing",
  "weekly briefing", "Monday report", "how is the club doing", "what needs my
  attention this week", or a regular summary of schedule, attendance, enrollment and
  money for their club.
metadata:
  version: "0.1.0"
---

# Club briefing

Produce a short, accurate briefing of one club for its administrator, from BoxStat records only. This skill reads; it changes nothing.

## Gather

1. Call `boxstat_context`. Stop if the account is not an administrator's, and say the briefing needs an administrator connection.
2. Read, using whichever of these tools the connection offers (skip any it does not, and say what was left out):
   - `boxstat_list_events` for the next 7 days.
   - `boxstat_get_attendance_rsvp_analytics` for the last 7 days.
   - `boxstat_get_enrollment_program_health` for enrollments that are pending, in grace, paused or about to expire.
   - `boxstat_get_upcoming_payments` for families charged soon and charges that are due or overdue.
   - `boxstat_get_revenue_payment_analytics` for the last 30 days.
   - `boxstat_get_signup_funnel` for the last 30 days.
3. Use the person's stated week if they gave one. Otherwise use the next 7 days for the schedule and say which dates that covers.

## Write

Lead with the two or three things that need a decision this week. Then give one short section each for **This week**, **Attendance**, **Enrollment**, **Money** and **New families**.

- Use the numbers the tools returned, with their date range. Never estimate, average across tools or fill a gap.
- Money arrives in minor units (cents for USD): convert before showing it. Net cash flow is collected minus refunded for the period, not bank balance or accounting revenue.
- A missing RSVP is "no reply recorded", never "not coming".
- An event with no stored time zone has an unknown zone. Say so.
- Name teams and programs. Leave individual families and players out unless the person asks who.
- Keep it to what fits on one screen. When a result also appears as a card under the reply, do not repeat every row.

## Offer the next step

End with at most three concrete follow-ups the person could ask for, such as "Remind the families with an overdue charge" or "Show who has not replied for Saturday's game". Do not start any of them unasked. Changes go through the `boxstat` skill's rules: routine changes return a receipt, and anything touching money, billing or enrollment waits for the administrator's Apply on the review card.

If the person asks for the briefing on a schedule, set that up with Claude's own scheduling, and tell them each run needs the BoxStat connection to still be signed in.
