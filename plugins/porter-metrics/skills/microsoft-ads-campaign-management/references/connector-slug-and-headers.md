# Connector slug and headers

### Connector slug + required headers

Microsoft Advertising surfaces under the single slug `microsoft-ads` in Porter:
- `list_accounts(connector="microsoft-ads")` returns the account + a signed
  `account_id` ref you pass to `execute_action`.
- The write actions are `microsoft_ads.<verb>` (e.g. `microsoft_ads.campaign_create`,
  `microsoft_ads.ad_create`, `microsoft_ads.account_list`), discovered via
  `list_actions(task="…", connector="microsoft-ads")` and run via `execute_action`.

**Required headers (flat params).** Microsoft requires, on every Campaign
Management call:
- `CustomerId` — the manager/customer (the account-owning customer) id.
- `CustomerAccountId` — the ad account id; it MUST equal the account's numeric id.
  A mismatch is rejected.

`microsoft_ads.account_list` (Customer Management `Accounts/Search`) is the only action
that does NOT need `CustomerAccountId` (it is how you discover accounts) — it still
takes `CustomerId`.

Pass `CustomerId` / `CustomerAccountId` as flat entries in `params`, next to the
body fields. The OAuth access token and the Microsoft developer token are injected
server-side — never pass them.
