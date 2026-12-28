# Search console query planning

Use **`query_data`**. There is also a raw
`google_search_console_searchanalytics_query` action in the catalog, but
it needs a URL-encoded `site_url` and `dimensionFilterGroups`; for
reporting it buys you nothing. Take the account ref from
`list_accounts(connector="google-search-console")` and the field ids from
`list_fields(connector="google-search-console")`.

**Four things that silently give you the wrong answer**

0. **Search Console cannot be joined to another connector in one
   `query_data`. Run two queries and join by date yourself.** Three
   forms, three different wrong answers — all measured, none of which
   errors:
   - `metrics=["clicks","sessions"], dimensions=["date"]` → 31
     well-formed rows with **`clicks: 0` on every one**. Search Console
     has zero coverage in the cross-connector catalog and the blend
     materializes that absence as a literal `0`. The most believable
     result and the most false.
   - prefixed metrics + **prefixed** dimensions → `row_count: 62`, two
     disjoint blocks: 31 rows with the SC clicks and an empty GA4 date,
     31 with the GA4 sessions and an empty SC date. **No row holds both.**
   - prefixed metrics + **unprefixed** `date` → the whole month of
     Search Console collapses into **one row with a blank date** (the
     correct monthly total, no daily breakdown) beside the GA4 rows.

   So: `query_data(accounts=[SC], metrics=["google_search_console_clicks"],
   dimensions=["google_search_console_date"])`, then a second call for
   the other connector, then join on the date in your own code. Same
   trap for pinterest-ads, google-dv360, facebook-public-data,
   sheets-source, bigquery, snowflake and postgresql.

   And if you are comparing organic traffic: GA4 `sessions` is **all**
   sessions. Segment with
   `google_analytics_4_sessionDefaultChannelGroup = "Organic Search"`
   or you are comparing organic clicks against total sessions.
1. **A filter `value` is ALWAYS a string, even against a metric.**
   `{"field": "google_search_console_position", "operator": "lte",
   "value": "5"}` — with `5` instead of `"5"` `query_data` fails
   validation outright.
2. **The calendar dimensions come back packed.** Measured 2026-10-07, for
   the Sunday 2026-09-27:

   | field | value | meaning |
   |---|---|---|
   | `_date` | `20260927` | YYYYMMDD |
   | `_week` | `202639` | year + week number, weeks start on **Sunday** |
   | `_year_week` | `2026-W39` | weeks start on **Monday** — not an ISO week |
   | `_day_of_week` | `0` | 0–6, **Sunday = 0** |
   | `_year_month` | `202609` | YYYYMM |
   | `_year_quarter` | `2026Q3` | |
   | `_month` | `09` | two digits |

   `_week` and `_year_week` disagree near a Sunday and around New Year;
   pick one and say which. Reformat before showing them; never echo
   `202639` as a date.
3. **`truncated` works now, but a bigger `limit` still is not the fix.**
   It used to come back `false` on a cut result; re-measured 2026-08-06 it
   returns `true` correctly. Trust it — and when it is `true`, narrow the
   query instead of raising the limit (see "the response has a size
   ceiling" below).

**An account is a PROPERTY, not a site**

The same site can exist several times — `sc-domain:example.com`,
`https://example.com/`, `http://example.com/` — and each is a separate
property with its own data. The `sc-domain:` one covers every subdomain
and protocol; the URL-prefix ones cover only that exact prefix. If the
user says "my site" and several appear, ask which, or prefer
`sc-domain:` and say which one you used.

**Fields**

Metrics: `google_search_console_clicks`,
`google_search_console_impressions`, `google_search_console_ctr`,
`google_search_console_position`.

Dimensions: `google_search_console_query`, `_page`, `_country` (ISO
alpha-3), `_device` (DESKTOP / MOBILE / TABLET), `_search_appearance`,
`_date`, and the calendar roll-ups `_week`, `_month`, `_year_month`,
`_quarter`, `_year_quarter`, `_year`, `_day_of_week`, `_year_week`.

`google_search_console_position_raw` is the per-row position `_position`
weights by impressions. It is internal and `list_fields` does not show it:
never query it, even if you know the name — on any roll-up it comes back
summed (384.6 where the real position is 12.98). Use
`google_search_console_position`.

**An empty `_search_appearance` is a real group, not missing data**

Asked for on its own, `_search_appearance` returns one row per special
appearance (`VIDEO`, `TRANSLATED_RESULT`, …) and only that traffic.
Combined with any other dimension — a calendar field counts, since it
adds the date — the traffic with no special appearance comes back too,
with the field empty. That is usually most of the clicks, so it tops a
list sorted by clicks. Label it "no special appearance".

**A metric filter hits the aggregate, at the grain you asked for**

The filter is evaluated on the aggregated row, not day by day, so a query
whose 30-day average position is 4.5 passes `lte "5"` even though single
days sat at 5.1 or 7.4. That is normally what the user means, but say it
out loud when it matters.

**`position` is weighted correctly at every grain — use it as-is**

`google_search_console_position` is computed as
`Σ(position × impressions) / Σ(impressions)` over whatever rows Porter
folds together, which is how Google computes it. Re-measured 2026-10-07 on
one property, September 2026: `12.98` by `_year_month`, and `13.98` /
`11.51` / `9.65` by `_device` + `_year_month` — no more sums in the
hundreds (the defect this section used to warn about was fixed in August
2026). Do not recompute it from `_date` rows, and never average daily
positions yourself: a plain mean is wrong whenever daily volume varies.

If you ever see a position above ~100, report it: it is not a rank.

**Worked example — keywords where I rank well AND have volume**

```
query_data(
  accounts=[<account ref from list_accounts>],
  metrics=["google_search_console_impressions",
           "google_search_console_clicks",
           "google_search_console_position"],
  dimensions=["google_search_console_query"],
  date_range={"preset": "last_30_days"},
  filters=[{"field": "google_search_console_position", "operator": "lte", "value": "5"},
           {"field": "google_search_console_impressions", "operator": "gte", "value": "50"}],
  order_by=[{"field": "google_search_console_impressions", "direction": "desc"}],
  limit=200
)
```

Several filters combine with AND. To go the other way — high impressions
but poor position, i.e. the pages worth optimising — use
`{"operator": "gt", "value": "10"}` on position (`gte "10"` would let
position exactly 10 through, which is not "worse than 10").

**The response has a size ceiling — a bigger `limit` is not the fix**

A wide result dies with `result (N characters) exceeds maximum allowed
tokens`, and the row is lost, not truncated. `limit=1000` over queries or
pages will usually hit it. So when `row_count` equals your `limit`, do
NOT simply retry with a larger one — narrow instead:

- drop metrics you are not going to show,
- tighten the filters (raise the impressions floor),
- or walk the set in non-overlapping bands on a metric
  (`gte "200"` + `lt "400"`, then `gte "400"` + `lt "900"`, …) and add up
  the counts.

Tell the user the list is partial and by what rule you cut it. Never
present the first N rows as if they were all of them.

Search Console data lands with a couple of days of delay, so a range that
ends today looks thin at the end. Prefer `last_30_days`, or a range
ending three days back, when the user is comparing figures.
