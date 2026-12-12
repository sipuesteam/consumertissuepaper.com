# ConsumerTissuePaper.com

Static website for **consumertissuepaper.com** — an independent guide to
consumer tissue (bath tissue, paper towels and facial tissue), with a
brand/factory directory, a true-cost calculator, a Technology Watch
section (Papernet Dissolve Tech, Dry Tech, Double Layer Tech,
HyTech Seas, FullOne/HighFast), a Shop section linking to Sofidel
products on Amazon (plain links, no affiliate), an FAQ assistant, and
information about acquiring the domain.

## Independent disclaimer

This is an **independent project by the domain owner**. It is **not owned,
sponsored, affiliated with or endorsed by Sofidel S.p.A. or Sofidel
America**, and it does not use the Sofidel logo. Company information is
summarised from public reporting. For official information, visit
[sofidel.com](https://www.sofidel.com/).

Photographs on the site are real stock/editorial images used
illustratively; they do not depict Sofidel facilities, products or people.
There is no published asking price for the domain — price is on inquiry.

Domain inquiries: domain@consumertissuepaper.com

## Deploy notes (GitHub Pages)

- This folder is the GitHub Pages publishing root. No build step:
  plain HTML/CSS/JS, no Jekyll (`.nojekyll` is present on purpose).
- `CNAME` contains the custom domain: `consumertissuepaper.com`.
- `index.html` references five unique photographs as real files:
  `assets/photo-1.jpg` … `assets/photo-5.jpg` (photo-2 is reused in
  the guide and Shop sections). Hero image is preloaded; the rest are
  lazy-loaded with width/height set. Social-share image is
  `assets/og.png` (1200×630 PNG, referenced by
  og:image/twitter:image); `assets/og.svg` is kept as the source
  design. App icons: `assets/icon-192.png`, `assets/icon-512.png`,
  `assets/apple-touch-icon.png`, plus `assets/site.webmanifest`.
  Publish the whole `assets/` folder with the HTML.
- `404.html` is the branded not-found page; `robots.txt` and
  `sitemap.xml` point at `https://consumertissuepaper.com/`.
- To publish: push this folder's contents to the repository root (or a
  `gh-pages` branch), enable GitHub Pages for that source, set the custom
  domain to `consumertissuepaper.com`, and enable "Enforce HTTPS" once
  the certificate is issued.
- DNS (at the registrar): four `A` records for the apex domain pointing
  to GitHub Pages (`185.199.108.153`, `185.199.109.153`,
  `185.199.110.153`, `185.199.111.153`) and a `CNAME` record for `www`
  pointing to the owner's `*.github.io` host.
- The inquiry form opens the visitor's email app (`mailto:`) with a
  pre-written inquiry to domain@consumertissuepaper.com, and offers a
  "Copy inquiry text" fallback. There is no server, database,
  analytics or tracking on this site. Inquiries forward to the owner
  via ImprovMX (domain@ + catch-all).
- Optional direct submission: `../form-backend/Code.gs` is a ready
  Google Apps Script backend (Sheet log + email notification,
  honeypot + time-trap). It is NOT deployed yet — owner steps are in
  `../form-backend/SETUP.md`. Until the owner pastes the deployed
  `/exec` URL into `FORM_ENDPOINT` in `index.html`, the mailto flow
  above is the live behaviour.

## v4.1 audit fixes (2026-12-11)

- Meta/schema: en-US, trimmed title/description, og:site_name/locale,
  og.png social image, referrer + max-image-preview, single JSON-LD
  @graph (WebSite/WebPage/Organization/FAQPage; no Offer/price).
- Accessibility/responsive: skip link, focus-visible outlines,
  reduced-motion + print styles, safe-area chat, 44px touch targets,
  darker link-blue text (#0077b6, sky kept decorative), mobile
  single-column included/steps.
- SEO/content: brand cards (12) and directory entries (29)
  pre-rendered in HTML with search synonyms; JS filters the DOM.
  Hero/section CTAs point to the acquisition form.
- Form: split name/organisation, role + timeline selects, indicative
  amount helper, per-field validation with inline errors, character
  counter, honeypot + time-trap payload, copy-inquiry fallback,
  privacy notice. Mailbox copy updated (forwarding is live).
- Calculator validation/clamping and verdict fixes; chat suggested
  prompts, Esc-to-close, acquisition links in answers.

## Reverse-audit fix pass (2026-12-11)

- Images extracted from base64 data URIs to `assets/photo-*.jpg`
  (5 unique photos, deduplicated); HTML shrank from ~403 KB to
  ~112 KB. Icons + web app manifest added.
- Mobile menu (≤960px), short "Acquire" pill label (≤600px),
  44px chat chips / footer links.
- Semantics/a11y: h3 card titles, sections labelled by their
  headings, focusable labelled table regions, chat live region for
  bot replies only, debounced directory count, print colour fixes.
- JS: per-feature error guards, form fetch timeout + honest
  unknown-state copy, calculator clamp notes and stale-output
  resets, token-AND directory search, improved chat routing
  (price intent, shop-for-domain, calculator before locations).
- Content-Security-Policy meta tag on index + 404 (404 now uses a
  system font stack, no Google Fonts).
- Form backend hardened: spreadsheet formula-injection guard,
  CRLF stripping, amount cap, CacheService rate limits
  (5/hr per email, 30/hr global), partial-failure reporting.
