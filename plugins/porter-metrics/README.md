# Porter Metrics

See all your marketing in one conversation. Ask Claude which channels bring sales, turn the answer into a report your team or client can open, and act on it without switching tabs.

Porter connects Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Google Analytics 4, Search Console, Shopify, HubSpot, Stripe and more than 25 sources in total.

## What you can ask

- "Which channel brought the cheapest sales last month?"
- "Put my Google and Meta spend next to Shopify orders in one table."
- "Build a weekly report for my client and email it every Monday."
- "Which campaigns are spending without results?"
- "Lower the daily budget of this campaign to 40 dollars."

## Get started

```text
/plugin install porter-metrics --marketplace portermetrics/porter
```

Sign in to Porter in your browser, then ask "connect my Google Ads account". For claude.ai and Claude Desktop, follow the [installation guide](https://mcp.portermetrics.com/install).

## What is included

- **The Porter server**, at `https://mcp.portermetrics.com/lite-mcp`: marketing data, saved analyses, hosted reports and actions on the platforms you connect.
- **Skills:** a cross-channel report, comparisons for paid media, social media, organic traffic and stores, and one set per platform to report, audit and manage: Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads, Google Analytics 4, Search Console, Instagram, Facebook Pages, TikTok, LinkedIn Pages, YouTube, Shopify, Stripe and HubSpot. The `porter-metrics` skill covers Porter itself.
- **Commands:** `/connect`, `/performance`, `/audit`, `/report`, `/export`, `/weekly-report`, `/budget-pacing`, `/seo`, `/social` and `/sales`. For Facebook and Instagram ads: `/facebook-ad-library`, `/facebook-audience-analysis`, `/facebook-automated-rules`, `/facebook-budget-pacing`, `/facebook-budget-plan`, `/facebook-change-budget`, `/facebook-competitor-matrix`, `/facebook-competitor-research`, `/facebook-creative-fatigue`, `/facebook-creative-test`, `/facebook-dashboard`, `/facebook-edit-campaign`, `/facebook-fix-error`, `/facebook-lead-forms`, `/facebook-new-campaign`, `/facebook-pause`, `/facebook-placements`, `/facebook-portfolio`, `/facebook-resume`, `/facebook-roas`, `/facebook-special-categories`, `/facebook-targeting`, `/facebook-utm`, `/facebook-video-script`, `/facebook-wasted-spend`.
- **From Porter's skill gallery:** `ad-creative-test-plan`, `ad-landing-page-outline-builder`, `ga4-ecommerce-dashboard`, `google-ads-ad-relevance-audit`, `google-ads-results-scraper`, `google-serp-scraper`, `landing-page-design`, `landing-page-hero-section-writer`, `linkedin-template-giveaway-post-writer`, `marketing-api-data-audit`, `marketing-data-dictionary`, `meta-ad-library-scraper`, `meta-ads-dashboard`, `meta-ads-utm-builder`, `meta-ads-video-script-writer`, `page-performance-analyzer`, `paid-media-brief-writer`, `report-builder`, `search-terms-audit`, `seo-brief-writer`, `seo-copywriting`, `seo-external-links`, `seo-internal-links`, `seo-page-prioritization`, `seo-topic-research`, `serp-analysis`, `short-form-video-script-interview`, `short-form-video-storyboard`, `social-media-content-brief-writer`, `website-scraper`, `website-seo-analyzer`, `youtube-script-writer`, `youtube-transcript-scraper`.
- **Agents:** a marketing analyst and a change reviewer, which never change anything, and a Facebook Ads analyst, which changes something only after you approve that exact change.

The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose.

## What it can do in your accounts

Porter only reaches the accounts you connect, with the access you grant when you sign in to each platform. Through it, Claude can:

- **Read** performance, campaigns, audiences, orders, customers, contacts, leads and invoices. Stripe is read-only: Porter never charges or refunds.
- **Create and change** campaigns, ads, budgets, audiences, products, discounts, contacts and deals. Changing budgets or activating ads **spends money** on that platform.
- **Publish** posts, photos, videos, comments and replies on your social profiles, and reports at a web address.
- **Send** emails and messages through the tools you connect, scheduled reports by email, and files to Google Drive, Sheets, BigQuery and other destinations you choose.
- **Delete** campaigns, ads, audiences, posts, comments, products, contacts, saved analyses and reports. Many platforms do not let you recover what is deleted.
- **Change access**: share a report by email or by public link, connect it to your own domain, connect or disconnect accounts, and edit user access in Google Analytics.
- **Automate**: run an action on a schedule or when an event arrives, and create, pause or delete those automations and the webhook addresses that start them. An automation keeps running until you pause or delete it.

You decide which actions need your approval in your connector settings. We recommend keeping approval on for anything that changes, publishes, sends or deletes.

## What Porter stores

- **Your business profile**: your website, industry and type of company, if you want Porter to remember them. Ask "what does Porter know about my business?" to see it or change it.
- **Problem reports and feature requests**: sent to Porter's team when you agree. Credentials are removed first.
- **Connected accounts, saved analyses and reports**, until you delete them.

Read the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms of service](https://portermetrics.com/en/tos/).

## If Claude cannot open a Porter link

Uploading a file or opening a report may need permission to reach Porter's domain. Add `*.portermetrics.com` in **Settings → Capabilities → Domains**.

Support: support@portermetrics.com
