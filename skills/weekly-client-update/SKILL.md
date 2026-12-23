---
name: weekly-client-update
description: Turns weekly ad results into a short plain-language update for a client or manager, ready to paste into an email or chat. Use when asked to "write a client update about ads", "summarize last week's ads for my boss", or "turn this report into an email".
---

# Weekly Client Update

Write a short message about last week's ads for someone who does not work in the ad accounts.

## Before you start

- This skill writes a draft in the chat. Never send or publish it, even if a connected tool could, such as an email or messaging tool of the Ryze AI connector. The user copies it and sends it.
- This skill does not call any connector tools.
- Use numbers from a report in this conversation or from files the user gives. If there are none, run the `weekly-ads-report` skill first.
- Ask who will read the update only if it changes the content, for example a client who cares about leads and not sales.

## Workflow

1. **Pick the main result.** Choose the one number the reader cares about most, such as sales, leads or cost per lead.
2. **Pick up to three points.** One thing that went well, one thing that did not, and one thing that happens next.
3. **Check every number** against the report. Keep the same dates, currency and rounding.
4. **Write the message** in the language the user writes in.

## Style

- 80 to 150 words.
- No jargon. Write "cost per sale", not "CPA". Write "how often people click", not "CTR".
- Say bad news plainly, with the plan next to it.
- Do not promise results, and do not present a guess about the cause as a fact.
- Do not say that a change was made in the account unless the user confirmed it.

## Output

A subject line, then the message. Under the message, list anything the user should confirm before sending it, such as a next step that is not agreed yet.
