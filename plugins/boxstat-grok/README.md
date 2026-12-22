# BoxStat for Grok Build

Check your club’s schedule, teams, registrations and dues. Ask which games would change after a delay and review the proposal in BoxStat.

## Install

In the Grok Build terminal, install the plugin from BoxStat’s public repository.

```sh
grok plugin install 'meadowsrjack-rgb/boxstat-gemini#plugins/boxstat-grok'
```

Check the source and the files before confirming trust. The package contains one skill and one HTTPS server. There are no hooks or setup scripts. Use `grok inspect` to confirm the server points to `https://boxstat.app/mcp`. Open `/mcps` to authenticate. Sign in on BoxStat, check the club and select **Read only** for reports.

For Grok chat, use **Connectors → New Connector → Custom** and paste `https://boxstat.app/mcp`. For Grok Bot, follow the [BoxStat guide](https://boxstat.app/connect-ai?app=grok). You only need one connection per client.

## Try it

- “Which BoxStat club am I connected to and what can I access?”
- “What’s on our team schedule this week?”
- “Which teams have registered for our next tournament?”

Grok receives the records needed to answer your authorized requests. With write access, routine actions can take effect immediately. Review pending changes in BoxStat. Never paste a password or sign-in code into chat.

[Manage connections](https://boxstat.app/connections/ai) · [Support](https://boxstat.app/support) · [Privacy](https://boxstat.app/privacy-policy) · [Terms](https://boxstat.app/terms)
