# Query footguns

These do not raise an error. They return a result that looks fine and
is wrong, which is why they belong in the read-before-presenting list.

**1. The automatic `cost_micros > 0` filter.** When
`google_ads_cost_micros` is in `fields`, Porter excludes rows with zero
spend. Paused or never-served campaigns silently disappear. Ask "how
many campaigns ran last month" with `cost_micros` in the field list and
a $0 campaign will not be in the answer. When zero-spend rows matter,
re-run swapping `cost_micros` for `google_ads_impressions` (no
automatic filter), or add an explicit filter on
`google_ads_impressions > 0`.

**2. Some resources ignore `date_range`.** Queries routed through
`click_view`, `audience`, `*_label` resources, change events or lead
form submission data do not apply the requested window — they return
historical or capped data, so expect more rows than the window should
contain. Prefer date-aware resources (level tables, conversion tables,
breakdown tables, geographic / search-term / keyword views) for any
time-windowed question.

**3. `conversions` vs the Google Ads UI.** Non-primary conversion
actions show in some UI views but are excluded from
`google_ads_conversions`. When the user's number differs from yours,
run the conversion-action breakdown before conceding or arguing — see
`references/conversions-and-roas.md`.

**4. PMax cost is whole-campaign, PMax impression share is Search-slot
only.** "Your PMax cost $5k and your IS is 14%" without stating the
scope of IS misleads. Always disclose — see `references/campaign-types.md`.

**5. An empty result is not an error.** `total_rows: 0` with the right
columns means "no data for that combination in that window". Common
causes: a zero-spend period plus footgun 1; a campaign type that does
not expose the requested breakdown (`search_term` on PMax → 0 rows); a
window that predates the campaign. Do not retry — explain which.

**6. Account currency is not in the numbers.** `cost_micros` and every
cost-derived field are in the account's configured currency, and
nothing in the reporting surface tells you which one. Never label a
figure "$" because it looks like dollars — read the currency first
(`account-troubleshooting` in the google-ads-campaign-management skill), and when comparing accounts,
disclose: "Account A in USD, Account B in EUR — not directly
comparable."

**7. Ratios and ratings get SUMMED when you drop the date dimension.**
A per-unit value is not additive, but a query with no time dimension
returns one row per keyword/campaign for the whole window and rated
fields come back added up. Measured live:
`google_ads_historical_quality_score` over one month returned values up
to **300** on a 1-10 scale. Treat a rating outside its own scale, an
average position in the hundreds, or an order-of-magnitude revenue jump
as an aggregation artifact — not a number to paste. Add
`google_ads_date` and average the daily rows yourself, or present the
field as a ranking and say the absolute value is unusable.

**8. Some failures are the account, not the query.** A row
`list_accounts` labels `"connected"` can still reject every read on
permissions. That is not something to fix by changing fields — see
`account-troubleshooting` in the google-ads-campaign-management skill.

### Anti-patterns

* **Do not memorize tap-side rules.** The MCP is the source of truth —
  if it rejects a combination, split. Do not "know better" than the
  error.
* **Do not fingerprint without measuring.** Run the campaign-type query
  before suggesting Search-only or PMax-only optimizations.
* **Do not invent fields.** If neither the field index nor
  `list_fields(connector="google-ads", query=…)` returns it, it does not
  exist — or it is a per-account custom field, so check
  `list_fields(connector="google-ads", account_id=<id>)`. The keyword
  filter is `query=`; there is no `search=` parameter.
* **Do not add `campaign_name` (or `ad_group_name`, or
  `ad_group_ad_ad_name`) to a `historical_quality_score` query.** That
  view has no campaign label column; the call will be rejected. See
  `references/specialized-reports.md`.
