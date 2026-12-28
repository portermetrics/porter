# Conversion tracking

**What you deliver:** three account-level verdicts, the per-action detail behind
them, and the fixes in order.

## Why this comes first in an audit

Every bidding recommendation downstream assumes the account is counting the right
thing. If the primary conversion is a page view, then Maximize Conversions is
faithfully buying page views, and no bid-strategy change fixes that. Run this
before the "value based bidding" guide (`get_knowledge`).

## The three questions

**1. Is there offline / CRM import?** For any business where the sale closes off
the website — a call, a quote, a contract — Google is otherwise optimising toward
a form fill it cannot tell apart from a bad lead. Absence is not automatically a
fault; for pure ecommerce it is expected. State which case this account is.

**2. Are the counted conversions down-funnel?** Only actions marked **primary**
feed bidding. Page views, "time on site" and legacy Universal Analytics goals
counted as primary teach the algorithm to buy traffic, not customers. List the
primary actions and say what each one actually is.

**3. Do they carry values?** Without values, value-based bidding is impossible
and every ROAS in the account is zero or fictional.

## Per action

Name, category, whether it is primary, its counting setting, whether it carries a
value, and its recent volume. An action with zero conversions in 90 days that is
still primary is worth flagging — it dilutes nothing but signals a stale setup.

## The boundary

Which specific event *should* be the KPI is a business decision. Report what the
account counts and what that causes; do not decide the advertiser's KPI for them.
