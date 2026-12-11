# Small digital businesses with verified or documented revenue (US / Canada / English-speaking internet) — evidence for Brazil replication

Research date: 2026-12-11. Researcher slice: business-sale marketplaces + verified-revenue founder sources.

**READ THIS FIRST — limits of this slice (they materially affect how the notes should be used):**

1. **Research was cut short.** The shared web-search budget for the whole session (200 searches across all agents) ran out after 27 searches by this researcher. The last 4 planned searches (Whop, Shopify apps, and two TrustMRR detail look-ups) returned nothing.
2. **Direct page reads were not possible.** WebFetch failed for trustmrr.com, microns.io and motioninvest.com (hosts not in the session's allowed network domains). Every figure below therefore comes from **search-engine result summaries of the cited pages**, not from reading the pages themselves. Treat each number as "reported by the search tool as being on that page" and re-open the URL before relying on it.
3. **The Brazil check was NOT performed for any model.** Zero Portuguese-language searches were run. The Brazil column in these notes is either "not checked" or an explicitly labelled background-knowledge prior. No model should be treated as "absent in Brazil" on the basis of this file.
4. **Sources not covered at all:** Microns, Motion Invest, Tiny Acquisitions, Quiet Light, FE International, Whop, Gumroad, Lemon Squeezy, Etsy/eRank/EverBee, Shopify App Store, Product Hunt revenue disclosures, Indie Hackers Stripe-verified product pages, Reddit, Trends.co, Failory, Exploding Topics, SimilarWeb.
5. **Per-model fields mostly missing:** launch month, profit/margin, price, acquisition channel and initial investment were found for very few businesses. Where a field is not stated below, it is "no reliable data found".

Verification legend used throughout:
- **V (platform-verified):** figure shown on TrustMRR, which reads revenue from the payment processor (Stripe / Paddle / Lemon Squeezy / RevenueCat / DodoPayments) through an API key supplied by the founder. Verifies processor receipts only — not profit, not refunds policy, not sustainability.
- **S (self-reported):** founder post, founder blog, Indie Hackers post, Starter Story, GetLatka.
- **E (estimate / secondary):** third-party blog, aggregator or vendor content.

---

## Key question 1 — Which specific types of small digital businesses show verified or well-documented revenue and recent growth in the last 12 months?

### Takeaway
The platform-verified evidence found clusters in five places: done-for-you content services sold as subscriptions, AI browser extensions, outbound-sales infrastructure (cold-email mailboxes, lead/contact validation), creator tooling (social scheduling, link-in-bio, faceless video), and marketplaces/databases about startups themselves. Marketing, e-commerce and marketplace products are over-represented among top earners relative to their share of all listed startups, while productivity and developer tools are under-represented.

### Cited Findings
- TrustMRR is a database/marketplace of startups whose revenue is verified through a payment-processor API key (Stripe; also Paddle, Lemon Squeezy, RevenueCat). Third-party counts of listed startups vary by snapshot: 8,000+ across 31 categories, 10.6K, 12,388, 12,948 and 13,763. — [TrustMRR directory](https://trustmrr.com/startups); [Crawlora dataset page](https://crawlora.net/datasets/trustmrr); [BigIdeasDB](https://bigideasdb.com/trustmrr)
- A third-party analysis of TrustMRR's 4,803 categorized startups versus its top 200 by revenue found: marketing is about 5% of all startups but about 10% of top earners; e-commerce rises from 2.4% to 6%; marketplace from 1.5% to 4%; AI is roughly a quarter of both groups; productivity falls from 6.5% to 2% and developer tools from 7% to 4%. (E — one analyst, undated in 2026, not independently verified.) — [webscraperapi.ai blog](https://www.webscraperapi.ai/blog/i-used-openclaw-to-analyze-trustmrrs-top-200-startups); [Chinese repost of same data](https://www.hubwiz.com/blog/trustmrr-startups-revenue-top200-analysis/)
- Same analysis: 4 in 10 of the top 200 are under $10K MRR, and much of the revenue at the top comes from one-time purchases rather than subscriptions. (E) — [webscraperapi.ai blog](https://www.webscraperapi.ai/blog/i-used-openclaw-to-analyze-trustmrrs-top-200-startups)
- TrustMRR top of the MRR leaderboard (snapshot age unclear; one snapshot was described as ~391 days old): Stan ~$3.57M MRR, Postiz ~$535K–$553K MRR (another snapshot: $312K), GojiberryAI ~$424K–$500K MRR. These are not small businesses; they are listed here only to show what the leaderboard top looks like. (V) — [TrustMRR home](https://trustmrr.com/); [TrustMRR SaaS category](https://trustmrr.com/category/saas)
- Mid-table verified examples in the "small" range: Post Bridge (Canada, social media tool) $50,570 MRR; Stencil AI $48,482 MRR (founder Simon Turkovič; product not identified in this research); Liinks (link-in-bio) $32,159 MRR, +2% MoM (founder Charlie Clark); DataFast (web analytics) $30,729 MRR. (V) — [TrustMRR Post Bridge](https://trustmrr.com/startup/post-bridge); [TrustMRR home](https://trustmrr.com/); [superframeworks article citing TrustMRR](https://superframeworks.com/articles/best-micro-saas-ideas-solopreneurs)
- TrustMRR mobile-apps category is led by anonymous listings at $450K, $270K and $103K MRR (products not disclosed). (V, but anonymous) — [TrustMRR mobile apps](https://trustmrr.com/category/mobile-apps)
- Flippa H1 2026 (1 Jan–30 Jun 2026) deal volume by model: content-site sales −39%, YouTube channel sales +23%, SaaS sales +21%, apps −15%; AI Apps & Tools hold 3.4% of total valuation share on the platform. — [Flippa H1 2026 insights](https://flippa.com/blog/digital-ma-insights-h1-2026/); [travelwebmarket summary](https://www.travelwebmarket.com/content-site-sales-dropped-39-in-h1-2026-inside-flippas-new-valuation-rulebook)
- Hacker News "Ask HN: Those making $500/month on side projects in 2026" (mirror dated 24 Aug 2026) got little traction; the original poster was at $0/month and a commenter expected few projects over $500/month. The December 2025 edition had commenters at roughly $500/month (e.g., an Anki extension) and one at ~$3K/month from a mix of courses, apps and books; another noted revenue was closer to $500/year. (S) — [zeli.app mirror of 2026 thread](https://zeli.app/story/49417766); [2025 thread mirror](https://hn.nuxt.dev/item/46307973)

### Inferences
- The decline in Flippa content-site sales (−39%) alongside growth in SaaS (+21%) and YouTube (+23%) sales suggests buyer demand has moved away from SEO content sites; "niche content site" should not be treated as a currently strong model on this evidence.
- Because a large share of top-200 revenue is one-off and 40% of the top 200 sit under $10K MRR, "30-day revenue" on TrustMRR overstates recurring income for many listings. MRR and 30-day revenue must not be mixed.
- The weak 2026 HN thread is a survivorship-bias warning: verified leaderboards show winners only; the base rate of side projects reaching $500/month looks low.

### Gaps
- No category-level revenue totals for TrustMRR were retrieved.
- No data retrieved from Indie Hackers Stripe-verified pages, Whop, Gumroad, Etsy, Shopify App Store or Skool's own leaderboard (search budget exhausted / fetch blocked).
- Growth over the last 90 days (Sep–Dec 2026) was retrieved for only two businesses (White Glove Content, Liinks).

---

## Key question 2 — For each model: named business, product, revenue, price, structure, acquisition, source

### Takeaway
Fourteen concrete models were identified with at least one named business and a financial figure; seven have platform-verified revenue, the rest are self-reported or estimates. Profit, margin, launch cost and acquisition channel are almost entirely undocumented in the sources reached.

### Cited Findings

Startup-cost tier is this researcher's inference (not sourced): **T1** = plausibly launchable solo in ≤30 days under ~US$900; **T2** = needs specialised skill, ops capacity or US$900–5,000; **T3** = regulated, capital- or team-dependent.

#### Model 1 — Done-for-you "faceless video" production sold as a monthly/annual subscription (T1–T2)
- **Business:** White Glove Content — United States, founded 2026, B2C content creation. Clients pay a recurring monthly or annual fee and receive ready-to-upload videos (script, AI voiceover, editing, thumbnail) for YouTube, TikTok, Reels and Facebook. — [TrustMRR listing](https://trustmrr.com/startup/white-glove-content)
- **Revenue (V):** page title shows $59,707 in the last 30 days. Successive snapshots: ~$62,787 (≈45 days old), $60,321 (≈30 days), $55,273 (≈15 days), $52,216 (≈10 days); an X post cites $63,073/mo from a 2 Nov 2026 snapshot. — [TrustMRR listing](https://trustmrr.com/startup/white-glove-content); [neewp tracker](https://neewp.com/en/product/trustmrr-white-glove-content); [X post by Cydel](https://x.com/cydelmg/status/2117432155429015820)
- **Customers:** about 611 active subscriptions (E — secondary review site, not confirmed on TrustMRR). — [autober review](https://autober.net/white-glove-content)
- **Recent trend:** a tracker page labels it "Rev −18%" with 9.8K visitors in 30 days. — [neewp growth tracker](https://neewp.com/en/product/growth-tm-white-glove-content)
- **Counter-evidence:** a separate "Faceless Video" listing shows ~$20 MRR and 1 subscription. — [TrustMRR Faceless Video](https://trustmrr.com/startup/faceless-video)
- **Related verified business:** Vid.AI (faceless-video generation software) shows $46,403 in the last 30 days. — [TrustMRR Vid.AI](https://trustmrr.com/startup/vidai-llc)
- Founder, price, profit, margin, acquisition channel, initial investment: no reliable data found.
- **Brazil check:** not performed.

#### Model 2 — AI virtual staging for real-estate agents (productized service, then SaaS) (T1)
- **Business:** Refined Listings — United States, founded 2024, B2B real estate. Lets agents virtually stage listing photos. Started as a productized-service agency and moved to SaaS in October 2025. — [TrustMRR listing](https://trustmrr.com/startup/refined-listings)
- **Revenue (V):** page title shows $35,882 in the last 30 days; all-time verified revenue shown as $228,899 on the profile and $265K–$277K on other pages (snapshot differences). MRR is only $433 from 5 active subscriptions — i.e., revenue is overwhelmingly one-off orders, not recurring. — [TrustMRR listing](https://trustmrr.com/startup/refined-listings); [TrustMRR US directory](https://trustmrr.com/country/us)
- **Founder claim (S):** over $800K lifetime revenue, mostly from the agency era. — [TrustMRR listing](https://trustmrr.com/startup/refined-listings)
- Price, profit, team size, acquisition channel: no reliable data found.
- **Brazil check:** not performed.

#### Model 3 — Local-language marketplace / broker for buying and selling small digital businesses, with verified revenue (T1 to list, T2 to broker)
- **Business A:** TrustMRR (founder Marc Lou per third-party posts). Free verified listing; paid ads; marketplace listing from a one-time $29; 3% closing fee split 50/50 between buyer and seller. — [founders.page](https://www.founders.page/blog/best-founder-directories-2026); [TrustMRR vs Acquire](https://trustmrr.com/compare/trustmrr-vs-acquire)
- **Revenue A (V):** $38,688 in the last 30 days. A third-party site reports a $35K/mo run-rate. — [TrustMRR's own listing](https://trustmrr.com/startup/trustmrr); [Starter Story](https://www.starterstory.com/businesses/trustmrrr/revenue)
- **Activity A:** 2,524 startups listed for sale; 175 acquisitions in 365 days; average time to acquisition 23 days. — [TrustMRR acquire](https://trustmrr.com/acquire); [TrustMRR about](https://trustmrr.com/about)
- **Business B:** Dotmarket.eu — France, founded 2020 by Kévin Jourdan and Mayane Guez; French-language marketplace/broker for content sites, e-commerce and SaaS; described as doing 220+ deals a year. — [makeurjourney interview](https://makeurjourney.substack.com/p/kevin-jourdan-dotmarket); [Starter Story](https://www.starterstory.com/businesses/dotmarket)
- **Pricing B:** free listing, success fee about 8% excl. VAT (sources give 6–8%, and ~12.5% for full M&A support). — [Shine](https://www.shine.fr/blog/meilleurs-sites-vente-site-web/); [dixmilleheures](https://www.dixmilleheures.fr/avis/dotmarket)
- **Revenue B — sources conflict and are unresolved:** TrustMRR profile ~$407K MRR / ~$436K last 30 days / $9.8M total; TrustMRR marketplace category page shows $12K MRR; Starter Story $21,988 MRR with $10,549/month Stripe-verified; GetLatka $384K run-rate in 2023. — [TrustMRR Dotmarket](https://trustmrr.com/startup/dotmarket-eu); [TrustMRR marketplace category](https://trustmrr.com/category/marketplace); [Starter Story revenue](https://www.starterstory.com/businesses/dotmarket/revenue); [GetLatka](https://getlatka.com/companies/dotmarket.eu)
- **Brazil check:** not performed.

#### Model 4 — Cold-email infrastructure: reselling pre-configured mailboxes/domains to outbound agencies (T2)
- **Business:** ColdSire — $18,866 MRR and $1,012,069 all-time revenue (V as shown on TrustMRR; a GetLatka figure of $330K appears in the same results and could not be reconciled). — [TrustMRR ColdSire](https://trustmrr.com/startup/coldsire); [Starter Story sources](https://www.starterstory.com/businesses/coldsire/sources)
- **Other operators (S):** Outreach Today — $330K 2025 revenue, ~3 employees, no outside funding; LiteMail (mailbox marketplace) — $220K 2025 revenue, no outside funding. — [GetLatka Outreach Today](https://getlatka.com/companies/outreach2day.ai); [GetLatka LiteMail](https://getlatka.com/companies/litemail.ai)
- **Large-end signal (E — broker listing, company unnamed):** a cold-email infrastructure-as-a-service platform listed at $8.0M ARR, $3.2M+ normalized EBITDA, 3,100+ active subscriptions. — [BizBuySell listing](https://www.bizbuysell.com/business-opportunity/cold-email-infrastructure-as-a-service-ciaas-platform-8m-arr/2522082/)
- **Counter-evidence (V):** TheMailSupply — $617 MRR from 8 subscriptions, word-of-mouth only. — [TrustMRR TheMailSupply](https://trustmrr.com/startup/themailsupply?metric=mrr)
- Price, margin, launch date: no reliable data found.
- **Brazil check:** not performed.

#### Model 5 — AI Chrome extension that answers online exam/homework questions (T1; ethically problematic)
- **Business A:** CheatMate — ~$6,383 MRR, 379 active subscriptions, $81,702 total revenue, $5,803 last 30 days; listed for sale at $200,000. (V) — [TrustMRR CheatMate](https://trustmrr.com/startup/cheatmate)
- **Business B:** "Confidential Startup" (AI Chrome extension in education) — $14,122 MRR, 1,001 active subscriptions, $14,894 last 30 days; asking $800,000. (V, anonymous) — [TrustMRR confidential-startup-76](https://trustmrr.com/startup/confidential-startup-76)
- **Brazil check:** not performed.

#### Model 6 — Chrome extensions that add features to AI chat apps (folders, export, prompts) (T1)
- **Business A:** Superpower for AI — bundle of extensions for Gemini, Claude, ChatGPT, Grok and NotebookLM; $2.1K revenue in 30 days; asking $100K. (V) — [TrustMRR acquire](https://trustmrr.com/acquire)
- **Business B:** Easy Folders (Edmund Yong) — $9/month extension organizing ChatGPT/Claude history; $3,700+ MRR and $42,000+ lifetime revenue six months after launch. (S; date of the six-month mark not confirmed.) — [small-start case page](https://small-start.com/en/cases/global-6-months-post-launch-my-chrome-extension-has-h/)
- **Business C:** an unnamed solo operator — ~$20K in five months from a $29 one-time extension, ~$2/month costs, no paid ads; Stripe MRR only ~$272. (S) — [buildmvpfast](https://www.buildmvpfast.com/blog/chrome-extension-20k-solo-founder-lessons-2026)
- **Unverified:** Superpower ChatGPT described as a one-person operation at $20K–$30K MRR. (E) — [Sopenu blog, 24 Jul 2026](https://blog.sopenu.com/en/posts/2026-07-24-chrome-extension-monetization/)
- **Counter-evidence (V):** many extension listings are tiny — TradingView shortcuts extension $19/month (asking $10,000); Amazon Reviews Extractor ~$98 MRR (asking $1,500); Chromapick asking $400; a 3-extension bundle with 12,000+ weekly users and no subscriptions asking $2,300. — [TrustMRR TradingView extension](https://trustmrr.com/startup/tradingview-magical-keyboard-shortcuts-extension); [TrustMRR Amazon extension](https://trustmrr.com/startup/amazon-reviews-extractor-ai-summary-chrome-extension); [TrustMRR Chromapick](https://trustmrr.com/startup/chromapick-chrome-extension); [TrustMRR bundle](https://trustmrr.com/startup/20-000-weekly-users-15-000-tier-1-country-users-no-maintenance-browser-extension)
- **Brazil check:** not performed (product is global by nature; Chrome Web Store is not country-bound).

#### Model 7 — Social-media cross-posting / scheduling tool for creators and small brands (T2)
- **Business:** Post Bridge — Canada; $50,570 MRR; $51,841 last 30 days; ranked #192; page updated 3 Dec 2026. (V) — [TrustMRR Post Bridge](https://trustmrr.com/startup/post-bridge); [TrustMRR Canada](https://trustmrr.com/country/ca)
- **Others (V):** Postiz ~$535K–$553K MRR; Marky $18,475 last 30 days. — [TrustMRR SaaS category](https://trustmrr.com/category/saas); [TrustMRR Marky](https://trustmrr.com/startup/marky)
- Price, founder, acquisition channel: no reliable data found.
- **Brazil check:** not performed.

#### Model 8 — Niche paid directory monetised by sponsored/featured listings (T1)
- **Business A:** OpenAlternative (directory of open-source alternatives) — ~200,000 monthly visitors, roughly $6,500/month; founder reported 1 million unique visitors and $57,361 revenue in 2025. (S — the article is written by the same person who runs the site.) — [Dirstarter blog](https://dirstarter.com/blog/how-much-do-directory-websites-make)
- **Business B:** SaaSHub — over $10,000 MRR from roughly 100 featured listings; mostly user-generated content and SEO traffic. (S, via Indie Hackers as cited by the same blog.) — [Dirstarter blog](https://dirstarter.com/blog/how-much-do-directory-websites-make)
- **Vendor benchmark (E):** $500–5,000/month in year one; $80K–400K/year for established sites. — [Dirstarter blog](https://dirstarter.com/blog/how-much-do-directory-websites-make)
- **Brazil check:** not performed.

#### Model 9 — Screenshot / HTML-to-PDF rendering API (T2; technical)
- **Business A:** ScreenshotOne (Dmitro Krasun) — over 800 paying customers and over $25K MRR. (S; post undated; a 2023 comment gave ~$8.5K MRR.) — [Indie Hackers post](https://www.indiehackers.com/post/jQRZDnzwm8DFAaS4Xrq0)
- **Business B:** PDFBolt — $2.9K MRR, Stripe-verified, updated 28 Oct 2026. (V) — [TrustMRR PDFBolt](https://trustmrr.com/startup/pdfbolt)
- **Counter-evidence:** ScreenshotDEV — no active subscriptions, for sale (20 Oct 2026) (V); RenderPix — $9 MRR, 1 paying customer in mid-2026 (S); another solo builder — 50 users, 9 paying. — [TrustMRR ScreenshotDEV](https://trustmrr.com/startup/screenshotdev-for-sale); [Indie Hackers RenderPix](https://www.indiehackers.com/product/renderpix); [DEV post](https://dev.to/sleywill_45/i-built-a-screenshot-api-from-tbilisi-50-users-9-paying-heres-everything-i-learned-jf4)
- **Brazil check:** not performed (developer APIs sell globally; a Brazil-only version has no obvious localisation edge).

#### Model 10 — AI voice receptionist for local service businesses (T2)
- **Businesses (V, but figures' placement on the page was ambiguous in the search extract):** QuickVOC — AI voice receptionist for service businesses, syncs Google Calendar and Google Local Services Ads leads, ~$4.3K MRR; ScaleMove — AI virtual receptionist for UK businesses, ~$3.5K MRR. — [TrustMRR green-tech category](https://trustmrr.com/category/green-tech); [TrustMRR UK](https://trustmrr.com/country/gb)
- **Counter-evidence (V):** Call to AI — $49 MRR; MedPilot (AI patient booking) — $302 MRR; an "AI voice and chat agents for SMB" profile with no active subscriptions. — [TrustMRR OpenAI tech page](https://trustmrr.com/tech/openai); [TrustMRR health & fitness](https://trustmrr.com/category/health-fitness); [TrustMRR Bogatu Ion](https://trustmrr.com/startup/bogatu-ion)
- No dentist-specific listing with revenue was found.
- **Brazil check:** not performed.

#### Model 11 — Paid investor database for founders raising a seed round (data product) (T1–T2)
- **Business:** Angel Match — database of 124,000 angels and VCs; ~$912K total revenue shown on TrustMRR's fintech category page. (V; MRR not retrieved.) — [TrustMRR fintech category](https://trustmrr.com/category/fintech); [TrustMRR US directory](https://trustmrr.com/country/us)
- **Brazil check:** not performed.

#### Model 12 — Link-in-bio page builder (T2)
- **Business:** Liinks (Charlie Clark) — $32,159 MRR, +2% MoM. (V) — [TrustMRR home](https://trustmrr.com/)
- **Brazil check:** not performed.

#### Model 13 — Paid community on Skool (T1 if an audience exists)
- **Aggregate (E — self-published, methodology undocumented):** top 1,000 paid Skool communities estimated at $20.26M/month across 788 visibly priced communities; median $4,870/month, mean $25,707/month; communities founded in 2026 average $6.9K/month. — [Skool paid report](https://skool-paid-report.pages.dev/data/executive_synthesis.md)
- **Named (S):** a Skool Games winner is described at $60K MRR. — [Skool Founders Guild post](https://www.skool.com/founders-guild/chatting-with-the-skool-games-winner-60k-mrr)
- **Popularity only, not revenue:** AI Automation (A-Z) had 164,744 members at $7/month as of 14 Jul 2026. — [RevenueGeeks](https://revenuegeeks.com/software/skool/best-communities)
- Skool's own leaderboard ranks MRR *growth* during the Games, excludes one-time sales, and reflects paid headcount only. — [Skool Games FAQ](https://help.skool.com/article/182-skool-games-leaderboard-faq)
- **Brazil check:** not performed.

#### Model 14 — Niche job board (T1) — weak evidence
- **Businesses:** RemoteOK — $35K/month as of 2026 (E — secondary blog; general remote board, solo founder); one niche board reported passing $5,000 MRR after three years (S); Old Geek Jobs $1K MRR and EDM Hunters $1.5K MRR (S; page ~3 years old). — [stealwhatworks](https://stealwhatworks.com/blogs/news/indie-hacker-projects-making-money); [Dirstarter blog](https://dirstarter.com/blog/how-much-do-directory-websites-make); [Indie Hackers stories](https://www.indiehackers.com/stories)
- **Pricing claim (E — vendor marketing):** niche boards charge $300–$600 per listing. — [Cavuno](https://cavuno.com/blog/job-board-monetization)
- No platform-verified job-board revenue was found.
- **Brazil check:** not performed.

#### Other verified data points seen but not developed (product details not retrieved)
- 1Lookup (phone/email/IP validation API) — $253K MRR. — [TrustMRR security category](https://trustmrr.com/category/security)
- DataExpert.io (data-engineering education) — $50K MRR, $4.9M total. — [TrustMRR SaaS category](https://trustmrr.com/category/saas)
- Indexsy (Canada) — ~$44K MRR, $2.5M all-time; Advise.so (Canada) — ~$24K MRR. — [TrustMRR Canada](https://trustmrr.com/country/ca)
- Anonymous UK hormone-prescribing service — $169K MRR, $6.6M total. — [TrustMRR health & fitness](https://trustmrr.com/category/health-fitness)
- Vectosolve (AI-assisted productized service) — $2,874/month, $1,620 MRR, 257 active subscriptions. — [TrustMRR Vectosolve](https://trustmrr.com/startup/vectosolve)
- Reel On Demand (white-label design subscription for agencies) — from $249/month; MRR unclear. — [TrustMRR design tools](https://trustmrr.com/category/design-tools)
- Econic (AI trading analysis) — $6.8K MRR. — [TrustMRR fintech category](https://trustmrr.com/category/fintech)
- MkSaaS (Next.js boilerplate) — ~$723 last 30 days, ~$109K total; Promethee/Eclipse (gamified Notion templates) — ~$153K all-time, $643 last 30 days; Sentele (Notion business templates, India) — $215 last 30 days, ~$31K total. — [TrustMRR US directory](https://trustmrr.com/country/us); [TrustMRR Eclipse](https://trustmrr.com/startup/eclipse); [TrustMRR India](https://trustmrr.com/country/IN)

### Inferences
- White Glove Content: if the ~611-subscription figure and ~$52–63K/30-day figures are both right, average revenue is roughly $85–105 per subscription per month. This is arithmetic on two figures of different reliability, not a published price.
- CheatMate's asking price is about 2.6x its annualised MRR ($200,000 ÷ ($6,383 × 12)); the anonymous education extension asks about 4.7x ($800,000 ÷ ($14,122 × 12)). Both are asking prices, not sales.
- Refined Listings shows that a one-off-order productized service can out-earn its own SaaS version by two orders of magnitude ($35.9K in 30 days vs $433 MRR).
- Template/boilerplate listings show large all-time totals with very low current 30-day revenue (Promethee $153K total vs $643; MkSaaS $109K vs $723), which is consistent with launch-spike revenue that decays.
- The Dotmarket figures on TrustMRR may include transaction pass-through rather than commission income; this would explain the gap versus Starter Story and GetLatka, but it is unconfirmed.

### Gaps
- For 13 of 14 models: no founder-published profit or margin, no initial-investment figure, no documented acquisition channel.
- Launch dates beyond the founding year were not found.
- Stencil AI, Indexsy, Advise.so, 1Lookup, GojiberryAI: product descriptions and pricing not retrieved (search budget exhausted).
- AI receptionist: the MRR figures could not be tied to the right listing with certainty.
- No evidence gathered on: paid newsletters, Etsy/Gumroad digital products, Shopify apps, rank-and-rent, white-label resale, WordPress/Figma/Canva templates.

---

## Key question 3 — Asking multiples and TTM profit on current listings; over-represented categories among profitable sub-$1M listings

### Takeaway
Small online businesses are listed at roughly 2–4x annual profit (medians) across Acquire.com, Flippa and Empire Flippers, with averages for SaaS pulled far higher by outliers. Data was obtained only for Acquire.com (via third-party scrapes), Flippa, Empire Flippers and TrustMRR; the other five marketplaces were not reached.

### Cited Findings
- Acquire.com listings (third-party analysis, 615 live listings): median asking price about $190,000; overall median about 2.0x TTM revenue and 3.4x TTM profit. — [BigIdeasDB State of SaaS Acquisitions 2026](https://bigideasdb.com/state-of-saas-acquisitions-2026)
- Acquire.com listings (third-party analysis, 651 live listings): median asking $195,800, middle 50% $75,000–$512,550; typical listing $121,500 trailing revenue and $55,500 profit. — [BigIdeasDB State of Small SaaS Valuations 2026](https://bigideasdb.com/state-of-saas-valuations-2026)
- "SaaS startup" segment averages (not medians): $484K asking, $203K TTM revenue, $106K TTM profit, 2.6x revenue, 10.7x profit. Other snapshots from the same publisher: average ask $434K and 7.8x profit across 522 listings; median $249,000 at 4.0x profit (407 listings with profit) and 2.4x revenue (418 with revenue). — [BigIdeasDB multiples](https://bigideasdb.com/saas-valuation-multiples-2026); [BigIdeasDB valuation guide](https://bigideasdb.com/saas-valuation-guide-2026)
- Acquire.com's own 2025 annual report: SaaS changing hands at higher earnings multiples; holdbacks in 14% of analysed deals. (Older — 2025.) — [Paddle summary](https://paddle.com/news/industry/acquire-market-report-2025-saas-m-and-a)
- Flippa H1 2026 sold-deal profit multiples (annual): SaaS 2.47x average, 4.06x top quartile; content sites 2.32x average, 4.68x top quartile; e-commerce 1.55x average, 2.75x top quartile. — [Flippa H1 2026 insights](https://flippa.com/blog/digital-ma-insights-h1-2026/); [Flippa e-commerce multiples](https://flippa.com/blog/ecommerce-valuation-multiples-h1-2026-data/)
- Empire Flippers 2026 State of the Industry Report (covers 2025 deals): 161 deals (141 in 2024), $45.6M transacted ($38.3M in 2024); average multiple 23.93x monthly net profit (~2.0x annual); multiples down 0.5% year on year. — [Empire Flippers 2026 report PDF](https://info.empireflippers.com/hubfs/2026%20Lead%20Magnets/2026%20State%20of%20the%20Industry%20Report.pdf)
- Empire Flippers by deal size (secondary summary): under $300K ≈ 22.42x monthly (77.7% of deals); $300K–$1M ≈ 26.69x; over $1M ≈ 35.09x; Amazon FBA was 36.1% of deals. — [buyouts.ai summary](https://buyouts.ai/alternatives/empire-flippers-valuation-multiple)
- Empire Flippers moved all site multiples to annual on 8 Sep 2026, so monthly and annual figures circulate side by side. — [Empire Flippers](https://empireflippers.com/switching-to-annual-multiples/)
- TrustMRR marketplace: 2,524 startups for sale; sellers set their own price with no minimum revenue; listing multiples seen range from about 0.4x to 50x (e.g., $20 of 30-day revenue with a $20K ask); 175 acquisitions in 365 days. — [TrustMRR acquire](https://trustmrr.com/acquire); [TrustMRR about](https://trustmrr.com/about)
- Chrome-extension multiples are quoted at 3–5x annual revenue on Acquire.com. (E — affiliate-style source.) — [Moonlite](https://moonlitemoney.com/moonlite/micro-saas-chrome-extension-business)

### Inferences
- Empire Flippers' deal base is dominated by Amazon FBA and deals under $300K, so its ~2.0x multiple says little about micro-SaaS.
- A typical Acquire.com listing (≈$55K annual profit, ≈$190K ask) describes a business earning under $5K/month profit — the "median success" on these marketplaces is modest.
- Asking multiples (Acquire, TrustMRR) and sold multiples (Flippa, Empire Flippers) are different things and are not comparable.

### Gaps
- No category breakdown of profitable sub-$1M listings was retrieved for any marketplace, so the "over-represented categories" question is answered only indirectly (Flippa volume shifts; Empire Flippers FBA share; the TrustMRR top-200 analysis in Key question 1).
- Microns, Motion Invest, Tiny Acquisitions, Quiet Light, FE International: no data (fetch blocked or search budget exhausted).
- The Empire Flippers report's per-business-model multiples were not retrieved.

---

## Key question 4 — Platform-verified revenue versus self-reported claims

### Takeaway
Of the 14 models, seven rest on processor-verified figures (TrustMRR) and seven on self-reports or estimates. Verification covers gross receipts only; no source reached verifies profit.

### Cited Findings
- **Platform-verified (TrustMRR):** White Glove Content; Refined Listings; TrustMRR itself; ColdSire; CheatMate and the anonymous education extension; Superpower for AI; Post Bridge; PDFBolt; Liinks; Angel Match (total only). — URLs in Key question 2.
- **Self-reported:** OpenAlternative; SaaSHub; ScreenshotOne; Easy Folders; Outreach Today and LiteMail (GetLatka); Skool Games winner; niche job boards. — URLs in Key question 2.
- **Estimates / secondary:** RemoteOK $35K/month; Superpower ChatGPT $20–30K MRR; Skool top-1,000 report; ~611 subscriptions for White Glove Content; BizBuySell $8M ARR listing. — URLs in Key question 2.
- TrustMRR verification method: a Stripe (or other processor) API key; the API exposes "verified revenue in the last 30 days". — [TrustMRR API docs](https://trustmrr.com/docs/api/list-startups)
- Third-party summaries of TrustMRR data can conflict with TrustMRR's own pages (e.g., TrustMRR's own run-rate; Dotmarket). — [Starter Story](https://www.starterstory.com/businesses/trustmrrr/revenue); [TrustMRR](https://trustmrr.com/startup/trustmrr)

### Inferences
- Processor-verified revenue can include pass-through money (marketplace escrow, ad spend re-billed, service costs), so it is an upper bound on what the founder keeps.
- Anonymous TrustMRR listings ("Confidential Startup", "Anonymous Startup") are verified in amount but cannot be checked for what is actually sold.

### Gaps
- Indie Hackers Stripe-verified pages, Baremetrics/ProfitWell open dashboards, Open Startups, Gumroad and Whop leaderboards were not reached.

---

## Key question 5 — Counter-evidence: failures, shrinking listings, dependence on audience, timing, ad spend or US-specific conditions

### Takeaway
Every model has visible failures at the low end of the same verified database, and several of the strongest examples carry a specific fragility: platform dependence, launch-spike decay, a declining trend, or reliance on a founder's existing audience.

### Cited Findings
- White Glove Content's 30-day revenue fell across four successive snapshots (~$62.8K → ~$52.2K) and a tracker labels it "Rev −18%". — [neewp tracker](https://neewp.com/en/product/trustmrr-white-glove-content); [neewp growth tracker](https://neewp.com/en/product/growth-tm-white-glove-content)
- Content-site sales on Flippa fell 39% in H1 2026; app sales fell 15%. — [Flippa H1 2026 insights](https://flippa.com/blog/digital-ma-insights-h1-2026/)
- Chrome extensions: one comparison of 200+ bootstrapped products says standalone SaaS reaches 2–4x the MRR of a comparable extension by month 18–24 (E — vague methodology); several verified extension listings earn under $150/month. — [micronichebrowser](https://www.micronichebrowser.com/blog/chrome-extension-vs-standalone-saas-comparison); [TrustMRR Amazon extension](https://trustmrr.com/startup/amazon-reviews-extractor-ai-summary-chrome-extension)
- Rendering APIs: ScreenshotDEV has no active subscriptions and is for sale; RenderPix has one paying customer. — [TrustMRR ScreenshotDEV](https://trustmrr.com/startup/screenshotdev-for-sale); [Indie Hackers RenderPix](https://www.indiehackers.com/product/renderpix)
- AI receptionists: verified listings at $49 and $302 MRR sit beside the ~$3.5–4.3K ones. — [TrustMRR OpenAI tech page](https://trustmrr.com/tech/openai); [TrustMRR health & fitness](https://trustmrr.com/category/health-fitness)
- Templates/boilerplates: several listings show $0 verified revenue (Startplate, ShipSprint) or ~$160 all-time (Notionist). — [TrustMRR Startplate](https://trustmrr.com/startup/startplate); [TrustMRR ShipSprint](https://trustmrr.com/startup/shipsprint); [TrustMRR Notionist](https://trustmrr.com/startup/notionist)
- Local newsletters: Patch laid off contract curators and launched AI-generated newsletters in more than 30,000 US communities; 6AM City bought Good Daily, a network of AI-generated local newsletters; the only solo exit found (Madison Minutes, six figures, acqui-hire) dates from July 2023. — [Nieman Lab AI newsletters](https://www.niemanlab.org/tag/ai-newsletters/); [They Got Acquired](https://theygotacquired.com/content/madison-minutes-acquired-by-city-cast/)
- Skool: the most common plateau is $5K MRR (E); 2026-founded communities average far less than the overall mean. — [Communipass](https://communipass.com/?p=20194); [Skool paid report](https://skool-paid-report.pages.dev/data/executive_synthesis.md)
- The 2026 HN "$500/month" thread drew little participation and scepticism. — [zeli.app mirror](https://zeli.app/story/49417766)

### Inferences
- **Platform dependence:** AI-chat extensions depend on the host apps' interfaces and on the Chrome Web Store; exam-answer extensions additionally face store-policy and academic-integrity risk.
- **US-specific conditions:** cold-email infrastructure depends on a cold-email outbound culture and on Google/Microsoft tenant policies; AI receptionists as found are tied to phone-first US/UK service businesses and Google Local Services Ads; virtual staging depends on listing-photo norms in the local property market.
- **Audience dependence:** TrustMRR, DataFast and DataExpert.io are run by founders with large existing followings (background knowledge, not verified in this research); their revenue should not be read as a cold-start benchmark.
- **Two-sided liquidity:** a local marketplace for digital businesses needs both sellers and buyers before it earns commissions; Dotmarket took years (founded 2020) to reach its current deal flow.

### Gaps
- Failory post-mortems and Reddit failure threads were not searched.
- No churn, refund or CAC data found for any model.
- No evidence on heavy ad-spend dependence was retrieved (the TrustMRR top-200 analysis notes TikTok-pixel use among consumer startups, without spend figures). — [webscraperapi.ai blog](https://www.webscraperapi.ai/blog/i-used-openclaw-to-analyze-trustmrrs-top-200-startups)

---

## Key question 6 — Preliminary Brazil check for each model

### Takeaway
No Brazil check was carried out: the search budget ran out before any Portuguese-language query. Nothing in this file is evidence for or against the existence of Brazilian equivalents.

### Cited Findings
- None. No Portuguese-language searches were run for any of the 14 models.

### Inferences
- The grades below are **priors from general background knowledge only — unverified, no searches run**. They exist so the next researcher knows where to look first, not as findings.
  - Faceless-video done-for-you subscription — prior B/C (unknown).
  - Virtual staging for real-estate agents — prior B/C (unknown).
  - Local-language marketplace for digital businesses with verified revenue — prior B/C (unknown).
  - Cold-email infrastructure reselling — prior A/B (unknown; Brazilian B2B outreach may lean on WhatsApp rather than cold email, which could mean low demand rather than an open gap).
  - Exam/homework AI extension — prior unknown.
  - AI-chat add-on extensions — not country-specific.
  - Social-media scheduling — prior D (established Brazilian tools are believed to exist).
  - Niche paid directories — prior C (depends entirely on the niche).
  - Rendering APIs — not country-specific.
  - AI voice receptionist — prior C (Brazilian businesses commonly use WhatsApp rather than phone; equivalent would likely be a WhatsApp agent, a crowded space).
  - Investor database — prior B/C (small addressable market).
  - Link-in-bio — prior D.
  - Paid communities — prior D (the Brazilian "infoproduto" market is large; Skool itself is English-first).
  - Niche job boards — prior C.

### Gaps
- Suggested Portuguese queries for the follow-up (none executed): "vídeos dark pronto assinatura mensal", "canal dark terceirizado"; "home staging virtual corretor", "decoração virtual imóvel IA"; "comprar vender site SaaS negócio digital marketplace", "vender micro-SaaS Brasil"; "aquecimento de domínio caixas de e-mail prospecção", "infraestrutura cold mail"; "diretório pago de ferramentas", "banco de dados de investidores anjo"; "recepcionista IA telefone clínica", "atendente virtual WhatsApp clínica odontológica"; "vagas nicho site de empregos".
- Payment-rail and regulatory differences (Pix, LGPD, CRECI rules for property marketing) were not examined.
