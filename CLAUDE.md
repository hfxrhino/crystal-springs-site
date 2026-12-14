# Crystal Springs Trees website — instructions for Claude

This repository is the live website for **crystalspringstrees.ca**, owned by Ryan Kennedy
(admin@crystalspringstrees.ca). It is a hand-coded static site. There is no build step:
Netlify publishes the repository root as-is (`netlify.toml` → `publish = "."`).

## How changes go live

- Every commit to `main` deploys to production automatically through Netlify.
- **Never push to `main`.** Always work on a new branch (`bot/<job>-<YYYY-MM-DD>`) and open a
  pull request against `main` with the GitHub REST API
  (`gh api repos/hfxrhino/crystal-springs-site/pulls -f title=... -f head=... -f base=main -f body=...`).
- Ryan reviews and merges. Nothing goes live until he clicks **Merge pull request**.
- Netlify's free plan blocks builds from commits it doesn't recognise as Ryan's, so the deploy
  preview on a bot pull request may show "Build blocked". That is expected; production deploys
  fine once Ryan merges. Don't try to work around it.

## Site structure

| Path | Page |
|---|---|
| `/index.html` | Home |
| `/pricing/` | Pricing (source of truth for prices) |
| `/how-it-works/` | Process, seasons, site prep, watering |
| `/service-area/` | Sample towns in Alberta and Saskatchewan |
| `/blog/` | Blog index (post cards + post count) |
| `/blog/<slug>/index.html` | One folder per post |
| `/faq/` | FAQ |
| `/contact/` | Quote request: Jobber embedded work-request form, phone, text line, email |
| `/404.html`, `/_redirects`, `/sitemap.xml`, `/robots.txt`, `/style.css`, `/img/` | Support files |

Every page shares the same `<head>` pattern (title, description, canonical, Open Graph tags,
Google Analytics tag `G-QNCH2RCP82`, JSON-LD), header nav and footer. When adding a page, copy
an existing page of the same kind and change only what differs. Keep `lang="en-CA"` and
Canadian spelling.

## Business facts (check against `/pricing/` before using)

- Supplies and plants **4–6 ft White Spruce only**, across Alberta and Saskatchewan, since 1999.
- **$79 per tree, supplied and planted**, plus delivery and GST. 30-tree minimum per property.
- Delivery **$150–$400** depending on location; **free on orders of 200+ trees**.
- **No payment until the job is done.**
- Planting seasons: **May–June** and **late September–October**. Delivery about 7–10 days after
  the order is placed.
- Each planting: machine-drilled 22" hole, tree staked, bark mulch. Transplant fertilizer is
  injected into each rootball **prior to shipping** (not at planting).
- Phone 403-820-0961 · Text line 825-609-4588 (answered by an AI assistant) ·
  info@crystalspringstrees.ca

## Copy rules (do not break these)

- **Never say Crystal Springs grows its own trees** (no "our nursery", "we grow", "home-grown").
  Don't describe where the trees come from beyond what the site already says.
- **Never change prices, fees, minimums, phone numbers, emails or guarantees on your own.**
  If something looks outdated or inconsistent, flag it for Ryan instead.
- Describe delivery only as a range based on distance and load. Never publish a per-kilometre
  or per-tree breakdown of the delivery fee.
- Never invent testimonials, customer names, statistics, or claims about survival rates.
  Keep the existing figures (27 years, 200,000+ trees, 1,500+ acreages) only where they already
  appear.
- Horticultural advice must be conservative and accurate. Check anything you're unsure of.
- Don't name or criticise competitors.

## Blog posts

- Write for Alberta and Saskatchewan acreage and farm owners. Plain, practical, 700–1,200 words.
- Topic buckets: **cost/commercial intent**, **local/location** (a region or town in the service
  area), **buyer's guide** (windbreaks, privacy screens, spacing, species), **trust/process**
  (what planting day looks like, aftercare). Cost and local topics come first. Time topics to the
  season: Jan–Apr → spring planting; Jul–Sep → fall planting.
- Read the existing posts first and don't repeat a topic.
- Structure: copy the most recent post's HTML. Update title, meta description, canonical,
  `og:*` tags, both JSON-LD blocks (`BlogPosting` with today's `datePublished`/`dateModified`,
  and `BreadcrumbList`), the header block, the date and read time.
- Every post links to `/contact/` (get a quote) and `/pricing/`, and to at least one other post.
- Use existing images from `/img/`. Don't add images from the web.
- Also update: the post list and post count in `/blog/index.html` (newest first) and
  `/sitemap.xml`.

## Weekly site check

Look for and fix (on a branch, via pull request):

- Broken internal links, missing pages, missing images, broken anchors.
- Typos, malformed HTML, missing or duplicate titles/meta descriptions, canonical or `og:url`
  pointing at the wrong page, pages missing from `sitemap.xml`.
- The footer copyright year (update it in January).

Check and **report but don't change** (Ryan decides):

- Anything about prices, fees, minimums, contact details, or season wording that looks
  outdated (for example "2026 season pricing" once 2027 begins, or "Book now for fall planting"
  in winter).
- Whether the live site loads, and whether the Jobber quote form script on `/contact/` is still
  present.

## Monthly best-practice improvements

Once a month, pick the **3–5 most valuable** improvements from the list below and make them in
one pull request. Explain each in plain English (what changed, why it helps). Keep a running
log in `docs/improvements-log.md` (date, change, pull request) and don't repeat finished work.

- **Search (SEO):** titles under ~60 characters and descriptions under ~155, one `<h1>` per
  page, sensible heading order, internal links between related pages and posts, `lastmod` in
  `sitemap.xml` kept current, structured data where it fits (`LocalBusiness` on the home page,
  `FAQPage` on the FAQ, `BlogPosting` on posts) using only facts already on the site.
- **Speed:** `width`/`height` on images, `loading="lazy"` below the fold, `fetchpriority="high"`
  on the hero image, no render-blocking extras, sensible cache headers in `netlify.toml`.
- **Accessibility:** descriptive `alt` text, form and button labels, colour contrast, visible
  focus styles, link text that makes sense on its own.
- **Mobile and conversion:** tap targets, the quote and call buttons easy to find on every page,
  phone numbers as `tel:` links.

Limits: don't redesign the look, don't rewrite key sales copy (headline, pricing, guarantees)
without asking, and don't add third-party scripts, trackers or plugins.

## Files that must never be public

`CLAUDE.md`, `README.md` and `docs/` are blocked from the live site in `_redirects`. Keep it that way, and
never commit passwords, API keys or customer information to this repository.
