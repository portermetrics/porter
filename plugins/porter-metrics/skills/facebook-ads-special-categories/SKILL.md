---
name: facebook-ads-special-categories
description: Check Meta's special ad category rules before advertising credit, loans, insurance, financial products, housing, real estate, jobs or politics on Facebook or Instagram. Use when a campaign falls in one of these sectors, or when an ad was rejected for targeting by age, gender or zip code.
---

# Special ad categories

Declare the category on the campaign and drop the targeting Meta forbids. Never declare "none" to avoid the limits: Meta pauses the ads later.

| Sector | `special_ad_categories` |
|---|---|
| Loans, cards, insurance, investment, banking | `FINANCIAL_PRODUCTS_SERVICES` |
| Homes, rentals, mortgages | `HOUSING` |
| Job offers | `EMPLOYMENT` |
| Elections, political causes | `ISSUES_ELECTIONS_POLITICS` |

With a category declared:

- **Age is 18 to 65+.** No narrower range.
- **Every gender.** No men-only or women-only ad sets.
- No zip codes or small radius, and no interests about income, family, race or religion.
- `special_ad_category_country` lists every targeted country.

When the user asks for something forbidden, say which part cannot be done, why, and what the closest valid campaign is. Let the message and the creative speak to the intended group instead of the targeting.

- `references/categories.md`: When the brief is housing, loans / credit / financial products, employment, politics or gambling: how to declare the special ad category and which targeting it restricts

## Checklist

- **Before:** Ask what is being advertised, where it will run and what the landing page offers. Check the selected category, geography and available targeting options. Consult current official Meta rules for that location when available.
- **During:** Compare the declared category with the offer. Flag inconsistent or unavailable targeting choices. If the category is uncertain, pause setup and request a decision. Never suggest bypassing platform restrictions.
- **Answer:** Return a checklist of declared category, evidence, affected controls and unresolved questions. Do not certify compliance or launch the campaign.
