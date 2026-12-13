# alcazmedia.ae — Core update loss audit (December 2026)

**Site:** https://www.alcazmedia.ae (Dubai digital marketing agency, English, about 65 pages, Webflow, UAE market)
**Problem reported:** The PPC, Google Ads, Facebook Ads and Social Media service pages fell from positions 19–31 to 32–58 after Google's November 2026 core update. Blog clicks are down about 76% over 3 months.
**Audit date:** 13 December 2026
**Evidence used:** DataforSEO Labs (ranked keywords for UAE and US, lost keywords, 12-month rank history, relevant pages, SERP competitors for 6 head terms) and DataforSEO backlink summary.
**Not inspected:** the pages themselves. Neither this environment nor a fetch agent could reach the site, and the on-page crawl request is waiting for approval. So every on-page E-E-A-T, content and page-experience check below is **Not assessed**, and each one is listed as an evidence task.

> This is an expert assessment of the evidence above. It is not Google's rating, not an E-E-A-T score, not a certification, and not a prediction of rankings or AI citations. DataforSEO positions and traffic (ETV) are modelled estimates, sampled on dates that do not line up with your Search Console data. For exact positions and clicks, Search Console is the authority.

---

## 1. Executive summary

1. **The November update made a long decline worse. It did not start it.** The site's ranking footprint in the UAE fell from **138 keywords (Feb 2026) to 49 (Nov 2026)**. Estimated monthly organic traffic fell from **~135 to ~11.5**. The largest single drop was **September → October** (ETV 51.6 → 12.3), before the November rollout. The site has had no top-3 ranking since September. This looks like a site-wide quality or relevance reassessment building over several months. A single technical fault would not produce this pattern. Confirm the timeline in Search Console (step 6.1).
2. **Visibility rests on two URLs.** `/services/social-media-agency-dubai` (23 keywords) and `/services/ppc-agency-dubai` (17) hold almost all of the site's rankings. `/services/google-ads-agency` ranks for **one** keyword (position 47). **No Facebook Ads URL appears in the ranking data at all**, in the UAE or the US. With four pages built around one paid-media intent, the likely cause is cannibalisation, not complementary coverage. This is a hypothesis to check on the pages.
3. **The service pages seem to target competitor brand names.** The Social Media page ranks for "socialeyez" (1.6k/mo) and "social camels". The homepage ranked for, and lost, "al katef it solutions", "altamyz advertising llc" and "volga tigris". A page that ranks for other agencies' names usually mentions them, for example in a "top agencies in Dubai" or comparison block. That mismatches what searchers want, and it is the kind of content core updates tend to demote. **This needs checking on the page before any conclusion.**
4. **The blog writes for the world, not for Dubai buyers.** In the UAE data, only one blog URL ranks: `/blog/real-estate-lead-generation-dubai`, at position 59. Blog visibility shows up mostly in the **US** data, on generic how-to topics: "how to run tiktok ads", "content that converts", "what is funnel optimization". On those topics the site competes with TikTok's own documentation and large global publishers, and it has no clear first-hand angle. Agency blogs with this profile are the typical losers of a helpfulness-focused core update. It is the most likely explanation for the 76% loss in clicks.
5. **The content that wins is proof content.** The highest-value URL on the site is a **case study**: `/case-studies/international-property-show-dubai`, at position 16 for "ips dubai" (720/mo). Industry pages (fintech, real estate) also rank. The recovery plan builds on this pattern.
6. **The authority gap is real but secondary.** The site has 103 referring domains, 39 of them nofollow. Its domain was first seen in December 2024. Its backlinks include an unusual share of `.xyz` (19) and Colombia-located (17) referring links, with a spam score of 11. The domains outranking it include directories and aggregators (agencies.semrush.com, sortlist.com) and established agencies. Disavowing links is not the fix. Being listed and reviewed where buyers compare agencies is.

---

## 2. Evidence

