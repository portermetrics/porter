---
name: organic-traffic-analysis
description: Join Google Search Console and Google Analytics 4 to explain organic traffic - which pages get clicks, which convert and what caused a drop. Use for SEO questions that need both sources.
---

# Organic Traffic: analysis

1. Run two queries over the same dates: Search Console by `page`, and Analytics by `landingPagePlusQueryString` filtered to the Organic Search channel. They cannot be joined in one query.
2. Match them by path, without the domain and without parameters.
3. Do not expect clicks and sessions to be equal: consent, bots and redirects separate them. Watch whether the gap changes.
4. Drop: when clicks and sessions fall together, it is Google. When only sessions fall, look at the tag or the consent banner.
5. Order the pages to improve by impressions x distance to the first positions, and then by key events.

| Page | What to do |
|---|---|
| Many clicks, few key events | The page does not answer or does not lead anywhere: improve the content and the call to action |
| Few clicks, many impressions | Improve the title and the position |
| Few clicks, many key events | Valuable topic: write more about it |

Every `query_data` call names its `connector`. The same account can be listed once per company, with the same data: any connected one works. When one source fails, show the others and say which one is missing.
