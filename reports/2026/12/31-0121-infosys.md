# Infosys — 20261231-0121

- **Status:** dry_run
- **Mode:** dry_run
- **Time (UTC):** 2026-12-30T19:51:55.704215+00:00
- **Trend:** "Infosys new salary structure: How FY27 hikes, 50% basic pay rule may affect employees' salaries – what we know" via feed
- **Angle:** FY27 hikes and 50% basic rule

## Published facts (verbatim)
### 1. In July 2026, Infosys was fined €175,000 by DRIEETS Île-de-France for violating French labour regulations.
- Source: https://en.wikipedia.org/w/index.php?title=Infosys&oldid=1390401156
  > In July 2026, Infosys was  fined €175,000 by DRIEETS Île-de-France, the country's regional labour authority after its working-time recording system was found to be violating French labour regulations.
- Second source: https://www.deccanherald.com/business/companies/france-fines-infosys-rs-2-crore-over-time-tracking-of-employees-narayan-murthys-70-hour-work-week-row-resurfaces-4091465 (published 2026-07-29)
  > r Infosys founder N R Narayana Murthy sparked a nationwide debate by urging young Indians to work 70 hours a week, the Bengaluru-headquartered IT giant has run into trouble in France, not for making employees work long hours, but for allegedly failing to properly record them.
Infosys has been fined €175,000 (around Rs 2 crore) by France's regional labour authority, DRIEETS Île-de-France, after its employee working-time recording system was found to be non-compliant with the country's labour regulations, according to a regulatory filing by the company.
The French authority concluded that Infosy
- Verifier model: Both excerpts confirm July 2026, Infosys, €175,000 fine, DRIEETS Île-de-France, and French labour regulation violation.

## Image credit
Government of Toba Regency / Wikimedia Commons — Public domain — https://commons.wikimedia.org/wiki/File:Office_Toba_Regency.jpg

## Caption
```
Infosys is in the business news.

In July 2026, Infosys was fined €175,000 by DRIEETS Île-de-France for violating French labour regulations.
Sources: Wikipedia, Deccan Herald

Photo: Government of Toba Regency / Wikimedia Commons
#trendonomics #business #money #Infosys #salary
```

## Every candidate fact and its checks
- **The revised compensation structure took effect on October 1, 2026 for employees at personal levels 5 and below.**
  - source: https://www.livemint.com/companies/news/infosys-new-salary-structure-how-fy27-hikes-50-basic-pay-rule-may-affect-employees-salaries-what-we-know-11798650170989.html
  - FAIL `g_on_topic` — fact does not name the topic 'Infosys'
- **At the company's October 23 earnings press conference, Infosys said it is rolling out compensation hikes to most employees effective October '26.**
  - source: https://www.livemint.com/companies/news/infosys-new-salary-structure-how-fy27-hikes-50-basic-pay-rule-may-affect-employees-salaries-what-we-know-11798650170989.html
  - PASS `a_quote_verbatim` — https://www.livemint.com/companies/news/infosys-new-salary-structure-how-fy27-hikes-50-basic-pay-rule-may-affect-employees-salaries-what-we-know-11798650170989.html
  - FAIL `b_claim_in_quote` — names not in quote: ['infosys']
- **In September 2026, Nvidia announced an agreement to acquire the AI startup for approximately $12.93 billion, nearly three times its 2023 valuation.**
  - source: https://www.livemint.com/companies/people/from-infosys-intern-in-bengaluru-to-hugging-face-co-founder-now-his-ai-startup-clinched-12-9b-buyout-from-nvidia-11798650007328.html
  - FAIL `g_on_topic` — fact does not name the topic 'Infosys'
- **In October 2025, Infosys secured a 15-year contract worth £1.2 billion ($1.59 billion) from the NHS Business Services Authority.**
  - source: https://en.wikipedia.org/w/index.php?title=Infosys&oldid=1390401156
  - PASS `a_quote_verbatim` — https://en.wikipedia.org/w/index.php?title=Infosys&oldid=1390401156
  - PASS `b_claim_in_quote` — all numbers, names and superlatives found in quote
  - PASS `e_dated` — dated
  - PASS `f_fresh` — from 2025
  - PASS `style` — ok
  - FAIL `c_corroborated` — no second non-Wikipedia domain contains the same figures, names and year
