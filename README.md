# Weekly Ads Report for Ryze AI (Unofficial)

Ask Claude how your ads did last week and get a clear answer. This plugin compares the last full week with the week before, shows which campaigns changed the most, and drafts a short update for a client or manager.

It works with CSV exports, or with live data through the Ryze AI connector.

**Who makes it.** This is an unofficial plugin made by Andrei P. It is not an official Ryze AI release. The connector it uses is run by Ryze AI. The Ryze AI name and the logo in the icon belong to Ryze AI.

## Skills

| Skill | Ask Claude | What you get |
|---|---|---|
| `weekly-ads-report` | "How did my ads do last week?" | Spend and results by platform and campaign, compared with the week before, and what to look at first |
| `weekly-client-update` | "Write a client update about last week's ads" | A short message in plain language, ready to copy |

Both skills only read data. They do not create, change, pause or delete anything, they do not spend money, and they do not send messages.

## What you need

- **For files:** a CSV export with dates, campaigns, spend and conversions. No account is needed.
- **For live data:** a Ryze AI account with at least one ad platform connected, such as Google Ads or Meta Ads.

## How it connects

The plugin includes one remote connector, `https://connector.get-ryze.ai/mcp`. When you first use live data, Claude asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. Claude then sends requests to the connector, and the connector reads from the accounts you connected in Ryze AI.

## What the Ryze AI connector can do

This plugin adds the full Ryze AI connector, not a read-only version of it. The connector has tools that can act in your accounts. The skills in this plugin do not use them, but they are available to Claude once you sign in, so you should know about them. Which tools you see depends on the platforms connected in your Ryze AI workspace.

- **Read:** campaigns, spend, results and other data from connected ad, analytics, store and business accounts.
- **Create and change:** create and edit campaigns, ads, budgets, bids and audiences, pause or enable them, apply Google Ads recommendations, upload images, and upload customer lists to Google Ads audiences. It can also change data in other connected apps, such as a store or a CRM.
- **Spend money:** start ad campaigns and raise budgets, which spends money on your ad accounts. It can launch campaigns that Ryze AI manages for a monthly fee, and set up an ad account owned by Ryze AI, where ad spend plus a fee is charged to the card on your Ryze AI plan.
- **Refund money and change accounting records:** issue refunds in a connected Shopify or eBay store, and create, void or delete records in connected accounting software such as QuickBooks.
- **Send:** send email from a connected Gmail or Outlook mailbox, send email campaigns from a connected marketing app such as Mailchimp, send text messages from a connected phone system such as Dialpad or Quo, and send calendar invitations.
- **Publish:** publish or schedule posts on connected social accounts such as Facebook, Instagram, LinkedIn, TikTok, YouTube, Threads and X, publish posts and public review replies on a Google Business Profile, publish website content, and publish a Google Tag Manager version, which changes your live site.
- **Delete:** permanently remove campaigns, ads and other items from Google Ads and Meta Ads, and delete records and content in other connected apps and in your Ryze AI workspace. Many deletions cannot be undone.
- **Change access:** create links that connect more accounts to your workspace, and add or invite people in some connected apps, such as an outside collaborator in CompanyCam.
- **Use a browser and run automations:** open web pages in a browser hosted by Ryze AI, click, fill in and submit forms on sites where you signed in, create a link that lets the person who opens it control that browser, and create automations that keep running on a schedule or trigger.

**How to stay in control.** The skills tell Claude to use only the read tools, but that is an instruction, not a technical lock. To be safe:

- In Claude, open the settings of the Ryze AI connector and block the tools you do not want, or have Claude ask before using them.
- Connect only the platforms you need for the report.
- Use CSV exports if you do not want to connect anything.

## Example requests

- "Make my weekly ads report"
- "What changed in my Google Ads and Meta Ads last week?"
- "Here are two exports. Compare the weeks."
- "Turn this report into a short email for my client"

## Support and policies

- Questions about this plugin: https://github.com/andreworia/ryze-weekly-ads-report/issues
- Connector setup guide by Ryze AI: https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp
- Ryze AI privacy policy, which covers data sent through the connector: https://www.get-ryze.ai/privacy
- Ryze AI terms: https://www.get-ryze.ai/terms-of-use

The plugin itself has no server, no scripts, no hooks and no tracking, and it stores nothing.

## License

MIT. See the LICENSE file.
