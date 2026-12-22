# BoxStat MCP connectors

Check a team’s schedule, review tournament changes and follow up on registrations from your AI assistant. Each person connects their own BoxStat account to one club.

Choose a web setup guide or install a plugin for Gemini CLI, Google Antigravity, Claude Code, Codex or Grok Build.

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

Install [BoxStat for Antigravity](./plugins/boxstat-antigravity) with one command.

```sh
agy plugin install https://github.com/meadowsrjack-rgb/boxstat-gemini/tree/main/plugins/boxstat-antigravity
```

In Antigravity, open **Plugins → Installed**. Choose BoxStat and sign in. For manual setup, use **MCP Servers → Add MCP Server → Custom** with automatic OAuth.

## Claude Code

In Claude Code, install the [BoxStat plugin](./plugins/boxstat-claude) with four skills.

```text
/plugin install boxstat --marketplace meadowsrjack-rgb/boxstat-gemini
```

Open `/mcp`, choose the BoxStat server and sign in.

In hosted Claude, only adults with club management access and a date of birth on file can connect. They can check the connected club, teams, a roster and upcoming events. These limits also apply to existing hosted connections. Claude Code uses the permissions shown at sign-in.

## Codex

Use the [BoxStat package](./plugins/boxstat) in a Codex installation that supports custom marketplaces.

```sh
codex plugin marketplace add meadowsrjack-rgb/boxstat-gemini
codex plugin add boxstat@boxstat
```

In ChatGPT, use the [ChatGPT setup guide](https://boxstat.app/connect-ai?app=chatgpt). Custom servers may require Developer mode or workspace permission.

## Grok Build

Install the [Grok Build plugin](./plugins/boxstat-grok) from the terminal.

```sh
grok plugin install 'meadowsrjack-rgb/boxstat-gemini#plugins/boxstat-grok'
```

Review the source and confirm the install. Use `grok inspect` to check the server and `/mcps` to authenticate. For Grok on the web, use **New Connector → Custom** in [Connectors](https://grok.com/connectors).

If you manage plugins from the Grok Build marketplace tab, you can add this repository as a source with `grok plugin marketplace add meadowsrjack-rgb/boxstat-gemini`. Open `/plugins` and select BoxStat. Skip this step if you already installed the plugin directly.

## Directory package

The [Claude Code plugin for directory review](./plugins/boxstat-directory) uses `https://boxstat.app/mcp/teams`. This connection has its own sign-in and offers named club tools. Payments and general dashboard controls stay in BoxStat. Choose one installation per assistant.

Check the tools shown for your account before relying on a feature. A package in this repository does not establish a marketplace listing.

[Watch the 64-second walkthrough](https://raw.githubusercontent.com/meadowsrjack-rgb/boxstat-gemini/main/docs/BoxStat-walkthrough.mp4) or [read the eight examples](./docs/Connector-walkthrough.md). They show a fictional club with administrator access in a local BoxStat test. Hosted Claude has a separate review process.

## Club counts preview

The separate read-only connection counts active teams and upcoming events, practices and games. Club owners and eligible administrators can compare the next 7 and 30 days. Individual records, billing and edits are unavailable.

[Watch the counts preview](https://raw.githubusercontent.com/meadowsrjack-rgb/boxstat-gemini/main/docs/BoxStat-counts.mp4) or [read the eight test cases](./docs/Club-counts.md). This example uses a fictional club and a local test client. Check the [ChatGPT setup guide](https://boxstat.app/connect-ai?app=chatgpt) for current connection options.

## Connect your club

Use this address for the remote MCP server.

```text
https://boxstat.app/mcp
```

Sign in on boxstat.app. Check the club and permissions. Choose read-only access for reports. Try “What’s on my club’s schedule this week?” and confirm the club name.

Your assistant receives the records returned by BoxStat for your authorized requests. With write access, supported routine changes can take effect immediately. Sensitive billing, enrollment and tournament changes require separate review. Dashboard access is optional. Leave it off unless you need it. Never paste passwords, sign-in codes or tokens into a conversation.

Revoke access at [BoxStat Connections](https://boxstat.app/connections/ai). For help with a specific assistant, visit the [setup guide](https://boxstat.app/connect-ai) or [contact support](https://boxstat.app/support).

[Privacy](https://boxstat.app/privacy-policy) · [Terms](https://boxstat.app/terms) · [MIT license for these packages](./LICENSE)
