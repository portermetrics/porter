# Graphql passthrough

### Raw GraphQL against the Admin API (2026-07)

Prefer a typed `shopify.*` action whenever one exists (better params, normalized output, safer). The
passthrough is for the long tail of the Admin API.

- `shopify.graphql_query(query, variables)` — read-only; a document containing a mutation is rejected
  (400). Paginate with `pageInfo { hasNextPage endCursor }` and pass the cursor through `variables`.
- `shopify.graphql_mutation(query, variables)` — any mutation the store's token allows, EXCEPT the
  blocklist: refunds (`refund*`), gift card writes (`giftCard*`), staff management (`staffMember*`),
  publishing or deleting themes, and theme file writes to the live theme. Blocked calls answer 403
  `blocked_mutation` before reaching Shopify — tell the user to do those in the Shopify admin.
  Every mutation is destructive by default: confirm the exact change with the user first and always
  select `userErrors { field message }` — they come back as 422.

Write the documents from the Admin API reference, not from memory: field names change between
versions (e.g. `Customer.email` → `defaultEmailAddress.emailAddress`, `Shop.billingAddress` →
`shopAddress`). Use variables for ids and inputs; never interpolate user text into the query string.
