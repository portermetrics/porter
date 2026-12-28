# Pages query planning

### The six rules that make a LinkedIn Pages query fail or lie

Rules 2, 3 and 5 are the expensive ones: they do not raise an error, they change the
number. Read all six before composing the call — and if the user asked for an
engagement rate or a follower count over a period, read "Reading the numbers back"
too, because those two metrics are wrong on any row that spans more than one day.

**1. For a report, use `query_data`, not the `linkedin_pages.statistics_*` actions.**
Those actions are read-only but are raw LinkedIn passthroughs: they want an
`organizationalEntity` URN (not a Porter account id), return LinkedIn's nested
JSON rather than rows, and **default to lifetime totals unless you also pass
`timeIntervals.timeGranularityType` + `timeIntervals.timeRange.start` / `.end`** —
which is why they so often come back "lifetime only". Use `query_data`:

    query_data(accounts=[<account_id from list_accounts, verbatim>],
               metrics=["linkedin_pages_impressions", ...],
               dimensions=["linkedin_pages_yearMonth"],
               date_range={"from": "2026-07-01", "to": "2026-07-31"})

`metrics` and `dimensions` are separate lists — there is no `fields` argument — and
`date_range` is `{"from", "to"}` or `{"preset": ...}`, never `{"from","to"}`.
`accounts` takes the opaque `account_id` strings from `list_accounts`, not account
dicts you assemble.

**2. A single post field re-grounds the WHOLE query on the posts table.**
The moment any post-level field enters `metrics` or `dimensions` —
`linkedin_pages_post_count`, `postText`, `postUrl`, `postUrn`, `postTitle`,
`postCreationDate`, `postImage*` — Porter answers from the *posts* table, and
every other metric in the same call changes meaning. Measured on one account,
same range, same date filter, the only difference being `post_count` added to
the metric list:

    impressions 19311 -> 11598   (-40%)
    engagements  1611 ->  1028

**No error, no warning.** The smaller number is the posts' sum; the bigger one is
the page's own total. Only one answers "how did the page do in July". Keep page
totals and post breakdowns in **separate calls**, always.

**3. Post metrics are lifetime-per-post and ignore the window.** Each row's
`impressions` is that post's total since publication, not its share of your
`date_range`, and rows are matched on the post's *activity* in the window, not its
creation date — a post created before the window still shows up with its full-life
number. Rank posts against each other; never sum them into a period total.

**4. Lifetime and time-bound metrics cannot travel together.** Every page metric
exists twice — `linkedin_pages_impressions` (inside your `date_range`) and
`linkedin_pages_lifetimeImpressions` (since page creation, range ignored) — and the
same holds for reach, clicks, comments, shares, reactions, engagements, engagement
rate and every `*PageViews`. Mixing them returns:

> Sorry, you cannot combine lifetime and time-bound posts statistics

A monthly report wants the **time-bound** (unprefixed) names.

