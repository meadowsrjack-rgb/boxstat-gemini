# BoxStat for Gemini CLI

Work with your BoxStat club's schedule, teams, registrations, and payments from Gemini CLI. Changes are prepared for your approval in BoxStat.

## Install

```bash
gemini extensions install https://github.com/meadowsrjack-rgb/boxstat-gemini
```

Then authenticate your BoxStat administrator account in Gemini CLI:

```text
/mcp auth boxstat
```

Alternatively, you can add the `mcpServers` block from `gemini-extension.json` to `~/.gemini/settings.json` and run `/mcp auth boxstat`.

## How it works

- Each connection binds one BoxStat administrator account to one club using that account's existing permissions.
- Family emails, phone numbers, birthdays, and health notes arrive masked.
- Money, billing, enrollment, and subscription changes are prepared as review cards and apply only when you press **Apply** in BoxStat.
- Refunds, charges, payouts, bank/payment details, passwords, and other clubs are out of reach.

## Links

- Setup guide: https://boxstat.app/connect-ai
- Support: https://boxstat.app/support
- Privacy policy: https://boxstat.app/privacy-policy
- Terms of service: https://boxstat.app/terms
