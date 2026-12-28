# Find existing

### Finding what the client already has (do NOT create)

Every call: `execute_action(action="facebook_ads.<verb>", account_id=<ref from list_accounts>, params={...})`.

1. **The right ad account.** `list_accounts(connector="facebook-ads")`. Clients often have
   several; "can't find my campaign" is usually the wrong account — confirm which when more
   than one could match.
2. **Find by name server-side.** Meta has no `search` param (it is ignored). Use `filtering`:
   `facebook_ads.campaign_list` with
   `params={filtering:'[{"field":"name","operator":"CONTAIN","value":"Spring Sale"}]', fields:"id,name,status,effective_status,objective"}`.
   Three things hide existing entities: a bare `search`/`name` param (ignored);
   `effective_status` (a FILTER — omit it to see PAUSED / ARCHIVED too); `limit` (default 25 —
   raise it or pass `paging.cursors.after` back as `after`). Always request `effective_status`:
   a `status: ACTIVE` campaign can still be `CAMPAIGN_PAUSED` by a parent.
3. **Drill down:** `facebook_ads.adset_list` / `facebook_ads.ad_list` with `parent_id` = the
   account's native id (`act_…`, shown by list_accounts), a campaign id, or (ads) an ad set id.
   Same `filtering` / `after` / `limit`.
4. **Read one object:** `facebook_ads.object_read` with `{object_id, fields}`; `fields` is a CSV
   string, never a JSON array. An ad's copy lives on the CREATIVE:
   `fields:"name,status,effective_status,creative{id,body,title,call_to_action_type,link_url,image_hash,video_id,object_story_spec,asset_feed_spec}"`.
   A 200 with fewer fields than you asked for means a wrong field path, NOT a missing
   permission — re-read with the nesting instead of telling the user they lack access.
