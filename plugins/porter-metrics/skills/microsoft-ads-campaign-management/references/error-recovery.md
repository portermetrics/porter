# Error recovery

### Error recovery — Microsoft Ads

**Batch errors live in the 200 body.** Add/Update/Delete operations return HTTP 200
with a **`PartialErrors`** array; an empty `CampaignIds`/`AdGroupIds`/`AdIds`/
`KeywordIds` (or a `null` at an index) means that item failed even though the HTTP
status is 200. ALWAYS inspect `PartialErrors` — each entry has `Code`, `ErrorCode`,
`Message` and `FieldPath`. Treat a non-empty `PartialErrors` as a failure, not a
success, and surface the `Message`.

**Common failures**
- *Account/customer header mismatch* — `CustomerAccountId` must equal the account's
  numeric id, and `CustomerId` must be the owning customer. Re-check both (see
  `references/connector-slug-and-headers.md`).
- *Wrong action ref* — actions are `microsoft_ads.<verb>` (e.g.
  `microsoft_ads.campaign_create`); the old `bing_ads_*` names are retired. Discover
  the current set with `list_actions(task="…", connector="microsoft-ads")`.
- *Editing immutable fields* — `keyword` `text`/`match_type` and `campaign`
  `campaign_type` can't be updated; delete + recreate instead.
- *Conversion-based bidding without tracking* — `MaxConversions`/`TargetCpa`/
  `TargetRoas` need conversion tracking configured on the account.

If a read (`*.list`) or write returns HTTP **404**, the endpoint path is wrong for
the deployed connector build — escalate (it is an infrastructure/version issue,
not something to retry with different params).