### 2.1 12-month UAE organic trend (DataforSEO Labs, google.ae, English)

| Month | Keywords ranked | Top 3 | Pos 4–10 | Pos 11–20 | Est. traffic (ETV) | Lost that month |
|---|---|---|---|---|---|---|
| Dec 2025 | 89 | 5 | 4 | 5 | 131.7 | 4 |
| Jan 2026 | 118 | 4 | 6 | 6 | 134.9 | 6 |
| Feb 2026 | 138 | 3 | 5 | 10 | 128.6 | 9 |
| Mar 2026 | 117 | 2 | 2 | 12 | 121.6 | 21 |
| Apr 2026 | 111 | 2 | 0 | 19 | 103.9 | 41 |
| May 2026 | 84 | 1 | 0 | 21 | 43.7 | 52 |
| Jun 2026 | 86 | 1 | 1 | 15 | 41.1 | 50 |
| Jul 2026 | 71 | 0 | 1 | 9 | 31.9 | 39 |
| Aug 2026 | 75 | 2 | 1 | 5 | 63.6 | 30 |
| Sep 2026 | 70 | 2 | 0 | 5 | 51.6 | 20 |
| Oct 2026 | 54 | 0 | 1 | 7 | 12.3 | 28 |
| Nov 2026 | 49 | 0 | 1 | 7 | 11.5 | 28 |

How to read it: the site lost keywords and rankings step by step from March onwards, with sharp drops in **May** and **October**. Match these months against your Search Console history and against Google's Search Status Dashboard incident list for 2026. If the falls line up with earlier core or spam updates, the same causes are at work and the fixes are the same.

### 2.2 Which pages rank now (UAE)

| URL | Keywords | Best positions | Notes |
|---|---|---|---|
| /services/social-media-agency-dubai | 23 | 15–60 | Also ranks for "social media advertising in dubai" (49), the Facebook Ads page's intent. Ranks for competitor brands. |
| /services/ppc-agency-dubai | 17 | 9–56 | "ppc service in dubai" fell 5 → 9. "pay per click advertising dubai" fell 21 → 40. |
| /services/branding-agency-dubai | 3 | 47–53 | |
| /case-studies/international-property-show-dubai | 1 | 16 | Highest ETV on the site. |
| /industries/real-estate-digital-marketing-agency | 1 | 28 | |
| /services/google-ads-agency | 1 | 47 | Only "google ads agency dubai". Slug has no "dubai", unlike the others. |
| /blog/real-estate-lead-generation-dubai | 1 | 59 | The only blog URL in the UAE data. |
| **Facebook Ads page** | **0** | — | **No URL found. Check that it exists, is indexed and is not canonicalised elsewhere.** |

Your Search Console shows the four pages at 32–58, worse than the DataforSEO sample. That fits a sample taken partly before the update finished rolling out.

### 2.3 Head-term SERPs: who outranks the site (UAE)

Terms: ppc agency dubai · google ads agency dubai · facebook ads agency dubai · social media agency dubai · social media marketing agency dubai · ppc company dubai.

| Domain | Positions | Type |
|---|---|---|
| legend1st.com | SMM agency dubai #1 | Agency |
| redberries.ae | Google Ads agency dubai #1, PPC #13 | Agency |
| googleadsagencydubai.agency | Google Ads agency dubai #1 | Exact-match domain |
| pushgroup.ae | PPC agency dubai #2 | Agency |
| prism-me.com | SMM #2, PPC #17 | Agency |
| digitalgravity.ae | PPC #3 | Agency |
| creativemediahouse.ae | SMM #3 | Agency |
| admoon.agency | Google Ads #3 | Agency |
| agencies.semrush.com | SMM #5, PPC #8 | **Agency directory** |
| sortlist.com | Google Ads #5, SMM #24 | **Agency directory** |
| digitalnexa.com, brandstory.ae, bicommunications.ae, volgatigris.com | 4–15 | Agencies |
| **alcazmedia.ae** | SMM 28, PPC 43, Google Ads 47 | — |

