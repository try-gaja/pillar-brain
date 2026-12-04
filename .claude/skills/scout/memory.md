---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | the site, its feature pages, stories and localized versions | curl on the server HTML, Playwright on home and about-us; Exa for LinkedIn, press and terms | none |
| 2026-11-26 | competitors | the competitors' sites, prices and buyer guides | Exa search and fetch, curl on Edilizia in Cloud | acca.it/primus: 403 to Exa, navigation only to curl |
| 2026-11-26 | audience | customer stories, job ads | curl on pillar.it, Exa search and fetch | none |
| 2026-11-26 | audience-deep | builders' forums, reviews, job ads | Exa search, Firecrawl search and scrape | Reddit threads out of reach, excerpts only |
| 2026-11-26 | narrative | the claims, the reviews, the ad libraries | curl on pillar.it, Exa; the Meta Ad Library in Playwright, the LinkedIn Ad Library in Chrome | LinkedIn Ad Library: Cloudflare 403 to Playwright |
| 2026-11-26 | voice | stylesheet, press kit, posts | curl on the CSS and the press kit files, Firecrawl branding and the Notion kit, Exa for LinkedIn | Playwright refused, browser in use; the branding format named no purple, the stylesheet wins |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
