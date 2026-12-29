# Write master flow

### Master flow — Shopify store management

Every write goes through `execute_action(action="shopify.<verb>", account_id=<ref>, params={...})`;
the `account_id` ref comes from `list_accounts(connector="shopify")` (one row per store). Discover
params with `list_actions(task="…", connector="shopify")`. Admin API 2026-07; ids are GIDs like
`gid://shopify/Product/123` but every action also accepts the bare number.

**One action per job — do not chain what a single action already does:**

| Job | Action | Notes |
| --- | --- | --- |
| Create a product (with options, variants, images, collection) | `shopify.product_create` | ONE call: `options` + `variants[]` + `images[]` + `collection_id`; DRAFT unless `status=active`; `publish=true` to put it on the Online Store |
| Edit a product, its variants or images | `shopify.product_update` | `variants[{variant_id,…}]`, `images[]`, `remove_media_ids[]` in the same call; get ids from `shopify.product_get` first |
| Activate / draft / archive many products | `shopify.product_bulk_update_status` | ≤50 `product_ids` or a `collection_id`; per-product results; confirm with the user before ARCHIVED |
| "Delete" a product | `shopify.product_archive` | reversible; there is no hard delete |
| Find products | `shopify.product_list` | Shopify search syntax (`status:active`, `vendor:Nike`, `tag:sale`, `price:<=25`); `after` for the next page |
| Create / edit a collection, add products to it | `shopify.collection_create` / `collection_update` / `collection_add_products` | see `references/collections-smart-vs-manual.md` |
| Check / set stock | `shopify.inventory_list` → `shopify.inventory_set` | see `references/inventory-set-with-compare.md` |
| Discount code | `shopify.discount_create` | see `references/discount-scoping.md` |
| Look up orders / customers | `shopify.order_list` / `order_get` / `customer_list` / `customer_get` | reads only; see the shopify-reporting skill |
| Online Store pages | `shopify.page_create` / `page_update` | see `references/schema-page.md` |
| Live analytics (sales, sessions, inventory) | `shopify.analytics_query` | ShopifyQL, same numbers as the Shopify admin |
| Anything without a typed action (metafields, draft orders, order edits) | `shopify.graphql_query` / `shopify.graphql_mutation` | see `references/graphql-passthrough.md` |

**Read the answer, not just the status.** Compound actions (`product_create`, `product_update`,
`collection_create`, `bulk_update_status`) return the entity plus `steps[]`. A **207** with
`partial_failure=true` means the main thing was created but an optional step failed (typically an
image URL Shopify could not fetch): tell the user what succeeded and retry ONLY the failed step
(`shopify.product_add_media`), never the whole create.

**Errors** — Shopify's `userErrors` become HTTP 422; never report them as success. HTTP 403 does not
identify a missing scope or prove an app-approval problem. Possible causes include token permissions,
store access, and Shopify app approval. Inspect the store's permissions and app approval in Shopify;
use `connect_account(connector="shopify")` only if an authorization problem is independently confirmed.
If an app-approval problem is independently confirmed, offer to report it with `report_bug`. Show the user the text and send it only if they agree. For a duplicate
`handle`, choose a different handle before trying the write again.
