# SEO Ninja tools: project showcase

[SEO Ninja](https://www.seoninja.com/) is a full-service digital marketing and SEO agency based in Palm Harbor, Florida, that grew out of [Plaxonic Technologies](https://www.plaxonic.com/). Alongside client work, the team publishes **25 free web tools** at [seoninja.com/tools](https://www.seoninja.com/tools/) for SEO, AI search, content, paid search and e-commerce.

**How to read this page**

- **Key features** are summarised from each tool's own page on seoninja.com.
- **Platform:** all tools run as web apps on seoninja.com, which is a WordPress site. Each tool page identifies itself as a WordPress page with `SoftwareApplication`/`WebApplication` structured data. Nothing beyond that is claimed about their internal stack.
- **Source code:** all tools are proprietary web applications. The Website SEO Analysis Tool has a GitHub repository, which is currently private.
- **Repository?** gives a recommendation on whether the tool would benefit from its own repository.

Last reviewed: December 2026.

---

## 1. Audit and analysis

### Website SEO Analysis Tool
- **Live:** https://www.seoninja.com/tools/free-seo-analysis/
- **What it does:** Audits a single URL and returns a score out of 100, an A–F grade and a Priority Fix Guide.
- **Key features:** 43 checks across On-Page, Technical, Content, Performance, Security and AI Search & AEO; weighted scoring; shareable reports; PDF export.
- **Audience:** site owners, marketers and agencies needing a fast technical and on-page check.
- **Technology (verified from source):** WordPress plugin in PHP 8.1+; vanilla JavaScript front end; dompdf; optional Google PageSpeed Insights API.
- **Source:** Private repository (`website-seo-analysis-tool`, GPL-2.0-or-later); not publicly available at the moment.

### AI Search Readiness Checker
- **Live:** https://www.seoninja.com/tools/ai-search-readiness-checker/
- **What it does:** Audits how ready a site is to be surfaced and cited by AI search engines.
- **Key features:** visibility score across major AI engines; structured content and citation audit; prioritised fixes covering SEO, AEO, GEO, schema and E-E-A-T.
- **Audience:** brands optimising for AI Overviews, ChatGPT, Perplexity and similar.
- **Source:** Proprietary web app. **Repository?** Strong candidate if the team decides to open-source it.

### Local SEO Audit Tool
- **Live:** https://www.seoninja.com/tools/local-seo-analysis/
- **What it does:** Finds local ranking issues for location-based businesses.
- **Key features:** NAP consistency and citation audit; Google Business Profile scoring; map pack visibility analysis.
- **Audience:** local businesses and multi-location brands.
- **Source:** Proprietary. **Repository?** Showcase only.

### Google Business Profile Audit
- **Live:** https://www.seoninja.com/tools/google-business-profile-audit/
- **What it does:** Grades a Google Business Profile against local ranking factors.
- **Key features:** graded score; prioritised, plain-English action plan; Local Pack and Google Maps focus.
- **Audience:** local businesses and local SEO consultants.
- **Source:** Proprietary. **Repository?** Showcase only.

### Keyword Cannibalization Checker
- **Live:** https://www.seoninja.com/tools/keyword-cannibalization-checker/
- **What it does:** Scores pages on a site that may compete for the same queries.
- **Key features:** 7-signal scoring with evidence per result; intent detection that separates real conflicts from topical clusters; CSV export; up to 100 pages.
- **Audience:** content and SEO teams managing large blogs.
- **Source:** Proprietary. **Repository?** Good candidate (self-contained crawler and scoring logic).

### Orphan Page Checker
- **Live:** https://www.seoninja.com/tools/orphan-page-checker/
- **What it does:** Finds pages with no internal links pointing to them.
- **Key features:** combines sitemap and crawl data; flags redirect chains and 404s; CSV and PDF export; up to 500 pages.
- **Audience:** technical SEOs and site maintainers.
- **Source:** Proprietary. **Repository?** Good candidate.

## 2. Strategy and AI assistants

### SEO Strategy Generator
- **Live:** https://www.seoninja.com/tools/seo-strategy-generator/
- **What it does:** Generates an AI-powered SEO plan for a business.
- **Key features:** keyword cluster mapping; content and link-building priorities; niche-tailored recommendations; 3-month roadmap.
- **Audience:** small businesses and marketers starting an SEO programme.
- **Source:** Proprietary. **Repository?** Showcase only (depends on hosted AI services).

### AI Marketing Strategy Generator
- **Live:** https://www.seoninja.com/tools/ai-marketing-strategy-generator/
- **What it does:** Builds a budget-matched marketing plan.
- **Key features:** channel plan across 5 channels; 90-day roadmap with a weekly checklist; KPIs and quick wins; PDF report.
- **Audience:** founders and marketing leads.
- **Source:** Proprietary. **Repository?** Showcase only.

### SEO Ninja AI Assistant
- **Live:** https://www.seoninja.com/tools/ai-seo-assistant/
- **What it does:** A chat assistant for SEO and digital marketing questions.
- **Key features:** covers SEO, PPC, content and local SEO; generates strategies, content and images.
- **Audience:** anyone with a marketing question.
- **Source:** Proprietary. **Repository?** Showcase only.

### AI Content Detector
- **Live:** https://www.seoninja.com/tools/ai-content-detector/
- **What it does:** Estimates the probability that text was AI-generated.
- **Key features:** AI vs human probability score; flags thin, unedited AI output; paste-and-analyse workflow.
- **Audience:** editors and content managers.
- **Source:** Proprietary. **Repository?** Showcase only.

### AI Content Humanizer
- **Live:** https://www.seoninja.com/tools/ai-content-humanizer/
- **What it does:** Rewrites AI-generated drafts to read more naturally.
- **Key features:** 11 modes, from light edit to full rebuild; preserves facts, keywords and links; up to 25,000 words per run.
- **Audience:** content writers and marketers.
- **Source:** Proprietary. **Repository?** Showcase only.

## 3. Technical SEO, content and SERP

### Schema Markup Generator
- **Live:** https://www.seoninja.com/tools/schema-markup-generator/
- **What it does:** Generates JSON-LD structured data.
- **Key features:** copy-ready JSON-LD; 25+ schema types; aims for Google Rich Results compatibility.
- **Audience:** site owners and developers adding structured data.
- **Source:** Proprietary. **Repository?** Good candidate (client-side, self-contained).

### XML Sitemap Generator
- **Live:** https://www.seoninja.com/tools/sitemap-generator/
- **What it does:** Crawls a site and produces an XML sitemap.
- **Key features:** auto-discovers indexable URLs; output compatible with Google and Bing.
- **Audience:** owners of sites without CMS-generated sitemaps.
- **Source:** Proprietary. **Repository?** Good candidate.

### Internal Linking Suggestions
- **Live:** https://www.seoninja.com/tools/internal-linking/
- **What it does:** Recommends internal links and anchor text.
- **Key features:** context-aware link suggestions; directs link equity to priority pages; supports topical authority.
- **Audience:** content and SEO teams.
- **Source:** Proprietary. **Repository?** Showcase only.

### SERP Simulator
- **Live:** https://www.seoninja.com/tools/serp-simulator/
- **What it does:** Previews how a title, URL and description appear in Google results.
- **Key features:** pixel-based desktop and mobile preview; title and meta truncation testing.
- **Audience:** copywriters and SEOs writing snippets.
- **Source:** Proprietary. **Repository?** Good candidate (small client-side tool).

### YouTube Video Rank Checker
- **Live:** https://www.seoninja.com/tools/youtube-rank-checker/
- **What it does:** Finds where a video ranks on YouTube for a keyword.
- **Key features:** top-50 depth; 30 countries; standard, short and Shorts URLs; competitor tracking.
- **Audience:** YouTube creators and video marketers.
- **Source:** Proprietary. **Repository?** Showcase only.

### Link Building Opportunity Finder
- **Live:** https://www.seoninja.com/tools/link-building/
- **What it does:** Surfaces backlink prospects for a topic.
- **Key features:** 60+ queries across 8 link strategies; 10 country-specific Google domains; CSV export.
- **Audience:** link builders and outreach teams.
- **Source:** Proprietary. **Repository?** Showcase only.

### Social Search
- **Live:** https://www.seoninja.com/tools/social-search/
- **What it does:** Searches public content across 9 social platforms in one query.
- **Key features:** 7 search modes (profiles, hashtags, posts, videos, images, brands, competitors); location, niche and language filters; date and phrase filters.
- **Audience:** social media managers and researchers.
- **Source:** Proprietary. **Repository?** Showcase only.

## 4. Forecasting and calculators

### SEO Forecasting Tool
- **Live:** https://www.seoninja.com/tools/seo-forecasting-tool/
- **What it does:** Projects organic traffic, revenue and ROI from ranking improvements.
- **Key features:** traffic and revenue projections based on a CTR-curve methodology; no data upload needed.
- **Audience:** SEOs building business cases.
- **Source:** Proprietary. **Repository?** Good candidate (calculation model).

### Google Ads Forecasting Planner
- **Live:** https://www.seoninja.com/tools/google-ads-forecasting/
- **What it does:** Estimates spend, clicks, conversions and ROAS before launch.
- **Key features:** CPC and CTR benchmarks; campaign planning.
- **Audience:** PPC managers and advertisers.
- **Source:** Proprietary. **Repository?** Showcase only.

### Conversion Rate Calculator
- **Live:** https://www.seoninja.com/tools/conversion-rate-calculator/
- **What it does:** Calculates website, e-commerce, PPC and lead conversion rates.
- **Key features:** instant calculation; revenue impact projections; A/B variation comparison.
- **Source:** Proprietary. **Repository?** Showcase only.

### App Development Cost Calculator
- **Live:** https://www.seoninja.com/tools/app-cost-calculator/
- **What it does:** Estimates a mobile app's budget, timeline and team.
- **Key features:** 8-step flow; 60+ features; native and cross-platform; hour-based cost model.
- **Source:** Proprietary. **Repository?** Showcase only.

### Amazon FBA Calculator
- **Live:** https://www.seoninja.com/tools/amazon-fba-calculator/
- **What it does:** Calculates FBA fees, profit, margin and ROI.
- **Key features:** editable fees; 20+ marketplaces; line-by-line cost breakdown.
- **Source:** Proprietary. **Repository?** Showcase only.

### Etsy Fee Calculator
- **Live:** https://www.seoninja.com/tools/etsy-fee-calculator/
- **What it does:** Breaks down Etsy listing, transaction, payment processing and Offsite Ads fees.
- **Key features:** real-time net profit and margin per sale.
- **Source:** Proprietary. **Repository?** Showcase only.

### eBay Fee Calculator
- **Live:** https://www.seoninja.com/tools/ebay-fee-calculator/
- **What it does:** Calculates eBay final value, payment processing and promoted listing fees.
- **Key features:** US, UK, Canada and Australia; net payout and margin per sale.
- **Source:** Proprietary. **Repository?** Showcase only.

---

### Repository recommendations at a glance

| Status | Tools |
|---|---|
| Has a repository (private for now) | Website SEO Analysis Tool |
| Strong open-source candidates (self-contained logic, useful to developers) | AI Search Readiness Checker, Schema Markup Generator, SERP Simulator, Keyword Cannibalization Checker, Orphan Page Checker, XML Sitemap Generator, SEO Forecasting Tool |
| Better as showcase entries (depend on hosted AI or third-party data, or are simple calculators) | All others |

Publishing any further tool is a decision for SEO Ninja. None of the proprietary tools above should get an empty placeholder repository.
