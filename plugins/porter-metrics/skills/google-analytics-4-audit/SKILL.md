---
name: google-analytics-4-audit
description: Diagnose Google Analytics 4 - what changed, why, and what to do about it, ordered by impact. Use when the user asks for an audit, a diagnosis, why results dropped, or what to improve in Google Analytics 4.
---

# Diagnose Google Analytics 4

Work from data and change nothing. Independent reads can run together.

1. Active users, sessions, engagement rate and key events against the previous period.
2. The same by default channel group.
3. Landing pages of the channel that moved.
4. Key events by name, to rule out a tracking change.

## Reading it

| Signal | Likely meaning | Action |
|---|---|---|
| Every channel falls the same day | Tag, consent or site problem | Check the tag before the marketing |
| One channel falls | A change in that source | Open source and medium for that channel |
| Sessions hold and key events fall | Page, form or tracking | Compare landing pages and events by name |
| Direct traffic jumps | Lost campaign tags or bots | Review UTM tags, countries and engagement |

Say it when the sample is small. Two things moving together do not prove that one caused the other: separate what the data shows from what you infer.

## Deliver

Three to five findings ordered by impact. For each: the figure, what it means and the action. Close with what could not be verified.
