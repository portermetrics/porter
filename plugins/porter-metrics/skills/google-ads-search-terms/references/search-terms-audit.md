# Google Ads search-terms audit

**What you deliver:** a ranked list of negative keywords to add, themes to expand,
and what each problem costs this account in real money — optionally published as a
hosted Porter report.

Each step below is ONE action call. The actions pull their own data; never fetch
search-term rows with `query_data` and pass them in. Use these refs verbatim and
do not search for alternatives — a search for "search terms" also returns the
generic reporting skills, and building the analysis out of raw rows re-derives it
differently on every run.

## Step 0 — scope, with the user

`list_accounts(connector="google-ads")` to get the account. Then establish two
things, because every verdict below depends on them:

- **`brand_terms`** — the advertiser's own brand and product names. Infer them
  first from the account itself (brand campaign names, the company name) and
  confirm only the doubtful ones. Branded search converts because the user had
  already decided; counted as generic it flatters every number.
- **the bar** — `target_cpa` for lead-gen, or `roas_breakeven` for ecommerce.
  If the user does not know it, say which one you assumed and move on.

`competitor_terms` and `geo_terms` are worth asking for when the account clearly
has conquest campaigns or serves specific regions.

## Step 1 — the money, first

```
execute_action("google_ads_analysis.search_term_insights", {
  "brand_terms": ["<brand>"], "competitor_terms": ["<rival>"],
  "target_cpa": 45, "date_range": {"preset": "last_month"}
}, account_id="<id>")
```

This is the dollar roll-up across every problem lane, split into `measured` and
`estimated` — never add those two together in a sentence. It runs the labelling
and per-term passes itself, so it needs no prior call. Lead with its
`totalPotential`: it is the number that makes the rest worth reading.

## Step 2 — the two recommendation lists

```
execute_action("google_ads_analysis.search_term_ngrams", {…same context…}, account_id="<id>")
execute_action("google_ads_analysis.search_term_performance", {…same context…}, account_id="<id>")
```

`search_term_ngrams` is where the list-level negatives come from — one negative
on a recurring token kills many bad terms at once, and that pattern is invisible
at the single-term level. `search_term_performance` is the per-term verdict and
carries `dollars_at_risk`.

## Step 3 — check before you recommend

```
execute_action("google_ads_analysis.negative_keywords", {
  "candidates": [{"text": "free", "match": "phrase"}, …]
}, account_id="<id>")
```

**Do not skip this.** It reads the account's existing negative map — campaign,
ad group and shared lists — and applies Google's real negative-match semantics,
so it catches a recommendation that something already in place blocks. It does
not check the account's positive keywords: whether a negative would strangle a
keyword the account is bidding on is still your call.

## Step 4 — adjudicate, then write

Apply `references/search-terms-contract.md` and the adjudication table in
`references/search-term-ngrams.md`. Then write:

- **headline** — the one-line insight, in money.
- **diagnosis** — where it leaks, stated through the funnel.
- **action** — the highest-dollar fix, as where / what / why.

## Step 5 — the deliverable

If the user wants it as a report: `draft_report_spec` → a `patch` with the
search-terms `table` (by `google_ads_search_term`) and the headline, diagnosis
and action as `text` → `publish_report_spec(draft_id=…, patch=[…])`
(`get_knowledge`, "report spec reference"); build (`get_knowledge`, "report create static spa") only for what
the spec cannot express. Publish it in one flow; a chat summary with the report
offered afterwards is not the deliverable.

## Retrying is safe

Every action here is read-only and pulls fresh data. A dropped call can simply be
repeated — nothing is written to the Google Ads account at any point.
