# Connector support boundaries

### Shopify connector — support boundaries

**Typed actions** (ref `shopify.<verb>`, GraphQL Admin API 2026-07, same coverage as Shopify's own MCP):
- Products: `product_create` (compound), `product_update` (compound), `product_bulk_update_status`,
  `product_archive`, `product_get`, `product_list`; atomic `variant_create/update/delete`,
  `product_add_media`, `product_publish`.
- Collections: `collection_create`, `collection_update`, `collection_add_products`, `collection_get`,
  `collection_list`.
- Inventory: `inventory_list`, `inventory_set`, `location_list`. Discounts: `discount_create`.
- Orders / customers (READ): `order_list`, `order_get`, `customer_list`, `customer_get`.
- Analytics: `analytics_query` (ShopifyQL). Store: `shop_get`. Pages: `page_create/update/get/list`.
- Raw: `graphql_query`, `graphql_mutation` (blocklist below).

**Safe-by-default**: products are created DRAFT; "delete a product" → `product_archive` (reversible);
no hard product delete. "Delete a page" → `page_update` with `is_published=false`.

**By design, not typed (use `graphql_mutation` after confirming with the user)**: order edits, tags,
cancel/close, draft orders, customer create/update/delete. The retired REST-era refs answer with a
retirement notice naming the replacement.

**NOT supported — escalate, do not fake a call**:
- Refunds, gift card writes, staff/user management (Shopify's Admin API has no staff provisioning;
  only SCIM through an IdP), publishing/deleting themes, writing files to the live theme.
- Local image files sent directly: images go by public HTTPS URL. `prepare_upload(purpose="public_url", path="<file name>")` turns a local file into one.
- Orders older than 60 days unless the store's token has `read_all_orders`.

**Permissions**: HTTP 403 does not identify a missing scope or prove an app-approval problem.
Possible causes include token permissions, store access, and Shopify app approval. Inspect the
store's granted permissions and app approval in Shopify. Use `connect_account(connector="shopify")`
only if an authorization problem is independently confirmed. For a confirmed app-approval problem,
offer to report it with `report_bug` instead of repeating the call. Show the user the text and send it only if they agree.
