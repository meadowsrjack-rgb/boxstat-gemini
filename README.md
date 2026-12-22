# BoxStat connectors

Check a team’s schedule, review tournament changes and follow up on registrations from your AI assistant. Each person connects their own BoxStat account to one club. You can use the web setup guides or install a plugin from this repository.

| Assistant | Web setup | Plugin or extension |
| --- | --- | --- |
| Gemini | [Add a custom app](https://boxstat.app/connect-ai?app=gemini) | [Gemini CLI gallery](https://geminicli.com/extensions/?name=meadowsrjack-rgbboxstat-gemini) |
| Google Antigravity | [Connection steps](https://boxstat.app/connect-ai?app=antigravity) | [Antigravity plugin](#antigravity) |
| Claude | [Add a connector](https://boxstat.app/connect-ai?app=claude) | [Claude Code](#claude-code) |
| ChatGPT | [Add a custom server](https://boxstat.app/connect-ai?app=chatgpt) | [Codex](#codex) |
| Grok | [Add a custom connector](https://boxstat.app/connect-ai?app=grok) | [Grok Build](#grok-build) |

These are direct downloads from BoxStat. Availability in each provider’s own directory varies. Use one setup method per assistant to avoid duplicate tools.

## Gemini CLI

```sh
gemini extensions install https://github.com/meadowsrjack-rgb/boxstat-gemini
```

Start Gemini CLI and enter `/mcp auth boxstat`. If you already use the extension, your existing settings still work. For the Gemini web and mobile apps, start at [Connected Apps](https://gemini.google.com/apps) on the web and add the custom server below.

## Antigravity

Open the [Antigravity plugin](./plugins/boxstat-antigravity). To install from a local copy, run these commands in a terminal.

```sh
git clone https://github.com/meadowsrjack-rgb/boxstat-gemini.git
agy plugin install ./boxstat-gemini/plugins/boxstat-antigravity
```

In Antigravity, open **Plugins → Installed**. Choose BoxStat and sign in. For manual setup, use **MCP Servers → Add MCP Server → Custom** with automatic OAuth.

## Claude Code

In Claude Code, install the [BoxStat plugin](./plugins/boxstat-claude) with four skills.

```text
/plugin install boxstat --marketplace meadowsrjack-rgb/boxstat-gemini
```

Open `/mcp`, choose the BoxStat server and sign in.

## Codex

Use the [BoxStat package](./plugins/boxstat) in a Codex installation that supports custom marketplaces.

```sh
codex plugin marketplace add meadowsrjack-rgb/boxstat-gemini
codex plugin add boxstat@boxstat
```

In ChatGPT, use the [ChatGPT setup guide](https://boxstat.app/connect-ai?app=chatgpt). Custom servers may require Developer mode or workspace permission.

## Grok Build

[Grok Build supports Claude Code marketplaces](https://docs.grok.com/build/features/skills-plugins-marketplaces). With the BoxStat marketplace configured in Claude Code, open the plugins view to check availability. For Grok on the web, use **New Connector → Custom** in [Connectors](https://grok.com/connectors).

## Connect your club

Use this address for the remote MCP server.

```text
https://boxstat.app/mcp
```

Sign in on boxstat.app. Check the club and permissions. Choose read-only access for reports. Try “What’s on my club’s schedule this week?” and confirm the club name.

Your assistant receives the records returned by BoxStat for your authorized requests. With write access, supported routine changes can take effect immediately. Sensitive billing, enrollment and tournament changes require separate review. Dashboard access is optional. Leave it off unless you need it. Never paste passwords, sign-in codes or tokens into a conversation.

Revoke access at [BoxStat Connections](https://boxstat.app/connections/ai). For help with a specific assistant, visit the [setup guide](https://boxstat.app/connect-ai) or [contact support](https://boxstat.app/support).

[Privacy](https://boxstat.app/privacy-policy) · [Terms](https://boxstat.app/terms) · [MIT license for these packages](./LICENSE)