What to take from it: Google mixes **comparison and directory results** into these queries. For an agency, being *listed and reviewed on* Semrush Agencies, Sortlist, Clutch and Google Business Profile is part of ranking. An agency page that only claims to be "the best" competes poorly against pages that show proof.

"facebook ads agency dubai" returned no ranking data for any domain in the sample. Check its real demand in Keyword Planner before rebuilding a standalone page.

### 2.4 Blog visibility (US data, which is where it shows up)

| Keyword | Volume | Position | URL |
|---|---|---|---|
| how to run tiktok ads | 170 | 36 | /blog/step-by-step-guide-to-setting-up-tiktok-ad-campaign |
| tiktok ads guide | 50 | 44 | same |
| content that converts | 50 | 29 | /blog/how-to-write-content-that-converts |
| how to create content that converts | 40 | 20 | same |
| what is funnel optimization | 30 | 29 | /blog/effective-funnel-optimization-techniques |

None of these posts targets a UAE buyer, and none ranks in the UAE. Generic "how to" marketing posts have limited room for agency-specific experience, and Google has many better-qualified sources for them.

### 2.5 Backlinks

| Metric | Value |
|---|---|
| First seen | 7 Dec 2024 |
| Referring domains | 103 (39 nofollow) |
| Backlinks | 230 |
| Domain rank (DataforSEO) | 180 |
| Spam score | 11 |
| Referring TLDs | .com 114, **.xyz 19**, .co 17, .ae 11 |
| Referring countries | unknown 73, US 39, **CO 17**, AE 12 |

The site has few UAE links, and some of its links look low-value or bought. Google mostly ignores spammy links, so treat this as a weakness, not a penalty, unless Search Console shows a manual action.

---

## 3. Likely causes, ranked

These are hypotheses from the off-page evidence. Each comes with the on-page check that would confirm it.

| # | Hypothesis | Evidence so far | Confirm by |
|---|---|---|---|
| 1 | **Generic, off-market blog content** is reassessed as unhelpful and pulls down the whole site. | Blog ranks only for global how-tos, almost nothing in the UAE. 76% click loss. | GSC: blog clicks by country and by page, before and after. Read 5 posts for first-hand detail, author, date and Dubai relevance. |
| 2 | **Service pages lack proof.** Claims outweigh evidence (results, clients, process, pricing, team). | Directories and agencies with reviews outrank the site. The one case study outranks every service page. | Inspect the 4 pages for case-study links, figures, named clients, Google Partner / Meta Business Partner badges, team members, pricing. |
| 3 | **Cannibalisation and overlap** across PPC / Google Ads / Facebook Ads / Social Media. | Google Ads page: 1 keyword. Facebook Ads page: 0. Social Media page ranks for social advertising queries. | Compare titles, H1s, H2s and body text across the 4 pages. GSC Performance → Pages for each query. |
| 4 | **Competitor-name content** on service pages or the homepage, such as listicles of rival agencies. | Rankings for Socialeyez, Social Camels, Al Katef, Altamyz, Volga Tigris. | Search each page for these names. |
| 5 | **Weak authority and reputation** compared with established Dubai agencies. | Young domain. 103 RDs. Few .ae links. Not visible on directories. | Check reviews on GBP, Clutch, Sortlist, Semrush Agencies. Check mentions in UAE press. |
| 6 | Technical or indexing problems: Facebook Ads page missing, Webflow duplicates (staging `.webflow.io` indexed, CMS collection pages, `/category/` and `/tag/` pages). | No Facebook Ads URL in any dataset. | GSC → Pages report and URL Inspection on all four URLs. Search `site:*.webflow.io alcaz`. Check the Webflow "Disable indexing of webflow.io subdomain" setting. |

---

