---
name: ecommerce-comparison
description: Compare sales across Shopify, WooCommerce, Amazon Seller, Amazon Vendor, TikTok Shop and VTEX. Use for questions about several stores or marketplaces, total sales or products across channels.
---

# E-commerce: comparison

1. Agree on the stores, the period and one definition of sales: net, without taxes or shipping, is the fairest.
2. One query per channel. For WooCommerce, Amazon, TikTok Shop and VTEX, find the field names with `list_fields` before asking.
3. Check the currency and the timezone of each store. Never add different currencies.
4. Match products by SKU. Titles differ between channels.
5. Explain a change with orders x average order value on each channel before talking about causes.
6. Marketplaces charge fees and hold returns: sales are not profit. Say what is not included.

| Figure | Fields |
|---|---|
| Net sales | `net_sales_order` (Shopify) |
| Orders | `orders` (Shopify) |
| Product key | `sku` (Shopify) |

Every `query_data` call names its `connector`. The same account can be listed once per company, with the same data: any connected one works. When one source fails, show the others and say which one is missing.
