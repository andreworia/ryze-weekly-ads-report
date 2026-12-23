---
name: weekly-ads-report
description: Builds a weekly ads report that compares the last full week with the week before, by platform and by campaign, from live ad accounts or CSV exports. Use when asked for "my weekly ads report", "how did ads do last week", "what changed in my ads this week", or "compare this week with last week".
---

# Weekly Ads Report

Show what happened in the user's ad accounts last week, what changed from the week before, and where to look first.

## Before you start

- This skill only reads data. See "Tools this skill may use" below.
- Use the last full week, Monday to Sunday, and the full week before it. Use other dates if the user asks. State the exact dates in the report.
- Do not estimate numbers that were not returned. Write "not available" instead.

## Tools this skill may use

The Ryze AI connector also has tools that change campaigns, spend or refund money, send messages, publish, delete, and invite people. This skill does not need them.

- **Use only:** `native__get_workspaces`, `native__list_connections`, `native__get_provider_docs`, `native__read_tool_output`, and the read tools of connected ad platforms, such as `google_ads__read`.
- **Never use while making the report:** any tool that writes, deletes, launches or updates a campaign, sets up an ad account, sends, publishes, opens a browser, or creates an automation.
- If the user asks for a change after reading the report, treat it as a separate request. Say exactly what would change and what it would cost, and wait for a clear yes.

## Choose the data source

- **Files.** If the user attached exports, use them and skip the connector.
- **Live data.** If the Ryze connector is signed in, use it.
- **Neither.** Offer both options in one sentence and let the user choose.

## Workflow with live data

1. **See what is connected.** Call `native__list_connections`. If there is more than one workspace, call `native__get_workspaces` first and ask which one to use. Keep the connected ad platforms, such as Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads and Reddit Ads. If a connection lists default accounts, use those.
2. **Confirm the scope.** If more than one account is possible on a platform, ask which one to report on.
3. **Pull both weeks.** For each platform, use the connector's read tools only. Their names start with the platform, such as `google_ads`. Read the tool's description for the arguments it needs. For each campaign get spend, impressions, clicks, conversions and conversion value for each of the two weeks.
4. **Check the numbers.** Google Ads returns cost in micros, so divide by 1,000,000. Note the currency and the time zone of each account.

## Workflow with files

1. Read every attached file. Find the date, platform, campaign, spend, clicks, conversions and conversion value columns. Ask about a column only when its meaning is unclear.
2. Leave out total rows, so nothing is counted twice.
3. If a day is missing from either week, name the missing dates and say that the comparison is incomplete.

## Work out the results

For each platform and each campaign, for both weeks:

- Click rate is clicks divided by impressions.
- Cost per conversion is spend divided by conversions. With zero conversions, write "no conversions".
- Return on ad spend is conversion value divided by spend. Leave it out when there is no conversion value.
- Change is this week minus last week, shown as an amount and a percentage. When last week was zero, write "new".

Do not add conversions from different platforms into one total. Each platform counts them in its own way, and the same sale can appear twice. Spend can be added when the currency is the same.

## Output

1. **Summary.** Three sentences: total spend and its change, the best result, and the biggest problem.
2. **Platforms.** One table: platform, spend, change, conversions, change, cost per conversion, change.
3. **Campaigns that moved most.** Up to eight rows: campaign, platform, what changed, and the amount of money involved.
4. **Look at first.** Up to three points, each with the number behind it. Say what to check. Describe a cause as possible unless the data proves it.
5. **Data notes.** Dates, accounts, currency, and anything missing.

## If something is missing

- A campaign with fewer than 10 conversions in a week swings a lot by chance. Say so before drawing a conclusion from it.
- Conversions for the last few days can still rise, because some are reported late. Mention it when the week ended less than three days ago.
- If no ad platform is connected in Ryze, point the user to https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp or ask for exports.
