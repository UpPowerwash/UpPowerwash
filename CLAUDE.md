# UpPowerwash website

Single-page static marketing site for "Under Pressure Powerwash" (pressure washing service, Limburg, Belgium). Dutch-language content.

## Stack
- Plain static HTML/CSS/JS — no framework, no build step, no package.json
- `index.html` (main page), `privacy.html` (privacy policy), `voorwaarden.html` (gebruiksvoorwaarden for the site and the social-media links; required by the TikTok developer app — no sales terms/prices there, those are in `algemene-voorwaarden.html`), `algemene-voorwaarden.html` (the verkoopsvoorwaarden of the BV, copied literally from Noah's PDF, versie 1 november 2026; the PDF is `assets/algemene-voorwaarden.pdf`; for a new version replace both the HTML and the PDF, and bump the version line and sitemap lastmod). Linked from the footer of all pages (except 404) and from a fine-print line above the submit button of the price-request forms
- Service pages for local SEO: `oprit-reinigen.html`, `terras-reinigen.html`, `gevel-reinigen.html` (see "Service pages" below)
- `css/styles.css`, `js/main.js`
- `assets/` — logo, favicon, mascot cutouts (`mascotte-*.png`, transparent background), before/after photos (`project-voor-na-1.jpg` oprit, `project-voor-na-2.jpg` terras — 900x1125 split image, VOOR/NA labels)
- Google Fonts (Poppins) loaded via CDN link in `<head>`
- `CNAME` at repo root — GitHub Pages custom domain (`uppowerwash.be`), DNS managed at Combell

## Structure (index.html sections, in order)
`#hero` → `#diensten` (services) → `#projecten` (before/after) → `#werkwijze` (how it works) → `#waarom` (why us) → `#contact`

## js/main.js
Three independent init functions wired on `DOMContentLoaded`:
- `initMobileNav` — hamburger menu toggle
- `initSmoothScroll` — smooth-scroll for in-page anchor links
- `initContactForm` — the price-request form: shows the company-name field for "Bedrijf of VME", validates (at least one service, 4-digit postcode, email), joins the `dienst`/`extra` checkboxes into one `diensten`/`extra` field each (FormSubmit would otherwise keep separate same-named fields), scales up to 3 photos down to max 1600px JPEG (`resizePhoto`, FormSubmit allows 10 MB of attachments in total) and appends them as `foto1..3`, then submits via `fetch` and shows inline status

## Known placeholders (not yet filled in with real data)
- "Reviews" section was removed (was showing made-up example quotes, which isn't something to publish as real). CSS for it (`#reviews`, `.reviews-grid`, `.review-card`) is still in `css/styles.css` for reuse — re-add the `<section id="reviews">` block once there are genuine client reviews to show.
- "Voor & Na" has two photos (`project-voor-na-1.jpg` oprit, `project-voor-na-2.jpg` terras, the latter also on `terras-reinigen.html`); more can be added the same way (`.project-photo` inside `.before-after-grid`, which fits up to three per row)

Real contact info in place: phone/WhatsApp `+32 456 94 17 81`, email `info@uppowerwash.be`. Socials in the footer of all four pages and in the index JSON-LD `sameAs`: Instagram `@up.powerwash` and Facebook page `https://www.facebook.com/profile.php?id=61595994253226` (no vanity URL yet; update everywhere if the page gets a username).

## Contact form
The form is a 3-step price request (what/how big/surface type → how dirty/extras/photos → contact details), identical on all four pages; service pages pre-check their own service (`checked` on that `dienst` checkbox) and name it in `_subject`. When changing the form, change it on all four pages. The photo `<input type="file">` deliberately has no `name`: JS adds the resized copies instead of the originals. Keep the options to services the business actually offers (no coating/impregnation claims).

`action="https://formsubmit.co/info@uppowerwash.be"` — no account/API key needed, FormSubmit forwards submissions by email. Requires a one-time activation click in a confirmation email FormSubmit sends to that inbox after the first-ever submission; until activated, submissions may not be delivered even though the client-side `fetch` gets a 200. A hidden `_honeypot` field is spam protection; `_subject`/`_template` set the forwarded email's subject and layout.

## Hosting & domain
Hosted on **GitHub Pages**, free because this repo is public (private repos need a paid GitHub plan for Pages). No server to manage — GitHub serves the repo's files directly.

- `CNAME` file at repo root (`uppowerwash.be`) tells GitHub Pages which custom domain to answer to.
- Domain is registered at **Combell**; DNS there points to GitHub: 4 A-records on the apex (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`) and a `www` CNAME to `uppowerwash.github.io`.
- HTTPS certificate is auto-issued/renewed by GitHub (Let's Encrypt) — no manual action needed.
- Deploys automatically on every push to `main` (Settings → Pages → source: "Deploy from a branch", `main` / root).

Stays working as long as: the repo stays public, the Combell domain registration keeps getting renewed, and nobody changes the DNS records above. No recurring cost beyond the yearly domain renewal at Combell.

## SEO
- People search for the brand as "UpPowerwash" (domain, email, Instagram `@up.powerwash`), but the visible business name is "Under Pressure Powerwash" (the exact BV name from the oprichtingsakte, so don't split it into "Power Wash") — so `<title>`, meta description, footer and the JSON-LD `alternateName` all carry "UpPowerwash" too. Keep both names in sync if either changes.
- `<head>` of `index.html` has a canonical URL, Open Graph tags (preview image = `project-voor-na-1.jpg`) and a `LocalBusiness` JSON-LD block (phone, email, area served, Instagram). No street address on purpose — it's a service-area business; only add one if the owner wants it public.
- `robots.txt` + `sitemap.xml` at repo root. Bump `<lastmod>` in `sitemap.xml` when page content changes meaningfully, and add any new page to it.
- Indexing itself depends on Google Search Console (property `uppowerwash.be`, sitemap submitted there) — code changes alone don't get the site indexed.

## Service pages
`oprit-reinigen.html`, `terras-reinigen.html`, `gevel-reinigen.html` — one page per service, each targeting "<dienst> reinigen in Limburg". Same header/footer/contact form as `index.html` (so `js/main.js` works unchanged), plus: breadcrumb in the hero, `.service-detail` text block (`.has-photo` variant = two columns with a photo, oprit and terras pages have a photo, gevel not yet), `#werkwijze` steps, `.faq` (`<details>`), `.related-services` cross-links. Each has its own `<title>`/description/canonical and a `Service` + `BreadcrumbList` JSON-LD `@graph`. The form's `_subject` names the service so incoming emails show which page they came from. Linked from the homepage service cards (`.service-link`) and the footer of every page. Copy deliberately makes no claims about prices, products or experience the business hasn't confirmed — keep it that way. When adding a service page: copy one of these, update all meta/JSON-LD URLs, add it to `sitemap.xml`, the footer links on all pages and the `.related-links` on the other service pages.

## Mascot
`assets/mascotte-*.png` are cropped/cutout from art the client supplied (a 4x3 sprite sheet for `mascotte-schild`/`mascotte-piepen`; `mascotte-hogedruk` was re-cropped from a separate, less-tightly-cropped source photo of the same pose so more of the water spray is visible), background made transparent. Currently used: `mascotte-hogedruk` (hero, positioned left of the text via `order: -1` on desktop so the spray points toward it; stacks below the text again on mobile), `mascotte-schild` (waarom section), `mascotte-piepen` (footer, decorative/`aria-hidden`).

**Cache-busting:** each `<img src="assets/mascotte-*.png">` in `index.html` has a `?v=N` query param. Bump it whenever a mascot PNG's *content* changes (not on unrelated edits) — GitHub Pages/browsers cache these images by filename, and without a version bump a visitor's browser can keep showing a stale image for a long time after a fix ships, which looks like the fix didn't work. Current: hogedruk `v=3`, schild `v=4`, piepen `v=4`.

`mascotte-schild` and `mascotte-piepen` are used on dark sections, but their prop (the shield / the wall) and the small droplet marks were originally drawn solid black — invisible against a dark background. Fixed by connected-component analysis on the black pixels: the prop is always the one big (~9500px) blob; among the small (~350-900px) blobs, the ones touching the lime body are eyes (left black), the ones floating free of the body are the droplet marks, recolored to the same water-blue as the spray in `mascotte-hogedruk` (`rgb(115, 205, 250)`) since they read as water splashes. Uses 4-connectivity with a strict darkness threshold.

The shield itself is `rgb(196, 201, 207)` (a light steel silver), not pure white — flat white read as a "cutout sticker" rather than a shield/metal object; silver looks more like actual shield material while keeping the same contrast against the dark background. `mascotte-hogedruk`'s gun/hose prop was left black (no contrast problem there, it's not the biggest thing on a dark section the way the shield/wall were) — only its two droplet marks were recolored blue; a ~23px fleck near the gun trigger was excluded by a minimum-size check so it doesn't get mistaken for a droplet. If more poses from the sprite sheet get used later on a dark section, check for the same issue.

**`mascotte-piepen` needed one more fix beyond connectivity settings:** in the original art, the visible eye actually *touches* the wall (no gap between them), so even with 4-connectivity they're genuinely one connected shape — no threshold change can separate them. Recoloring that whole shape white turned part of the eye white too, which read as a second eye. Fixed by computing the wall's dominant column bounds (median left/right edge across rows) and reclassifying anything outside that band — the part that was actually the touching eye — back to black instead of white.

Every mascot eye has a tiny (~5-8px) white highlight dot inside the black pupil — that's original art style, not a bug, and it's present on all three poses.

## Performance & images (2026-11-06)
- Header/footer logo uses `assets/logo-96.png` (96px, ~8 KB) with `width/height` attributes; `assets/logo.png` (794px) stays only for JSON-LD/large uses.
- Before/after photos are served as WebP via `<picture>` (`project-voor-na-N.webp`, quality 68) with the JPG as fallback; OG image stays the JPG. When adding a photo, make both and keep `width`/`height` on the `<img>` (avoids layout shift).
- Every `<img>` has `width`/`height`; CSS keeps `height: auto`.
- `404.html` at the root (GitHub Pages serves it for unknown URLs) uses absolute paths (`/assets/...`, `/css/...`) and `noindex`.
- Floating WhatsApp button (`.whatsapp-float`, before the main.js script on the four main pages): pill with text on desktop, round icon on phones, links to wa.me with a prefilled Dutch message.
- Service pages carry a `FAQPage` in their JSON-LD `@graph`, generated from the visible `<details>` FAQ. **When you change a FAQ question or answer, update the JSON-LD too** (Google requires them to match).
- Both Google Fonts hosts are preconnected (`fonts.googleapis.com` and `fonts.gstatic.com` crossorigin).
- `css/styles.css?v=N` is cache-busted on all pages (current v=2). Bump it when the CSS changes; GitHub Pages caches it for 10 minutes and browsers may keep it longer.
- Footer socials: Instagram, Facebook, TikTok (`https://www.tiktok.com/@uppowerwash`), also in the index JSON-LD `sameAs`.

## Conventions
- All visible copy is Dutch
- No JS framework/build tooling — edits to `js/main.js`/`css/styles.css` take effect directly on page load
- Icons are inline SVG with `stroke="currentColor"` (see `.icon` elements), not Unicode symbol characters — a Unicode glyph like `&#9776;` (the old `#nav-toggle` hamburger icon) can get rendered by an emoji/symbol font on some mobile devices, ignoring the CSS `color` entirely. SVG always respects `currentColor`.

## Dashboard (private UP Dashboard, repo C:\Users\jorri\UpDashboard)
- Every page has the Cloudflare Web Analytics beacon just before `</body>` (cookieless, token `c9d551eb...`). Add it to any new page too, otherwise its visits are not counted. The token is public by design.
- `privacy.html` mentions Web Analytics; keep that paragraph in sync if tracking changes.
- `js/main.js` `sendLeadCopy()` posts a copy of each successful quote request (services, extras, postcode, particulier/bedrijf, page path; never name/e-mail/phone) to `https://up-collector.up-dashboard.workers.dev/lead`. Fire-and-forget, never blocks the FormSubmit flow. Bump `js/main.js?v=N` on the four pages when main.js changes (current v=2).
