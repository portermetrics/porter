# Analytics 4 query planning

### Users are NOT additive — never add daily rows into a week or month

`google_analytics_4_totalUsers`, `google_analytics_4_activeUsers` and
`google_analytics_4_newUsers` count **distinct people** in the range you ask
for. A visitor who comes back on three days of the same week is one user
for that week but appears in three daily rows. Adding daily rows up into a
weekly or monthly figure double-counts every returning visitor: the total
comes out higher than GA4 shows, and the gap grows with the period.

**For a weekly or monthly table: one `query_data` call per period, with
that period as the range and no date dimension.**

```
query_data(
  accounts=[<property from list_accounts(connector="google-analytics-4")>],
  metrics=["google_analytics_4_activeUsers", "google_analytics_4_sessions",
           "google_analytics_4_screenPageViews"],
  dimensions=["google_analytics_4_pagePath"],
  date_range={"from": "2026-10-26", "to": "2026-11-01"},
  filters=[{"field": "google_analytics_4_pagePath", "operator": "eq", "value": "/pricing/"}]
)
```

Eight weeks = eight calls, one per week; three months = three calls. Do not
derive a period's users from `google_analytics_4_date` rows, and do not add
users across rows of different pages either: a person who saw two pages is
in both rows, so the sum of the page rows is not the site's users.

If a multi-day call refuses a users metric and names it, that is this rule
enforced: split by period as above, do not add `google_analytics_4_date`
and sum the days.

### What you CAN add up

Counts of things, not of people, add up across days and pages:
`google_analytics_4_screenPageViews`, `google_analytics_4_eventCount`,
`google_analytics_4_conversions`. `google_analytics_4_sessions` and
`google_analytics_4_engagedSessions` add up only approximately: a session
that crosses midnight counts once in each day, and GA4 estimates session
counts (HyperLogLog++), so summed daily rows run a few percent above the
period figure (measured: 239 by day vs 229 for the same 30 days). That gap
is GA4's, not a Porter error: quote the total of the per-period call and
use daily rows only for the trend.

Ratios (`google_analytics_4_sessionsPerUser`,
`google_analytics_4_screenPageViewsPerSession`) are never summed or
averaged: re-divide the per-period totals.

### Which users number matches the GA4 interface

What the GA4 interface calls "Users" in its reports is **active users**:
use `google_analytics_4_activeUsers`. `google_analytics_4_totalUsers` also
counts people who only fired background events and runs a little higher.
When the user compares your table with a screenshot, check this field and
that your period starts and ends on the same days as theirs before
anything else.

### Page path is not landing page

- `google_analytics_4_pagePath` ("Page path") — every page viewed. A
  session that sees three pages counts toward three paths.
- `google_analytics_4_landingPagePlusQueryString` ("Landing page + query
  string") — only the first page of the session, so each session lands
  once. It carries the query string: filter with `contains` on the path
  (`"value": "/pricing/"`), not `eq`.

A "Landing page" report in GA4 and a "Pages and screens" report give
different numbers for the same URL. Ask which one the user means, or say
which one you used, before presenting the table.
