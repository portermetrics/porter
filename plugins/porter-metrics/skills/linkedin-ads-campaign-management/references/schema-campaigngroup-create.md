# Schema campaigngroup create

### `linkedin_ads.campaigngroup_create`

Campaign groups organize campaigns under a shared budget/schedule. Pass the signed
`account_id` ref to `execute_action`.

Required: `account` (URN `urn:li:sponsoredAccount:<id>`), `name`, `schedule_start`
(epoch ms). `status` defaults to **DRAFT** (enum: ACTIVE, DRAFT). Creating a group
directly as PAUSED is rejected by LinkedIn (`STATUS_CHANGE_NOT_ALLOWED` null->PAUSED).

Optional: `total_budget_amount` + `total_budget_currency` (a lifetime budget,
requires `schedule_end`), `schedule_end` (epoch ms).

### `linkedin_ads.campaigngroup_update`
Partial update (see `references/partial-update-rule.md`). Mutable: `name`, `status`
(enum: ACTIVE, PAUSED, ARCHIVED, PENDING_DELETION), `total_budget_*`,
`schedule_start`, `schedule_end`. The `account` is immutable — you cannot move a
group to another ad account.

### `linkedin_ads.campaigngroup_delete`
DELETE only works on a **DRAFT** group. For a live group, set
`status: PENDING_DELETION` via `linkedin_ads.campaigngroup_update` instead.
