# Query planning

### 0 rows? The default `date_range` is `last_30_days`, not all history

Omitting `date_range` is **exactly** `{"preset": "last_30_days"}` — measured: both
return the identical rows. An account whose last post is older than 30 days comes
back `row_count: 0`. The posts exist; they are outside the window.

Verified on a live account (today = 2026-08-01):

| `date_range` | rows | oldest |
|---|---|---|
| omitted | 7 | `20260704` |
| `{"preset": "last_30_days"}` | 7 | `20260704` (identical) |
| `{"from": "2026-01-01", "to": "2026-08-01"}` | 54 | `20260107` |

**"My last post was in June" → pass an explicit range that covers June.** Do the
arithmetic before blaming the connector.

### A profile metric REPEATS on every row — it does not blank the dimension

`instagram_insights_media_count` and the follower metrics are account-level
snapshots. Put one next to a post dimension and the snapshot is **copied into
every row**:

```
metrics=["instagram_insights_media_count", "instagram_insights_post_reach"]
dimensions=["instagram_insights_media_type"]
→ ["454.0", "1848.0", "CAROUSEL_ALBUM"]
  ["454.0",  "464.0", "IMAGE"]
  ["454.0", "27180.0", "VIDEO"]
```

`media_count` is 454, not 1362. Summing that column triples it silently. **Never
put a profile metric and a post metric in the same call** — query them separately.

### One row per DAY, not per post

With only `instagram_insights_timestamp` as the dimension, posts published the
same day are collapsed into one row (measured: 3 posts on 2026-03-03 became a
single reach of 1125). Same range, same account: 54 rows by timestamp, **62** rows
by `timestamp` + `instagram_insights_id`. So a row count will not match the user's
post count unless you add the post id:

```
query_data(
  accounts=[<account_id from list_accounts>],
  metrics=["instagram_insights_post_reach", "instagram_insights_like_count"],
  dimensions=["instagram_insights_timestamp", "instagram_insights_id"],
  date_range={"from": "2026-01-01", "to": "2026-08-01"}
)
→ columns: [post_reach, like_count, timestamp, id]   # metrics first, then dimensions
  rows:    [["116.0", "0.0", "20260704", …], …]
```

Read values through `columns`, never by assumed position. Add
`instagram_insights_caption` to label each row with the post text. Confirm names
with `list_fields(connector="instagram-insights")` — they are prefixed; a bare
`reach` is rejected.

**Known limit:** `instagram_insights_id` comes back in scientific notation
(`"1.8324350485171964e+16"`), so it is unusable as a join key or to rebuild a post
URL. Use it to split rows, not to identify a post.

### Audience timing (online followers) — `query_data`, NOT `execute_action`

"When are my followers online", "mejor hora para publicar", "best time to post" is
a **third** family, account-level, with its own dimensions — and it is a
`query_data` call. `execute_action(action="query_data")` answers `action_not_found`:
`query_data` is a tool, called directly. `execute_action` only runs catalog rows
named `<connector>.<operation>`. The action `instagram_insights.insights_account`
also lists `online_followers`, but going through `query_data` is the supported path.

Metric `instagram_insights_online_followers`, plus ONE dimension:
`..._hour` (hour of day) · `..._day` (day of week) · `..._date` · `..._date_hour`.

```
query_data(
  accounts=[<account_id>], metrics=["instagram_insights_online_followers"],
  dimensions=["instagram_insights_online_followers_hour"],
  date_range={"preset": "last_30_days"})
→ 24 rows: [["223.0","00"], ["865.0","11"], ["886.0","14"], …, ["251.0","23"]]
```

Measured live: exactly 24 rows, hour as a zero-padded `"00"`–`"23"` string.

**It is an AVERAGE over the days in the range, not a total.** This is the opposite
trap to `media_count` above: that one repeats, this one is already a mean. Summing
the column is meaningless, and **any day inside the range with no data enters the
mean as a 0 and drags it down**. Measured on a live account with `..._day`:
`["678","0"], ["709","1"], ["711","2"], ["707","3"], ["709","4"], ["709","5"],
["551","6"]` — that `551` is not a quiet Saturday, it is one zero-day averaged into
five. Check the daily series with `..._date` before reporting a weekday as weak.

Two things the data does NOT tell you, so do not assert them:

- **`..._day` returns bare `"0"`–`"6"`**, with no label anywhere. Pin the mapping by
  cross-checking a few `..._date` values before naming weekdays.
- **The hour carries no timezone.** Confirm the peak against something the client
  already knows before turning it into a posting schedule.

Prefer a range of several weeks. On a 1–3 day window the boundaries of this stream
do not line up with the dates you asked for (measured: `from=to=2026-07-15` returned
`20260715` **and** `20260716`), so a narrow window is not a reliable way to read a
single day.

### Not 0 rows but an error message?

`query_data` answering *"To re-connect your Instagram data…"* (`error_type:
porter_error`) is a broken authorization, not an empty range — no `date_range`
fixes it. Call `connect_account(connector="instagram-insights")` and hand over the
card. The account must be **Business or Creator**, linked to a Facebook Page you
administer, and that Page ticked on the consent screen; a profile missing after
connecting: the "account missing after connect" guide (`get_knowledge`). `data_freshness.coverageUntil` tells you how
far the stored data actually reaches.
