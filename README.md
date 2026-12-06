# dankc.com — merged portfolio site

Single static site. Front page is the portfolio (formerly `dankc.com/about/`), the WordPress project archive lives at `/archive/`.

## Structure

- `/` — portfolio: latest builds, 6 selected projects, about, contact. No "AI" wording, no weekly-builds section, nav is About + Contact only.
- `/archive/` — full WordPress project grid, paginated (`/archive/page/2/`, `/archive/page/3/`, `/archive/page/4/`). Its images and plugin scripts currently hotlink to `https://dankc.com/wp-content/` on the live WordPress host — the uploads folder (4 GB in the original export) is not in this repo. Migrate/trim uploads before removing that hotlink.
- 110 project pages at root (`/<slug>/`) — every project page from the WordPress static export (19 Sep 2026), including the 6 selected case studies. Their images use the Jetpack CDN (`i0.wp.com/dankc.com/...`), so they load from the live host; plugin scripts were rewritten to hotlink `https://dankc.com/wp-content/` for the same reason.
- `/about/` — redirect to `/#about`.
- `assets/` — hero, chapter, and portrait images + résumé PDF (already in the repo, unchanged by the merge).
- `ig-feed.json` — Instagram feed data record; the page now uses embeds, nothing reads this file.

## Preview

```sh
python3 -m http.server 8000
# http://localhost:8000/
```

## Deploy

GitHub Pages serves this repo (`dchen02/dankc.com`, branch `main`). Pushing to `main` updates `https://dchen02.github.io/dankc.com/`. The custom domain `dankc.com` is still served by the WordPress host — pointing it at GitHub Pages is a separate DNS step, not done by this push.

Not included: `1880-2` (not a page — a folder of attachment files with no `index.html`), attachment subpages inside project folders (e.g. `lastmoment15-2`), and WordPress taxonomy/feed/API paths (`category/`, `feed/`, `wp-json/`, `wp-content/`, `wp-includes/`).

## Notes

- No frameworks, no autoplay video.
- Do not push the full `wp-content/uploads/` export (4 GB) — GitHub Pages repos cap at 1 GB, 100 MB per file.
