# Query planning

### Read this before composing any Meta Ads query

Porter runs every Meta Ads query live against the Facebook Graph API —
there is no materialized storage to read from. Four things decide
whether the call succeeds; the rest is in the routing table at the
bottom.

**1. Never invent an account id.** Discover first with
`list_accounts(connector="facebook-ads")`. Every row carries
`connection_status`: `"connected"` (already used in Porter, which
bills for it) or `"available"` (authorized in the third party but not
yet registered; billing starts the first time you query it,
so ask the user before querying one).

When the user named an account ("my Example Store account",
`act_1234567890`), use
`list_accounts(query="example", connector="facebook-ads")` — it lands
the exact match at top-1 even for partial substrings and numeric ids.
If the brief is generic and there is more than one, ask which. Never
silently pick one.

**2. You do not pass the level — Porter infers it** from the most
granular dimension you request:

```
ad_name      -> level=ad
adset_name   -> level=adset
campaign_name-> level=campaign
only account_name -> level=account
```

Those four are the only levels. Porter also decides, from the metric
names, whether the call routes to regular insights or unique-insights.

**3. The 17 breakdown families are mutually exclusive.** One query may
use breakdowns from ONE family only. `["age", "country_code"]` is
Demographics + Country and is rejected by Porter with a message
listing the legal groupings. This is the most common first-try
failure, and it is enforced by Porter — NOT by the MCP schema, so
`list_fields` will happily show you two fields that cannot travel
together. The families and their legal combinations are in
`references/breakdowns.md`; read it before composing a breakdown.

Separately, `action_type` and `action_type_value` combine with each
other and with **nothing else** — not even a campaign name.

**4. `date_range` has exactly two shapes.**

Shape A — `preset`, and the MCP enum has only these 7 values (any
other name is rejected before reaching Porter):

```
today, yesterday, last_7_days, last_30_days, last_month,
this_month, this_year
```

Shape B — `{"from": "YYYY-MM-DD", "to": "YYYY-MM-DD"}` for
anything else: last 90 days, last quarter, a specific month, or two
windows to compare (run two queries). Facebook keeps ~37 months of
insights; Porter auto-bisects long ranges, so wide windows work but
are slower.

### When the user just says "ROAS"

Use `purchase_roas_purchase` — general purchase, the ad set's
configured attribution window, which is what Ads Manager shows by
default. **Always disclose destination and window**, because Meta has
21 ROAS variants and the user may want another. The full matrix and
the disclosure wording: `references/roas.md`.

### `total_rows: 0` is not a malformed query

If the columns match what you asked for and `rows` is empty, the
account has no data for that period or those breakdown values. Do not
retry — tell the user the period is empty.

### Building a hosted REPORT instead of an ad-hoc query

Same field rules, but no `query_data`: `draft_report_spec` → `patch` →
`publish_report_spec` (`get_knowledge`, "report spec reference"; a chart the catalog lacks
is a `viz`). Build (`get_knowledge`, "report create static spa") only for what the spec
cannot express.

### Where the rest lives

| Skill | Fetch it when |
|---|---|
| `references/breakdowns.md` | Before any breakdown, or after "must be combined as follow". The 17 families, legal combos, regular vs unique metrics. |
| `references/roas.md` | The user wants ROAS, or questions the number you gave. |
| `references/fields-and-formats.md` | "by city", "CPL", "leads" — mapping user language to fields; date output formats; custom conversions. |
| `references/examples.md` | You want a worked `query_data` call to pattern-match against. |
| `references/attribution-windows.md` | "attribution", "7-day click", "view-through", or "doesn't match Ads Manager". |
