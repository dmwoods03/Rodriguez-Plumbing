# Rodriguez Plumbing RP — Website

Three files, no build step: `index.html`, `style.css`, `script.js`.

## What's in here

- **Hero** — a "work order ticket" visual (the site's core motif) with the phone number, license, and live-availability stamp.
- **The Call Log** — the signature section. Five real reviews reformatted as timestamped dispatch entries, expandable to show the full quote. This is the site's central argument: fast response, proven, not promised.
- **Services, Reviews, About, FAQ, Location, Contact** — built entirely from real review content and confirmed business facts (see punch-list below).

## Editing the common stuff

- **Phone number**: search-and-replace `(559) 696-6422` and `tel:+15596966422` throughout `index.html`.
- **Reviews / testimonials**: in `index.html`, look for `<section class="reviews">` and `<section class="calllog">` — each quote sits in its own card or `.log-entry` block.
- **Services**: `<section class="services">` — each is a `.service-card` with an inline SVG icon, a title, and one sentence.
- **Colors**: all defined as CSS variables at the top of `style.css` under `:root`. Change `--copper`, `--navy`, `--brass`, `--paper` to re-theme everything at once.
- **Fonts**: loaded from Google Fonts in the `<head>` of `index.html` (Space Grotesk, Inter, IBM Plex Mono).

## Deploying

**Fastest path (Netlify drag-and-drop):**
1. Unzip this folder.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag the unzipped folder in.
3. Done — Netlify gives you a live URL immediately. No build command needed, this is a static site.

**GitHub + Netlify (for auto-redeploy on future edits):**
1. Push this folder to a new GitHub repo.
2. In Netlify: "Add new site" → "Import an existing project" → connect the repo.
3. Leave build command blank, publish directory as `/` (root).

**Custom domain:** In Netlify, go to Site configuration → Domain management → Add a custom domain, then point your domain's nameservers or DNS records at Netlify as instructed.

## Keeping Google rankings moving

- Ask happy customers for reviews right after a job — review *velocity* (steady new reviews over time) matters as much as the star average.
- Keep the Google Business Profile fully filled out (hours, service list, photos) — it feeds directly into local search ranking.
- Add a photo or two of real trucks/jobs when available; real photography outperforms stock every time for local SEO and trust.
- Backlinks from local sources (BBB profile, Chamber of Commerce, local news mentions) help slowly over time.

## Punch list — things to verify or finish before launch

- **Contact form** currently submits via `mailto:info@rodriguezplumbingrp.com`, which is a placeholder address — this opens the visitor's email client rather than sending silently. Swap in a real inbox, or wire the form to a service like Formspree/Netlify Forms for a proper inbox-free submission.
- **Business hours**: online listings show a mix of "Open 24 hours" and one inconsistent Thursday entry (likely a data error at the source). The site currently states "24 hours for emergencies" generally — confirm exact posted hours with the owners before finalizing copy.
- **Map coordinates** are approximate (based on the Fresno 93702 area, not a pinpoint geocode of the exact address) — fine for the embedded map, but worth swapping in an exact geocode for the JSON-LD schema if precision matters.
- **Facebook link** goes to the business's existing page (202 likes) — confirm it's still the account they want linked.
- **No existing photography** was available for this build, so the design leans on typography, color, and a custom "work order ticket" motif instead of stock photos. If the owners send real job-site or team photos, there's room in the About and Gallery-style areas to add them — swap stock imagery in only with their approval, never invented photos.
- **License number** (CSLB #475994) and BBB A+ status were pulled from public directory listings — worth a final double-check with the owners that the license is still active before publishing.
