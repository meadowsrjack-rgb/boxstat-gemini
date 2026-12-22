# BoxStat for Google Antigravity

Ask about your club’s schedule, rosters, tournament games, attendance and registrations. You need a BoxStat account with access to a club.

## Connect

Install from the public BoxStat repository.

```sh
agy plugin install https://github.com/meadowsrjack-rgb/boxstat-gemini/tree/main/plugins/boxstat-antigravity
```

Open **Plugins → Installed → MCP Servers** or enter `/mcp` in the CLI. Choose the BoxStat server and select **Authenticate**. Sign in to BoxStat and check the club and permissions before connecting.

For manual setup, skip plugin installation. Choose **Add MCP Server → Custom**, enter `https://boxstat.app/mcp` and leave OAuth on **Automatic**. Use either the plugin or the manual connection to avoid duplicate tools.

## Try it

- “Which practices and games are scheduled for this week?”
- “Which teams are registered for our next tournament?”
- “Summarize attendance for the past month.”

Check the club name in the response. If you need a different club, disconnect and sign in to that club before continuing.

## Access and privacy

BoxStat uses the permissions of the connected account in one club. Choose read-only access for reports. With write access, supported routine changes can take effect immediately. Follow the secure BoxStat link to review a sensitive change before it can take effect. Sign in and approve only on boxstat.app.

The plugin connects to BoxStat over HTTPS with OAuth. It includes no local executable, background hooks or embedded credentials. Google receives the records requested through the connector. Keep passwords, tokens and sign-in codes out of prompts.

Revoke access at [BoxStat Connections](https://boxstat.app/connections/ai) and remove the plugin from Antigravity. If the connection is unavailable, check with your club owner or contact [BoxStat support](https://boxstat.app/support).

[Setup guide](https://boxstat.app/connect-ai?app=antigravity) · [Privacy](https://boxstat.app/privacy-policy) · [Terms](https://boxstat.app/terms)
