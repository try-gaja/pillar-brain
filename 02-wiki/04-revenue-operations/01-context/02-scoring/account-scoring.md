---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-27
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.pillar.it/clienti · 05-projects/complete-your-brain/history.md -->

**An account scores 0 to 100 on eight rows read from the company registry, LinkedIn and the job boards, with nobody on a call. The weights are our reading of 2026-11-26, built from Pillar's four customer stories, its CEO's revenue band and the job ads of firms like its customers, and they are re-derived after the first 30 closed deals, won and lost.**

## The rows

<!-- source: https://www.pillar.it/clienti · https://www.economyup.it/startup/pillar-la-storia-i-founder-e-i-progetti-della-startup-delledilizia-che-ha-raccolto-152-milioni-in-otto-mesi/ · https://it.trabajo.org/offerta-1389-5172b23b6d94228b9acce405460d9951 · https://www.infobuild.it/dal-cantiere-all-amministrazione-cambia-impresa-edile/ -->
[HYPOTHESIS] Every weight below is our reading. The most points go to row 6, the sign that the firm still runs its sites on Excel and paper, which no construction software vendor reads from the job boards.

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, **10** | Spain, France, Poland, Portugal, the United Kingdom, Mexico, Colombia, Peru, Argentina, Chile, Brazil, **5** | Any other country, **0** |
| 2 | Industry | Building construction, renovation and restoration, Ateco 41 and 43, **5** | Civil engineering and infrastructure, Ateco 42, or a developer that builds its own projects, **3** | Not a construction company, **0** |
| 3 | Size | 10 to 50 employees, about €0.5M to €5M, **25** | 5 to 9 or 51 to 100 employees, **13** | Under 5 or over 100, **0** |
| 4 | Their customers | Private clients and investors: homes, renovations, hospitality, **10** | Private and public works together, **5** | Public tenders only, **0** |
| 5 | The role that opens the door | A technical director, or the owner's son or daughter, arrived in the firm in the last twelve months, **10** | A technical director in place, **5** | Only the owner, **0** |
| 6 | Excel and paper on the sites | A job ad of the last twelve months for an office or site role that asks for Excel, the matching of delivery notes and invoices or site reports by hand, **20** | A job ad that names a generic administrative management tool, **10** | No ad, or an ad that names a construction ERP, **0** |
| 7 | New sites | A new site, contract or project announced on its site, social pages or local press in the last six months, **10** | In the last twelve, **5** | Older or none, **0** |
| 8 | Hiring on the sites and in the office | Several open roles for site managers, surveyors or office clerks, **10** | One open role, **5** | None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The registered office in the company registry; the headquarters on the LinkedIn company page |
| Industry | The Ateco code of the company registry record |
| Size | The employees on the registry record or the published accounts; the LinkedIn headcount as a cross-check |
| Their customers | The projects and portfolio pages of the company's site, its social pages |
| The role that opens the door | A LinkedIn people search on the company: titles and start dates |
| Excel and paper on the sites | Job boards: Indeed, InfoJobs, LinkedIn Jobs, the company's own careers page |
| New sites | The company's site and Instagram, local press, building permit notices |
| Hiring on the sites and in the office | The same job boards, counted over the last 90 days |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
