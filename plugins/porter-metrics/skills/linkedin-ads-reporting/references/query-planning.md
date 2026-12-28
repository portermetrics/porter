# Query planning

### Ratio and cost-per metrics: Porter computes them — request them directly

`ctr`, `cpc`, `cpm`, `cvr`, `openRate`, `viewRate`, `frequency`, `costPerReach`,
`costPerThousandReach`, `costPerImpression`, `postClickConversionRate`,
`postViewConversionRate` and **every** `CostPer*` are formula fields. LinkedIn
does not report them; Porter fetches their inputs and computes each one as a
**ratio of sums** over the row, so they are correct on any grain and any date
range:

| Field | Formula |
|---|---|
| `linkedin_ads_ctr` | clicks / impressions |
| `linkedin_ads_cpc` | costInLocalCurrency / clicks |
| `linkedin_ads_cpm` | 1000 × costInLocalCurrency / impressions |
| `linkedin_ads_viewRate` | videoViews / impressions |
| `linkedin_ads_frequency` | impressions / approximateUniqueImpressions |
| `linkedin_ads_costPerThousandReach` | 1000 × costInLocalCurrency / approximateUniqueImpressions |
| any `linkedin_ads_CostPer<X>` | costInLocalCurrency / \<x\> |

Reading them back:

* Rates are fractions — `0.025` is 2.5%. Costs are in the account's currency.
* Every quotient is wrapped in `IFNULL(..., 0)`: a **0 means the denominator was
  0** (no impressions, no clicks, no reach). If a ratio is 0 while its inputs in
  the same row are both above 0, that is a Porter defect — say so, and give the
  quotient of the inputs instead.
* `frequency`, `costPerReach` and `costPerThousandReach` depend on reach, so they
  inherit its limits (92 days, no week dimension — see "Reach" below).

### One entity grain per query — this is the rule that breaks queries

LinkedIn's reporting API answers **one entity grain per call**. Porter picks it
from the dimensions you ask for, and the **most granular one wins**:

    ACCOUNT  <  CAMPAIGN_GROUP  <  CAMPAIGN  <  CREATIVE

So asking for campaign *and* creative dimensions returns **creative rows** — not a
campaign x creative cross. Ask for the grain you actually want; the parent columns
come along with it. No dimensions at all = a single aggregate row for the account.

Date dimensions are orthogonal: they combine with any grain and never change it.

### Demographics: exactly one, and never with creative

The demographic dimensions — country, region, seniority, job title, job function,
industry, company, company size — go through a separate request path with two hard
limits:

1. **One demographic per query.** Two or more is rejected with *"you can't make
   combinations with Demographic dimensions"*.
2. **Only alongside account, company, campaign or campaign-group dimensions.**
   Pairing a demographic with a **creative** or **conversion** dimension is rejected
   with that same message.

Ask for campaign + one demographic. If you need two breakdowns, run two queries.

### Conversion dimensions

A conversion dimension may only be combined with an account or company dimension
(three dimensions maximum). Anything else is rejected with *"you can't make
combinations with Conversion dimensions"*.

### Reach: the field is not called "reach"

The metric labelled **Reach** has the id **`linkedin_ads_approximateUniqueImpressions`**.
Searching `list_fields(query="reach")` does **not** return it — you get
`costPerReach` and `costPerThousandReach` instead. Porter is not missing reach; the
id just does not contain the word.

It is refused when the date range exceeds **92 days**, and it cannot be combined
with a **week** dimension. Both come back as explicit errors, so narrow the range
before asking rather than after.

### Audience reached is NOT the audience targeted

`memberSeniority`, `memberJobTitle`, `memberJobFunction`, `memberIndustry`,
`memberCompany`, `memberCompanySize`, `memberCountryV2`, `memberRegionV2` are the
people the ads **actually reached** — that is what a reporting question asks for.

The `targeting_seniorities` / `targeting_job_titles` / `targeting_industries`
parameters are a different thing entirely: they are who the campaign was **aimed
at**, set at campaign creation. Same words, opposite data. Never answer a reporting
question from targeting parameters.

### "Last quarter" is not a preset

`query_data` presets are `today`, `yesterday`, `last_7_days`, `last_30_days`,
`last_month`, `this_month`, `this_year`. There is no `last_quarter` /
`this_quarter` / `last_90_days` — pass the explicit `{"from": ..., "to": ...}`
range instead. (The blend export vocabulary is wider; the two are not
interchangeable.)

### Putting it together

    list_accounts(connector="linkedin-ads")     # take account_id verbatim
    list_fields(connector="linkedin-ads")       # confirm the exact field ids
    query_data(accounts=[...], metrics=[...], dimensions=[...], date_range={...})

Pick the grain first, then the metrics, then at most one breakdown. If a query is
rejected, drop back one grain rather than adding dimensions.
