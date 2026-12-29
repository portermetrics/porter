---
name: ga4-ecommerce-dashboard
description: "Builds a GA4 e-commerce dashboard on your own property: purchase funnel, revenue, products, events, channels, landing pages and devices, in a live report. Runs on the Porter Metrics MCP."
---

# GA4 E-commerce Dashboard

> **name:** ga4-ecommerce-dashboard
>
> - **objective:** A live two-page dashboard of an online store's Google Analytics 4 data: how sessions turn into purchases and revenue, which products sell, and which channels, landing pages and devices bring the buyers.
> - **trigger:** Ask for a GA4 e-commerce dashboard, a store funnel report, or product and revenue reporting from Google Analytics 4. For ad platform results, use a paid media dashboard.
> - **parameters:** The GA4 property to report on. A date range is optional; the default is the last 7 days against the 7 days before.
> - **output:** A live Porter report link with two pages, Purchases and Website, that refreshes from the property on every visit.
> - **reference:** [GA4 Data API schema](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema) for every field named below, and [GA4 recommended e-commerce events](https://developers.google.com/analytics/devguides/collection/ga4/reference/events). Every step runs through the Porter Metrics MCP (`https://mcp.portermetrics.com/lite-mcp`).

## Index

| Item | Part | Use it when |
| --- | --- | --- |
| [Connect Porter Metrics](#connect-porter-metrics) | Start | Starting any run |
| [Pages in the report](#pages-in-the-report) | Start | Checking which pages and sections the report has |
| [Shared rules](#shared-rules) | Start | Applying range, speed and money rules to every section |
| [GA4 field rules](#ga4-field-rules) | Start | Picking the right GA4 field and knowing what it cannot do |
| [Find the GA4 property](#find-the-ga4-property) | Setup | Turning the user's site or property name into an account id |
| [Check the fields on the property](#check-the-fields-on-the-property) | Setup | Confirming the property records e-commerce events before building |
| [Purchases](#purchases) | Build | Building the KPI tracker, scorecards, funnel, trend, products, events and channels |
| [Website](#website) | Build | Building traffic scorecards, trend, source / medium, landing pages and devices |
| [Publish and verify](#publish-and-verify) | Finish | Publishing the report and handing over the link |
| [Metric definitions](#metric-definitions) | Reference | Looking up how each metric and ratio is calculated |
| [E-commerce events](#e-commerce-events) | Reference | Filtering the events table |
| [Explaining the skill](#explaining-the-skill) | Reference | Answering how the skill works |
| [Tools](#tools) | Reference | Finding the Porter Metrics action for each job |

## Connect Porter Metrics

Run this **before any other step**.

| Rule | What to do |
| --- | --- |
| Check | Call the Porter Metrics MCP `whoami` tool. A reply **with an account** means the connection works. |
| Not connected | **Stop the task** and help the user connect: sign in to the Porter connector of this plugin, then run the check again. |
| Resume | Continue with [Find the GA4 property](#find-the-ga4-property) **once the check passes**. |

## Pages in the report

The report always has these **two pages**, in this order, with these sections.

| Page | Section | What it shows |
| --- | --- | --- |
| Purchases | KPI tracker | Revenue, funnel and traffic metrics by day, week or month, with the comparison period |
| Purchases | Scorecards | Revenue, purchases, average order value, conversion rate, cart-to-purchase rate, checkout-to-purchase rate |
| Purchases | Funnel | Sessions → product views → add to carts → checkouts → purchases, with the rate each step keeps and the biggest drop named |
| Purchases | Trend | Revenue, purchases or conversion rate by day, with a switch between them |
| Purchases | Products | Views, carts, purchases, item revenue, average price and step rates by product |
| Purchases | Events | E-commerce events in funnel order, then any other key event, with counts and value |
| Purchases | Channels | Sessions, carts, checkouts, purchases, revenue, conversion rate and revenue per session by default channel group |
| Website | Scorecards | Sessions, engagement rate, new users, conversion rate, revenue per session, revenue |
| Website | Trend | Sessions or revenue per session by day |
| Website | Source / medium | The same funnel columns by session source / medium |
| Website | Landing pages | The same funnel columns by landing page |
| Website | Devices | The same funnel columns by device category, naming the device that converts best |

## Shared rules

These rules apply to **every section**.

| Rule | What to do |
| --- | --- |
| Default range | Open on the **last 7 days** compared with the 7 days before; the user can change both. |
| One daily query | Feed the KPI tracker, scorecards, funnel and both trends from **one query** of the additive metrics by `date`, covering the range and its comparison period together. |
| Breakdowns on the server | Ask Porter for each breakdown **already grouped**, sorted and capped: 50 rows for products, source / medium and landing pages, 200 for events, 10 for devices. Never count raw rows in the page. |
| Tables | Show **10 rows** with a Show more button, a color scale per column, and each value's change against the comparison period. |
| Comparison after | Draw the **current period first** and fill in the comparison when it arrives. |
| Ratios from sums | Rebuild every ratio from the sums of its own column or row, **never by averaging** daily ratios. |
| Money | Show revenue as a plain number with **no currency symbol**, and say in the tooltip that it is in the property's currency. |
| Tooltips | Give **every metric** a tooltip with its plain definition and its GA4 field name. |
| No account | A section with no property attached shows **a chip** naming Google Analytics 4 instead of an empty chart. |
| Show data as it is | Show `Unassigned`, `(not set)` and zero key events **as GA4 returns them**, and say in the section what they mean. |

## GA4 field rules

Every field is **`google_analytics_4_`** plus the GA4 API name. These rules were checked with `list_fields` and `query_data`.

| Rule | What to do |
| --- | --- |
| Landing page | Use **`landingPagePlusQueryString`**. There is no `landingPage` field through Porter. |
| Currency | GA4 gives **no currency field** through Porter, so read the currency from the property settings or leave the symbol out. |
| Unique users | Leave out `activeUsers` and `totalPurchasers`: a user active on two days **counts twice** when summed by day. `newUsers` adds up, since a first visit happens once. |
| Event counts | `addToCarts` and `checkouts` **count events**, so a session can add to cart more than once; say so on the funnel. |
| Product data | Read products in **their own query** with item fields only: `itemName` with `itemsViewed`, `itemsAddedToCart`, `itemsPurchased` and `itemRevenue`. |
| Revenue | `purchaseRevenue` is purchases **minus refunds**, and `itemRevenue` is the same at item level. |
| Key events | `keyEvents` **stays at 0** until an event is marked as a key event in GA4 Admin › Events; the events table says so when every row is 0. |
| Custom events | Call `list_fields` with the property's **`account_id`** to see its custom events and conversions as extra metrics. |

## Setup

### Find the GA4 property

| Rule | What to do |
| --- | --- |
| Search | Call **`list_accounts`** with connector `google-analytics-4` and the site or property name as `query`. |
| Confirm | Show the property name and id and ask the user to **confirm it** before building. |
| None found | When no property comes back, help the user **connect Google Analytics 4** in Porter, then search again. |

### Check the fields on the property

| Rule | What to do |
| --- | --- |
| Test query | Run `query_data` on the property for the **last 30 days** with `sessions`, `itemViewEvents`, `addToCarts`, `checkouts`, `ecommercePurchases` and `purchaseRevenue`. |
| No e-commerce data | When purchases and revenue **are 0**, tell the user the property does not send GA4 e-commerce events and ask whether to build the Website page only. |
| Item data | Run one `itemName` query; when it returns no rows, **leave the products section out** and say why. |

## Build

### Purchases

| Section | Query | Notes |
| --- | --- | --- |
| KPI tracker | The daily query | **Three groups**: Revenue (revenue, purchases, average order value, conversion rate, revenue per session), Funnel (sessions, product views, add to carts, checkouts, cart-to-purchase, checkout-to-purchase), Traffic (engaged sessions, engagement rate, new users) |
| Scorecards | The daily query | Each scorecard shows **its change** against the comparison period |
| Funnel | The daily query | Size each bar **against sessions**; label each step with the share of the step before that continues and its share of sessions |
| Trend | The daily query | **One switch** between revenue, purchases and conversion rate, with a one-line summary |
| Products | `itemName` × `itemsViewed`, `itemsAddedToCart`, `itemsPurchased`, `itemRevenue`, sorted by item revenue | Add **average price**, view-to-cart rate and cart-to-purchase rate |
| Events | `eventName` × `eventCount`, `keyEvents`, `eventValue`, sorted by event count | Keep the e-commerce events in **funnel order**, then any other event with key events above 0 |
| Channels | `sessionDefaultChannelGroup` × `sessions`, `addToCarts`, `checkouts`, `ecommercePurchases`, `purchaseRevenue`, sorted by sessions | Add conversion rate and revenue per session; name the channel with the **largest share of revenue** |

### Website

| Section | Query | Notes |
| --- | --- | --- |
| Scorecards | The daily query | Answered from the **same cached query** as the Purchases page |
| Trend | The daily query | **One switch** between sessions and revenue per session |
| Source / medium | `sessionSourceMedium` × the channel metrics, sorted by sessions | **Same columns** as Channels |
| Landing pages | `landingPagePlusQueryString` × the channel metrics, sorted by sessions | **`(not set)`** means sessions GA4 could not tie to a first page view |
| Devices | `deviceCategory` × the channel metrics, sorted by sessions | Name the device with the **best conversion rate** |

**The daily query** holds `date`, `sessions`, `engagedSessions`, `newUsers`, `itemViewEvents`, `addToCarts`, `checkouts`, `ecommercePurchases` and `purchaseRevenue`.

## Publish and verify

| Rule | What to do |
| --- | --- |
| Build | Draft the report with **`draft_report_spec`** and publish it with `publish_report_spec`, the property's `account_id` in the report's accounts. For a section the spec cannot express, build the report as a web project: `create_report`, then upload the build through the link `edit_report` returns. |
| Verify | Call `preview_report` and **fix every chart** its diagnostics name as broken or empty, except an empty section the property has no data for. |
| Private first | The report **starts private** to the user; share it only when they ask, with `share_report`. |
| Hand-off | Give the user the report link with the property name, the range, and **any section left out** and why. |
| Another store | To make the same dashboard for another property, call **`duplicate_report`** with the new property's `account_id` in `accounts_used`. |

## Reference

### Metric definitions

| Metric | Calculation | GA4 field |
| --- | --- | --- |
| Sessions | Sessions that began on the site | `sessions` |
| Engaged sessions | Sessions longer than 10 seconds, with a key event, or with 2 or more page views | `engagedSessions` |
| Engagement rate | Engaged sessions ÷ sessions | — |
| New users | Users on their first visit | `newUsers` |
| Product views | Product detail views, the `view_item` event | `itemViewEvents` |
| Add to carts | Times items were added to the cart | `addToCarts` |
| Checkouts | Times checkout started | `checkouts` |
| Purchases | Completed purchases | `ecommercePurchases` |
| Revenue | Purchase revenue minus refunds | `purchaseRevenue` |
| Average order value | Revenue ÷ purchases | — |
| Conversion rate | Purchases ÷ sessions | — |
| Cart-to-purchase rate | Purchases ÷ add to carts | — |
| Checkout-to-purchase rate | Purchases ÷ checkouts | — |
| Revenue per session | Revenue ÷ sessions | — |
| Average price | Item revenue ÷ units purchased | `itemRevenue`, `itemsPurchased` |
| View-to-cart rate | Units added to cart ÷ units viewed | `itemsAddedToCart`, `itemsViewed` |

### E-commerce events

Keep these events in the events table, **in this order**; leave out technical events such as `page_view`.

| Order | Event |
| --- | --- |
| 1 | `view_item_list` |
| 2 | `select_item` |
| 3 | `view_item` |
| 4 | `add_to_cart` |
| 5 | `remove_from_cart` |
| 6 | `view_cart` |
| 7 | `begin_checkout` |
| 8 | `add_shipping_info` |
| 9 | `add_payment_info` |
| 10 | `purchase` |
| 11 | `refund` |

### Explaining the skill

When the user asks how it works, say it **in plain words**:

| Question | Answer |
| --- | --- |
| What it does | It connects to your Google Analytics 4 property and builds a live dashboard of how visits turn into purchases, which products sell and where buyers come from. |
| Where the numbers come from | Straight from GA4 through Porter on every visit, so the report stays current. |
| What stays the same | The pages, sections, metrics and definitions, so two stores' dashboards compare side by side. |
| What it cannot see | Store orders outside GA4, the currency code, and unique users over a range; purchases are GA4's own count. |

### Tools

| Use | Tool | Parameters |
| --- | --- | --- |
| Connection check | `whoami` | none |
| Find the property | `list_accounts` | `connector` google-analytics-4 · `query` the site or property name |
| Check fields | `list_fields` | `connector` google-analytics-4 · `query` a keyword · `account_id` for custom events |
| Test and read data | `query_data` | `accounts` · `connector` google-analytics-4 · `metrics` · `dimensions` · `date_range` · `order_by` · `limit` |
| Draft the report | `draft_report_spec` | the pages and sections above |
| Publish the report | `publish_report_spec` | `draft_id` · `patch` |
| Custom build | `create_report` | `name` [Store] · GA4 e-commerce dashboard · `accounts_used` the property |
| Upload link | `edit_report` | the report id |
| Read the report | `get_report` | the report id; confirm the current version changed |
| Verify charts | `preview_report` | the report id |
| Copy for another store | `duplicate_report` | the report id · `accounts_used` the new property |
| Share | `share_report` | the report id, only when the user asks |
