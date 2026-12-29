---
name: facebook-ads-campaign-builder
description: Plan and create new Facebook and Instagram ad campaigns - traffic, leads with instant forms, sales with the pixel, awareness, engagement and catalog ads - as paused drafts the user approves. Use when the user wants to create, launch, set up or draft a Facebook, Meta or Instagram campaign, ad set or ad.
---

# Build a Facebook campaign

Four steps: account, plan, approval, creation.

1. **Account.** `list_accounts(connector="facebook-ads", query="<name>")`.
2. **Plan.** Call `execute_action(action="facebook_ads_build.campaign_preview", account_id=..., params={...})` with the whole campaign as one structure. It writes nothing and looks up cities, interests, the Page, the pixel and forms by itself, so no other lookup is needed.
3. **Approval.** `ok`: write the plan in your reply (account, objective, budget, audience, placements, ad text and warnings, from `summary_for_user`) and ask for one yes. The user does not see tool results, so a reply that only says the plan is ready shows nothing. `needs_user`: ask only what `problems` lists. `blocked`: apply each `fix`, or explain what cannot be built. When the user already approved this exact plan with its budget in the request, show it and continue.
4. **Creation.** Call `execute_action(action="facebook_ads_build.campaign_create", account_id=..., params={...})`. Send the same structure with the `build_id` and `plan_hash` of the plan. Report the ids and that the campaign is PAUSED.

## Structure

```json
{"campaign": {"name": "Traffic - Colombia", "objective": "TRAFFIC", "special_ad_categories": [],
   "budget": {"mode": "ABO", "daily_amount": 10, "split": "each"}},
 "defaults": {"link": "https://example.com", "cta": "LEARN_MORE"},
 "ad_sets": [{"name": "CO 25-45", "targeting": {"countries": ["CO"], "age_min": 25, "age_max": 45}}],
 "media": {"main": {"url": "https://example.com/image.png"}},
 "ads": [{"name": "Ad 1", "message": "Primary text", "headline": "Headline", "media": "main"}]}
```

- Objectives: `TRAFFIC`, `LEADS`, `SALES`, `AWARENESS`, `ENGAGEMENT`.
- Budgets are the user's number in the account currency: 10 USD is `10`, 50.000 COP is `50000`. Never multiply by 100.
- One ad set per audience. Cities by name and country. Interests by their English name in Meta.
- Several ideas in one ad set for the same audience beat many ad sets with little budget each.

## Before planning

- Credit, loans, insurance, housing, jobs, politics: read the `facebook-ads-special-categories` skill. They change who can be targeted.
- Leads need the client's own privacy policy URL. Ask for it; never use another company's.
- App installs, excluding interests and Advantage+ Shopping are not possible here. Say so in the plan.

## Going live

Creating is not launching. Activating spends money and needs its own yes from the user.

## More detail

Read these only when the one-call plan cannot express the request.

- `references/one-call-build.md`: one call build
- `references/manual-flow.md`: manual flow
- `references/manual-setup-and-ad-sets.md`: manual setup and ad sets
- `references/manual-ads-and-launch.md`: manual ads and launch
- `references/objective-matrix.md`: objective matrix
- `references/leads.md`: leads
- `references/traffic.md`: traffic
- `references/sales.md`: sales
- `references/catalog.md`: catalog
- `references/params-campaign.md`: params campaign
- `references/params-ad-set.md`: params ad set
- `references/params-ad.md`: params ad
- `references/params-lead-form.md`: params lead form
- `references/several-images-or-videos.md`: several images or videos
- `references/buttons.md`: buttons

## Checklist

- **Before:** Collect objective, conversion location, event, country, audience, schedule, currency, budget level, Facebook Page, Instagram identity, creative, destination and tracking. Confirm special categories before targeting. Check that the selected identities, assets and event are available.
- **During:** Present the full hierarchy, daily or lifetime budget and destination previews. After approval create the campaign paused, with its ad sets and ads inside it. Stop if paused creation cannot be guaranteed. Reuse returned IDs and check for partial creation before retrying.
- **Answer:** Read back IDs, statuses, budgets and destination URLs. Report any missing objects. Require separate approval for activation.
