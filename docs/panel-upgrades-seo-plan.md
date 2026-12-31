# Panel Upgrades: SEO & Content Plan

Volts & Watts Electrical (voltsandwatts.net), Naperville, IL and the western suburbs.
Prepared Dec 30, 2026. Goal: make electrical panel upgrades a showcase, high-ticket service and rank for panel upgrade searches locally.

## 1. Research notes (quick scan, Dec 30, 2026)

- Competitors ranking for "electrical panel upgrade Naperville" and nearby towns publish dedicated service pages plus cost guides (for example chargehomesolutions.com, cobservicesil.com, jimcoelectric.com, davids-electric.com). Cost and "do I need one" content is the main informational entry point.
- Published general cost ranges for a 100A to 200A upgrade cluster around **$1,800–$4,500**, with full service upgrades that include the meter/service entrance around **$3,000–$6,000** (gibens.com, national). Naperville-area pages cite roughly **$1,500–$4,500** (chargehomesolutions.com, cobservicesil.com). These are third-party ranges, not Volts & Watts prices.
- **Utility nuance:** parts of Naperville are served by the City of Naperville's municipal electric utility, not ComEd. Content should say "your electric utility (ComEd or the City of Naperville electric utility, depending on your address)" and never imply affiliation with ComEd.
- ComEd handles service modifications (including upgrades) through its Service Installation & Upgrades Portal (SIUP); projects must follow ComEd service requirements. Source: comed.com service requests page.
- Naperville requires an electrical permit for panel upgrades and a residential load calculation worksheet with the permit (per competitor summaries of city requirements). Permit requirements and fees vary by town.
- Demand drivers: EV chargers, heat pumps / electrification, additions and remodels, hot tubs, standby generators, and replacement of older or problem panels (Federal Pacific Stab-Lok, Zinsco) flagged by inspectors or insurers.
- Current site gaps: one-page site, "Panel Upgrades" is one row in the services list; no canonical tag, no sitemap.xml, no site robots.txt (Cloudflare serves a managed one), no FAQ, relative OG image URL, no dedicated service pages.

## 2. Target keywords per page

| Page | Primary | Secondary |
|---|---|---|
| `/` (homepage) | electrician Naperville IL | commercial electrician Naperville, panel upgrades Naperville (link to landing) |
| `/panel-upgrades/` | electrical panel upgrade Naperville | panel upgrade Naperville IL, electrical panel replacement Naperville, 200 amp service upgrade, electrical panel upgrade near me, commercial panel upgrade |
| `/panel-upgrades/cost/` | electrical panel upgrade cost | panel upgrade cost Naperville, 200 amp panel upgrade cost, cost to replace electrical panel |
| `/panel-upgrades/signs-you-need-an-upgrade/` | signs you need a panel upgrade | flickering lights breaker tripping, Federal Pacific panel replacement, Zinsco panel replacement, old electrical panel |
| `/panel-upgrades/100-amp-vs-200-amp/` | 100 amp vs 200 amp | 100 to 200 amp upgrade, do I need a 200 amp panel, EV charger panel upgrade |
| Phase 2+ town pages (only if genuinely useful) | electrical panel upgrade Aurora / Wheaton / Plainfield / Downers Grove / Bolingbrook | panel replacement + town |

## 3. Site structure

```
/                                   Homepage (panel upgrades featured + link)
/panel-upgrades/                    Pillar landing page (commercial intent)
/panel-upgrades/cost/               Guide: cost
/panel-upgrades/signs-you-need-an-upgrade/   Guide: signs
/panel-upgrades/100-amp-vs-200-amp/ Guide: sizing / EV / heat pump
/sitemap.xml, /robots.txt
```

Internal linking: homepage hero/feature section and the "Panel Upgrades" service row link to `/panel-upgrades/`. The landing links to all three guides; each guide links back to the landing and to the other guides, with a quote CTA.

## 4. On-page and local SEO checklist

