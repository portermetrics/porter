---
name: shopify-reporting
description: Answer questions about Shopify stores - orders, gross, net and total sales, average order value, products, customers, discounts and inventory, by product, channel, UTM or date. Use when the user asks for Shopify results, a report, a comparison between periods or a figure from Shopify.
---

# Shopify reporting

1. Find the account: `list_accounts(connector="shopify", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="shopify"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `shopify_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| orders | `orders` |
| sales, before anything | `gross_sales_order` |
| sales, after discounts and returns | `net_sales_order` |
| sales, with taxes and shipping | `total_sales_order` |
| average order value | `average_order_value` |
| units | `sale_quantity` |
| product | `product_title` - `variant_title` for sizes and colors |
| new and returning | `customer_type` |
| campaign that brought the order | `utm_campaign` |

## Read them right

- Say which sales figure you used: gross, net or total. Total = gross - discounts - returns + taxes + shipping.
- Use the dates of the store's own timezone.
- To match a report of the Shopify admin exactly, use `shopify.analytics_query`, which runs ShopifyQL on the store.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/query-planning.md`: query planning
- `references/orders-customers-lookup.md`: orders customers lookup
