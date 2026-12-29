---
name: hubspot-crm-management
description: Create and update HubSpot contacts, companies, deals and tickets, move deals between stages and add notes. Use when the user wants to change something in their HubSpot CRM.
---

# HubSpot: crm management

Covers contacts, companies, deals, tickets and notes.

1. Find the account with `list_accounts(connector="hubspot")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `hubspot.contact_list`, `hubspot.deal_list`, `hubspot.pipeline_list`, `hubspot.property_list` |
| Change | `hubspot.contact_create`, `hubspot.contact_update`, `hubspot.deal_create`, `hubspot.deal_update`, `hubspot.note_create` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Look the record up before creating it, to avoid duplicates.
- Read the pipeline with `hubspot.pipeline_list` and the fields with `hubspot.property_list`: stages and properties have internal names.
- Before changing several records, show how many and which.
- Deleting a record affects the whole team. Prefer closing the deal or the ticket.
- After a failed change, check what exists before repeating it, so nothing is duplicated.