- **In July 2026, Infosys was fined €175,000 by DRIEETS Île-de-France for violating French labour regulations.**
  - source: https://en.wikipedia.org/w/index.php?title=Infosys&oldid=1390401156
  - PASS `a_quote_verbatim` — https://en.wikipedia.org/w/index.php?title=Infosys&oldid=1390401156
  - PASS `b_claim_in_quote` — all numbers, names and superlatives found in quote
  - PASS `e_dated` — dated
  - PASS `f_fresh` — from 2026
  - PASS `style` — ok
  - PASS `c_corroborated` — https://www.deccanherald.com/business/companies/france-fines-infosys-rs-2-crore-over-time-tracking-of-employees-narayan-murthys-70-hour-work-week-row-resurfaces-4091465 (year 2026 confirmed by publication date 2026-07-29)
  - PASS `d_verifier` — Both excerpts confirm July 2026, Infosys, €175,000 fine, DRIEETS Île-de-France, and French labour regulation violation.

## Sources fetched
- Wikipedia (1801 words): https://en.wikipedia.org/w/index.php?title=Infosys&oldid=1390401156
- Mint (724 words): https://www.livemint.com/companies/news/infosys-new-salary-structure-how-fy27-hikes-50-basic-pay-rule-may-affect-employees-salaries-what-we-know-11798650170989.html
- Mint (706 words): https://www.livemint.com/companies/people/from-infosys-intern-in-bengaluru-to-hugging-face-co-founder-now-his-ai-startup-clinched-12-9b-buyout-from-nvidia-11798650007328.html
- BusinessLine (archived) (598 words): https://web.archive.org/web/20090921224359/http://www.thehindubusinessline.com/2003/12/19/stories/2003121902640100.htm
- The Hindu (archived) (485 words): https://web.archive.org/web/20130927134254/http://www.thehindu.com/business/infosys-acquires-swiss-firm-lodestone-for-rs1925-crore/article3880535.ece
- The Economic Times (archived) (784 words): https://web.archive.org/web/20171007122812/http://economictimes.indiatimes.com/tech/ites/infosys-buys-automation-technology-startup-panaya-deal-valued-at-rs-1200-crore/articleshow/46258808.cms
- The Economic Times (archived) (178 words): https://web.archive.org/web/20171007123357/http://economictimes.indiatimes.com/tech/ites/infosys-completes-skava-acquisition-for-120-million/articleshow/47539280.cms
- The Economic Times (archived) (179 words): https://web.archive.org/web/20170207075428/http://economictimes.indiatimes.com/tech/ites/infosys-completes-acquisition-of-noah-consulting/articleshow/49844733.cms
- Deccan Herald (293 words): https://www.deccanherald.com/business/companies/france-fines-infosys-rs-2-crore-over-time-tracking-of-employees-narayan-murthys-70-hour-work-week-row-resurfaces-4091465

