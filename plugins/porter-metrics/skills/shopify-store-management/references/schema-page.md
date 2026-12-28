# Schema page

### Schema — Shopify page actions

- `shopify.page_create` — REQUIRED `title`. Optional `body_html` (HTML content), `handle`
  (must be unique; omit to auto-generate), `is_published` (storefront visibility),
  `template_suffix`. -> `pageCreate.page.id`.
- `shopify.page_update` — REQUIRED `id` (GID or numeric). Only provided fields change; set
  `is_published=false` to unpublish (the safe alternative to deleting a page).
- `shopify.page_get` — REQUIRED `id`. `shopify.page_list` — optional `first`, `query` (e.g.
  `title:About`).

A duplicate `handle` can cause HTTP 422. Page writes require `write_content`, but HTTP 403 alone does
not prove that permission is missing. Inspect the store's granted permissions and app approval in
Shopify before changing authorization. Use `connect_account(connector="shopify")` only if an
authorization problem is independently confirmed.
