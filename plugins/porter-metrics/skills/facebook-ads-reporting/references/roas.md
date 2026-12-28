# Roas

"ROAS" maps to one of a finite set of fields in the connector's schema.

Every variant below is in the catalog: `list_fields(connector="facebook-ads",
query="roas")` returns all 21. An unfiltered listing is capped at 75
fields, so search instead of scrolling. Pick from the lists below; never
invent or paraphrase a name.

### Destination — pick by where the conversion happened

| Destination | Field |
|---|---|
| General purchase (any source) | `purchase_roas_purchase` |
| Website pixel purchase | `website_purchase_roas` |
| Mobile app purchase | `mobile_app_purchase_roas` |
| Catalog ads (omni) | `catalog_segment_value_omni_purchase_roas` |
| Catalog ads (website) | `catalog_segment_value_website_purchase_roas` |
| Catalog ads (mobile) | `catalog_segment_value_mobile_purchase_roas` |

### Attribution window

Available for the general, website and mobile_app destinations — NOT
for the catalog-segment ones:

```
(no suffix)            the ad set's configured window
_1d_click
_1d_click_1d_view
_7d_click
_28d_click
```

A full field name is `<destination>` + `<window suffix>`, e.g.
`website_purchase_roas_7d_click`.

### The default, and disclosing it

When the user just says "ROAS", use **`purchase_roas_purchase`** —
general purchase with the ad set's configured attribution. That matches
what Facebook Ads Manager shows by default.

Always name the destination and the window in your answer, so the user
can ask for a different one:

> "ROAS the last 30 days was 3.2x (general purchase, ad set's default
> attribution window). Want website-only, app-only, or a specific
> window — 1-day click, 1-day click + 1-day view, 7-day click, or
> 28-day click?"

If the user picks a different destination or window, use it for the
rest of the session. Porter does not persist that preference across
sessions — cross-session memory depends on the LLM client, so re-ask
rather than assuming a past choice still holds.

### Rare variants

Only emit these when the user asks explicitly:

- `website_purchase_roas_perc` — website ROAS expressed as a percentage.
- `value_mobile_app_roas`, `unique_action_mobile_app_roas` — legacy /
  niche mobile-app variants.

### When the number is questioned

A ROAS that disagrees with the user's Ads Manager view is almost always
a different variant, not a wrong number: a different attribution window
or website-only versus general purchase. Name the variant you used
before adjusting anything, and offer to re-run with theirs.