**5. Followers: `totalFollowers` is a snapshot and stands alone.** Combining it
with `newFollowers` / `newOrganicFollowers` / `newPaidFollowers` returns *"Sorry,
you cannot combine 'Total Followers' with either 'New Total Followers', 'New
Organic Followers' or 'New Paid Followers'"*. And **any date dimension on
`totalFollowers` returns 0.0 on every row** — it is not a daily series. **And
asking for it next to any other metric is just as wrong, only silently: it comes
back multiplied by the number of rows in the answer.** Measured: a July query
returned `191184` for a page with `9104` followers — exactly 21 × the real number,
21 being the days with data; the same query over June returned exactly 30 × the
same `9104`. There is no error and no warning. **Ask for it in a call of its own —
`metrics=["linkedin_pages_totalFollowers"]`, nothing else, no date dimension** —
and present it as "as of today". Note the second half of that: the value is the
current count even when you asked for a past range (both months above returned
today's `9104`), so **a past month's closing follower count cannot be obtained from
this connector**. Say so instead of improvising one. Growth
over a period is `newFollowers` (organic + paid), `newOrganicFollowers` or
`newPaidFollowers`, which do respect `date_range` and do break down by date.

**6. Time grain comes from a dimension.** `date_range` with no dimension returns
one aggregate row that matches the `yearMonth` row — verified. For a series use
`linkedin_pages_yearMonth`, `year_week`, `date` or `quarter`.
`linkedin_pages_month` alone is the month *number* and collapses years together.

### Worked calls

Monthly page summary — no post field anywhere in it, and **no `engagement_rate` and
no `totalFollowers`** (rules 5 and the ratio note below: on a multi-day row the
first is a plain average of daily rates and the second comes back multiplied):

    query_data(accounts=[<id>],
               metrics=["linkedin_pages_impressions", "linkedin_pages_reach",
                        "linkedin_pages_engagements",
                        "linkedin_pages_clicks", "linkedin_pages_reactions",
                        "linkedin_pages_comments", "linkedin_pages_shares",
                        "linkedin_pages_newFollowers"],
               dimensions=["linkedin_pages_yearMonth"],
               date_range={"from": "2026-07-01", "to": "2026-07-31"})

The engagement rate for that month is `engagements / impressions` from this same
row — divide it yourself. If the user also wants the follower count, that is a
third, separate call with `linkedin_pages_totalFollowers` alone.

Best posts — a SECOND, separate call, same metrics but with
`dimensions=["linkedin_pages_postText", "linkedin_pages_postUrl",
"linkedin_pages_postCreationDate"]` and
`order_by=[{"field": "linkedin_pages_impressions", "direction": "desc"}]`.

Audience breakdown — one demographic dimension per call
(`linkedin_pages_country`, `region`, `industry`, `seniority`, `jobFunction`,
`companySize`) with the page-view metrics.

### Reading the numbers back

* `linkedin_pages_ctr` **is** `clicks / impressions` — verified against the row.
* `linkedin_pages_engagement_rate` **is** `engagements / impressions` — but only on
  a single-day row. **On any row that covers more than one day, Porter returns the
  plain average of the daily rates, which is not the period rate.** Verified to
  eight decimals on two independent months: the 21 daily rates of July summed and
  divided by 21 reproduce Porter's July value exactly, and the same for June's 30.
  It is not a rounding difference — one measured month came back at `0.1570` when
  the period rate was `0.0662`, **more than double**, because two near-empty days
  (12 engagements over 8 impressions, 13 over 8) count as much as a busy one.
  **Always compute the period rate yourself: ask for `linkedin_pages_engagements`
  and `linkedin_pages_impressions` and divide the totals.** Never publish the
  returned `engagement_rate` for a multi-day row, and never sum it.
  _(An earlier version of this guide said the denominator was some other LinkedIn
  field and told you to report Porter's value as-is. That was wrong: it compared an
  already-aggregated row against the ratio of sums and mistook this defect for a
  definition.)_
* `linkedin_pages_engagements` **is** `clicks + reactions + comments + shares`
  (verified: 1102 + 482 + 12 + 15 = 1611).
* `reach` is unique impressions (`reach <= impressions`); sliced by a dimension,
  per-row reaches do not add up to the period reach.
* Ratios come back as fractions — `0.0892` is 8.92%.
* `linkedin_pages_real_time` forces a live API call and is much slower.
* These responses carry no `warnings` / `data_freshness`, so a range running past
  today is **silently truncated** to the last ingested day. Before presenting "the
  month", check the last row of a daily series and say whether it is closed.

### When accounts are missing

`list_accounts(connector="linkedin-pages")` returns nothing when the LinkedIn
member is not an **administrator** of any Company Page — page admin rights are
what Porter reads, not personal profile access. Re-run
`connect_account(connector="linkedin-pages")` and tick the page on the consent
screen.

Two traps when it *does* return rows:

* **`status: "connected"` does not guarantee a live token.** A listed, connected
  account can still fail with `reauth_required component=linkedin-pages`. That is
  the account's authorization, not your query — try another account before
  rewriting the call, and name the page that needs reconnecting.
* **The `hint` can contradict the payload**: dozens of accounts returned alongside
  a hint that an authorization "did not complete, so no accounts can be listed
  yet". It reflects *one* failing authorization among several. Trust the rows.
