---
name: stripe-audit
description: Diagnose Stripe - what changed, why, and what to do about it, ordered by impact. Use when the user asks for an audit, a diagnosis, why results dropped, or what to improve in Stripe.
---

# Diagnose Stripe

Work from data and change nothing. Independent reads can run together.

1. MRR and its movements: new, expansion, contraction and churn. MRR and ARR are daily balances: query them with the `date` dimension and take the last day, never the sum.
2. Subscriptions canceled, by plan and reason.
3. Failed payments and past due subscriptions.
4. Refunds and disputes, as a share of volume.

## Reading it

| Signal | Likely meaning | Action |
|---|---|---|
| Churned MRR above new MRR | The base shrinks | Look at plans and reasons before acquisition |
| Many past due subscriptions | Failed cards, not lost customers | Review the retry and reminder settings in Stripe |
| Refunds concentrated in one product | Expectation problem | Review what that page promises |
| Volume up and MRR flat | One-time sales | Report them apart |

Say it when the sample is small. Two things moving together do not prove that one caused the other: separate what the data shows from what you infer.

## Deliver

Three to five findings ordered by impact. For each: the figure, what it means and the action. Close with what could not be verified.
