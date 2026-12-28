# Account troubleshooting

When a Google Ads read fails, first decide whether the problem is the
field set (`field-combinations` in the google-ads-reporting skill) or the account. These are
the account ones.

### "connected" but every read is rejected

`list_accounts` can return `status: "connected"` for an account whose
reads all fail with:

```
the manager's customer id must be set in the 'login-customer-id' header
```

Two things matter here:

* **You cannot fix it from the call.** The Google Ads *actions* do take
  a `login-customer-id` param, so the fix documented for
  `execute_action` looks like it should apply here. It does not:
  `query_data` has no such parameter. Do not go looking for a header to
  set on a read.
* **It means the stored account pair is wrong.** Porter keys Google Ads
  accounts as `<customer_id>-<login_customer_id>`; this error says the
  manager half is missing or does not match. Nothing about the field
  list changes it, so retrying with fewer fields is wasted work.

What to do: pick a different account (a standalone one, where both
halves are the same id, always works), or have the user re-run
`connect_account` for Google Ads. Tell the user the account is
mis-linked in Porter — do not report it as "no data", which sends them
looking at their campaigns for a problem that is not there.

### Accounts missing from `list_accounts`

The response carries a `hint` field, and it is worth reading before
concluding the user has no accounts. It distinguishes:

* rows filtered because the user has no role in that Porter company —
  a permissions matter inside Porter, not a Google one;
* an authorization Porter has on file as **not** completed — the
  consent screen was finished without ticking an asset Porter can read.
  Fix: `connect_account` again, with the asset ticked.

A Google user whose only access is a **manager (MCC) account** exposes
no readable accounts at all. That is expected: an MCC on its own has no
campaign data. The user needs access to a standard Google Ads account.

### Reading the account currency

Cost fields are in the account's configured currency and **nothing in
the reporting surface tells you which one** — not `list_accounts`, not
`list_fields`, not the `query_data` response. Presenting a bare "$" is
a guess.

To name it, call the connector action — note the underscore in the ref
and that `customer_id` is required:

```
execute_action(action="google_ads.customer_get",
               account_id=<the list_accounts id>,
               params={"customer_id": "<the ten-digit customer id>"})
```

`customer_id` is the FIRST half of the `<customer>-<login_customer>`
pair, without the dash. The default field set includes
`customer.currency_code` alongside `customer.descriptive_name`,
`customer.time_zone` and `customer.manager`. Read the currency once per
account, then label the figures with it.

If for any reason you cannot read it, say so — "amounts are in the
account's configured currency, which I could not confirm" — rather than
picking a symbol. A number labelled with the wrong currency is worse
than an unlabelled one.
