---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is tropical indigo, #9079ED, your brand colour, with carbon #1F2227 for text?

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Do margin and cash, the site and the office, and the team hold as your three subjects?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is the home's "14h risparmiate a settimana" measured on your customers, and on which sample?
- [ ] Is the home's "4.8/5" your Trustpilot score, the one your October ads gave as 4.6?
- [ ] Are the quote page's -62% time and -47% errors measured on your customers?

### [[01-foundations/04-narrative/positioning.md]]

- [ ] Do you lead with "gestionale per l'edilizia" in Italy and "sistema operativo" abroad, on purpose?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would your team cost one open job from a prospect's Excel before the demo, as a first step?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Is the sweet spot builders of 10 to 50 people with three or more sites open at once?
- [ ] Do you have customers outside Italy today, in Spain first?

### [[01-foundations/02-audience/02-segments/02-sites-full-of-subcontractors.md]]

- [ ] Do general contractors of 20 to 100 people buy Pillar for subcontractors' documents and delivery notes?

### [[02-wiki/01-product-marketing/01-context/02-personas/construction-company-owner/profile.md]]

- [ ] The construction company owner is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/site-administrator/profile.md]]

- [ ] The site administrator is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/site-manager/profile.md]]

- [ ] The site manager is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are TeamSystem Construction, Edilizia in Cloud and ACCA the competitors you meet, with no other to research?
- [ ] Do you meet Edilizia in Cloud in deals, the vendor that publishes "Edilizia in Cloud vs Pillar"?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the monthly price set by the number of sites the company runs at once?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Are Pillar Sicurezza and Procurement sold apart from the platform, each as its own offer?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is the configuration always included in the subscription, with no setup fee?

### [[01-foundations/01-identity/category.md]]

- [ ] Do your buyers file Pillar as a "gestionale per l'edilizia" before they hear "sistema operativo"?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Paolo Tarsia Incuria's title Chief Revenue Officer, as the press wrote on 2026-11-12?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
