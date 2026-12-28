# The four essential extensions

**What you deliver:** present or missing, per type, with what each absence costs.

## Why it matters

Extensions are free real estate. An ad with sitelinks, callouts and an image
occupies far more of the results page than a bare one, and takes attention that
would otherwise go to a competitor. They also feed Ad Rank — expected impact of
extensions is one of its inputs.

An account missing all four is usually the cheapest CTR fix available.

## Getting the data

`google_ads_analysis.creative_inventory` returns the campaign-linked extensions
alongside the ads.

## Reporting honestly around a known gap

The asset reads are **partially broken today** and you must not report a gap as a
zero:

- **callouts** read correctly;
- **image assets** currently error;
- **sitelinks and structured snippets** can return blank rows;
- **`asset_primary_status` comes back empty**, so active cannot be separated from
  REMOVED.

So a type that returns nothing means "not readable", not "not present". Say
which types you could verify and which you could not. Telling an advertiser they
have no sitelinks when they do is worse than saying you could not check.

Where the read is unreliable, confirm in the Google Ads UI before making the
finding — and say that is what you did.
