# Monthly improvements log

One entry per change, newest month first. The website bot reads this before each monthly pass so it
doesn't repeat finished work.

## December 2026 — branch `bot/improvements-2026-12`, pull request #2

| Date | Change | Why |
|---|---|---|
| 2026-12-15 | Fixed the mobile header and added a gold **Call** button beside **Menu** on every page (phones and tablets only). The site name shrinks a little on narrow phones so everything fits on one line. | On phones 320–420px wide (most iPhones and Androids) the Menu button ran off the right edge and the page scrolled sideways. The phone number was only reachable at the very bottom of inner pages; now it is one tap away at the top. |
| 2026-12-15 | Added a "Ready for a quote?" box with **Get a Free Quote** and **Call** buttons, plus links to related pages, at the end of Pricing, How It Works, Service Area and FAQ. | Those pages ended with no next step except the footer. Visitors who have just read the prices or the FAQ are the most ready to ask for a quote. The related links also help search engines and readers move between pages. |
| 2026-12-15 | Each page now has exactly one main heading (`<h1>`): Pricing, How It Works, Service Area, FAQ, Contact and Blog had none. The existing page heading was promoted; it looks the same. | Search engines and screen readers use the `<h1>` to understand what a page is about. |
| 2026-12-15 | Shortened page titles to about 60 characters and the Pricing and one blog post's descriptions to under 155, keeping the same facts and keywords. Sitemap `lastmod` dates updated. (The Home description was later left at its full length, which opens with the headline line, when main's "seven years" headline change was merged in on 2026-12-26.) | Google cuts off longer titles and descriptions in search results, so the important part (what, where, price) was being hidden. |
| 2026-12-15 | Darkened the light grey used for small text (testimonial names, price notes, dates, form notes) from `#837C68` to `#6B6553`. | The old grey failed the WCAG AA contrast minimum (3.5:1, needs 4.5:1) and is hard to read outdoors on a phone. The new shade passes on every background on the site. |

### Candidates for a later month
- Gallery photo `alt` text is generic ("Fresh Install — Crystal Springs Trees"); describe what each photo shows.
- Google Fonts stylesheet is render-blocking; consider self-hosting the two fonts.
- Pricing page jumps from `<h1>` to `<h3>` ("Every planting includes").
