---
name: porter-metrics
description: Set up and run Porter Metrics - connect marketing accounts, see who is signed in and on which plan, find what Porter can do, save blends, export to Google Sheets or BigQuery, create, share or email reports, schedule automations, and fix a query that is slow or fails. Use when the user mentions Porter, is new, has no accounts, or wants a dashboard, a spreadsheet, a recurring report or an action on a platform with no skill of its own.
---

# Porter Metrics

Porter reads and manages the marketing accounts the user connects. Each main platform has its own skills in this plugin. This one covers Porter itself and everything they share.

## A new user

1. `list_connectors` shows every platform and which ones are connected.
2. `connect_account(connector="<platform>")` returns an `authorization_url`. Give the user the link and wait: they sign in to that platform in the browser.
3. When they confirm, `list_accounts(connector="<platform>")` shows the accounts. Offer one first question about their own data.

An empty list means nothing is connected yet, not that Porter is broken. Accounts marked `available` have not been used in Porter yet. Querying one takes a place in the user's plan, so say it and ask first.

`whoami` answers whose account this is, which plan is active and how much of the free plan is used. It accepts `whoami(skill="porter-metrics@2.6.2")` and then also says whether a newer version of this plugin exists.

## Which one do they need

| The user wants | Use |
|---|---|
| A number or a table now | `list_fields`, then `query_data` |
| The same data again, or several platforms in one table | A blend: `create_blend`, `query_blend` |
| The data in Google Sheets or BigQuery | A blend plus an export |
| Something to open or send to a client | A report |
| Something to change on a platform | An action |

## Slow queries and errors

- When `query_data` or `query_blend` returns `{"status": "running", "query_id": ...}`, the work continues. `get_query_result(query_id=...)` with that id collects it. Starting the same query again begins from zero.
- Thumbnails, image and video links make a query much slower. Leave them out unless the user wants them.
- An error comes with a `hint` that says how to fix it. `get_knowledge` with the text of the error finds known causes.
- If the network blocks portermetrics.com, the user adds `*.portermetrics.com` in Settings, Capabilities, Domains.

## Blend and export

1. Ask where the data will go before creating the blend: `destination_type` cannot be changed later.
2. `create_blend` with a name and the accounts. It takes no metrics or dimensions.
3. `query_blend` with the full field ids, such as `google_ads_cost_micros`, to check the numbers.
4. `list_accounts(connector="google-sheets")` or `list_accounts(connector="bigquery-target")` finds the destination. `connect_account(connector="google-sheets")` or `connect_account(connector="bigquery")` connects one.
5. Show what will be written, where, whether it replaces what is there, and when. After the user agrees, create it with `execute_action(action="blend_export.create")`.

- `date_range` uses `type`: `{"type": "last_30_days"}`.
- OVERWRITE replaces what the table or tab holds.
- With `cron_expression`, also pass `frequency` in capitals. Cron is in UTC: convert the user's hour and tell them.

## Reports

1. `draft_report_spec` with the user's words, the accounts and one line per section they asked for.
2. `publish_report_spec` with the `draft_id`. It returns the link.
3. A new report is private. Ask before opening it to anyone with the link or emailing it with `share_report`.
4. For a recurring email, agree on recipients, day, hour and timezone, then use the action `report_email_schedule.create`.

`duplicate_report` copies a report for another client. `manage_report_domain` serves reports under the client's own domain.

## Actions

1. `list_actions(task="...")` finds the action by what it does. The catalog covers ad platforms, social networks, stores, CRM, email and more.
2. `read_action` runs the ones that only read.
3. Before `execute_action`, show the account, the item, the value now and the new value, and wait for a yes. One approval covers exactly what was shown: one change, or one campaign with its ad sets and ads. For a campaign, show its total budget and that it starts paused; activating it needs its own yes.
4. Read the item again and tell the user how it ended up.

Changing a budget or activating an ad spends money. Publishing and sending reach real people. Many platforms cannot recover what is deleted.

## Automations

`create_trigger` runs an action on a schedule or when something happens. Create one only when the user asks for it, with the hour, the days and what it will do, and tell them how to stop it: `pause_trigger` or `delete_trigger`. A trigger does not write in this chat: the result arrives by email or shows in `list_trigger_runs`.

## What the user tells you about their business

Porter can remember their website, industry and type of company. If the user wants that, `execute_action(action="profile.set")` keeps it, and `profile.get` shows it. If not, leave it in the conversation.

## When something is missing or broken

`report_bug` and `request_feature` write to Porter's team. Show the user the text and send it only if they agree. An expired sign-in, a wrong field name or an empty account list are not bugs. For prices, invoices, team members or passwords, search `get_knowledge` and answer from what it returns.
