# Organic spark ads

### What an authorization code is

Spark Ads run a creator's organic post as the ad creative. The post owner enables **Ad
authorization** on the post and gets an `auth_code`; an advertiser redeems that code in
Ads Manager (or through the Marketing API) and the post becomes usable as a `tiktok_item_id`
creative. The organic side of that handshake is on `tiktok-insights`; the ad side on
`tiktok-ads`. Both need the user's own connections — a code cannot be generated for someone
else's post.

### Generate — `tiktok_insights.post_authorize_set`

1. `execute_action(action="tiktok_insights.video_list", params={"fields": "[\"item_id\",\"caption\",\"video_views\",\"is_ad\"]"})`
   → pick the `item_id` ("my top video" = highest `video_views`; `is_ad: true` means it is
   already used in an ad).
2. ```
   execute_action(action="tiktok_insights.post_authorize_set", params={
     "item_id": "<item_id>",
     "is_ad_promotable": true,
     "authorization_days": 30      # 7 | 30 | 60 | 180 | 365 (default 30)
   })
   ```
   → `data.auth_code` (looks like `#1Ea2bc…=`), `auth_code_start_time`, `auth_code_end_time`
   (UTC), `authorization_days`. Give the user the code AND its end time.
   `is_ad_promotable: false` disables ad authorization (empty `data`); it cannot be disabled
   while the post is running in a Spark Ad.

### Check / extend / delete

- `tiktok_insights.post_authorize_status` (`item_id`) → the current code plus
  `auth_code_status`: `NOT_USED`, `IN_USE`, `EXPIRED`. Errors when the post never had a code.
- `tiktok_insights.post_authorize_renew` (`item_id`, `authorization_days`) → extends an existing
  code by that many days (180 + 180 = 360), or issues a new code if the old one was deleted.
- `tiktok_insights.post_authorize_delete` (`item_id`) → `auth_code_status: DELETED`. Pause the
  ads that use the post first, or TikTok refuses.

### Redeem on the ad side (tiktok-ads)

Redeeming the code binds the post to the ad account; TikTok exposes it afterwards as a
`tiktok_item_id` creative under an `AUTH_CODE` identity. Porter's `tiktok-ads` connector has
**no action that redeems a code**: the advertiser pastes it once in TikTok Ads Manager
(Assets → Creatives → Spark Ads posts → Apply for authorization) or the ops team does. After
that, `tiktok_ads.identity_list` shows the identity and `tiktok_ads.ad_create` takes
`tiktok_item_id` = the post's `item_id` with that identity (`identity_type: AUTH_CODE`) —
see `identity-requirement` in the tiktok-ads-campaign-management skill and the master flow. Tell the user exactly that: the code
is generated, the redemption step is theirs.
