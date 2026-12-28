# Categories

### Special ad categories

`special_ad_categories` takes an array; `["NONE"]` when nothing applies (never `[]`).

| Category | The brief is about |
|---|---|
| `HOUSING` | real estate, rentals, apartments, mortgages, property listings |
| `FINANCIAL_PRODUCTS_SERVICES` | loans, credit cards, financing, insurance, investments, installment plans, bank accounts, payments |
| `EMPLOYMENT` | hiring, vacancies, job offers, recruitment |
| `ISSUES_ELECTIONS_POLITICS` | candidates, elections, referendums, political causes |
| `ONLINE_GAMBLING_AND_GAMING` | betting, casinos, real-money games — **escalate** (boundary 6 of `not-supported` in the facebook-ads-troubleshooting skill) |

- `CREDIT` is retired by Meta for new campaigns (subcode 2909060): a credit offer is
  `FINANCIAL_PRODUCTS_SERVICES`. `CREDIT` only appears on old campaigns.
- Match intent in any language; a brand that IS the category ("…Realty", "…Credit") counts.
  Several can combine (`["HOUSING", "FINANCIAL_PRODUCTS_SERVICES"]` for mortgages); if any of
  them is gambling, escalate.
- Never fall back to `["NONE"]` to avoid restrictions — Meta pauses the ads later.

**The campaign of a categorised build** also sends `special_ad_category_country`: the ISO codes
of every country its ad sets target (`["CO"]`, `["US", "MX"]`). Without it Meta creates the
campaign but rejects every ad set (100/2909035, #2909034); Porter refuses the create earlier and
says so.

**Every ad set of a categorised campaign:** ages 18-65+ — send `targeting_age_min: 18` and no
`targeting_age_max` below 65 (a custom range → 2909035, #2909037) —, no `targeting_genders`,
no zip / small-radius targeting, `targeting_advantage_audience: 0`, no interests about income,
family status, race or religion. Politics also needs advertiser identity verification on the
account, done in Meta, not via the API.

EU / EEA targeting may require beneficiary / payer (DSA) information. This connector exposes no
DSA params — if Meta asks for them, see `error-codes` in the facebook-ads-troubleshooting skill and escalate.
