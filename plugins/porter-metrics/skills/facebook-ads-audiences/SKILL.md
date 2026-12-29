---
name: facebook-ads-audiences
description: Create and use Facebook custom audiences and lookalikes - customer lists, website retargeting, value-based seeds and exclusions. Use when the user wants a lookalike, a retargeting audience, to upload customers to Facebook, or to exclude people from an ad set.
---

# Facebook audiences

- See what exists first: `facebook_ads.customaudience_list`.
- Lookalike: a seed audience plus a country. 1 % (`ratio: 0.01`) for similarity, 3 to 10 % for volume.
- Use an audience in an ad set with `targeting_custom_audiences: [{"id": "..."}]`; for retargeting keep `targeting_advantage_audience: 0`, or Meta expands beyond it.
- **Excluding an interest or behavior does not exist**: Meta removed it from the API. Only audiences can be excluded: build a custom audience of that group and send it in `targeting_excluded_custom_audiences`.
- Uploading customers sends personal data to Meta. Do it only with the user's file and their explicit request.
- Replacing or deleting an audience cannot be undone, and lookalikes built from it are lost.

- `references/lookalikes.md`: Create a lookalike / similar audience on Meta from a custom audience or customer list — 'crear un público similar', 'lookalike 1% of my customers', 'audiencia parecida a

## Checklist

- **Before:** Identify market, goal, exclusions, source audience and ad set. Check special category restrictions. Inspect supported audience types and eligible sources. For lookalikes confirm the seed, country and size. Never request raw customer lists in chat.
- **During:** Compare existing audience definitions and available reach estimates. Distinguish suggestions from strict targeting controls. Show inclusions, exclusions, geography and any expansion settings. If a requested control is unavailable, explain the gap.
- **Answer:** Return a targeting plan. With approval create or edit supported audiences and verify their IDs and status. Ask separately before attaching a new audience to live delivery.
