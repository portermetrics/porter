---
name: search-terms-audit
description: Audits every Google Ads search term by brand, competitor, duplicate, relevance and opportunity, sorted by spend, into a dashboard of fixes in dollars. Runs on the Porter Metrics MCP.
---

# Google Ads Search Terms Audit

> **name:** search-terms-audit
>
> - **objective:** Break down every Google Ads search term by brand, competitor, duplicate, relevance and opportunity, tied to the keyword and match type that triggered it, sorted by spend, and return the optimizations in dollars.
> - **trigger:** Ask to audit or clean a Google Ads search terms report, or ask which search terms are branded, competitor, duplicate, irrelevant or an opportunity. To check each keyword's ad and landing page, use [Google Ads Ad Relevance Audit](https://portermetrics.com/en/skills/ads/google-ads/google-ads-ad-relevance-audit/).
> - **parameters:** The Google Ads account; the period, the last 30 days by default.
> - **output:** A live Porter Metrics dashboard with the optimizations in dollars, the brand split, the match types and one card per keyword with its search terms, plus the run's JSON.
> - **reference:** [Banks](https://portermetrics.com/en/skills/libraries/), the fixed value lists every label comes from. Every step runs through the Porter Metrics MCP (`https://mcp.portermetrics.com/lite-mcp`) with the user's own Google Ads account connected.

## Index

| Item | Part | Use it when |
| --- | --- | --- |
| [Connect Porter Metrics](#connect-porter-metrics) | Start | Starting any run |
| [Workflow](#workflow) | Start | Checking the steps, what each reads and what each returns |
| [Shared rules](#shared-rules) | Start | Applying scope, sorting, math and language rules to every step |
| [Build the context](#build-the-context) | Setup | Reading brand, competitors, products, geos and model before any label |
| [Pull the search terms](#pull-the-search-terms) | Setup | Pulling every search term of the period in one query |
| [Map the keywords](#map-the-keywords) | Setup | Tying each search term to its keyword, match type, ad group and campaign |
| [Label the brand class](#label-the-brand-class) | Labels | Labeling brand, competitor and generic, and finding brand and competitor leaks |
| [Judge relevance](#judge-relevance) | Labels | Judging each search term against its keyword, blind to money |
| [Route duplicates](#route-duplicates) | Labels | Routing a search term caught by several keywords to one owner |
| [Read the match types](#read-the-match-types) | Labels | Choosing between tightening a keyword and blocking its terms |
| [Find opportunities](#find-opportunities) | Labels | Grouping terms by intent and naming unmet demand |
| [Judge performance](#judge-performance) | Money | Labeling Winning, Watch or Waste against the account's own CPA |
| [Write the optimizations](#write-the-optimizations) | Money | Writing one action per lane, with its terms and dollars |
| [Build the dashboard](#build-the-dashboard) | Finish | Building the live Porter Metrics dashboard |
| [Design](#design) | Finish | Styling the dashboard in light and dark |
| [Output](#output) | Reference | Filling the JSON every run returns |
| [Explaining the skill](#explaining-the-skill) | Reference | Answering how the skill works |
| [Banks](#banks) | Reference | Looking up the fixed value lists used for labeling |
| [Tools](#tools) | Reference | Finding the Porter Metrics tool for each job |

## Connect Porter Metrics

Run this **before any other step**.

| Rule | What to do |
| --- | --- |
| Check | Call the Porter Metrics MCP `whoami` tool. A reply with an account means the **connection works**. |
| Not connected | **Stop the task** and help the user connect: sign in to the Porter connector of this plugin, then run the check again. |
| Google Ads account | Call `list_accounts` with connector `google-ads`. When it returns no account, **help the user connect** Google Ads with `connect_account`, then run it again. |
| Several accounts | List them by name and **ask which one** to audit; pass the chosen `account_id` unchanged to every later call. |
| Resume | Continue with [Build the context](#build-the-context) once the **check passes**. |
| Porter only | Every step runs through the Porter Metrics MCP; the skill **needs no browser** and no other tool. |

## Workflow

Run **one agent per step**; each step reads the previous step's output.

| Step | Agent | Reads | Returns |
| --- | --- | --- | --- |
| [Build the context](#build-the-context) | Context agent | The account | The context block |
| [Pull the search terms](#pull-the-search-terms) | Data agent | Account, period, context | The rows, the period and the coverage block |
| [Map the keywords](#map-the-keywords) | Data agent | The rows | One row per search term and keyword, sorted by spend |
| [Labels](#labels) | Five agents in parallel: brand class, relevance, duplicates, match types, opportunity | The keyword map and the context | Their labels on each row |
| [Judge performance](#judge-performance) | Money agent | The keyword map | Winning, Watch or Waste per search term |
| [Write the optimizations](#write-the-optimizations) | Synthesis agent | Every label and the money | The action list in dollars |
| [Build the dashboard](#build-the-dashboard) | Build agent | The filled output | The Porter Metrics dashboard link |

## Shared rules

These rules apply to **every step**.

| Rule | What to do |
| --- | --- |
| Search campaigns | Audit Search campaigns, **Dynamic Search Ads included**: these are the campaigns that tie a search term to a keyword. |
| Sorted by spend | Sort by **cost, highest first**; every table and card keeps this order. |
| Math in code | Sums, shares, counts and rates **run in code**; labels come from the agent reading the rows. |
| Base counts | Compute CPA, conversion rate and ROAS from **summed** cost, clicks, conversions and value; native ratio fields **read wrong** in totals. |
| Money apart from meaning | A relevant term that loses money keeps its relevance verdict; money and meaning stay in **separate columns**. |
| Measured apart from estimated | Measured dollars are money already spent; estimated dollars are a forecast, labeled as one and **never added** to the measured total. |
| Language | Write in the language the user asks for, or the language of the request when they name none. Search terms **stay as typed**. |
| Reuse | Save the run's JSON in a run folder named `search-terms-audit/[date]/[account]/`, and **reuse its context** on the next run. |

## Setup

### Build the context

Build the account context from the account's own signals **before any label**.

| Field | Rule |
| --- | --- |
| Brand terms | Read the account name, domain and brand campaign keywords; **confirm the list** with the user. |
| Competitor terms | Read competitor names from the search terms and the category; **confirm the list** with the user. |
| Competitor policy | **Ask the user** whether the account bids on competitors or blocks them. |
| Brand campaigns | Read them from campaign names; when the account **has none**, carry that into the optimizations. |
| Products | Read product lines from campaign names, ad group names and keywords; **confirm the edges**. |
| Geos | Read the **regions served** from campaign names and targeting. |
| Business model | Lead generation is judged on **CPA**, ecommerce on **ROAS**. Ask the user when the account puts a value on leads. |
| Refresh | Reuse the last run's context and **refresh it** when campaigns change. |

### Pull the search terms

Pull the complete search terms report of the period **in one query**, sorted by spend.

| Rule | What to do |
| --- | --- |
| Complete | Pull **every search term** of the period with the limit in Tools, following `next_cursor` until it is absent; read large results from the saved file with code. |
| One query | Ask every field in Tools in **one call**, so every label reads the same rows. |
| Search only | Filter the campaign advertising channel type to **SEARCH**. |
| Coverage | Pull spend by campaign type and report the share of spend outside Search as **outside the analysis**. |
| Hidden terms | Google hides low-volume terms; report campaign spend minus the summed term spend **as hidden**. |
| Period | Read the **resolved date range** from the response and carry it to the dashboard header. |
| Cost | Read cost **as returned**; Porter already converts it to the account currency. |
| Paid rows | Rows with spend carry the money and get every label; rows with impressions and zero spend count for **duplicates only**. |
| Empty account | When Search spend is near zero or one campaign holds it all, **pick another account** or period before labeling. |

### Map the keywords

Tie **every search term** to the keyword that triggered it.

| Field | Rule |
| --- | --- |
| Row | **One row** per search term, keyword, ad group and campaign. |
| Keyword | The keyword text that **triggered** the term. |
| Match type | Exact, phrase or broad, **from the keyword**. |
| Place | The **campaign** and **ad group** of the keyword. |
| Money | Cost, impressions, clicks, conversions and conversion value **of that row**. |
| Term total | Sum the **base counts** across a term's rows for every term-level view. |
| Keyword group | Group terms under their keyword; keywords **sorted by spend**, terms inside each keyword sorted by spend. |
| Echo | Mark the row when the keyword text **equals** the search term. |

## Labels

The five label steps run **in parallel** on the keyword map and the context.

### Label the brand class

Label each search term with the Search term brand class bank, then check that the **right campaign** serves every brand and competitor term.

| Rule | What to do |
| --- | --- |
| Label | Tag each term **Brand**, **Competitor** or **Generic** with the Search term brand class bank. |
| Competitor list | Start from the account's own competitor negative lists and conquest lists, then add rivals read in the terms; drop names that are **common words**. |
| Brand leak | A brand term served by a campaign outside the brand campaigns; the action is a **brand negative list** on those campaigns. |
| Competitor leak | A competitor term served outside the competitor campaigns, when the account bids on competitors **on purpose**. |
| Brand role | Report brand spend **as defense**, kept apart from generic performance. |
| Split | **Return** spend, clicks, conversions and CPA for brand, competitor and generic. |

### Judge relevance

Judge each search term against the keyword that triggered it with the Search term relevance bank, reading **meaning only**.

| Rule | What to do |
| --- | --- |
| Inputs | The keyword, its match type, the term and the context, judged **blind to cost** and conversions. |
| Grain | One verdict per term and **keyword pair**; a term caught by several keywords carries one verdict per keyword. |
| Tag | Leak shows as **Irrelevant** on the dashboard; Loose and Misplaced keep the term and fix its **routing**. |
| Scope | Judge every row **with spend**; rows with zero spend wait until they spend. |
| Storage | Save each verdict under its search term and keyword **together**, so the same term under its right keyword keeps Justified. |

### Route duplicates

Route each search term caught by two or more keyword texts to **one owner keyword**.

| Rule | What to do |
| --- | --- |
| Trigger | Two or more **distinct keyword texts** serve the same search term. |
| Pattern | **Name it**: across ad groups of one campaign, across campaigns of one product, or across products. |
| Intentional copies | The same keyword text copied across segment or test campaigns counts as one keyword; **leave it**. |
| Geo and language split | Campaigns split by region or language keep the **shared term**; compare keywords inside one region and one language. |
| Same ad group | Two keywords of one ad group catching one term **stay** as they are. |
| Owner | Pick in order: the **right product line**, then exact over phrase over broad, then the closest keyword text, then spend. |
| Fix | Add the term **as a negative** in every other keyword's ad group; negatives inside test campaigns go to review. |
| Own keyword | When no keyword text equals the term, add the term as an **exact keyword** under the owner. |
| Dollars | Each row carries its own keyword's spend; the duplicate dollars are the spend on rows **outside the owner** keyword. |
| Harm | Describe it as **wrong routing** and split data: Google runs one auction per search and picks one keyword. |

### Read the match types

Read every keyword through its match type to choose between **tightening** the keyword and **blocking** its terms.

| View | Rule |
| --- | --- |
| Spend share | Spend, clicks, conversions and CPA **per match type**: exact, phrase, broad. |
| Spread | **Per keyword**: number of search terms, share of spend on Justified terms, share on Loose and Leak terms. |
| Tighten | A keyword with more than half its spend on **Loose and Leak** terms: move broad to phrase or exact, or split the keyword. |
| Block | A keyword with more than half its spend on **Justified terms**: add negatives for its few Leak terms. |
| Promote | A Winning term served by a phrase or broad keyword, with no echo keyword: add it as an **exact keyword**. |
| Close variants | Count the distinct search terms under each exact keyword; many terms under one exact keyword show Google **widening it**. |
| Blended conversions | When the account counts several primary conversion actions, label match-type efficiency **directional**. |

### Find opportunities

Group search terms by intent with the Search term intents bank and name what each **underserved intent** calls for.

| Rule | What to do |
| --- | --- |
| Intent | Tag each term with the **first intent** in the bank whose words it holds, read in the account's language. |
| Signal | Clicks with conversions below the **account rate** on a cost, comparison or informational intent mark the cluster as an opportunity. |
| New keyword | A converting term with **no echo keyword**, outside Irrelevant: add it as an exact keyword. |
| Served check | Read campaign names and current landing pages, and mark each cluster **served or unmet**. |

## Money

### Judge performance

Judge each search term's money against the **account's own CPA** with the Search term performance bank.

| Rule | What to do |
| --- | --- |
| Label | Tag each term **Winning**, **Waste** or **Watch** with the Search term performance bank. |
| Benchmark | The **account CPA**, total Search spend over total conversions, or the target CPA the user gives; for ecommerce, the target ROAS. |
| Floor | A term passes the floor when its clicks times the account conversion rate reach **one conversion**; below it the term is unproven. |
| Keyword level | Apply the same floor to each keyword's summed rows; a keyword past the floor with CPA above the account CPA, or with zero conversions, is **Above CPA**. Search terms rarely reach the floor alone, so the keyword shows the waste. |

### Write the optimizations

Turn every finding into **one action** that names its search terms, its campaign and its dollars, with each dollar in one lane.

| Lane | Dollars | Basis | Action |
| --- | --- | --- | --- |
| Keywords above account CPA | Keyword spend minus its conversions times the account CPA, for keywords marked Above CPA | Measured | **Cut bids** or budget until the keyword's CPA nears the account CPA. |
| Irrelevant | Spend of Leak pairs | Measured | Add the terms **as negatives**, or one phrase negative when a word repeats, naming the good terms it would also block. |
| Competitor leak | Spend of competitor terms served outside competitor campaigns | Measured | Add the names to the **competitor negative list** of those campaigns. |
| Brand leak | Spend of brand terms served outside brand campaigns | Measured | Add a **brand negative list** to those campaigns. |
| Misplaced | Spend of Misplaced pairs | Measured | Add the term as a negative **where it landed**, so the right campaign serves it. |
| Duplicate | Spend of rows outside the owner keyword | Measured | Add the term as a negative in the ad groups that **do not own** it. |
| Tighten | Spend of Loose pairs under keywords marked Tighten | Measured | Change the **match type** or split the keyword. |
| Opportunity | Clicks of underserved intent terms times account conversion rate times account CPA | Estimated | Build the **page or keyword** the intent calls for. |

| Rule | What to do |
| --- | --- |
| Lane order | A row joins the **first lane** it fits, in this order: irrelevant, competitor leak, brand leak, misplaced, duplicate, tighten. The keyword lane is counted on its own. |
| Existing negatives | Read the account's **negatives first** and list only the ones it lacks. |
| Competitor policy | When the account bids on competitors on purpose, competitor spend inside competitor campaigns is judged on CPA through the keyword lane; **name the policy** in the action. |
| Totals | The **measured total leads**; estimated lanes stay apart, marked, with their formula. |
| Order | Measured lanes **by dollars**, then estimated lanes; each lane names its top terms with their spend. |
| Read only | The skill suggests changes and **applies none**; the user makes them in Google Ads. |

## Build the dashboard

Build the output as a live Porter Metrics dashboard where the run's judgments travel as rules and every number comes from the **live query**.

| Part | Rule |
| --- | --- |
| Route | `draft_report_spec` with a KPIs section, then `publish_report_spec` with **one custom section** uploaded through `prepare_upload` with purpose `report_source`. |
| Live only | Every number, tag and lane comes from the query and refreshes with the date control; **only titles** are fixed text, and explanations sit in tooltips. |
| Rules, live numbers | The custom section carries the run's rules: brand pattern, brand campaigns, competitor list, competitor campaign marker, language markers and the verdicts by search term and keyword. It queries search terms live and **computes every label**, lane and dollar in the page. |
| Not reviewed | A row with spend and no stored verdict shows the tag **Not reviewed**; its spend shows as a total. |
| Search only | Query the campaign type as a dimension and **keep Search rows** in code. |
| Row limit | A report query returns at most **a thousand rows** in no set order; read queries with zero-spend rows through `useTopRows`. |
| Header | Account name and a title with a light lead-in and a semibold payoff; the period sits in the **date control**. |
| KPI row | Spend, clicks, conversions, CPA and conversion rate, each card with a **tinted header**. |
| Splits | Two cards **side by side**: spend by brand class and spend by match type, each row with spend, share of spend, conversions and CPA. |
| Filter bar | All, Branded, Duplicate, Competitor, Irrelevant, Opportunity; it **hides rows**, and a card when none of its rows are left. |
| Keyword cards | One card **per keyword**, two per row on desktop, sorted by spend. Header: keyword, match type, action tag, campaign and ad group. Body: each search term with status dot, spend, conversions, CPA and tags. Footer: the keyword total. |
| Equal heights | Every box in a row shares **one fixed height**; longer content scrolls inside its box and shorter content keeps blank space. |
| One-line cells | Keyword, search term and campaign stay on **one line**, cut with an ellipsis and shown whole in the tooltip; tags stay in one row. |
| Insights card | Below the cards: the **measured total** as the headline, then one row per lane with its tag, action, top terms and dollars, marked measured or estimated. |
| Tags | Branded, Competitor, Duplicate, Irrelevant, Misplaced, Opportunity, Review, Not reviewed; a term that needs no action **stays untagged**. |
| States | Each section shows loading, empty and error states; an error breaks only its **own section**, with a retry. |
| Known gap | The live query returns rows with spend only, so a duplicate whose owner keyword has zero spend appears in the run's JSON and stays **off the dashboard**. |
| Check | Read the preview image with `preview_report` and **compare each lane** with the run's JSON before handing over. |
| Return | The **dashboard link**, the period and who it is shared with. |

## Design

Style the dashboard with the Dashboard design bank, **once for light** and **once for dark**, then give each label **its family**.

| Family | Labels |
| --- | --- |
| Purple | Branded |
| Aqua | Opportunity |
| Pink | Irrelevant |
| Yellow | Review, Duplicate |
| Neutral | Competitor, Not reviewed |

## Output

Every run fills **this JSON**, and the dashboard reads it.

| Block | Fields |
| --- | --- |
| account | name, id, period_from, period_to |
| coverage | search_spend, other_spend_by_type, hidden_spend, terms_count, keywords_count |
| context | brand_terms, competitor_terms, competitor_policy, brand_campaigns, products, geos, model |
| benchmark | cpa, conversion_rate, roas_target |
| brand_split | brand, competitor, generic: spend, clicks, conversions, cpa |
| match_types | exact, phrase, broad: spend, clicks, conversions, cpa, keywords |
| keywords | keyword, match_type, campaign, ad_group, spend, clicks, conversions, cpa, spread, keyword_action, terms |
| terms (inside each keyword) | term, spend, clicks, conversions, cpa, brand_class, brand_leak, relevance, duplicate, owner, intent, performance, tags |
| optimizations | lane, basis, dollars, action, formula, terms |
| totals | measured, total |

```json
{
  "account": {"name": "", "id": "", "period_from": "", "period_to": ""},
  "coverage": {"search_spend": 0, "other_spend_by_type": {}, "hidden_spend": 0, "terms_count": 0, "keywords_count": 0},
  "context": {"brand_terms": [], "competitor_terms": [], "competitor_policy": "", "brand_campaigns": [], "products": [], "geos": [], "model": ""},
  "benchmark": {"cpa": 0, "conversion_rate": 0, "roas_target": 0},
  "brand_split": [{"class": "", "spend": 0, "clicks": 0, "conversions": 0, "cpa": 0}],
  "match_types": [{"match_type": "", "spend": 0, "clicks": 0, "conversions": 0, "cpa": 0, "keywords": 0}],
  "keywords": [{
    "keyword": "", "match_type": "", "campaign": "", "ad_group": "",
    "spend": 0, "clicks": 0, "conversions": 0, "cpa": 0,
    "spread": {"terms": 0, "justified_share": 0, "loose_leak_share": 0},
    "keyword_action": "",
    "terms": [{
      "term": "", "spend": 0, "clicks": 0, "conversions": 0, "cpa": 0,
      "brand_class": "", "brand_leak": false, "relevance": "",
      "duplicate": false, "owner": "", "intent": "", "performance": "", "tags": []
    }]
  }],
  "optimizations": [{"lane": "", "basis": "", "dollars": 0, "action": "", "formula": "", "terms": []}],
  "totals": {"measured": 0, "total": 0}
}
```

## Explaining the skill

When the user asks how it works, say it in **plain words**:

| Question | Answer |
| --- | --- |
| What it does | It reads every search that triggered your Google Ads in a period and tells you what each one is and what to do with it. |
| What it reads | The search terms report of your Search campaigns, through Porter Metrics, with the keyword behind each search. |
| How it labels | Each search gets a brand class, a relevance verdict against its keyword, a duplicate check, its match type, its intent and a money verdict. |
| How it ranks | Everything is sorted by spend, so the biggest dollars come first. |
| What you get | A live Porter Metrics dashboard: the optimizations in dollars, the brand split, the match types and one card per keyword with its searches. |
| Measured and estimated | Measured dollars are money already spent; estimated dollars are a forecast and say so. |
| What it changes | Nothing in your account: it suggests the negatives, keywords and match types, and you apply them. |
| What it leaves out | Performance Max, Demand Gen and Shopping hide the keyword behind a search; their spend shows as outside the analysis. |

## Banks

Fixed value lists. In each table, check the rows **in order** and take the first whose test passes.

### Search term brand class bank

| Brand class | Rule |
| --- | --- |
| Brand | The term holds the advertiser's own brand or product name, misspellings included; read each misspelling in the term before tagging it |
| Competitor | The term names a confirmed competitor by its exact name |
| Generic | No row above matches |

A term holding both the brand and a competitor takes Brand and goes to review as a conquest decision. A competitor name that is also a common word takes Competitor only when the full term reads as the company.

Full bank page: https://portermetrics.com/en/skills/libraries/search-term-brand-class/


### Search term relevance bank

| Verdict | Rule | Action |
| --- | --- | --- |
| Justified | The term fits the keyword's intent | Keep it |
| Loose | The term is related, stretched by the keyword's match type | Tighten the keyword |
| Leak | The term sits outside what the business sells; the dashboard tags it Irrelevant | Add a negative |
| Misplaced | The term fits the business and belongs to another keyword or product | Route it to the right keyword |
| Review | Only the user can decide | Ask the user |

Judge one verdict per search term and keyword pair, blind to cost and conversions. A term caught by several keywords carries one verdict per keyword.

Full bank page: https://portermetrics.com/en/skills/libraries/search-term-relevance/


### Search term intents bank

| Intent | Words that signal it | What it calls for |
| --- | --- | --- |
| Cost | cost, price, how much, cheap, affordable, rates | A calculator or pricing page |
| Comparison | best, top, vs, compare, reviews, alternatives | A comparison page and ad angle |
| Informational | what is, how to, guide, questions | A guide |
| Persona | for [audience] | A persona landing page or ad |
| Geo | a place served, near me | A local page |
| Transactional | buy, apply, quote, sign up, online | The current landing page |

Match the same meaning in the account's own language, and extend each word list with the account's own vocabulary.

Full bank page: https://portermetrics.com/en/skills/libraries/search-term-intents/


### Search term performance bank

| Label | Rule | Action |
| --- | --- | --- |
| Winning | CPA at or under the benchmark; for ecommerce, ROAS at or over target | Promote to an exact keyword |
| Waste | Clicks past the floor and zero conversions | Add a negative or fix the keyword |
| Watch | Converts above the benchmark, or clicks below the floor | Leave it and read it next run |

The benchmark is the account CPA (total Search spend over total conversions) or the target CPA the user gives. A term passes the floor when its clicks times the account conversion rate reach one conversion.

Full bank page: https://portermetrics.com/en/skills/libraries/search-term-performance/


### Dashboard design bank

Style every dashboard with **these tokens**, **once for light** and **once for dark**.

| Rule | What to do |
| --- | --- |
| Your brand first | When the user gives **their own design system**, take its colors, type and shapes and keep only the rules below. |
| Light and dark | **A mode toggle** in the header sets `data-mode` on the page root, starts from **the system setting** and **keeps the reader's choice**. |
| Stylesheet | The report **refuses CSS custom properties**: write **each token as its value**, once under `.pm` and once under `.pm[data-mode=dark]`, and **use classes** in the sections instead of inline colours. |
| Meaning | **Purple** is brand or selected; aqua is positive; pink is negative; **yellow is pending only**; **neutral carries no meaning**. |

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| Page | #F0F4F7 | #0E161E | Page background |
| Card | #FFFFFF | #293036 | Cards and panels |
| Sunken | #E5EEF6 | #080C10 | Rails and recessed zones |
| Text primary | #0E161E | #FFFFFF | Titles and key figures |
| Text secondary | #40474E | #D3DCE4 | Body and table values |
| Text muted | #727A81 | #A9B2BA | Metadata and captions |
| Line | #D3DCE4 | #FFFFFF1A | Separators |
| Accent | #824DF7 | #AF9DFF | Links, eyebrows, selected state |
| Card edge | Shadow `0 12px 12px -6px #0e161e0a, 0 6px 6px -3px #0e161e0a, 0 3px 3px -1.5px #0e161e0a, 0 1px 1px -0.5px #0e161e14, 0 0 0 1px #0e161e0f` | 1px border #C5BEFF33 and an inner top line #FFFFFF14 | Every card |
| Purple family | Surface #F3F2FF, text #3D1C87 | Surface #12022F, text #C4B5FD | Brand, selected, column and KPI headers |
| Aqua family | Surface #DEFBF3, text #005447 | Surface #005447, text #99F6E4 | Positive labels |
| Pink family | Surface #FFEFF2, text #7E1E35 | Surface #7E1E35, text #FBCFE8 | Negative labels |
| Yellow family | Surface #FFFFE8, text #663D00 | Surface #663D00, text #FEF3C7 | Pending labels |
| Neutral family | Surface #F0F4F7, text #586067 | Surface #40474E, text #E5E7EB | Filters and labels with no meaning |
| Type | Geist; titles pair Light 300 and SemiBold 600 at -3% tracking; figures, URLs and keys in Geist Mono | Same | Every text |
| Radius | Cards 20px, inner panels 14px, tags 7px, chips and pills 999px | Same | Every shape |
| Chip | White fill, 1px border #A9B2BA, text #0E161E; selected #3D1C87 fill, white text | Fill #293036, 1px border #FFFFFF52, white text; selected #824DF7 fill, white text | Filter and date chips; state chips keep their family fill with a border in the family colour |
| Tag | Family surface fill, soft inner shadow, 7px dot in the family colour, 12px medium text | Same with dark family values | Every label on a row |
| Key badge | Key in mono on the family deep colour, value on the family surface | Same | Match type and other key-value pairs |

Full bank page: https://portermetrics.com/en/skills/libraries/dashboard-design/


## Tools

Porter Metrics MCP tools. Actions run through `execute_action`, or `read_action` for **read-only ones**.

| Use | Tool | Parameters |
| --- | --- | --- |
| Connection check | `whoami` | none |
| Account | `list_accounts` | connector `google-ads`; query the account name; pass the returned `account_id` unchanged to every later call |
| Connect Google Ads | `connect_account` | connector `google-ads`; only when `list_accounts` returns none |
| Search terms | `query_data` | metrics `google_ads_cost_micros`, `google_ads_impressions`, `google_ads_clicks`, `google_ads_conversions`, `google_ads_conversions_value`; dimensions `google_ads_search_term`, `google_ads_keyword_info_text`, `google_ads_keyword_info_match_type`, `google_ads_campaign_name`, `google_ads_ad_group_name`; filter `google_ads_campaign_advertising_channel_type` eq `SEARCH`; order by `google_ads_cost_micros` desc; limit 5000; `date_range` preset or from and to; follow `next_cursor` until it is absent |
| Coverage | `query_data` | metrics `google_ads_cost_micros`, `google_ads_clicks`, `google_ads_conversions`; dimensions `google_ads_campaign_name`, `google_ads_campaign_advertising_channel_type`; same period |
| Existing negatives | `google_ads.keyword_list` | `customer_id` (and `login-customer-id` under a manager account) from the account; a GAQL `query` on `campaign_criterion`, `ad_group_criterion` and `shared_criterion` where `negative` is true, plus `campaign_shared_set` for the lists each campaign uses |
| Quick first read | `google_ads_analysis.search_term_insights` | `brand_terms`, `competitor_terms`, `target_cpa` or `roas_breakeven`, `date_range`; a cross-check only, the skill's own steps decide labels and lanes |
| Dashboard | `draft_report_spec`, `prepare_upload` purpose `report_source`, `publish_report_spec` | As set in [Build the dashboard](#build-the-dashboard) |
| Dashboard check | `preview_report` | the report id |
| Large results | Saved file | The MCP saves big results to a file; read it with code. |
| Period | `date_range_resolved` | Read it from every response and carry it to the output. |
