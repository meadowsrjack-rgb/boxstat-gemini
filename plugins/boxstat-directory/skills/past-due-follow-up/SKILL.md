---
name: past-due-follow-up
description: >
  This skill should be used when a BoxStat administrator asks "who hasn't paid",
  "who is past due", "chase overdue payments", "send payment reminders", "follow up
  on failed payments", or wants to work through families with an unpaid or overdue
  charge.
metadata:
  version: "0.1.0"
---

# Past-due follow-up

Help an administrator see which families owe money and send each a reminder they have approved. Nothing in this skill charges, refunds or changes billing.

## Find who owes

1. Call `boxstat_context`. This needs an administrator connection that can see finances.
2. Call `boxstat_get_upcoming_payments` for charges that are due or overdue and renewals coming soon.
3. If the connection offers `boxstat_get_people_recovery_queue`, read it too. It shows each family's state, the reason, and whether BoxStat's own follow-ups are already contacting them.
4. For a family the person asks about, read `boxstat_get_user_billing_overview`, and `boxstat_get_boxy_follow_up_activity` to see what has already been sent.

Present a short list: family (account holder's name), what is owed and for which program, how overdue, and what has already been sent. Group by how late. Do not show contact details; they arrive masked and are not needed.

Say plainly what the records do and do not prove. A saved "past due" is not a live Stripe check unless the result says it was verified live, and a family may have paid since.

## Decide before sending

Ask the administrator which families to remind, unless they already said. Leave out, and say why:

- a family BoxStat's own follow-ups contacted in the last few days,
- a family whose follow-ups are paused or marked as needing the administrator,
- anyone the person says they have spoken to.

Never decide for the administrator that a family should be removed, paused or charged.

## Send reminders

For each chosen family, call `boxstat_prepare_send_past_due_reminder` if the connection offers it. One call is one reminder to one account holder, with a secure link to pay or update their card. It never charges anyone.

- A reminder reaches a real family. Send only the ones the administrator named, once each.
- Use the default channel. Add a text message only when the tool confirms the family has given consent for texts.
- If the tool saves a review instead of sending, show it with `boxstat_review_action` and wait for the administrator's Apply. Never report "sent" for a reminder that is only saved or queued; say what the result says.
- If the tool is not offered, say reminders are not available on this connection and that they can be sent from the family's page in BoxStat.

Finish with what was queued or sent, for whom, and who was left out and why. Refunds, charges, pausing or cancelling a membership and changing a billing date are separate changes: the first two stay in BoxStat Billing, and the rest need their own review card.
