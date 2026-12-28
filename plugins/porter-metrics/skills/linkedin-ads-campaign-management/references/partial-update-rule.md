# Partial update rule

### Updates are partial updates

Every `linkedin_ads.*_update` action (campaigngroup / campaign / creative) is a **partial
update**: a POST carrying the `X-RestLi-Method: PARTIAL_UPDATE` header and a body
shaped like `{"patch": {"$set": {<changed fields>}}}`. Porter builds that envelope
and the headers for you — you just pass the flat fields you want to change (only
those; omit everything else). A successful partial update returns **`204 No
Content`** (empty body) — treat 204 as success, not an error.

* Only send fields you actually want to change.
* Common use: flip `status` ACTIVE/PAUSED, adjust budget/bid, replace targeting.
* Each `targeting_*` field you send **replaces** that facet's existing targeting.

### Deleting
`linkedin_ads.*_delete` (DELETE) works only on a **DRAFT** entity (creatives: DRAFT or
processing-failed). For anything live, set `status` / `intendedStatus` to
`PENDING_DELETION` via the `linkedin_ads.*_update` action instead — a hard DELETE will be
rejected.
