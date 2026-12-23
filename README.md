# Weekly Ads Report by Ryze AI

Ask Claude how your ads did last week and get a clear answer. This plugin compares the last full week with the week before, shows which campaigns changed the most, and drafts a short update for a client or manager.

It works with live data through the Ryze connector, or with CSV exports if you prefer not to connect anything.

## Skills

| Skill | Ask Claude | What you get |
|---|---|---|
| `weekly-ads-report` | "How did my ads do last week?" | Spend and results by platform and campaign, compared with the week before, and what to look at first |
| `weekly-client-update` | "Write a client update about last week's ads" | A short message in plain language, ready to copy |

## What you need

- **For live data:** a Ryze AI account with at least one ad platform connected, such as Google Ads or Meta Ads. Start at https://www.get-ryze.ai
- **For files:** a CSV export with dates, campaigns, spend and conversions. No account is needed.

## How it connects

The plugin includes one remote connector, `https://connector.get-ryze.ai/mcp`, which is run by Ryze AI. When you first use live data, Claude asks you to sign in to Ryze and choose a workspace. You never paste a password or API key into the chat.

## What this plugin does and does not do

- It contains two skills written in plain text and one connector address. It has no scripts, no hooks and no tracking.
- Both skills only read data. They do not create, change, pause or delete anything in an ad account, and they do not send messages.
- The Ryze connector itself can also make changes in connected ad accounts when you ask Claude for them. The skills in this plugin do not use those tools.
- With live data, Claude sends requests to the Ryze connector, and it reads from the accounts you connected in Ryze. With files, the skills do not need the connector.

## Example requests

- "Make my weekly ads report"
- "What changed in my Google Ads and Meta Ads last week?"
- "Here are two exports. Compare the weeks."
- "Turn this report into a short email for my client"

## Support and policies

- Setup guide: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp
- Help center: https://help.get-ryze.ai
- Privacy policy: https://www.get-ryze.ai/privacy
- Terms: https://www.get-ryze.ai/terms-of-use

## License

MIT. See the LICENSE file.