## Topic decisions
- drop — King (2026 film) — angle score 5 < 6
- drop — Werwulf — safety: UNSURE (Ambiguous title, likely a person or obscure entity.)
- drop — Harry Potter (TV series) — angle score 5 < 6
- drop — Cuba — safety: UNSAFE (Country involves politics and government.)
- drop — Clint Eastwood — safety: UNSAFE (Individual person, not a company.)
- drop — Irandu Vaanam — safety: UNSURE (Ambiguous title, likely a film or person.)
- drop — Jarman Impey — safety: UNSAFE (Individual person, not a company.)
- drop — Fidel Castro — safety: UNSAFE (Politician and historical political figure.)
- drop — Deaths in 2026 — safety: UNSAFE (Topic involves deaths.)
- drop — 2027 PDC World Darts Championship — angle score 4 < 6
- drop — Aakasamlo Oka Tara — safety: UNSURE (Ambiguous title, likely a film or person.)
- drop — The Further Mis-Adventures of Cliff Booth — angle score 3 < 6
- drop — Raúl Castro — safety: UNSAFE (Politician and political figure.)
- drop — Eve Brenner — safety: UNSAFE (Individual person, not a company.)
- drop — Miguel Díaz-Canel — safety: UNSAFE (Politician and political figure.)
- drop — Ansel Adams — safety: UNSAFE (Individual person, not a company.)
- drop — Marco Rubio — safety: UNSAFE (Politician and political figure.)
- drop — Dominic McLaughlin — safety: UNSAFE (Individual person, not a company or product.)
- drop — Mazzy Star — safety: UNSAFE (Individual artist, not a company or product.)
- drop — Killing of JonBenét Ramsey — safety: UNSAFE (Involves death, crime, and a minor.)
- drop — ipswich town vs chelsea — angle score 2 < 6
- drop — fulham vs arsenal — angle score 2 < 6
- drop — epl — angle score 3 < 6
- drop — manchester united — angle score 4 < 6
- drop — aston villa vs liverpool — angle score 2 < 6
- drop — premier league schedule — angle score 2 < 6
- drop — 2028 honda crv — tried: only 0 usable news source(s)
- drop — newcastle vs nottm forest — angle score 2 < 6
- drop — palace vs bournemouth — angle score 2 < 6
- drop — coventry vs brentford — angle score 2 < 6
- drop — notre dame basketball — angle score 3 < 6
- drop — luca de meo — safety: UNSAFE (Individual person, not a company or product.)
- drop — fed minutes today — angle score 5 < 6
- drop — marcus rashford — safety: UNSAFE (Individual person, not a company or product.)
- drop — cody sigler — safety: UNSAFE (Individual person, not a company or product.)
- drop — fomc — angle score 5 < 6
- drop — new year eve — angle score 0 < 6
- drop — fahadh faasil — safety: UNSAFE (Topic is a person on their own.)
- drop — Boss of Gucci owner apologises after saying they 'milk' big spenders like cows — safety: UNSAFE (Topic is a person on their own.)
- drop — Meta AI boss apologises for using slur and calling humans 'stupid' in leaked audio — safety: UNSAFE (Topic is a person on their own.)
- drop — Google says cutting-edge AI code stolen in Christmas hack — safety: UNSAFE (Involves crime and hacking.)
- drop — The end of the world? Why some experts are worried - and others aren't — safety: UNSAFE (Involves disaster and apocalyptic fears.)
- drop — Discount retailer Poundstretcher on brink of administration — angle score 4 < 6
- drop — Japan’s SMBC to up stake in YES BANK from 24.90% to 62% — safety: UNSURE (classifier gave no answer)
- drop — Sensex falls 636 points, Nifty slips below 25,100 as late selling wipes out early gains — angle score 1 < 6
- drop — Centre takes lead in finding investor for cash-strapped SpiceJet — safety: UNSAFE (Involves government political entity.)
- drop — M&A deals hots up with top-10 deals adding up to ₹12.23 lakh crore — tried: only 0 usable news source(s)
- drop — A rough 2026 for investors as major asset classes deliver indifferent returns — angle score 5 < 6
- drop — Anglo American establishes $100 million fund for those directly affected by toxic spills in Chile — safety: UNSAFE (Involves disaster and toxic spills.)
- drop — Anthropic Pulls Hidden Tracking Code After User Backlash — angle score 0 < 6
- drop — Exclusive-Anthropic saw unsuccessful hacking attempts around same time as Google AI breach, source says — safety: UNSAFE (Involves crime and hacking attempts.)
- drop — From Infosys intern in Bengaluru to Hugging Face co-founder: Now his AI startup clinched $12.9B buyout from Nvidia — safety: UNSAFE (Topic is a person on their own.)
- drop — Gold faces two-way risk in 2027, could decline 15% or gain 20%: World Gold Council — angle score 5 < 6
- drop — Air Ayodhya eyes March 2027 launch, plans 50-aircraft fleet in 10 years; targets Ramayana, Buddhist circuits — safety: UNSAFE (Involves religious circuits and places.)
- drop — Insurance in 2026: Setting the foundations for India’s next phase of growth — angle score 4 < 6
- drop — RBI asks banks to simulate cyberattacks as AI-powered threats mount: Report — safety: UNSAFE (Involves government regulatory body.)
- KEEP — Infosys new salary structure: How FY27 hikes, 50% basic pay rule may affect employees' salaries – what we know — PICKED: score 6, FY27 hikes and 50% basic rule
- KEEP — Dune: Part Three — runner-up: score 8, budget, box office forecasts, merchandising
- KEEP — National Payments Corporation of India — runner-up: score 7, transaction volume and fee revenue
- KEEP — Avengers: Doomsday — runner-up: score 6, production budget vs box office potential
