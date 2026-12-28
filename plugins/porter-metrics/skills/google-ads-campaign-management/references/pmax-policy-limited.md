# PMax asset group limited by policy — find the asset and the reason

**What you deliver:** for the asset group the user asked about, the list of
assets Google disapproved or limited — field type, the text (or the asset id
for images and videos), the approval status and the policy topic — and the
fix each one needs.

## Where the verdict lives

`asset_group_primary_status_reasons = ASSET_GROUP_LIMITED` only says *that*
something is limited. The *which* and *why* are per asset, on the link between
the asset and the asset group: `asset_group_asset.policy_summary`.

`query_data` is not the route. Its `google_ads_asset_policy_summary_*` fields
come from account, campaign and ad-group asset links — sitelinks, callouts and
other extensions — so PMax images and headlines never appear there, and the
connector refuses them next to `google_ads_asset_group_name`.

## The read

Call a Google Ads list action with a full GAQL `query` — any
`google_ads.*_list` action accepts one and runs it as-is. Use
`google_ads.ad_list` (`read_action` when it is offered, otherwise
`execute_action`) on the user's account:

```
SELECT campaign.name, asset_group.name, asset_group.primary_status,
       asset_group.primary_status_reasons,
       asset_group_asset.field_type, asset_group_asset.status,
       asset_group_asset.primary_status, asset_group_asset.primary_status_reasons,
       asset_group_asset.policy_summary.approval_status,
       asset_group_asset.policy_summary.review_status,
       asset_group_asset.policy_summary.policy_topic_entries,
       asset.id, asset.name, asset.type, asset.text_asset.text,
       asset.youtube_video_asset.youtube_video_id
FROM asset_group_asset
WHERE asset_group.name = '<asset group name>'
  AND asset_group_asset.status != 'REMOVED'
```

With `query` set, the action's other params (`fields`, `conditions`, `limit`)
are ignored — put everything in the GAQL. Quote the asset group name exactly
as the account spells it; if you only have the campaign, filter on
`campaign.name` instead.

## Reading it

- `approval_status` `DISAPPROVED` → the asset does not serve. `APPROVED_LIMITED`
  → it serves only in some places or to some audiences. `APPROVED` → not the
  cause. `UNKNOWN` with `review_status` `REVIEW_IN_PROGRESS` → still under
  review, nothing to fix yet.
- `policy_topic_entries` carries `topic` (the policy name, e.g. `TRADEMARKS_IN_AD_TEXT`),
  `type` (`PROHIBITED`, `LIMITED`, …) and, when Google gives them, `evidences`
  (the offending text) and `constraints` (the countries or networks where it
  is restricted). Quote the topic and the evidence; that is the answer.
- `asset_group_asset.primary_status_reasons` (e.g. `ASSET_DISAPPROVED`,
  `ASSET_UNDER_REVIEW`) confirms which links pull the group down.

Images and videos have no text: name them by `field_type` and `asset.id` (and
`asset.name` when set) so the user can find them in the asset group.

## The fix

Per asset: replace or edit the disapproved asset, or — when the user believes
the verdict is wrong — appeal it in Google Ads (Policy manager). An appeal is
the one step that happens in the Google Ads UI; finding the asset is not.

**Never tell the user** that the asset-level policy detail is not accessible
through the API, or that it is a Porter limitation. It is readable, with the
query above. If the read fails, say what failed and the error, not that the
data does not exist.

Performance questions about the same PMax campaign belong to
`pmax-diagnostics` in the google-ads-audit skill.
