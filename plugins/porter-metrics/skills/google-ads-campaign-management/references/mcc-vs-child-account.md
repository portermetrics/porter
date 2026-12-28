# Mcc vs child account

### MCC (manager) vs child account

A **manager account (MCC)** sits on top and *manages* other accounts — it does
**not** serve ads. So `google_ads.campaign_create` (and any ad-serving write)
against an MCC is rejected by Google ("…is a manager account and cannot…"). This
is a Google rule, not a Porter limit — you can't force or override it.

Campaigns live in **child accounts**. When operating under an MCC you must pass
**both** ids, in the **same `params`** of the `execute_action` call:
- **`customer_id`** = the **child** account (the one that serves ads).
- **`login-customer-id`** = the **MCC** (the manager you log in through).

`login-customer-id` is a real param of the action's `params_schema` (a header Porter
sends for you) — pass it in `params` like any other field. **You must include it
explicitly on every write; Porter does NOT auto-derive it.** Omitting it is the #1
cause of `USER_PERMISSION_DENIED` ("the manager's customer id must be set in the
'login-customer-id' header"). Both `login-customer-id` and `login_customer_id` are
accepted. Check the action's `params_schema` via `list_actions` if you don't see it.

Never pass `company_id` or `source_user_id`: Porter resolves the identity from the
`account_id` ref that `list_accounts(connector="google-ads")` returns. A
`401 failed to resolve credentials` means that ref is wrong or stale, which is a
different error from the manager-account one above: list the accounts again and use
the ref as it comes.

### How to tell if an id is an MCC
- In `list_accounts(connector="google-ads")` a child shows as
  `Account Name (CHILD_ID) - Managed by MANAGER_ID` — the **MANAGER_ID is the
  MCC**, the CHILD_ID is what you want.
- Or check directly: `execute_action(action="google_ads.customer_verify_is_manager", …)` /
  `execute_action(action="google_ads.customer_get", …)` → `customer.manager = true`
  means it's an MCC (don't use it as `customer_id`).

### How to find a child account
Run `list_accounts(connector="google-ads")` with `customer_id` =
the MCC (and the MCC as `login-customer-id`). It returns the accounts under the
manager. Pick one with `customer_client.manager = false` (and `status = ENABLED`) —
that's an ad-serving child. Filter with
`conditions: "customer_client.manager = false AND customer_client.status = ENABLED"`.

### Recovering from the error
If a write failed with a manager-account or permission error: don't retry the same
way. Call `list_accounts(connector="google-ads")` on the MCC,
choose a child, and retry the create with `customer_id` = that child and
`login-customer-id` = the MCC — on **every** step of the chain
(budget/campaign/adgroup/ad).

### When there's genuinely no workaround
If the only Google Ads account connected in Porter is the MCC and it has **no**
child accounts (or none are ad-serving), there's nothing to write into. The user
must connect/select a child account in Porter, or create one under the MCC in the
Google Ads UI first. You can't promote an MCC into an ad-serving account.
