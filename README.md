# kinhaushome.com

Public website for Kinhaus. Source of truth: kinhaus-company/website/index.html (copy here to publish). Hosted on GitHub Pages.

- **This repo is public.** Keep it to public copy only: founder name, city and the company email. No personal contact details, prices, "for sale" or certification claims (the footer states products are in development and not for sale).
- Files: `index.html` (the whole page), `img/` (product renders it uses), `CNAME` (custom domain), `.nojekyll` (serve files as-is).
- To publish: copy `kinhaus-company/website/index.html` and `website/img/` here, check every `img/` path the page uses exists, commit to `main`.

## Waitlist, tip jar and social links (added 2026-11-16)
The page works today with no accounts: the waitlist form opens an email to hello@kinhaushome.com. The Ko-fi tip page is live at `https://ko-fi.com/kinhaushome`.
To switch waitlist or socials on, edit the `KINHAUS` block at the top of `site.js`:
- `waitlistAction`: the form action URL from the email-list service (for Kit: the form's `.../subscriptions` URL; the email field is already named `email_address`). The form then posts straight to the list.
- `tipUrl`: the tip-jar page link (Ko-fi). Header, homepage and Support "Chip in on Ko-fi" links point at the same URL.
- `socials`: a list like `[{ name: "YouTube", url: "https://..." }]`. Links appear in the "Spread the word" card.
- Name the email-list provider on `privacy.html` once one is chosen.

Copy rules for anything about money: tips are gifts to a for-profit company, never "donations", never tax-deductible, and never buy a device, reservation, price or discount. No pre-orders, prices or "buy" buttons.
`img/og-card.jpg` is the preview image shown when the link is shared on social media.

## v4 (2026-11-21): "Home AI you own"
- New sections: what-if failure test, pillars, Hub (in design), four pledges, security, pilot home application (`#pilot`), merged FAQ. Waitlist, tip jar and privacy page kept.
- `pilot.html`: pilot program and opt-in beta data terms. Applying is non-binding; selected homes sign a separate Pilot Agreement (to be drafted and reviewed by counsel) before any device ships.
- Both forms open a pre-filled email to hello@ (no backend). If a form service is added, set `waitlistAction` and add its host to `form-action` in the page's Content-Security-Policy meta.
- Every page carries a CSP meta tag (GitHub Pages can't set headers). `.well-known/security.txt` (renew Expires before 2027-11-21).
- Copy must match the firmware: per-node API key, 30-minute setup window, pull-only HTTPS updates, hourly update check (disclosed in pledge 2 and privacy.html). Don't claim signed firmware or signed mesh until they ship in stable.
- Previous live version is tagged `live-before-v4`.

## v5 (2026-11-21): multi-page site
- Pages: index, node, hub, pledges (+security), pilot (application), pilot-terms, survey, results, support (tips + waitlist), about, faq, privacy. Forum = GitHub Discussions on this repo (enabled 2026-11-21).
- Shared `styles.css` and `site.js` (no inline script; CSP `script-src 'self'`). Settings (`waitlistAction`, `tipUrl`, `socials`) are at the top of `site.js`.
- `results.json` drives the public results page. Update it as survey emails arrive: `{"updated", "responses", "questions":[{"label","multi","counts":{option:n}}], "quotes":[...only from people who ticked permission...], "changes":[...]}`.
- Source and generator live in Claude's workspace build (build.py); keep orvyn-company/website in sync.
- Previous version tagged `live-before-v5`.

## v5.1: prominent Ko-fi tip links
- Support page: the "Chip in" card is first, above the waitlist card, and the button is a direct Ko-fi link.
- Homepage hero and the shared header (desktop + mobile) include a "Chip in on Ko-fi" button to `https://ko-fi.com/kinhaushome` (`target="_blank" rel="noopener noreferrer"`). No Ko-fi widget or third-party script.
- This public repo is the published site. README still names `kinhaus-company/website` as the earlier source of truth, and v5 notes that `build.py` generates the pages. If those still exist in Claude's workspace, copy these HTML/CSS/JS changes there so `kinhaus-company/website` stays in sync.