- Unique `<title>` (under ~60 chars) and meta description (under ~155 chars) per page, with the primary keyword and "Naperville".
- Absolute canonical URL on every page (`https://voltsandwatts.net/...`), absolute `og:image`, `og:url`.
- One H1 per page; H2s that mirror search intent (cost, signs, process, FAQ).
- JSON-LD:
  - Homepage: `Electrician` (LocalBusiness) with `@id`, `url`, `areaServed`.
  - Landing: `Service` (serviceType "Electrical panel upgrade") with `provider` referencing the Electrician `@id`, plus `FAQPage` and `BreadcrumbList`.
  - Guides: `Article` + `BreadcrumbList`.
- `sitemap.xml` listing all pages; `robots.txt` allowing crawl and pointing to the sitemap.
- Images: descriptive alt text, width/height set, lazy-load below the fold. Only existing brand assets.
- Mobile-first layout, sticky call bar on mobile, fast (no new JS libraries).
- NAP consistency: same business name, phone (312) 545-4972 and service area everywhere.

### Google Business Profile tips (needs owner access)
- Set primary/secondary categories (Electrician) and add a **Panel upgrades / Electrical panel replacement** service with a description linking to `/panel-upgrades/`.
- Add real photos of completed panel jobs (before/after, labeled panels) as they become available.
- Post updates about panel upgrade projects (no customer addresses or PII).
- Ask real customers for reviews and reply to them; never write or incentivize fake reviews.
- Keep hours, phone and service areas identical to the website. Add the website link with UTM tags to measure GBP traffic.

## 5. Content calendar (future articles)

| When | Topic | Target keyword |
|---|---|---|
| Phase 2 | EV charger installation: does your panel need an upgrade? | EV charger panel upgrade |
| Phase 2 | Federal Pacific & Zinsco panels: what homeowners should know | Federal Pacific panel replacement |
| Phase 2 | Panel upgrade permits and utility coordination in the Naperville area | electrical panel permit Naperville |
| Phase 3 | Heat pumps, induction ranges and home electrification: planning panel capacity | heat pump electrical panel upgrade |
| Phase 3 | Standby generator hookups and transfer switches | generator transfer switch installation |
| Phase 3 | Commercial panel and service upgrades for restaurants, retail and warehouses | commercial electrical panel upgrade |
| Phase 3 | Town pages for Aurora, Wheaton, Plainfield (only with unique local content, real jobs/photos) | panel upgrade + town |
| Ongoing | Project spotlights with real photos (with customer permission) | long-tail + GBP posts |

## 6. Tracking

- Lead form: the `leads` table already has a `service` column, so panel pages preselect `service = "Panel upgrade"` and prepend a source tag to `details`, e.g. `[Source: panel-upgrades]`. No schema change or migration needed. The source shows in the admin list and the email notification.
- GA4 events (existing tag G-RTBS3F3PNJ):
  - `generate_lead` with `service`, `method` and `page_source`.
  - `click_to_call` on `tel:` links, `click_to_text` on `sms:`, `click_whatsapp` on wa.me links, with `page_source`.
  - `panel_cta_click` on links to `/panel-upgrades/` from the homepage and guides.
- Mark `generate_lead` as a key event in GA4. Link Search Console and submit `sitemap.xml` after deploy.

## 7. Phases

- **Phase 1 (this PR):** plan, `/panel-upgrades/` landing, 3 guides, homepage feature section + nav link, sitemap, robots, canonical/OG, JSON-LD, lead source tagging, GA events.
- **Phase 2:** EV charger and Federal Pacific/Zinsco articles, permit/utility guide, GBP optimization, real job photos, Search Console submission.
- **Phase 3:** electrification/generator/commercial articles, town pages if supported by real local content, review generation.

## 8. Honesty rules

No invented reviews, ratings, license numbers, prices, warranties, years or certifications. Cost figures only as clearly labeled general ranges from public sources, with "every home is different, get a free quote". No claim of affiliation with ComEd or any municipality.
