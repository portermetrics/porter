# Conversions and roas

### Three counters, three meanings

| Field | What it counts | Pick when |
|---|---|---|
| `google_ads_conversions` | Conversions credited by Google's attribution to the actions marked **primary** in the account. Matches the "Conversions" column in the Google Ads UI. | Default for "how many conversions did I get". |
| `google_ads_all_conversions` | Every tracked conversion event — primary actions PLUS phone calls, store visits, page views, "engagement" actions, cross-device. Typically 15-30% higher than `conversions` in active accounts. | The user asks for "all conversions", or wants offline / phone / store-visit conversions, or the brief is "everything that happened". |
| `google_ads_view_through_conversions` | View-only credit (no click). Display and Video viewability. | Awareness or video questions where view-through impact matters. |

Value fields pair strictly:

| Value field | Counter it pairs with |
|---|---|
| `google_ads_conversions_value` | `google_ads_conversions` |
| `google_ads_all_conversions_value` | `google_ads_all_conversions` |

Never divide one counter's value by the other counter.

### Default and disclosure

When the user just says "conversions", use `google_ads_conversions` +
`google_ads_conversions_value`, and ALWAYS disclose the choice and
offer the alternative:

> "You had 412 conversions worth $18.4k last month (the Conversions
> column in the Google Ads UI — primary actions only). Want
> all_conversions instead? That includes phone calls and store visits
> and is usually 15-30% higher."

Do not silently default to `all_conversions` when the user said
"conversions".

### When the user's UI disagrees with your number

Many accounts have non-primary conversion actions that show up in the
user's own UI views but that `google_ads_conversions` excludes. If the
user says "I see 500 in the UI, you say 412", the gap is almost always
those non-primary actions, which `all_conversions` does count.

Run the conversion-action breakdown and explain from the rows:

```
campaign_name + conversion_action_name + conversion_action_category
+ conversions + all_conversions + conversions_value
```

Do not assert the user's UI is wrong, and do not adjust your number to
match without knowing which actions caused the gap.

### ROAS

There is NO native ROAS field in the Google Ads API. Porter exposes
`google_ads_conversion_value_per_cost` as the canonical one: it is
`conversions_value / cost_micros` and matches the UI column "Conv.
value / cost".

| Goal | How to get it |
|---|---|
| "ROAS" (default) | `google_ads_conversion_value_per_cost`. Disclose: "ROAS was 3.2x last month (Conv. value / cost — Google's default ROAS column)." |
| All-conversions ROAS (including offline / phone / store) | Request `google_ads_all_conversions_value + google_ads_cost_micros` and divide in the response. Porter does not pre-compute an all_conversions ROAS. |
| Per-conversion-action value | Google does not split cost per conversion action, so there is no true per-action ROAS. Query `campaign_name + conversion_action_name + conversions_value` and campaign cost separately; any "action value ÷ campaign cost" is fully loaded and not additive — say so. |

`google_ads_value_per_conversion` is `conversions_value / conversions` —
value PER conversion, not per cost. It is NOT a ROAS; do not reach for
it when the user asks for ROAS.

Beware of target-vs-realized confusion in the other direction too: a
field describing a bidding **target** (a tROAS setting) is the
advertiser's goal, not the return actually achieved. If a ROAS-looking
number is implausibly round or identical across campaigns, check
whether it is a target before presenting it as performance.

### Always state the formula

Present ROAS with its definition and the alternative on offer. A bare
"your ROAS is 3.2" is ambiguous across three different computations,
and the user cannot reconcile it with their own dashboard.
