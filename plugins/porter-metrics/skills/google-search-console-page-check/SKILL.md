---
name: google-search-console-page-check
description: Check whether Google has a page indexed, when it was last crawled and what blocks it, and review the sites and sitemaps of Search Console. Use when a page does not appear in Google or the user asks about indexing.
---

# Google Search Console: page check

Covers indexing of single pages.

1. Find the account with `list_accounts(connector="google-search-console")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `google_search_console.site_list`, `google_search_console.urlinspection_inspect` |
| Change | `google_search_console.sitemap_delete` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Inspecting a URL is read-only and works one page at a time.
- Porter cannot request indexing: the user does it in Search Console.
- Deleting a sitemap from Search Console does not remove its pages from Google. Do it only when asked.
- After a failed change, check what exists before repeating it, so nothing is duplicated.
