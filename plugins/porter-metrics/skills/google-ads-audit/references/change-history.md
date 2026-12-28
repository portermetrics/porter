# Change history

**What you deliver:** a day-by-day change log in plain English, overlaid on daily
CPA so an edit and its consequence sit next to each other.

## The hard limit

**Google retains only the last 30 days of change history, counted back from
now.** Anything older is gone — not from Porter, from Google. A start date older
than that is refused outright, so a 30-day range ending yesterday already fails:
start no more than 29 days before today. Say so plainly when the user asks about
a change from two months ago, rather than returning an empty result that reads as
"nothing changed".

## The pull — two calls, never one

**Change-event fields and metrics cannot travel in the same `query_data` call.**
Google's `change_event` resource carries no performance metrics, and there is no
join from it to a table that has them, so a single field like
`google_ads_impressions` next to `google_ads_change_event_changed_fields` is
refused — the query is impossible, not malformed, and no date range or extra
dimension rescues it.

So:

1. `query_data` over the change-event fields alone, one account at a time, with
   the start date no more than 29 days before today. Campaign, ad group and asset attributes
   (`google_ads_campaign_name`, `google_ads_ad_group_name`) DO belong in this
   call — they live in the same table.
2. A **second** `query_data`, same account and same date range, for daily cost
   and conversions.

Then line the two up **by date** yourself so CPA can be read per day. Each call
succeeds on its own; the join is yours to do in the analysis.

## Translating

A raw change event is unreadable. Turn each into a sentence naming the thing that
actually changed:

- "Added negative keyword `free` (phrase) to *Acme_Life_SEM*"
- "Daily budget on *Acme_Auto_SEM* raised $80 → $140"
- "Target CPA on *Acme_Health_SEM* changed $45 → $32"
- "Paused *Acme_Renters_SEM*"

Group by day, then by change type. A flat list of 400 events is a dump, not a log.

## Correlating — carefully

Line the daily CPA up against the change dates and point out where a move
**follows** an edit. Then stop.

**Sequence is not cause.** Say "CPA rose 34% in the three days after the target
was cut to $32" — an observation the reader can check — not "cutting the target
caused CPA to rise". Seasonality, auction pressure and mix shift all live outside
the identity; per `metric-relationships` in the google-ads-reporting skill they are interpretations and
must be labelled as such.
