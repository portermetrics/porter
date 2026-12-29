# Campaign creation master flow

### Master flow — LinkedIn Ads campaign end-to-end

All write actions run through
`execute_action(action="linkedin_ads.<verb>", account_id=<ref>, params={...})`.
Discover them + their params_schema with
`list_actions(task="create a LinkedIn Ads campaign", connector="linkedin-ads")`.
`execute_action` resolves identity from the signed `account_id` ref (from
`list_accounts(connector="linkedin-ads")`) — you do NOT pass source_user_id or
company_id. Inside the body you reference entities by **URN** (see
`references/money-urns-and-ids.md`).

```
discover account → linkedin_ads.campaigngroup_create → linkedin_ads.campaign_create → linkedin_ads.creative_create → activate
```

**0. Discover / connect the account.** Never invent an account id. Call
`list_accounts(connector="linkedin-ads")`; if the user has not connected LinkedIn,
run `connect_account(connector="linkedin-ads")` first. Use the signed `account_id`
ref for `execute_action`, and the account's URN (`urn:li:sponsoredAccount:<id>`)
for the body `account` field.

**1. Campaign group.** `linkedin_ads.campaigngroup_create` groups campaigns under a
shared budget/schedule. Returns the new id as `id` in the response body. Build its
URN as `urn:li:sponsoredCampaignGroup:<id>` for the next step. See
`references/schema-campaigngroup-create.md`.

**2. Campaign.** `linkedin_ads.campaign_create` under that group. Required: `account`,
`campaignGroup`, `name`, `type`, `costType`, `locale_country`, `locale_language`,
`offsiteDeliveryEnabled`, `schedule_start`, at least one `targeting_*` facet, and a
budget (`daily_budget_*` or `total_budget_*`). Set `format` to match the post the
creative will reference (`STANDARD_UPDATE` image/text, `SINGLE_VIDEO` video,
`CAROUSEL` carousel, `SPONSORED_UPDATE_EVENT` event); omitted, the campaign reads
back as `format: UNSUPPORTED`. Created DRAFT (a campaign under a DRAFT group CANNOT
be PAUSED). The new campaign id comes back as `id` in the body.
See `references/schema-campaign-create.md` and `references/targeting-facets.md`.

**3. Creative (the ad).** `linkedin_ads.creative_create` references the campaign URN
(`urn:li:sponsoredCampaign:<id>`) and a REQUIRED content URN (an existing
share/UGC post: `urn:li:share:<id>` / `urn:li:ugcPost:<id>`). Created
`intendedStatus=DRAFT`. See `references/schema-creative-create.md`.

**4. Activate.** The whole chain is created DRAFT for safety (DRAFT never serves
or spends). Launching spends money: show the total budget and wait for a yes of its own,
then partial-update TOP-DOWN: set the group ACTIVE first, then
the campaign, then the creative — a child cannot be more "live" than its parent
(e.g. PAUSED/ACTIVE under a DRAFT group is rejected). Use `linkedin_ads.campaigngroup_update`,
`linkedin_ads.campaign_update` and `linkedin_ads.creative_update` for the transitions. Leave
everything DRAFT while you verify with the `linkedin_ads.campaigngroup_list` /
`linkedin_ads.campaign_list` / `linkedin_ads.creative_list` reads. Updates are partial — see
`references/partial-update-rule.md`.
