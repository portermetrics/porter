# Identity requirement

### Identity is required — and must be an authorized TikTok account

Every standard in-feed ad needs an `identity_id` + `identity_type` on `tiktok_ads.ad_create`.

**Custom identities are deprecated.** Passing a `CUSTOMIZED_USER` identity now fails:

> `40002 Custom identities are no longer supported. Use an authorized TikTok
> account or the post authorized by the account.`

So `tiktok_ads.identity_list` may return an old `CUSTOMIZED_USER` entry that no longer
works. Valid paths for a new ad:
1. **Authorized TikTok account** — `identity_type: TT_USER` (or `BC_AUTH_TT` with
   `identity_authorized_bc_id`). The account must first be authorized to the ad
   account in TikTok Business Center. This is an operator/ops step; Porter's
   connector has no action to create/authorize an identity yet.
2. **Spark Ads** — use an organic post: pass `tiktok_item_id` (the post ID) with
   the matching Spark identity, instead of `video_id` + a custom identity.

A 403 on `tiktok_ads.identity_list` naming **Creative Management** is not the user's
connection: that permission is pending approval of Porter's TikTok app, so do not ask the
user to reconnect (see `references/error-recovery.md`). Ask for the identity id they see in Ads
Manager instead, and offer to report it once with `report_bug`. Show the user the text and send it only if they agree.

If no authorized identity exists, STOP and ask the user to authorize a TikTok
account in Business Center (or provide a Spark post) — do not retry with
`CUSTOMIZED_USER`.

**BC_AUTH_TT identities need `identity_authorized_bc_id`**: an
identity linked through the Business Center comes back from `tiktok_ads.identity_list` with
`identity_type: BC_AUTH_TT` and `identity_authorized_bc_id`. Pass BOTH `identity_id`,
`identity_type` AND `identity_authorized_bc_id` on `tiktok_ads.ad_create`; without the BC
id TikTok answers 40002 "Identity_type and Identity_bc_ID don't match" (reason
`IDENTITY_BC_ID_MISMATCH`). The ad group accepts the same three fields.
