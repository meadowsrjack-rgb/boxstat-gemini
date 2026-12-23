# BoxStat for Claude Code

Use this plugin in Claude Code to check schedules, follow up on registrations and prepare tournament changes with your club permissions.

The [hosted Claude connector](https://boxstat.app/connect-ai?app=claude) gives adult club management staff read-only access to club context, teams, rosters and upcoming events. The workflows below are for Claude Code.

## What you get

| Skill | Use it for |
|---|---|
| **BoxStat** | Any question or change in your club: schedule, teams, rosters, programs, enrollments, dues and families. Parents, players and coaches can use it for their own schedule, RSVPs and payments. |
| **Club briefing** | A one-screen weekly briefing: what needs a decision, this week's schedule, attendance, enrollment, money and new families. |
| **Past-due follow-up** | See which families owe money and send each a reminder you approved. It never charges anyone. |
| **Signup pipeline review** | Find where new families drop off between signing up and enrolling, and act on the leads that need attention. |

## Tournament reviews

Try “Court 2 is 25 minutes behind at Winter Classic. Show me a repair and draft updates for the coaches.” The director reviews changes before any games move. Claude can also prepare pool changes after a withdrawal and stage a private draft from selected spreadsheet rows. Connecting another service requires its own authorization.

## Connecting

Install the plugin once. It includes the BoxStat server. For a manual connection instead, run `claude mcp add --transport http --scope user boxstat https://boxstat.app/mcp`.

Enter `/mcp`, choose BoxStat and sign in on the same computer. Check the club and choose read-only access or grant the permissions you need to make changes. Each connection belongs to one BoxStat account in one club.

For optional dashboard access, open **Account settings → AI assistants** in BoxStat. Turn on **AI dashboard access** and open the page you want to share in the same tab. Account settings stay private.

- Changes to money, billing, enrollment and subscriptions always wait for you to press **Apply** on a review card. Claude cannot approve them.
- Emails, phone numbers, birthdays and health notes are masked before they leave BoxStat.
- Refunds, charges, payouts, passwords and bank details are never available through Claude.

Disconnect at any time in [BoxStat Connections](https://boxstat.app/connections/ai).

## Try

- "What's on our schedule this week?"
- "Give me this week's club briefing."
- "Who is past due, and what have we already sent them?"
- "Where are new signups dropping off?"

Help: https://boxstat.app/support · Privacy: https://boxstat.app/privacy-policy · Terms: https://boxstat.app/terms
