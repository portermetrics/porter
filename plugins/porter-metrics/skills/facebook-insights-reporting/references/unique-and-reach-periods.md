# Unique and reach periods

### A Page "reach" number is never the range you asked for

Meta's Page Insights API only serves unique/reach values over three fixed
windows — **`day` (1), `week` (7), `days_28` (28)**. There is no "unique over an
arbitrary range" call. So when you ask for a `*_unique` field
(`page_impressions_unique` and the other `*_unique` fields `list_fields` offers)
Porter picks the
**nearest supported window** to the range you gave and returns that.

The rule, exactly as Porter implements it, when **no date dimension** is in the
query:

| Your range | Window actually returned |
|---|---|
| 1–4 days | `day` |
| 5–17 days | `week` |
| 18–31 days | **`days_28`** |
| more than 31 days | **do not ask** — see the warning below |

(The pick is whichever of 1 / 7 / 28 is closest to your range length.)

**A longer range can return a SMALLER number, silently.** Two
example Pages, `page_impressions_unique` with no date dimension:

| Range | Page A | Page B |
|---|---|---|
| 1–31 jul (31 days) | 15,000 | 5,000 |
| 1 jun–31 jul (61 days) | **11,000** | **3,400** |

A range that *contains* the other returns **less** reach — no error, no
`warnings`. The connector's code does carry a guard for this (*"To report more than 31
days of data for unique or reach fields, please select the 'Year Month', 'Year
Week', or 'Date' field"*) but it was **not** observed firing. So: **never ask a
unique field over more than 31 days** without adding `Yearmonth`, `Yearweek` or
`date`, and never present such a number as reach.

The corollary for any range: what comes back for several days is an **aggregate
over stored daily values**, not a de-duplicated reach for your range — the
response carries `data_freshness`, so it is served from storage, and its
aggregation rule is not visible in the payload. Treat every multi-day unique
figure as an approximation whose window you must state.

**This is the whole answer to "why doesn't it match Business Suite".** Asking for
1–31 July returns a **28-day** unique, and Business Suite shows a **31-day** one
that it de-duplicates itself and never exposes through the API. A gap of a few
percent, with Porter *lower*, is the expected result — not a bug and not stale
data. Example: `page_impressions_unique` 15,500 (Porter, 28-day window) vs
16,500 ("Espectadores" in Business Suite, 31 days).

**So say the window.** Report it as "≈15,500 people over a 28-day window" rather
than "15,500 in July". A reach number without its window is wrong by
construction.

### Never add up daily unique values

If you request a `*_unique` field together with a date dimension you get one row
per day, each a **1-day** unique. Summing them counts the same person once per
day they came back — it is not a monthly reach, and it will overshoot Business
Suite badly. There is no way to derive a range-unique from daily uniques.

### The date dimension overrides the window

When the query does include a date field, that field — not the range length —
decides the window:

| Date dimension requested | Window |
|---|---|
| `date` or `timestamp` | `day` |
| `Yearweek` | `week` |
| `Yearmonth` | `days_28` |
| any other date field alone | **error**: *"Please select Year Month, Year Week, or Date fields."* |

So **`Yearmonth` is the closest thing to a monthly reach** — and it is still a
28-day window, not the calendar month.

### Errors you will actually hit

* **`(#100) The value must be a valid insights metric`** — Meta retired the
  classic Page reach metrics, and one dead field **fails the whole call**, so a
  query mixing good and retired fields returns nothing. Observed asking
  `page_impressions_unique` + `page_impressions_organic_unique` +
  `page_impressions` together; `page_impressions_unique` **alone works**.
  `list_fields` no longer offers the retired ones (paid/organic/viral/nonviral
  reach and impressions, `fans`, `page_fan_adds`, `page_fans_online_per_day`, …),
  but a saved report or blend can still carry them: if a call breaks, add fields
  **one at a time** and drop whichever breaks it.
* **Two of them ARE isolated**:
  `facebook_insights_fans` and `facebook_insights_page_engaged_users` each fail
  **alone**, on an account and range where `facebook_insights_follows`,
  `_page_impressions`, `_page_impressions_unique`, `_page_daily_follows` and
  `_post_count` all answer. The failure arrives as a generic `porter_error` with
  the provider's text omitted, so it does not look like a field problem — drop
  those two first. Nearest published fields: `facebook_insights_follows` for page
  likes and `facebook_insights_page_post_engagements` for engaged users; neither
  is the same definition, so say which one you reported.
* `Week` combined with a unique field when the window resolved to `days_28`:
  *"If you need to combine the 'Week' dimension with 'unique' fields, you also
  need to include either the 'Year Week' or 'Date' fields in your chart"* → add
  `Yearweek`.

### You cannot verify the window from the response

`query_data` does not report which window it applied — no `warnings`, no label.
The window in this skill comes from the connector's code, not from the payload, so
state it as the rule you applied, and never claim a calendar-month reach.

### Scope of the rule

It applies only when a `*_unique` field is in `metrics` — Porter checks the
fields you actually requested. Non-unique Page metrics (`page_impressions`,
`page_post_engagements`, `page_views_total`, `page_fans`, …) do not go through
this branch. They are still Page Insights numbers, so before declaring a
mismatch on those a bug, check that the user is comparing the same window and the
same metric definition Business Suite uses.

    list_accounts(connector="facebook-insights")   # a Page, not an ad account
    list_fields(connector="facebook-insights", query="unique")
    query_data(accounts=[...], metrics=["facebook_insights_page_impressions_unique"],
               date_range={"from": "2026-07-01", "to": "2026-07-31"})
