# Write 403 account enrollment

### The error, verbatim

    Connector API returned status 403: {'code': 'FORBIDDEN', 'message': 'Your
    application is not configured to access the related advertiser account(s),
    please ensure you have added the account ID(s) in your Account Management
    list.', 'status': 403}

**This is LinkedIn refusing, and it names its own cause: the ad account is not on the
allowlist of the LinkedIn app Porter calls with.** It is not the user's token, not a
missing scope, not a bad parameter, and not something re-authorizing fixes.

### The tell: reads pass, writes 403

On the very same connection and account, `list_accounts` and every read action
(`linkedin_ads.campaign_list`, `campaign_get`, `campaigngroup_list`) return 200 while
every `linkedin_ads.*` create / update / delete returns this 403. **A read-write split
on one account is the signature of enrollment, not of authorization** — an
authorization problem takes the reads down too.

### What does NOT fix it — do not spend turns here

* Retrying, or retrying with different params.
* `connect_account(connector="linkedin-ads")` again. The grant is already valid.
* Passing `X-RestLi-Method: PARTIAL_UPDATE` yourself — Porter builds that envelope
  (see `references/partial-update-rule.md`), and it was never the problem.
* Being an admin / Account Manager in LinkedIn Campaign Manager. The allowlist lives
  inside Porter's LinkedIn app, not in the customer's account.

There is nothing the user can click in LinkedIn that changes this.

### What does fix it

The numeric ad account id has to be added to the Account Management list of Porter's
LinkedIn app. That is a Porter-side change, so:

1. Take the numeric ids from `list_accounts(connector="linkedin-ads")` —
   the **`native_account_id`** field (e.g. `1234567890`), not the signed `account_id`.
   Without the numeric ids nobody can act on the report.
2. Offer to report it with `report_bug`: those ids, the action you called and the verbatim 403
   above. Show the user the text and send it only if they agree.
3. Tell the user: the change is on Porter's side, and whether it was reported; meanwhile the
   edit can be made in LinkedIn Campaign Manager by hand.

### It fails closed

The 403 comes back before LinkedIn applies anything — no half-written campaign, no
partial targeting, nothing to roll back. Read the entity back with
`linkedin_ads.campaign_get` and you will see it unchanged; you can say so plainly.

### Scope

Every `linkedin_ads.*` write acts on an ad account and is gated the same way:
`campaigngroup_create/update/delete`, `campaign_create/update/delete`,
`creative_create/update/delete`. **`linkedin_pages.*` is not affected** — those act on
an organization URN (`/organizationAcls`, `/organizations/{id}`), which this list does
not gate, so posting to a company page keeps working while ad writes are blocked.