## 4. Checklist status (based on Aleyda Solis's Content Quality, E-E-A-T, Helpfulness & Page Experience Checklist)

The checklist's reference files did not load in this environment, so this section groups checks by theme and uses no checklist IDs. Statuses follow the checklist's rubric.

| Area | Status | Basis |
|---|---|---|
| People-first purpose and audience fit (blog) | **Partly meets** (provisional) | Blog visibility is mostly outside the target market, on generic topics. Confirm by reading the posts. |
| Original value vs. ranking alternatives (service pages) | Not assessed | Pages not inspected. SERP shows directories and proof-rich agencies winning. |
| First-hand experience shown (case studies, results) | **Partly meets** (provisional) | Case study pages exist and rank. Whether service pages use them is unknown. |
| Who created the content (bylines, author pages) | Not assessed | — |
| Trust: contact details, address, licence, reviews, policies | Not assessed | — |
| Reputation (third-party reviews, mentions) | Not assessed | Low link authority is not negative reputation. |
| Duplicate / overlapping pages | Not assessed (strong suspicion) | See hypothesis 3. |
| Search-first or competitor-name targeting | Not assessed (signal present) | See hypothesis 4. |
| Indexability (status, robots, canonical, noindex) | Not assessed | Site unreachable from this environment. |
| Core Web Vitals (field data) | Not assessed | No CrUX access in this session. |
| Spam policy concerns | Nothing found | No evidence of a policy violation. |

---

## 5. Recovery plan

Core update recoveries usually show up at the **next** core update, once Google has re-crawled and reassessed the site, often 3–6 months out. Fix the substance. Do not change dates or reword pages cosmetically.

### Priority 1 — High impact, start now

**A. Rebuild the paid-media service cluster around one clear intent per page.**
- Decide on the structure using GSC query data. Recommended:
  - `/services/ppc-agency-dubai`: the hub for all paid search and paid social, targeting "PPC agency Dubai".
  - `/services/google-ads-agency` → rename to `/services/google-ads-agency-dubai` with a 301 redirect, and focus it on Google Ads only: Search, Performance Max, YouTube and Shopping, with UAE CPC benchmarks.
  - Facebook Ads: if demand exists, a focused Meta Ads (Facebook + Instagram) page. If not, merge it into the Social Media page with a 301 redirect.
  - Social Media page: organic social management and content. Move the paid social copy to the Meta Ads page.
- Each page needs a different title, H1 and main angle, with no shared body blocks. Cross-link them from one "Paid media" section.
- *Completion test:* GSC shows one ranking URL per head query, with no URL swapping, for 4 weeks.

**B. Put proof on every service page.** This is the largest gap against the pages ranking 1–10.
- 2–3 short case-study panels per page, each with client (or sector, if under NDA), challenge, budget range, channels, and results with dates (CPL, ROAS, leads). Link to the full case study. The IPS Dubai case study already ranks, so reuse that format.
- Platform credentials: Google Partner and Meta Business Partner badges **only if the agency actually holds them**, linked to the verification page.
- Who does the work: named specialists with photos and certifications, linked to team pages.
- How it works: onboarding, audit, account structure, reporting cadence, contract terms, minimum budget, and an indicative fee model in AED. Buyers in Dubai compare on price, and few competitors publish one.
- UAE detail: Arabic and English campaigns, Ramadan and DSF seasonality, regulated sectors (real estate, RERA, healthcare ads approval), Dubai vs. Abu Dhabi targeting.
- *Completion test:* each page shows at least 2 verifiable results and a named team member, and none of its text appears on the other three pages.

**C. Remove competitor-name content.** If any page lists or compares rival agencies such as Socialeyez, Social Camels, Al Katef, Altamyz or Volga Tigris, remove it or rewrite it as a fair, transparent comparison on a dedicated page. Do not leave it on service pages.

