# Structure audit

**What you deliver:** findings with severity, plus the theme-misalignment
suspects that need a human judgment.

## The call

```
execute_action("google_ads_analysis.structure_audit", {}, account_id="<id>")
```

It derives the account's own convention first, so the audit measures the account
against **itself** — not against an imported ideal.

## The four deterministic checks

1. **Competing naming schemes.** Two or more grammars in one account. Every
   filter, every report and every new hire pays for this.
2. **Match type vs the name.** An ad group called "— Exact" holding broad-match
   keywords. The name is a promise the structure breaks.
3. **Generic ad-group names.** "Ad group 1", "Ad group 2". Nothing downstream can
   segment on them, and nobody knows what they were for.
4. **Keyword redundancy.** The same keyword in multiple ad groups. Intentional
   replication — a segment or geo test — is quarantined by the account's own
   product codes, so a deliberate structure is not reported as a mistake.

## The check only you can make

`theme_suspects` are (keyword, ad group, campaign) triples where the keyword may
not belong to its ad group's theme. That is semantic and cannot be computed:
whether "life insurance for seniors" belongs in a Term Life ad group depends on
how the advertiser sells.

Judge each one. Reporting the count without judging them hands the work back.

## Severity is by consequence

Rank by what the problem costs: a misplaced high-spend keyword outranks a
naming inconsistency, however untidy. Structure findings are the easiest ones to
over-report — a tidy account is not the goal, a working one is.

To propose the standard the account should adopt, see
the "naming convention" guide (`get_knowledge`).
