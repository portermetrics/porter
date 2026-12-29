# Creative health — the two that cost money

**What you deliver:** the ads whose landing pages are dead and the ads Google has
disapproved or limited, ranked by the spend behind them.

## The call

```
execute_action("google_ads_analysis.creative_health", {
  "url_health": {"https://site.example/dead": 404, "https://site.example/ok": 200}
}, account_id="<id>")
```

## The URL probe is yours to supply

`url_health` maps each final URL to its HTTP status; use `0` for no response.
Fetching an arbitrary advertiser URL is a different trust boundary from reading
their Google Ads account, so the action does not do it for you.
When the user wants it, read each page with `web_scraping.firecrawl_scrape` and take the status
from its metadata, after telling them how many calls it takes.

Without it the URL leg is reported as **not assessed** — never as healthy. That
distinction matters: an empty finding that reads as "all pages fine" is worse
than an admitted gap.

## Why only these two

Ad Strength hygiene — headline counts, character usage, pinning — does not
reliably move performance. A 404 behind a live ad wastes 100% of every click it
receives, and a disapproved ad either does not serve or serves handicapped. These
two are unambiguous money.

The copy-quality questions belong to `references/rsa-copy-audit.md`.

## Ranking

By spend behind the broken entity. A dead URL on an ad that spent $4,000 last
month is the headline; the same fault on a paused ad is a footnote.