**D. Triage the blog. Do not mass-delete.**
- Export blog pages from GSC (last 16 months: clicks, impressions, country).
- **Keep and upgrade** posts that are Dubai- or UAE-relevant or tied to a service (for example, real estate lead generation in Dubai). Add first-hand data, screenshots from real accounts (anonymised), a named author with a bio, and links to the relevant service page and case study.
- **Consolidate** overlapping posts into one stronger post with a 301 redirect.
- **Noindex or retire** generic global how-tos (TikTok ad setup, "content that converts", funnel optimisation) that bring no UAE leads and no unique angle, *unless* you can rewrite them around your own UAE campaign data. Removal is the last resort. Rewriting is better where it is realistic.
- Future topics: UAE-specific questions buyers ask before hiring, such as "Google Ads cost in Dubai 2027", "Meta ad approval rules for UAE real estate", "Ramadan campaign benchmarks", and case-study write-ups.
- *Completion test:* every indexed post has a named author, a UAE angle or first-party data, and an internal link to a service page.

### Priority 2 — Medium

**E. Reputation and directory presence.** Claim and complete profiles on Semrush Agencies, Sortlist, Clutch, GoodFirms and DesignRush. Ask current clients for reviews there and on Google Business Profile. Get Dubai-specific mentions such as Gulf News or Khaleej Times contributor pieces, Dubai Chamber listings, and event partners (the IPS relationship is one). These are the sources Google and AI answers lean on for "best agency in Dubai" queries.

**F. Technical hygiene on Webflow.**
- URL Inspection for all four pages: indexed, Google-selected canonical equals the declared one.
- Confirm the `.webflow.io` staging subdomain is noindexed. Webflow: Site settings → SEO → Disable indexing.
- Check the Pages report for "Duplicate without user-selected canonical" and "Crawled – currently not indexed" on blog and CMS pages.
- Make sure category and tag collection pages are not indexed as thin pages.
- Pull CrUX field data (PageSpeed Insights or the CrUX API) for the origin and for the service-page template. Webflow sites with heavy Lottie or interaction animations often fail INP or LCP on mobile.

**G. Organization and Service structured data** that matches the visible content: Organization with address, legal name, trade licence number if shown, and `sameAs` links to the directories above. Do not add review markup for your own reviews on your own site; Google does not show it.

### Priority 3 — Low

**H. Link quality.** Do not run a disavow project unless Search Console shows a manual action. Put the effort into E instead.

---

## 6. Evidence tasks (needed to finish the assessment)

1. **Search Console** (last 16 months, daily): total clicks and impressions with update dates annotated. Blog vs. `/services/` split. Top 50 queries for the four service pages, with the URL that ranked for each. Clicks by country for `/blog/`.
2. **Page access:** allow the on-page crawl, or allow `www.alcazmedia.ae` in this environment's network settings, so I can inspect the four service pages, About, Contact, team pages, blog index and 5 posts against the checklist.
3. **URL Inspection** results for the four service pages, including the Facebook Ads page's exact URL.
4. **Business facts** for the trust section: registered entity, trade licence, years trading, Google and Meta partner status, headcount, named clients you are allowed to cite.
5. **Field Core Web Vitals:** CrUX or PageSpeed Insights field data for the origin and the service-page template.

---

> Assessment based on Google's Content Quality, E-E-A-T, Helpfulness & Page Experience Checklist by Aleyda Solis · Orainti & SEOFOMO (https://docs.google.com/spreadsheets/d/12-F9Z4NzDADOFRQtOiN-CtjY2aaqj-R5CcrJNCuTha4/). Stay up to date with SEO and AI search with SEOFOMO: https://seofomo.co/ · Skill source review: 29 October 2026 (scope in references/current-guidance.md). Checklist basis: bundled v1.1 workbook; the linked live sheet may change. Audit date and sources rechecked: 13 December 2026; ranking and backlink data from DataforSEO, retrieved 13 December 2026.
