# The journey — search term → keyword → ad → landing

**What you deliver:** a PASS / REVIEW / FAIL per ad group, the link where the
chain breaks, the highest-leverage fix, and the spend flowing through broken
journeys.

## Step 1 — build the packets

```
execute_action("google_ads_analysis.alignment_packets", {
  "date_range": {"preset": "last_month"}
}, account_id="<id>")
```

This rolls a search-term pull of thousands of rows down to **one packet per ad
group** — the top keywords, the terms they actually matched, the ad copy that
answered them, and the landing URL. That collapse is the whole reason the
judgment that follows stays affordable.

It joins the landing page on the **full canonical URL** (host + path), never the
last path segment: `/en/pricing` and `/fr/pricing` both end in "pricing" and
would collide into one page.

## Step 2 — read the landing pages

Scrape the highest-spend landing URLs with Porter's own scraping action — see
the "web scraping router" guide (`get_knowledge`) if you need the exact ref. Read the **whole** page but
weight the **H1 and hero** most: that is what the visitor sees before deciding to
stay.

If scraping is unavailable, the landing leg is REVIEW for every journey — say so
rather than passing journeys you could not see.

## Step 3 — judge the scent

Per journey, ask at each link whether the next thing delivers what the previous
one promised:

| Link | The question |
|---|---|
| term → keyword | Did this keyword deserve to catch this query? |
| keyword → ad | Does the ad copy speak to what was searched? |
| ad → landing | Does the page deliver what the ad promised? |

**Three states, no numeric score.** PASS, REVIEW, FAIL. A 7.3/10 relevance score
implies a precision this judgment does not have.

Name **where** it breaks — a journey can have a perfect ad and a page about
something else, and the fix is entirely different from a mismatched keyword.

## Step 4 — the roll-up

Total the spend flowing through FAIL journeys. That number is the finding; the
individual verdicts are its evidence.
