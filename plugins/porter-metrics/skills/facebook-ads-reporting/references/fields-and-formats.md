# Fields and formats

### `amount_spent` is NOT the spend metric — read first

Two fields look like spend; only one is a measure:

| Field | What it really is |
|---|---|
| `facebook_ads_spend` | The insights metric — spend for that row. Labelled "Amount spent". **This is the one you want.** |
| `facebook_ads_amount_spent` | The ad ACCOUNT's lifetime total, labelled "Account amount spent". Read once from the account object and repeated identically on EVERY row. |

Requesting `amount_spent` by date / campaign / ad returns the same
number on every row and nothing errors. `query_data` flags it in
`warnings` — surface that. `facebook_ads_spend_cap` and
`facebook_ads_balance` are the same trap.

The confusion is real: in the cross-connector catalog (`list_fields()`
with no connector, used by blends and hosted reports) `amount_spent`
IS the spend metric. The name does not survive being prefixed for a
connector query.

### Translating user language to fields

Phrasings whose mapping is not obvious from the field names:

| User says | Use this | Notes |
|---|---|---|
| "spend" / "gasto" / "amount spent" | `spend` | NOT `amount_spent` — see the section above. |
| "by city" | NO city breakdown exists. Fall back to `region`. | `business_city` is the advertiser's business address, not a user-location breakdown. |
| "by state" | `region` | Works for US states, Canadian provinces, etc. |
| "by place page" / location-tagged ads | NO place breakdown exists. Fall back to `region`. | Facebook dropped it; the old place-page fields are hidden from the catalog. |
| "by Facebook vs Instagram" | `publisher_platform` | Family 1 (Placement). |
| "by Reels vs Stories vs Feed" | `platform_position` | Family 1 — requires `publisher_platform` too. |
| "by mobile vs desktop" | `device_platform` | Family 16 (singleton). |
| "by phone model" | `impression_device` | Family 1 — requires `publisher_platform` too. |
| "CPL" / "cost per lead" | `cost_per_action_type` filtered to lead actions, or derived from `spend / lead`. | |
| "leads count" | `lead` (action) or `offsite_conversion_fb_pixel_lead` (pixel-based) | Different sources, different numbers — say which one you used. |
| "reach" / "alcance" | `reach` | Forces unique-metrics routing. |
| "frequency" | `frequency` | Same as above. |
| "result type" / "what result does this ad bring" | `results_indicator` (dimension) | Meta's **action type**, prettified — see the caveats right below before you use it. |
| the same, single-valued | `result_values_performance_indicator` (dimension) | Same vocabulary, one value. In practice the two are disjoint: rows that fill one leave the other `""`. |

#### `results_indicator` — three caveats, all measured

It is tempting to sell this as Ads Manager's "Results" column. It is not.

1. **The values are Meta's raw action types, not Ads Manager labels.** Real
   values from prod: `Link click`, `Like`, `Reach`, `Post engagement`,
   `Video thruplay watched actions`, `Leadgen other`,
   `Custom 1234567890`. A custom conversion shows its **numeric id**,
   never its friendly name, and an ad Ads Manager reports as "Leads" comes
   back as `Leadgen other`. Do not promise the user the wording they see in
   Meta — show the value and say it is the action type.
2. **One row per indicator, NOT comma-separated.** An ad with several result
   types comes back as several rows with the same `ad_name` (e.g. `#1 Keynote`
   appears three times: `""`, `Custom 1234567890`, `Link click`).
   Deduplicate on `ad_name` before counting ads, and never assume 1 row = 1 ad.
3. **It is often empty — including on the ads that spend.** Measured on one
   account for July 2026: every ad with real spend came back with
   `results_indicator = ""`, while the populated rows were all at `0.0` spend.
   Check for `""` and tell the user the column is blank rather than presenting
   an empty column as a finding.

Adding this dimension does not duplicate spend (each spending ad still appears
once), but it does add many zero-spend rows — filter or aggregate accordingly.

For ROAS see `references/roas.md`; the family numbers above are
explained in `references/breakdowns.md`.

### Date field output formats

These come from Porter's `parser_args.output_format`. They are
**strings, not ISO dates** — a common source of wrong sorting and
broken filters:

| Field | Format | Example |
|---|---|---|
| `date` | `YYYYMMDD` | `"20250905"` |
| `month` | `YYYYMM` | `"202509"` |
| `year` | `YYYY` | `"2025"` |
| `week` | Week number 0-53 (US convention) | `"35"` |
| `week_iso` | ISO week number 1-53 | `"36"` |
| `day` | Day of week 0-6 (Sunday=0) | `"5"` |
| `start_time`, `stop_time` | `YYYYMMDD` | `"20250905"` |

Sort and filter with these exact formats. String comparison is
chronological for `date`, `month` and `year` (lexicographic order
matches time order) but **not** for `week` / `day` — those are numbers
with no date meaning, so sorting them as strings gives nonsense.

### Field discovery, and its limits

`list_fields(connector="facebook-ads")` with no search is **capped at
75 fields** out of ~1,370: always pass `search`. The cap is a slice, not
the catalog. Conversions per attribution window are their own fields:
`references/attribution-windows.md`.

Custom conversions need an account scope — the account-less call does
not include them:

```
list_fields(connector="facebook-ads", account_id=<id>)
list_fields(connector="facebook-ads", account_id=<id>, field_type="custom")
```
