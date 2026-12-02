---
status: emergent
scope: company
description: "Pillar voice evidence from 72 public sources"
last-reviewed: 2026-11-26
tags: [research, onboarding]
related: []
---

# Pillar, voice from public sources

Fetched 2026-11-26, 72 sources. Read first and not fetched again: the company, narrative, audience and audience-deep evidence files of this folder (hero, values, culture lines, Meta ad hooks, founders' quotes). New in this file: the compiled stylesheet and the font loader of pillar.it by curl, the Notion Media Kit by the scraper, the press kit's logo files downloaded to the scratchpad (not the brain), the scraper's branding format on two pages, the blog and webinar sitemaps, and LinkedIn posts of the company page, the three founders and three executives by Exa search. Ad copy is taken from the narrative file. Every post date below is the date the search returned.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- The mark is a hexagon with rounded corners filled with a gradient from near-black through a red-pink to purple, with a white cut-out that reads as a "P" made of two blocks; the wordmark "Pillar" sits beside it in a heavy rounded geometric sans, capital P and lowercase rest, in near-black · observed · read from Pillar_Logo.png of the press kit (2026-11-26)
- Logo files on the site: https://www.pillar.it/logo.svg (header, 128 by 40, seven paths filled #1F2227, wordmark only) and https://www.pillar.it/logo-white.svg (white variant); the scraper reports the same logo URL on the home and on /flussi-di-cassa · observed · https://www.pillar.it/logo.svg
- Press kit logo archive "Scarica tutte le versioni del logo" (Google Drive, 1.1 MB zip dated 2025-08-27) holds Logo/Full in PNG and SVG as `PillarLogo-primary` and `PillarLogo-onDark`, Logo/Icon in PNG and SVG as `PillarIcon-primary` and `PillarIcon-onDark`, and `Logo Usage Guide.rtf` · observed · https://drive.google.com/uc?export=download&id=15rdas4vkYc7GBEaBlbwChAVRKjjmUVhP (listed with unzip -l, nothing run)
- Rules in the company's own logo guide, Italian and English: "The primary version is the main logo, to be used on light backgrounds." "The onDark version is the white variant, for use on dark backgrounds." "Always use the provided files (do not alter colors, proportions or effects)." "Keep a minimum clear space around the logo equal to half the height of the icon." "Do not scale the logo smaller than 40px high on digital or 20mm in print." · said · Logo Usage Guide.rtf inside the archive above
- The full primary logo SVG carries the wordmark fill #1F2227 (seven paths) and a raster pattern for the gradient icon; the onDark SVG is white · observed · read from the archive with unzip -p
- The press kit page has a Logo section, a Media gallery (founders and team photos), product screenshots and an investors strip; it prints no hex value, colour name, Pantone or typeface · observed · https://www.notion.so/Media-Kit-25b26178ef51805ba2d7f5ec012ea306

### Colours
Stylesheet read: three compiled CSS chunks of the home (https://www.pillar.it/_next/static/chunks/074805892e5dce2e.css at 217,890 characters, 323b35165d563172.css, cb6d5ef334397735.css), hex values counted by frequency; the site is Next.js with Tailwind v4.
- Brand accent: #9079ed, named in the token block as `--color-tropical-indigo` (also `--color-special-start`, with `--color-special-end: #6c5ae6`), 21 hex occurrences in the stylesheet, the most repeated non-neutral colour; in the home HTML the utility `text-tropical-indigo` appears 67 times and `bg-tropical-indigo` once, and the CSS also holds hardcoded `bg-[#9079ED]` and `border-[#9079ED]` · observed · https://www.pillar.it/ (2026-11-26)
- Dark ink: #1f2227, named `--color-carbon-steel`, 13 occurrences, with its near twin #202328, 7 occurrences, and the logo wordmark fill #1F2227; `text-carbon-steel` appears 66 times in the home HTML and `bg-carbon-steel` 5 times; this is the text and wordmark colour · observed · same
- Hero text gradient, defined on html as `--gradient-text-hero: linear-gradient(208deg,#202328 49.62%,#9f51ce 65.32%,#fc899a 81.03%,#ffc1b5 97.21%)`: carbon, violet #9f51ce (5 occurrences), pink #fc899a (5), peach #ffc1b5 (8); also `--color-coral: #fc9090` (8 occurrences) and #6b46c1 (6) · observed · same
- Neutrals, all shadcn zinc defaults: #ffffff (15), #f3f4f6 (13), #f4f4f5 (10), #d1d5db (10), #fafafa (9, the page background `--color-background`), #e5e7eb (7), #e4e4e7 (7, border and input), #6b7280 (5), #f9f9f9 (`--color-seasalt`), #f3f0ec (`--color-extra-light-gray`), #f3f0ff (4), and `--color-primary: #18181b` · observed · same
- Other tokens: `--color-success: #10b981`, `--color-destructive: #ef4444`, `--color-bill-of-quantities-background: #f8f7fc`, `--color-business-card-background: #fcfffd` · observed · same
- Scraper branding format on the home, kept as returned: colorScheme light; primary #1F2227, secondary #0F172A, accent #1F2227, background #F4F4F5, textPrimary #1F2227, link #1F2227; buttonPrimary background #1F2227 with white text and an 8px radius; buttonSecondary transparent with a #E4E4E7 border and a 6px radius; confidence for colours 0.7467, overall 0.8183 · observed · https://www.pillar.it/ (branding format 2026-11-26)
- Scraper branding format on /flussi-di-cassa, kept as returned: primary #18181B, accent #18181B, background #FFFFFF, textPrimary #1F2227; buttonPrimary #18181B with #FAFAFA text and a 6px radius; baseUnit 6 and borderRadius 12px against baseUnit 4 and 8px on the home; confidence for colours 0.7533, overall 0.8117 · observed · https://www.pillar.it/flussi-di-cassa
- Disagreement recorded: the scraper returns no purple on either page and names #18181B as primary on the inner page, where the stylesheet puts #18181B only on the shadcn `--color-primary` token and the brand colours are the named tokens #9079ed and #1f2227. #0F172A (the scraper's secondary) is not in the stylesheet hex count above. The files win.
- Design system: Tailwind v4 with shadcn/ui, the stock zinc theme (primary #18181b, background #fafafa, muted #f4f4f5, border #e4e4e7, ring #a1a1aa, radii .25, .375, .5 and .75rem); on top of it the company added named brand tokens (tropical-indigo, carbon-steel, coral, seasalt), so here the brand colour does live in a token and is not only hardcoded · observed · https://www.pillar.it/ ; the scraper reports framework tailwind, componentLibrary shadcn · observed
- Page robots: the scraper returns `robots: noindex` on the home and on /flussi-di-cassa · observed · https://www.pillar.it/

Not found: a palette printed by the company (no hex, name or Pantone on the press kit or the logo guide)

### Typefaces
- Headings and the whole site: Space Grotesk, a variable font, weights 300 to 700 (`font-weight:300 700` in the font-face), set on `html` through `--font-heading` and `--font-space-grotesk` and preloaded on the home; the scraper agrees (Space Grotesk for body and heading) · observed · https://www.pillar.it/ (stylesheet read 2026-11-26)
- Inter, static weights 400, 500 and 600, loaded by the `inter_*__className` module and the `--ui` variable (the in-product and dashboard blocks), preloaded on the home · observed · same
- Roboto, variable 100 to 900, declared on `html` as the `--font-roboto` variable and preloaded; no class in the home HTML applies it as the body face · observed · same
- Body copy is 14px with a 1.5 line height; the weights used in the home HTML are `font-bold` 19 times, `font-medium` 5 and `font-semibold` 3 · observed · same

### Do and do not
- Use the primary logo on light backgrounds and the white onDark logo on dark backgrounds; never alter colours, proportions or effects; clear space of half the icon height; no smaller than 40px high on screen and 20mm in print · said · Logo Usage Guide.rtf

Not found: any rule on colours, typefaces, imagery, tone of voice or misuse examples beyond the logo guide

### Voice principles (what the surfaces show)
- Plain Italian addressed as "tu", short declaratives, builder words (cantiere, SAL, DDT, margine, cassa): "Il SAL nasce dal cantiere che gestisci già. Zero trascrizioni." · said · https://www.pillar.it/gestione-sal-stato-avanzamento-lavori
- A fragment, then the point: "Non si compila. Si racconta." (a demo page H2) and "Un errore nel SAL sono soldi che arrivano tardi, o non arrivano." · said · https://www.pillar.it/prenota-demo , https://www.pillar.it/gestione-sal-stato-avanzamento-lavori
- Declared tone: "spiegati dal vivo e senza fuffa" (webinars) and "senza legalese e senza fuffa" (blog) · said · https://www.pillar.it/webinar , https://www.pillar.it/risorse/blog
- Culture lines: "Testa dura e mani sporche ... Parliamo chiaro" · said · https://www.pillar.it/about-us
- The blog states its own limit: "Una guida sui software che non dice quando farne a meno è un volantino." and gives a table of when Excel is enough ("Fino a due o tre cantieri in parallelo, con il titolare sempre presente, fogli Excel fatti bene bastano") · said · https://www.pillar.it/risorse/blog/cantiere-produttivita/gestione-cantiere-software-cosa-deve-fare (2026-11-11)
- Blog format: every post opens with a block of about five dash bullets that carry the answer, then a table with numbers, then "Cosa farsi mostrare." and "In Pillar." paragraphs; the product comes last · observed · same and https://www.pillar.it/risorse/blog/cassa-margini-gestione/sal-in-ritardo-quanto-costa (2026-10-15)
- Founders write in English with a number first, a short list, a thank-you line and a short close such as "Onto the next chapter." or "Back to work." · observed · https://www.linkedin.com/posts/gabriel-guinea-montalvo_we-added-13m-of-new-arr-in-october-alone-activity-7523412945498759168-jGn0
- Casual register on LinkedIn: "Pillar is growing AF", "LFG", "Let's fucking go", jokes about a singing debut and a LED plaque · said · https://www.linkedin.com/posts/mscrigner_pillar-is-growing-af-and-hiring-across-the-activity-7523742281690996737-DsT5 , https://www.linkedin.com/posts/thierrycollard1_we-just-closed-our-best-new-business-month-activity-7490669626448625664-LDtC
- Product mantra: "We release delightful software" · said (Lorenzo Demaio) · https://it.linkedin.com/posts/lorenzo-demaio_product-designer-notion-activity-7427006741877342209--Kiq (2026-02-10)

### Checklist before publishing
Not found: a publishing checklist, style guide or review step published by the company. Observable habits, not rules: every number in a founder post is round and dated ("9 months later", "39% above September"); every blog post carries a "Pubblicato" date and the byline "Team Pillar, Redazione Pillar"; every post ends with an action (see the funnel section) · observed · the URLs of this file

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

### Main and public phrases
- "Software gestionale per l'edilizia con l'AI" (home H1) · said · https://www.pillar.it/
- "Il sistema operativo per l'edilizia del futuro: dove innovazione, finanza e tecnologia si incontrano." (meta description and og:description of the home) · said · https://www.pillar.it/
- "Stiamo costruendo il futuro dell'edilizia" (about H1) and "Vogliamo rendere semplice costruire il mondo, che sia una casa o un'intera città." · said · https://www.pillar.it/about-us
- Close of a company post: "Construction is changing. We're making it happen." (2026-11-03) · said · https://www.linkedin.com/posts/wearepillar_something-is-shifting-in-construction-for-activity-7523419991145070592-2AV9
- Ad hooks that read as taglines are in the narrative file ("Il margine non sparisce: si perde un'ora alla volta", "Il SAL che si compila da solo", "Non è il cantiere che ti fa perdere soldi. È la gestione."), not repeated here · said · narrative file

### Website headlines, one row per main page (H1, the line under it, the page title where useful)
- Home · H1 "Software gestionale per l'edilizia con l'AI" · H2 "Fai crescere la tua impresa con più margine e controllo" · title "Pillar - Il software completo per le imprese edili" · said · https://www.pillar.it/
- Pillar AI · H1 "Intelligenza artificiale per le imprese edili" · H2 "L'AI che sta al tuo fianco ogni giorno" · title "Pillar AI per imprese edili - Chat AI per cantieri, conti e documenti" · said · https://www.pillar.it/pillar-ai
- Flussi di cassa · H1 "Flussi di cassa per imprese edili" · H2 "Tesoreria, scadenziario e previsione di cassa in un unico strumento" · said · https://www.pillar.it/flussi-di-cassa
- Rapportini e DDT · H1 "Rapportini e DDT di cantiere, dal cantiere all'ufficio" · H2 "Archivia i documenti di cantiere dal telefono" · said · https://www.pillar.it/gestione-ddt-e-rapportini
- Fatturazione · H1 "Fatturazione elettronica per l'edilizia" · H2 "Dal cantiere allo SDI con un unico software" · said · https://www.pillar.it/fatturazione
- Preventivi · H1 "Software preventivi per l'edilizia" · H2 "Come si fa un preventivo edile con Pillar, in tre passaggi" · said · https://www.pillar.it/preventivi
- Gestione commessa · H1 "Contabilità di cantiere e marginalità di commessa" · H2 "Un cantiere che si racconta da solo" · said · https://www.pillar.it/gestione-commessa
- Procurement · H1 "Trova le forniture per il tuo cantiere" · H2 "Costi ottimizzati in quattro passi" · said · https://www.pillar.it/procurement
- Sicurezza · H1 "Sicurezza e verifica documentale di cantiere" · H2 "Il tuo operatore di sicurezza digitale" · said · https://www.pillar.it/pillar-sicurezza
- SAL · H1 "SAL · Software per Stato Avanzamento Lavori" · H2 "Prepara, calcola e aggiorna il SAL in automatico" · said · https://www.pillar.it/gestione-sal-stato-avanzamento-lavori
- Strumenti gratuiti · H1 "Calcola, pianifica e decidi." · H2 "Domande concrete, risposte reali"; the page ends "Hai visto i numeri. Ora vedi Pillar in azione." · said · https://www.pillar.it/strumenti
- Clienti · H1 "Come le imprese edili crescono con Pillar" · said · https://www.pillar.it/clienti
- About · H1 "Stiamo costruendo il futuro dell'edilizia" · said · https://www.pillar.it/about-us
- Careers (talent.pillar.it) · "Rebuild foundations with us" · said · https://talent.pillar.it/ (read in the company file)
- Demo landing · H1 "Il gestionale per la tua impresa edile." · H2 "Prenota la tua demo" and "Scelto tutti i giorni, da più di 1.250 aziende italiane" · title "Pillar, Cantieri e finanza sotto controllo" · said · https://www.pillar.it/prenota-demo

Not found: a pricing page or pricing headline (the price is set on the demo call); a line the company labels as its tagline

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What they publish about. Items read: 56 blog posts (titles and the section in the URL, from the sitemap), 19 posts of the company page and 25 posts of named people, all 2026 except where dated. The sitemap lists 62 URLs: 56 posts and 6 section or index pages · observed · https://www.pillar.it/sitemap-blog.xml

### P1: the problem, margin and cash disappear unseen
- Blog, 37 of 56: all 21 of "Cassa, margini e gestione", all 13 of "Norme, bandi e scadenze" and 3 of "Novità" (manovra 2027 twice, crediti superbonus) · observed · https://www.pillar.it/sitemap-blog.xml
- LinkedIn, about 9 items state the problem in the founders' voice: "It still runs on PDFs, WhatsApp, calls and Excel files emailed at 11pm." (Gabriel, 2026-05-12); "Construction has been running on paper, WhatsApp and gut feeling for decades." (Gabriel, 2026-11-11); "«Su questo cantiere ci sto guadagnando o perdendo?»" (Paolo, 2026-11-11); "Construction companies already have the data. It's just scattered." (Lorenzo, 2026-11-11); "owners carrying the weight of an entire company in their heads, only to find out six months later which project actually made money" (Scrigner, 2026-10-01); "Il margine di un cantiere si erode in silenzio: varianti gestite male, clausole deboli..." (company page, 2026-03-05) · said · URLs in the Sources table

### P2: the offer, a site and an office run on one system with AI
- Blog, 15 of 56: all 13 of "Cantiere e produttività" and 2 of "Novità" (pillar-ai-edilizia, intelligenza-artificiale-edilizia) · observed · same sitemap
- LinkedIn, about 9 items: product launches and demos (SAL is live, 2026-10-19; automatic reconciliation "Flash news", 2026-03-02; Procurement, 2026-05-08; "Platform tour", 2026-11-17) and events (SAIE Bologna 7 to 10 October, Restructura Torino to 14 November, two ANCE webinars) · said · URLs in the Sources table

### P3: the people, the company and its team as proof of momentum
- Blog, 4 of 56 (round-seed-pillar-edilizia, round-pre-seed-pillar, 310-imprese-edili-ottobre-2026, come-va-edilizia-2026-previsioni) · observed · same sitemap
- LinkedIn, about 27 items, the largest group: growth numbers (EUR 100k ARR in January to EUR 4M, EUR 1.3M new ARR in October, 310 companies in a month), hiring in Milan, Barcelona and Paris, awards (LinkedIn Top Startups fifth, Sifted, Vertical 50, Startup.eu), "Life at Pillar" episode one (2026-10-23), the sales team's own stories · said · URLs in the Sources table
- What the counts say: the blog is about two thirds problem and one quarter offer, while LinkedIn is about three fifths people; the two surfaces carry different pillars · observed

### Founder viewpoints (the observable half)
- Gabriel Guinea Montalvo, Founder and CEO: speaks as himself and for the company in the same post; subjects are the ARR curve, funding, "a mission for the next decade", hiring heads of function, market launches (Spain, France); 9 posts found in 2026, mostly English, closing on a hiring line or "DM me" · said · https://www.linkedin.com/posts/gabriel-guinea-montalvo_we-added-13m-of-new-arr-in-october-alone-activity-7523412945498759168-jGn0
- Paolo Tarsia Incuria, co-founder and CRO (headline "GTM in vertical b2b SaaS"): writes in Italian, as himself, about what he hears from builders and the sales craft ("per vendere tecnologia a chi lavora nell'edilizia, prima devi capire come funziona un cantiere, cosa significa gestire un SAL"); he is the speaker in the company's webinars (ANCE Verona 2026-04-02, ANCE Palermo, Ragusa and Enna 2026-05-20, "Costruire senza perdere" 2026-03-12) and at Tech&Tonic; 2 own posts found in 2026 · said · https://it.linkedin.com/posts/paolo-tarsia-incuria_su-questo-cantiere-ci-sto-guadagnando-o-activity-7526290163908694016--2V3
- Lorenzo Demaio, co-founder and CPTO: writes in English about product decisions and the reason ("we build the features they ask for, not the ones we imagine"), data scattered across sources, product design hiring; 5 posts found in 2026, one personal (2026-05-25) · said · https://www.linkedin.com/posts/lorenzo-demaio_pillar-il-software-completo-per-le-imprese-activity-7458497032870248449-2KUc
- Massimiliano Scrigner, VP Growth: speaks for the company about hiring in the growth team, 2 posts (2026-10-01, 2026-11-04) · said · https://www.linkedin.com/posts/mscrigner_pillar-is-growing-af-and-hiring-across-the-activity-7523742281690996737-DsT5
- Thierry Collard, VP Commercial: monthly sales results and sales hiring ("from 2M to 3M ARR in the last 60 days", "500K in new ARR" in August), 3 posts found · said · https://www.linkedin.com/posts/thierrycollard1_pillar-talent-hub-activity-7508427385386573824-Z16k
- Salvatore Di Paola, sales management (first Account Executive, joined September 2025): his own sales story with conversion and ACV numbers, hiring, 3 posts found; the company page celebrated his EUR 1M ARR on 2026-08-25 · said · https://it.linkedin.com/posts/salvatore-di-paola-86b896156_sono-entrato-in-pillar-a-settembre-come-primo-activity-7465418464095240192-sI6CU
- Company page "Pillar": writes its own posts and sometimes reshares (a reshare of Lorenzo's Procurement post, 2026-05-08); it mixes Italian for customers, events and the margin theme with English for funding, hiring and growth; 19 posts found, about two a week in November (2026-11-03, 11-05, 11-11, 11-13, 11-17); reactions shown: 92 on the Corriere post, 86 on "SAL is live", 80 on the 310 post, 3 on the platform tour · observed · https://www.linkedin.com/company/wearepillar
- Functions the company's own record names (LinkedIn and jobs pages, read in the audience file): Sales (AE, SDR, BDR, VP Sales), Growth (CRM, SEO, performance, marketing Spain), Product and Engineering, Customer Success, Revenue Operations, International expansion; only Product, Sales, Growth and Commercial people post in 2026 · observed · https://www.linkedin.com/company/wearepillar

Not found: a post by an engineer, a customer success person or a support person; a post written by a customer (the G7 Costruzioni story is the company's own video)

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Counts are blog posts (B, of 56) and LinkedIn items read (L). A post is counted once, under its main subject; the grouping is ours and the titles are the evidence.

### P1: the problem

#### 1.1: margin on an open site is found out too late
- B 11: margine-di-cantiere, quanto-guadagna-impresa-edile, illusione-cantiere-pieno-controllo-margini, ore-non-fatturate-impresa-edile, aumento-prezzi-margini-adeguati-assetti, computo-metrico-prezzo-di-vendita, contabilita-di-cantiere, gestione-commesse-edilizia, modelli-excel-impresa-edile, preventivi-fermi-obiezioni-cliente, preventivi-edili · L 4
- Claim argued: "non vince chi fattura di più: vince chi incassa prima" and "il fatturato non è cassa"; 15 percent of paid hours not billable (10 employees, 16,000 hours, 2,400 unbilled) · said · https://www.pillar.it/risorse/blog/cassa-margini-gestione/illusione-cantiere-pieno-controllo-margini , /ore-non-fatturate-impresa-edile
- Angles: the number you can read while the site is open; the invisible hour; the quote that never became a budget

#### 1.2: cash and late payment
- B 10: flusso-di-cassa-impresa-edile, sal-in-ritardo-quanto-costa, split-payment-edilizia-lavori-pubblici, reverse-charge-edilizia-credito-iva, rating-bancario-impresa-edile, accesso-al-credito-imprese-edili, nuova-sabatini-2026-imprese-edili, fiducia-imprese-edili-istat-2026, ritardi-cantiere-risarcimento-danni, come-pianificare-2026-impresa-edile · L 2
- Claim argued: "Ogni settimana di ritardo nell'emissione è una settimana in cui stai finanziando il tuo committente", with a delay-cost table (a EUR 200,000 SAL, 60 days late, about EUR 2,630 at 8 percent) · said · https://www.pillar.it/risorse/blog/cassa-margini-gestione/sal-in-ritardo-quanto-costa (2026-10-15)
- Angles: the cost of lateness in euro; what the bank looks at; public against private payment chains

#### 1.3: rules, bonuses and deadlines
- B 16: the 13 of "Norme, bandi e scadenze" (dieci-settimane-2027, fatture-non-pagate-interessi-mora, bonus-ristrutturazioni-2026, obbligo-rinnovabili-edifici-2026, scadenze-fiscali-agosto-2026, voucher-doppia-transizione-2026, bonus-edilizi-2027-nuovo-tuir, bonus-assunzioni-2026, piano-casa-2026, costo-del-lavoro-edilizia-2026, patente-a-crediti-cantieri-2026, badge-di-cantiere-elettronico-2026, durc-di-congruita-2026) plus manovra-2027 twice and crediti-superbonus-dieci-rate · L 0
- Claim argued: the rule changes the margin and the calendar is the reason to look at it now (the line "i volumi tengono ma i margini si stringono" of the 310 post) · said · https://www.pillar.it/risorse/blog/novita/310-imprese-edili-ottobre-2026
- Angles: what changes for a contractor; the date it bites; what to ask the accountant

### P2: the offer

#### 2.1: the site captured without an app
- B 6: rapportini-di-cantiere, ddt-cantiere, cantiere-zero-attrito-rapportini-ddt-senza-app, documenti-di-cantiere-giornale-dei-lavori, gestione-subappaltatori-impresa-edile, cig-caldo-cantiere-2026 · L 3 (G7 Costruzioni story, platform tour, reconciliation)
- Claim argued: "Niente app, password o dispositivi: basta WhatsApp" · said · https://www.pillar.it/pillar-ai

#### 2.2: quote, SAL and invoice as one loop
- B 3: sal-stato-avanzamento-lavori, lavori-extra-non-pagati-varianti-appalto, intelligenza-artificiale-impresa-edile-preventivi · L 3 (SAL is live 2026-10-19, SAIE launch 2026-10-08, Procurement 2026-05-08)
- Claim argued: "In Pillar il preventivo diventa il cantiere, il cantiere ha il suo Programma, e il SAL prende i dati dal Programma." · said · https://www.pillar.it/gestione-sal-stato-avanzamento-lavori

#### 2.3: AI and digitalisation, method before software
- B 6: chatgpt-impresa-edile-prompt, quando-digitalizzare-impresa-edile, digitalizzazione-imprese-edili-banca-italia, gestione-cantiere-software-cosa-deve-fare, pillar-ai-edilizia, intelligenza-artificiale-edilizia · L 3
- Claim argued: "conta più il metodo che il programma" (only 16 percent of firms call their digital transformation a success, McKinsey cited) · said · https://www.pillar.it/risorse/blog/cantiere-produttivita/quando-digitalizzare-impresa-edile (2026-07-20)

### P3: the people

#### 3.1: the numbers of a company that is growing
- B 3 (round-seed-pillar-edilizia, round-pre-seed-pillar, 310-imprese-edili-ottobre-2026) · L about 12: "We started 2026 with €100k ARR. 9 months later, Pillar is at €4M." (2026-10-16); "We added €1.3M of new ARR in October alone ... 310 construction companies signed in a single month. Ten a day." (2026-11-03); the EUR 12M seed (2026-05-12); "Top 5% Global B2B SaaS for growth velocity" (2026-04-29) · said · URLs in the Sources table

#### 3.2: the team, hiring and the sales craft
- B 0 · L about 10: hiring in Milan, Barcelona and Paris; "Life at Pillar" (2026-10-23); the first Account Executive's eight months (2026-05-27); heads of Product, Engineering and Customer Success wanted · said · URLs in the Sources table

#### 3.3: the press and the market's verdict
- B 1 (come-va-edilizia-2026-previsioni) · L about 5: Corriere della Sera (2026-11-11, three posts), Infobuild interview (2026-09-29), COSA SPOSTA interview (2026-09-28), LinkedIn Top Startups fifth (2026-10-15), Startup.eu (2026-11-04) · said · URLs in the Sources table

### Want the angles your buyers respond to?
- The question the company says it hears most: "Su questo cantiere ci sto guadagnando o perdendo?" (Paolo, 2026-11-11, "la domanda che sento più spesso dagli imprenditori edili"); the ad "Hai mai perso soldi su un cantiere?" (SAIE interviews, narrative file) · said · https://it.linkedin.com/posts/paolo-tarsia-incuria_su-questo-cantiere-ci-sto-guadagnando-o-activity-7526290163908694016--2V3

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### Funnel stages (what each surface asks of the reader)
- Awareness, LinkedIn company page and ads: watch a customer video ("Hear it from Samuele", 2026-11-05), visit a stand ("Passa a trovarci. Ma no, non ti regaliamo la maglia", Restructura Torino, 2026-11-13), read the full article "in the comments" (Corriere, 2026-11-11) · said · https://www.linkedin.com/posts/wearepillar_customer-stories-activity-7524103982781366272-4vMR , https://it.linkedin.com/posts/wearepillar_se-lavori-nelledilizia-e-non-hai-mai-pensato-activity-7527021234342170624--I0H
- Consideration, blog and tools: read a guide that ends in the product, run a free tool (a downloadable PDF report), attend a webinar ("Iscriviti gratuitamente al Webinar", 2026-04-01) · said · https://www.pillar.it/strumenti , https://it.linkedin.com/posts/wearepillar_ediliziadigitale-gestionecantiere-anceverona-activity-7445102027887747072-J-EG
- Decision, product posts and site: "Vuoi vederla in azione? Scrivici in DM o prenota una demo!" (2026-03-02), "Se l'impresa che guidi vive lo stesso scollamento, scrivici su pillar.it" (2026-05-20), the demo button "Prenota un appuntamento" · said · https://it.linkedin.com/posts/wearepillar_oggi-abbiamo-chiuso-il-webinar-con-ance-palermo-activity-7462903956197859328-0Ibw
- Recruiting, a second funnel in the same feed: "text us", "DM me", "link in the comments", "Barcelona or Milan only" on founders' and executives' posts; "See all open positions here: https://talent.pillar.it/" · said · https://www.linkedin.com/posts/gabriel-guinea-montalvo_we-added-13m-of-new-arr-in-october-alone-activity-7523412945498759168-jGn0 , https://www.linkedin.com/posts/thierrycollard1_we-at-pillar-are-just-getting-started-and-activity-7517839920581885952-4srR
- The same action under several wordings on the site: "Prenota un appuntamento" (nav), "Prenota ora", "Prenota la tua demo", "Prenota demo gratuita", "Richiedi una demo" (procurement); the ads add "consulenza gratuita" and "videochiamata gratuita" · observed · the pages read on 2026-11-26 and the narrative file

### Weekly schedule
- Company page posts by weekday of the returned dates: Tue 2026-11-17, Fri 11-13, Wed 11-11, Thu 11-05, Tue 11-03, Fri 10-23, Mon 10-19, Thu 10-08, Mon 10-05, Mon 09-28, Tue 09-29; Gabriel's posts fall on Mon 10-12, Thu 10-15, Fri 10-16, Sat 10-24, Tue 11-03, Wed 11-11. No fixed weekday is visible · observed · LinkedIn URLs in the Sources table
- Blog sitemap lastmod dates cluster on Fridays and the days around them from July: 2026-07-03, 07-10, 07-17, 07-24, 07-31, 08-07, 08-28, 09-04, 09-11, 09-18, 09-26, 10-03, 10-09, 10-16, 10-23, 10-30, 11-07, 11-13, 11-20, 11-21; 19 posts carry one batch date, 2026-06-25, so that is a site migration or relaunch date and not their publication date; post pages show "Pubblicato" dates (2026-10-15, 2026-11-10, 2026-11-11); about two or three posts a week from July · observed · https://www.pillar.it/sitemap-blog.xml
- Series: "Flash news" (2026-03-02, product update); "Life at Pillar" (episode 1, 2026-10-23); a customer-story video (G7 Costruzioni, 2026-11-05); the ARR post by Gabriel (2026-04-29 at EUR 1M, 2026-10-16 at EUR 4M, 2026-11-03 for October); webinars with ANCE associations (Verona 2026-04-02, Palermo, Ragusa and Enna 2026-05-20) · observed · LinkedIn URLs in the Sources table
- Ads: new distinct texts per month, 12 in May, 13 in September, 14 in October, 28 in November · observed · narrative file

### Giveaways
- Seven free tools, "100% gratuiti, nessuna carta di credito, nessun limite di utilizzo", with a downloadable PDF report; the page names no field asked in return · said · https://www.pillar.it/strumenti
- Webinars, free, on demand and live: three on demand plus "Costruire senza perdere" (2026-03-12) · said · https://www.pillar.it/webinar , https://www.linkedin.com/feed/update/urn:li:activity:7435368591530561537
- A free consultation or demo of 20 to 30 minutes in the ads and "30 minuti per vedere come funziona" on the pages; a free guide "5 errori. Margini distrutti." in one ad · said · narrative file
- Guides with tables and models in blog posts: SAL, DDT, rapportini, cash flow, quotes, "modelli Excel", patente a crediti, planning 2026 · observed · https://www.pillar.it/sitemap-blog.xml
- In person: SAIE Bologna (7 to 10 October 2026, Hall 25 Stand B110, "free ticket"), Restructura Torino (to 2026-11-14, Stand C42), an aperitivo in Monza on 3 December in the ads · said · https://www.linkedin.com/posts/wearepillar_pillar-goes-to-saie-activity-7512896555176361984-MAS2 , narrative file

### Other giveaways
- Existing: the seven tools of /strumenti; the webinar library; the blog guides; for journalists, the media gallery and "Scarica tutti gli screenshot" of the press kit · said · https://www.notion.so/Media-Kit-25b26178ef51805ba2d7f5ec012ea306
- Gap seen: no gated downloadable asset tied to a subtopic is offered on the pages read, apart from the PDF report of the tools; the blog's tables (delay cost, "when Excel is enough") exist as page content only · observed · https://www.pillar.it/strumenti

## Conflicts
- Blog post count: the brief and the company file say 62 posts; the sitemap lists 62 URLs of which 56 are posts and 6 are index or section pages (https://www.pillar.it/sitemap-blog.xml). Counted here: 56.
- Brand colour: the scraper's branding output names #1F2227 (home) and #18181B (inner page) as primary and returns no purple (https://www.pillar.it/ , https://www.pillar.it/flussi-di-cassa), against the stylesheet's named tokens `--color-tropical-indigo: #9079ed` and `--color-carbon-steel: #1f2227` (https://www.pillar.it/_next/static/chunks/074805892e5dce2e.css). The files win.
- Company size in the press kit: "800 aziende clienti attive e 9.000 cantieri" and "oltre 70 persone" in the text, against stat tiles "1.200+ imprese clienti" and "15.000+ cantieri" on the same page, and the home's "1.250+" and "17.500+" (https://www.notion.so/Media-Kit-25b26178ef51805ba2d7f5ec012ea306 , https://www.pillar.it/). Dated stages of one series, but the kit is not current.
- Titles: the kit names "Co-Founder & CEO", "Co-Founder & CRO" and "Co-Founder & CPTO"; LinkedIn shows Gabriel as "Founder, CEO @Pillar" and Paolo as "Co-Founder @ Pillar | GTM in vertical b2b SaaS".
- Team size: "100 persone" (company page 2026-10-23) against "80+ people" (Thierry Collard 2026-09-23) against 82 on the company record (company file).
- Customer count: "oltre 1.000" (company page 2026-10-08 and 2026-10-23) against "900+" (Thierry Collard 2026-09-23) against "1.250+" on the site; stages again.
- Header logo: https://www.pillar.it/logo.svg is the wordmark alone in #1F2227, while the press kit's primary logo shows the hexagon icon with the gradient beside the wordmark.

## Outside the checklist
- Media Kit: a press office (Eleventh, an agency, with two named contacts), press releases of 2026-05-12 (seed) and 2025-09-23 (pre-seed) in Drive, the mission "Rimettere il controllo nelle mani di chi costruisce trasformando il caos in chiarezza", stat tiles (1.200+ imprese clienti, 8000+ lavoratori monitorati, 15.000+ cantieri gestiti, 500.000+ fatture processate) · said · https://www.notion.so/Media-Kit-25b26178ef51805ba2d7f5ec012ea306 · company or narrative
- Media Kit founder bios: Gabriel at Credimi (credit analyst, lending manager, then product, the company going from under EUR 1M annual revenue to over EUR 3M monthly) and Qomodo (Head of Product, BNPL, over 3,000 merchants in under two years); Paolo at Foodora, Cityscoot, Otovo, Macai (Head of Operations, 2021) and Qomodo (2022 to 2024, a EUR 13.5M Series A led by RTP Global); Lorenzo at H-Farm, a first company founded in 2014 (CEO to his exit in 2020) and Naki (CPO, product-market fit, a Swedish competitor acquired, profitable) · said · same · company (leadership-team)
- Investors in the kit: Earlybird, Base10 Partners, Emblem, Italian Founders Fund, Vento, Eden Ventures, B Heroes and business angels · said · same · company
- Awards in posts: LinkedIn Top Startups Italia 2026 fifth place (Gabriel, 2026-10-15, "E sbaglia di 20 persone"), Vertical 50 by Fortino Ventures and āltitude (Paolo, 2026-10-16), Sifted "14 Italian early-stage startups to watch" (Gabriel, 2026-10-24), Startup.eu Most Promising Startups 2026 (Lorenzo, 2026-11-04), "Top 5% Global B2B SaaS for growth velocity" (Gabriel, 2026-04-29) · said · URLs in the Sources table · narrative
- Growth series in posts: 2026-04-29 EUR 1M ARR in six months; 2026-05-12 EUR 12M seed; 2026-08-05 "500K in new ARR" in a month (Collard); 2026-09-23 "from 2M to 3M ARR in the last 60 days" (Collard); 2026-10-16 EUR 4M ARR, "more than €1M of ARR a month", "30% month over month"; 2026-11-03 EUR 1.3M new ARR in October, "39% above September, 30% above budget" · said · URLs in the Sources table · narrative proof block
- Sales and growth organisation in posts: first Account Executive joined September 2025 (Di Paola), sales team "30+ people" in May 2026 and 16 new sales hires in about 60 days to September, Founding Inbound SDR and Founding AE for France (2026-10-12), Head of CRM, SEO and GEO Specialist, performance marketers for Meta, TikTok and Google Ads, Marketing Manager Spain (Scrigner, 2026-11-04), heads of Product, Engineering and Customer Success (Gabriel, 2026-11-03) · said · URLs in the Sources table · audience (sales process) and company
- Press cited by Pillar: Corriere della Sera Economia (2026-11-11, "Sto facendo o sto perdendo soldi nel mio cantiere?"), Infobuild interview (2026-09-29), COSA SPOSTA interview with Giulio Michelon (2026-09-28), a 30-minute video of 7 hours of footage made by a third party who spent a day with the team (2026-10-01), Italia Economy on Spain: "punta a 160 dipendenti entro il 2026: aperte 60 nuove posizioni" (2026-11-13) · said and reported · URLs in the Sources table · narrative
- Events: Tech&Tonic panel "Scale with Sales" (2026-07, Le Village by CA Triveneto); SAIE Bologna with "the new SAL" launched on the day (2026-10-05 and 2026-10-08; the recap reports 1000+ clients, 12,000 sites, 100 people and EUR 15M raised); Restructura Torino · said · URLs in the Sources table · channels
- Partner post: Vento reshares "Please join Pillar, so Gabriel can stop trying to steal Tommaso from our team" (2026-05-22) · reported · https://www.linkedin.com/posts/vento-ventures_please-join-pillar-so-gabriel-can-stop-trying-activity-7463504031978553344-G5-j · channels
- Product facts stated on LinkedIn and not on the pages: Procurement "Upload the bill of quantities, AI extracts the materials, we match them with suppliers from our network, and it drafts the RfX" (2026-05-08); automatic bank reconciliation launched 2026-03-02 (a commenter asks "collegamento API banca?"); a "Platform tour" video (2026-11-17) · said · https://www.linkedin.com/posts/lorenzo-demaio_pillar-il-software-completo-per-le-imprese-activity-7458497032870248449-2KUc · product
- Honest limits on the SAL page FAQ: no payment certificate, register or libretto delle misure for public works (use a public-works accounting software), no VAT or retention lines, no invoice prefilled from the SAL yet ("la fattura precompilata dai dati del SAL è il prossimo sviluppo previsto") · said · https://www.pillar.it/gestione-sal-stato-avanzamento-lavori · positioning and competitors
- Latest updated blog posts are on credit, AI and the budget law: "Rating bancario dell'impresa edile" (2026-11-20), the ChatGPT prompts post (2026-11-21), "Dieci settimane 2027" (2026-11-21) · observed · https://www.pillar.it/sitemap-blog.xml · narrative
- Webinars on the site: the index plus three pages ("Pillar, piattaforma gestione cantieri e amministrazione", "Digitalizzazione imprese edili ANCE Verona", "Costruire senza perdere: il nuovo paradigma delle imprese edili") · observed · https://www.pillar.it/sitemap-webinar.xml · audience (channels)
- Robots: the home and /flussi-di-cassa return `noindex` to the scraper, an indexing flag worth a check by whoever owns the site · observed · https://www.pillar.it/ , https://www.pillar.it/flussi-di-cassa · none
- The stylesheet carries product-component tokens in the marketing CSS (`--color-bill-of-quantities-background`, `--color-business-card-background`) · observed · https://www.pillar.it/ · product

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.pillar.it/ | curl | 204,284 | server HTML |
| https://www.pillar.it/_next/static/chunks/{074805892e5dce2e, 323b35165d563172, cb6d5ef334397735}.css | curl | 217,890 / 18,842 / 6,009 | yes |
| https://www.pillar.it/logo.svg and /logo-white.svg | curl | 7,521 / not counted | yes |
| https://www.pillar.it/sitemap-blog.xml and /sitemap-webinar.xml | curl | 12,531 / 827 | yes |
| https://www.pillar.it/{pillar-ai, flussi-di-cassa, gestione-ddt-e-rapportini, fatturazione, preventivi, gestione-commessa, procurement, pillar-sicurezza, gestione-sal-stato-avanzamento-lavori, about-us, strumenti, clienti, webinar, risorse/blog, prenota-demo} | curl, one scripted run reading title, meta, H1 and H2 | headings only | server HTML |
| https://www.pillar.it/ and https://www.pillar.it/flussi-di-cassa | Firecrawl scrape, branding format | JSON | yes |
| https://www.notion.so/Media-Kit-25b26178ef51805ba2d7f5ec012ea306 | Firecrawl scrape, 6 second wait, markdown and links | about 9,000 | yes |
| Pillar_Logo.png, a Notion attachment of the Media Kit | curl download, read as an image, 1024 by 319 | 79,139 bytes | yes |
| https://drive.google.com/uc?export=download&id=15rdas4vkYc7GBEaBlbwChAVRKjjmUVhP, the logo archive | curl download, listed, two files and the guide read with unzip -p | 1,108,655 bytes | yes |
| https://www.linkedin.com/company/wearepillar and 19 of its posts (activity ids 7517947560385294336, 7524103982781366272, 7434194388932513792, 7458519068724232192, 7526302163283914753, 7510265427722174464, 7519347373253287936, 7512896555176361984, 7523419991145070592, 7445102027887747072, 7462903956197859328, 7435368591530561537, 7510726087946018816, 7486003011580825600, 7497970563961819136, 7527021234342170624, 7528447349896052736, 7460970192613990400, 7513934190900330496) | Exa search | highlights | yes |
| LinkedIn posts of Gabriel Guinea Montalvo (9: 2026-04-29, 05-12, 05-22 reshared, 10-12, 10-15, 10-16, 10-24, 11-03, 11-11), Paolo Tarsia Incuria (2: 2026-10-16, 11-11), Lorenzo Demaio (5: 2026-02-10, 05-08, 05-25, 11-04, 11-11), Massimiliano Scrigner (2), Thierry Collard (3), Salvatore Di Paola (3), third-party posts (the Angelia SAIE recap, Italia Economy, a video maker's post of 2026-10-01) | Exa search | highlights | yes |
| https://www.pillar.it/risorse/blog/novita/310-imprese-edili-ottobre-2026 , .../cantiere-produttivita/gestione-cantiere-software-cosa-deve-fare , .../cassa-margini-gestione/sal-in-ritardo-quanto-costa | Exa search | highlights | yes |

Calls: Firecrawl scrape 3 (Notion, two branding); Exa search 6; Exa fetch 0; Playwright 1 attempt, refused with "Browser is already in use", so the scraper read the Notion page. Curl fetches about 29 (home, 3 stylesheets, 2 logos, 2 sitemaps, 16 pages in one scripted loop, 2 press kit downloads, 1 archive read run), which is above the 8 scraper calls of the budget if each curl counts as one; the press kit downloads are 2 of the 6 allowed. Failed renders: none.
