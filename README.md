# Weekly Ads Report by Andrei P.

Ask Claude how your ads did last week and get a clear answer. This plugin compares the last full week with the week before, shows which campaigns changed the most, and drafts a short update for a client or manager.

It works with CSV exports. If you prefer live data, it can read it through a remote server that you sign in to.

**Who makes it.** Andrei P. makes and supports this plugin. The server for live data is a separate service, run by Ryze AI. This plugin is not an official release of that company.

## Skills

| Skill | Ask Claude | What you get |
|---|---|---|
| `weekly-ads-report` | "How did my ads do last week?" | Spend and results by platform and campaign, compared with the week before, and what to look at first |
| `weekly-client-update` | "Write a client update about last week's ads" | A short message in plain language, ready to copy |

Both skills only read data. They do not create, change, pause or delete anything, they do not spend money, and they do not send messages.

## What you need

- **For files:** a CSV export with dates, campaigns, spend and conversions. No account is needed.
- **For live data:** an account on the server described below, with at least one ad platform connected, such as Google Ads or Meta Ads.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. In this plugin it is called `andrei-p-ryze`. When you first use live data, Claude asks you to sign in to that service and choose a workspace. You never paste a password or API key into the chat. Claude then sends requests to the server, and the server reads from the accounts you connected there.

## What the server can do

The server has more tools than this plugin needs. The skills in this plugin do not use the tools that change things, but Claude can see them once you sign in, so here is what they do. They work only on platforms you connected to it.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that the service manages for you, which spend your ad budget and carry a service fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product, collection, page and article texts, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that the service runs on its own and emails the result, and send feedback to the team that runs it.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

**How to stay in control.** The skills tell Claude to use only the read tools, but that is an instruction, not a technical lock. To be safe:

- In Claude, open the settings of this connector and block the tools you do not want, or have Claude ask before using them.
- Connect only the platforms you need for the report.
- Use CSV exports if you do not want to connect anything.

## Example requests

- "Make my weekly ads report"
- "What changed in my Google Ads and Meta Ads last week?"
- "Here are two exports. Compare the weeks."
- "Turn this report into a short email for my client"

## Privacy

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing.

- **With files:** Claude reads the files you attach to the chat. The skills do not call the server.
- **With live data:** Claude sends requests to `tools.get-ryze.ai`, and the service handles your data under its own [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use).

## Support

Questions about this plugin: https://github.com/andreworia/ryze-weekly-ads-report/issues

## License

MIT. See the LICENSE file.
