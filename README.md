# Free SEO Tools

A curated list of SEO tools that are genuinely free or pay-as-you-go, organised by the job they do rather than by vendor.

Most "free SEO tools" lists are affiliate pages for paid products with a trial. This one isn't. Every entry below is free to use, free at a tier that does real work, or billed per API call with no monthly minimum. Where a tool has a meaningful limit, the limit is stated.

**Legend** — `free` no cost · `free tier` usable free tier, paid above it · `PAYG` pay per call, no subscription

## Contents

- [Keyword research](#keyword-research)
- [SERP data](#serp-data)
- [Backlinks](#backlinks)
- [Crawling and indexing](#crawling-and-indexing)
- [On-page and content](#on-page-and-content)
- [Schema and AI visibility](#schema-and-ai-visibility)
- [Images](#images)
- [Paid tools and what replaces them](#paid-tools-and-what-replaces-them)

## Keyword research

- [Google Keyword Planner](https://ads.google.com/home/tools/keyword-planner/) — `free` Google's own demand data. Without an active spending Ads account, volumes show as wide bands rather than exact numbers. Bands are enough for choosing between two terms.
- [Google Trends](https://trends.google.com/) — `free` Relative interest over time. Good for direction, useless for absolute volume.
- [Keyword Research](https://clicktoolsuite.com/keyword-research) — `free` Bing impression counts, broad and exact, over six months. Bing data, not Google — smaller numbers, but the ratio between two terms and the trend direction hold up.
- [Answer Socrates](https://answersocrates.com/) — `free` Question-shaped queries pulled from autocomplete.

## SERP data

- [Serpent API](https://apiserpent.com/) — `PAYG` SERP positions across engines, plus AI citation tracking.
- [DataForSEO SERP API](https://dataforseo.com/apis/serp-api) — `PAYG` Per-call SERP results, no seat fee.
- [Google Search Console](https://search.google.com/search-console) — `free` Your own positions, impressions and clicks, straight from the source. Nothing third-party beats it for your own site.

## Backlinks

- [DataForSEO Backlinks API](https://dataforseo.com/apis/backlinks-api) — `PAYG` Referring domains and per-page backlink data, billed per pull.
- [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools) — `free tier` Full backlink data, but only for sites you can verify ownership of.
- [Bing Webmaster Tools](https://www.bing.com/webmasters) — `free` Backlink data for your own site, and it does not require a paid plan.

## Crawling and indexing

- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) — `free tier` Crawls 500 URLs free. Covers most small and mid-size sites completely.
- [Google Index Checker](https://clicktoolsuite.com/index-checker) — `free` How many pages Google holds for a domain, with samples.
- [Sitemap and robots.txt Generator](https://clicktoolsuite.com/sitemap-robots-generator) — `free` Builds both files from a live site.
- [Broken Link Checker](https://clicktoolsuite.com/broken-link-checker) — `free` Finds dead internal and outbound links.
- [Redirect Checker](https://clicktoolsuite.com/redirect-checker) — `free` Traces and flags redirect chains.

## On-page and content

- [Website SEO Audit](https://clicktoolsuite.com/site-audit) — `free` Scores a page against a named competitor on on-page measures, rather than against a generic checklist.
- [SEO Meta Generator](https://clicktoolsuite.com/seo-meta-generator) — `free` Drafts titles and meta descriptions benchmarked against competing pages.
- [Keyword Density Checker](https://clicktoolsuite.com/keyword-density-checker) — `free` Flags repetition that reads as stuffing. Use it as a smoke alarm after drafting, not as a target.
- [OpenSEO](https://openseo.so/) — `free` On-page checks without a licence.
- [Hemingway Editor](https://hemingwayapp.com/) — `free` Readability, in the browser.

## Schema and AI visibility

- [Schema Markup Generator](https://clicktoolsuite.com/schema-generator) — `free` Writes FAQ and Article schema from any URL.
- [llms.txt Generator](https://clicktoolsuite.com/llms-txt-generator) — `free` Builds an llms.txt from your sitemap so AI crawlers can read the shape of your site without guessing.
- [Google Rich Results Test](https://search.google.com/test/rich-results) — `free` Validates structured data against what Google actually parses.
- [Schema.org Validator](https://validator.schema.org/) — `free` Spec-level validation.

## Images

- [Image SEO Checker](https://clicktoolsuite.com/image-seo-checker) — `free` Missing alt text and uncompressed images, per page.
- [Squoosh](https://squoosh.app/) — `free` Browser-side image compression. Files never leave your machine.
- [SVG Converter](https://clicktoolsuite.com/svg-converter) — `free` SVG to and from raster formats, client-side.

## Paid tools and what replaces them

| Paid tool | What people actually use it for | Free or PAYG replacement |
| --- | --- | --- |
| Semrush / Ahrefs | SERP positions | Serpent API, DataForSEO |
| Semrush / Ahrefs | Competitor backlinks | DataForSEO Backlinks API |
| Semrush / Ahrefs | Keyword volume | Google Keyword Planner |
| Semrush / Ahrefs | Site audit | Screaming Frog (500 URLs), OpenSEO |
| Moz Pro | Domain Authority | Nothing. It is a vendor metric Google has never used. |
| Surfer SEO | On-page scoring | Manual comparison against the page beating you |

There is one thing on this list nothing free replaces: historical backlink databases. Ahrefs has been crawling since 2010 and you cannot rebuild that from a fresh API call. Traffic estimates are the other — those come from paid clickstream panels, and any free tool showing you a traffic number is modelling it, not measuring it.

## Contributing

Pull requests welcome. One tool per PR, with the free tier or pricing model stated and verified. Tools with a time-limited trial and no usable free tier do not belong here.

## Disclosure

Several tools above link to clicktoolsuite.com and are maintained by the author of this list. They are included where they do the job the section describes; third-party and paid alternatives are listed alongside them so you can choose.

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/) — public domain.
