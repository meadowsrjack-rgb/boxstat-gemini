# BoxStat for Claude

Run your youth sports club from Claude. This plugin pairs the BoxStat connector with skills for the jobs club administrators do most.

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

[Add BoxStat to Claude](https://boxstat.app/connect-ai?app=claude). The guide opens a prefilled connector. If an organization owns your Claude workspace, its owner adds the connector once. Everyone signs in separately.

In Claude Code, run `claude mcp add --transport http --scope user boxstat https://boxstat.app/mcp` once. Then enter `/mcp`, choose BoxStat and finish signing in on the same computer.

The plugin adds the BoxStat connector (`https://boxstat.app/mcp`). The first time Claude uses it, you sign in to BoxStat and choose what Claude may do: read only, or read, prepare and apply routine changes. Each connection belongs to one BoxStat account in one club.

- Changes to money, billing, enrollment and subscriptions always wait for you to press **Apply** on a review card. Claude cannot approve them.
- Emails, phone numbers, birthdays and health notes are masked before they leave BoxStat.
- Refunds, charges, payouts, passwords and bank details are never available through Claude.

Disconnect at any time in BoxStat under **Organization → Connections → Manage connections**, or by removing the connector in Claude.

## Try

- "What's on our schedule this week?"
- "Give me this week's club briefing."
- "Who is past due, and what have we already sent them?"
- "Where are new signups dropping off?"

Help: https://boxstat.app/support · Privacy: https://boxstat.app/privacy-policy · Terms: https://boxstat.app/terms
