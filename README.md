# dankc.com — merged portfolio site

Single static site. Front page is the portfolio (formerly `dankc.com/about/`), the WordPress project archive lives at `/archive/`.

## Structure

- `/` — portfolio: latest builds, 6 selected projects, about, contact. No "AI" wording, no weekly-builds section, nav is About + Contact only.
- `/archive/` — full WordPress project grid (32 projects on page 1). Its images and plugin scripts currently hotlink to `https://dankc.com/wp-content/` on the live WordPress host — the uploads folder (4 GB in the original export) is not in this repo. Migrate/trim uploads before removing that hotlink.
- `/dan-meta/`, `/dan-culture-biosciences/`, `/team-spirit-generator/`, `/intimacy-machine/`, `/end-of-life-care-machine/`, `/cardboard-cnc/` — the 6 selected case studies, copied from the WordPress static export. Their images use the Jetpack CDN (`i0.wp.com/dankc.com/...`), so they load from the live host.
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

## Notes

- No frameworks, no autoplay video.
- Do not push the full `wp-content/uploads/` export (4 GB) — GitHub Pages repos cap at 1 GB, 100 MB per file.
