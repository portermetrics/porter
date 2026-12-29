---
name: meta-ads-dashboard
description: "Builds your own Meta Ads dashboard from Porter's public template: spend, results, campaigns, creatives, funnel and audiences on your account. Runs on the Porter Metrics MCP."
---

# Meta Ads Dashboard

> **name:** meta-ads-dashboard
>
> - **objective:** A live, shareable Meta Ads dashboard on the user's own ad account, copied from Porter's public template.
> - **trigger:** Ask for a Meta Ads (Facebook and Instagram Ads) dashboard, report or KPI tracker for your own ad account. To list another company's ads, use the Meta Ad Library Scraper skill.
> - **parameters:** The Meta Ads account to report on. A dashboard name is optional.
> - **output:** A link to the dashboard, private until the user shares it.
> - **reference:** [Meta Ads Dashboard Template](https://report.portermetrics.com/37eb5999-e195-4c12-a88d-701116cba092), the public report every copy starts from. Every step runs through the Porter Metrics MCP (`https://mcp.portermetrics.com/lite-mcp`).

## Index

| Item | Part | Use it when |
| --- | --- | --- |
| [Connect Porter Metrics](#connect-porter-metrics) | Start | Starting any run |
| [Pages in the dashboard](#pages-in-the-dashboard) | Start | Checking which pages the dashboard has and their order |
| [Connect Meta Ads](#connect-meta-ads) | Setup | Making sure the user's Meta Ads account is in Porter |
| [Pick the ad account](#pick-the-ad-account) | Setup | Choosing the one account the dashboard reads |
| [Copy the template](#copy-the-template) | Build | Creating the user's dashboard from the template |
| [Check it renders](#check-it-renders) | Build | Confirming every page shows the account's data |
| [Share the link](#share-the-link) | Finish | Handing the dashboard over and sharing it |
| [Metric rules](#metric-rules) | Reference | Reading or explaining a creative or funnel metric |
| [Explaining the skill](#explaining-the-skill) | Reference | Answering how the skill works |
| [Banks](#banks) | Reference | Looking up the creative verdict list |
| [Tools](#tools) | Reference | Finding the Porter Metrics tool for each job |

## Connect Porter Metrics

Run this **before any other step**.

| Rule | What to do |
| --- | --- |
| Check | Call the Porter Metrics MCP `whoami` tool. A reply **with an account** means the connection works. |
| Not connected | **Stop the task** and help the user connect: sign in to the Porter connector of this plugin, then run the check again. |
| Resume | Continue with [Connect Meta Ads](#connect-meta-ads) **once the check passes**. |

## Pages in the dashboard

The copy keeps the template's pages, **in this order**.

| # | Page | What it shows |
| --- | --- | --- |
| 1 | KPI Tracker | The main results against the previous period |
| 2 | Overview | KPI cards and a trend you can switch by metric and by day, week or month |
| 3 | Summary | The period in a few headline numbers |
| 4 | Campaign performance | Each campaign from budget to visibility, engagement and conversion |
| 5 | Budget & pacing | Spend against each campaign's budget |
| 6 | Segments | Results split by the parts of your campaign and ad set names |
| 7 | Account health | Signals that need attention in the account |
| 8 | Creative analysis | Each creative with its image, funnel metrics and a verdict |
| 9 | Placements & devices | Spend and results by platform, placement and device |
| 10 | Audience & geography | Spend and results by age, gender and country |
| 11 | Funnel | Impressions to link clicks, landing page views and purchases, with the drop at each step |
| 12 | Conversion windows | Conversions by attribution window |
| 13 | Trends | How the main metrics move over time |
| 14 | Video retention | How far people watch each video |
| 15 | Settings | The naming convention that splits campaign and ad set names into segments |

## Connect Meta Ads

| Rule | What to do |
| --- | --- |
| Check | Call `list_accounts` with connector `facebook-ads`. **A connected row** means the account is ready. |
| Not connected | Call `connect_account` with connector `facebook-ads` and give the user the `authorization_url` **to open and approve**. Run the check again once they finish. |
| Status words | When a row is not connected, show the user its `status_for_user` text **as it is**. |

## Pick the ad account

| Rule | What to do |
| --- | --- |
| One account | The dashboard reads **one Meta Ads account**. |
| By name | When the user names the account, pass that name as `query` to `list_accounts`; **a confident match** comes back alone. |
| Several matches | List each account's `name` and `native_account_id` and **ask the user** to pick one. |
| Keep the id | Use the chosen row's `account_id` **as it is** in every later step. |
| Data check | Call `query_data` on the account for `facebook_ads_spend` over the last 30 days. **No spend** means the dashboard will open empty: tell the user and ask for an account or date range that has ads. |

## Copy the template

| Rule | What to do |
| --- | --- |
| Copy | Call **`duplicate_report`** with `report_id` `37eb5999-e195-4c12-a88d-701116cba092`. |
| Re-point | Pass `accounts_used` as a list with the chosen `account_id`. The template shows sample data, so the copy needs **the user's account**. |
| Name | Pass `name` as `[Account name] · Meta Ads Dashboard`, or the name **the user gives**. |
| Private | The copy belongs to the user and **starts private**. |
| Warnings | When the answer has `warnings`, read them to the user **in plain words**: an uncovered connector leaves its charts empty. |
| Keep the result | **Save** the returned `report_id` and `url`. |

## Check it renders

| Rule | What to do |
| --- | --- |
| Render | Call `preview_report` with the copy's `report_id` and **`refresh` true**. |
| Ready | `ready` true means **every chart rendered**. |
| Broken chart | For each item in `diagnostics`, **follow its `hint`**. A missing or disconnected account goes back to [Connect Meta Ads](#connect-meta-ads). |
| Empty pages | An empty chart over a range with no ads **is expected**. Point the user to the date range control at the top of the dashboard. |
| Query budget | When `data_status` is `query_budget_exhausted`, wait `retry_after_seconds` and run the check again; **change nothing** in between. |
| Slow creatives | The Creative analysis page loads each ad one by one and can take up to a minute on first open; **that is normal**. |

## Share the link

| Rule | What to do |
| --- | --- |
| Hand-off | **Give the user** the copy's `url` and the `preview_url` from [Check it renders](#check-it-renders). |
| Share by link | Only when **the user asks**, call `share_report` with method `link` and give them the `share_url`. |
| Share with people | Only when **the user asks**, call `share_report` with method `email` or `access`, the `recipients` they name and a `role` of `viewer` unless they say otherwise. |
| Naming convention | Tell the user the Settings page splits campaign and ad set names **into parts**, so the Segments page groups results their way. |

## Metric rules

The dashboard computes its creative and funnel metrics this way. **Every field** below exists in the Porter `facebook-ads` connector.

| Metric | Rule |
| --- | --- |
| Spend | `facebook_ads_spend` |
| CTR | `facebook_ads_inline_link_clicks` ÷ `facebook_ads_impressions` |
| Thumbstop rate | 3-second plays ÷ impressions: `facebook_ads_video_play_actions` ÷ `facebook_ads_impressions` |
| Hold rate | 15-second plays ÷ 3-second plays: `facebook_ads_video_thruplay_watched_actions` ÷ `facebook_ads_video_play_actions` |
| ROAS | `facebook_ads_purchase_roas_purchase` |
| Retention curve | `facebook_ads_video_play_actions`, then `facebook_ads_video_p25_watched_actions`, `p50`, `p75` and `p100` |
| Days active | Days from `facebook_ads_created_time` to today |
| Format | Video when the ad has **3-second plays**, otherwise static |
| Verdict outcome | ROAS when the account **tracks purchases**, otherwise CTR |
| Verdict level | The creative's whole-period outcome against the account's **own average**, weighted by volume |
| Verdict trend | Weekly buckets of the outcome; the trend **only adjusts** the verdict, the level sets it |

## Explaining the skill

When the user asks how it works, say it **in plain words**:

| Question | Answer |
| --- | --- |
| What it does | It copies Porter's public Meta Ads dashboard template onto your own ad account and gives you the link. |
| What you get | 15 pages: results, campaigns, budget, creatives with verdicts, placements, audiences, funnel, attribution windows, trends and video retention. |
| Whose data | Only your own Meta Ads account, read live through Porter. |
| Who sees it | Only you, until you share it. |
| Changes later | Ask your AI app to change any page through the Porter Metrics MCP. |

## Banks

Fixed value lists. In each table, check the rows in order and take **the first** whose test passes.

### Creative verdicts bank

| Verdict | Rule |
| --- | --- |
| Testing | Fewer than 2,000 impressions or fewer than 4 days running |
| Unicorn | Outcome at 1.8 times the account average or more, with a strong funnel and enough volume |
| Winning | Outcome at 1.25 times the account average or more |
| Fatiguing | 28 days of history or more, and the weekly trend of the outcome keeps falling |
| Losing | Outcome below 0.8 times the account average, or link CTR below 0.5% |
| Steady | Outcome between 0.8 and 1.25 times the account average |

Full bank page: https://portermetrics.com/en/skills/libraries/creative-verdicts/


## Tools

Every tool is a **core** Porter Metrics MCP tool.

| Use | Tool | Parameters |
| --- | --- | --- |
| Connection check | `whoami` | none |
| Find Meta Ads accounts | `list_accounts` | `connector` facebook-ads · `query` the account name |
| Connect Meta Ads | `connect_account` | `connector` facebook-ads |
| Check the account has data | `query_data` | the `account_id` · `facebook_ads_spend` · last 30 days |
| Check a field exists | `list_fields` | `connector` facebook-ads · `query` the field |
| Copy the template | `duplicate_report` | `report_id` 37eb5999-e195-4c12-a88d-701116cba092 · `accounts_used` · `name` |
| Check the render | `preview_report` | the copy's `report_id` · `refresh` true |
| Read the copy | `get_report` | the copy's `report_id` |
| Share | `share_report` | the copy's `report_id` · `method` link, email or access |
