# ConsumerTissuePaper.com

Static website for **consumertissuepaper.com** — an independent guide to
consumer tissue (bath tissue, paper towels and facial tissue), with a
brand/factory directory, a true-cost calculator, an FAQ assistant, and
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
- `index.html` is self-contained — the five photographs are embedded as
  base64 data URIs, so there are no binary image files to upload.
  The only asset file is `assets/og.svg` (social-share image, text SVG).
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
- The inquiry form opens the visitor's email app (`mailto:`) — there is
  no server, database, analytics or tracking on this site. The
  `domain@consumertissuepaper.com` mailbox/forwarding must be configured
  separately at the registrar/mail provider for inquiries to arrive.
