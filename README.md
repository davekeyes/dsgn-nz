# dsgn.nz

Dave Keyes' design portfolio — a plain static site, no build step and no
dependencies. Hosted on Vercel, deployed automatically on every push to
`main`.

Originally extracted from Squarespace on 2026-08-19 ahead of cancelling
that subscription; it now *is* the site rather than a copy of one.

## What's here

- **`site/`** — a clean, plain HTML/CSS reconstruction. All 9 nav pages
  (home + 8 project pages), all 83 case-study images at full resolution (WebP),
  same copy, same layout, same colours, working mobile nav (hamburger
  overlay) and mobile type scale checked against the live site down to
  375px. Open `site/index.html` in a normal browser (double-click it, or
  use the `dsgn-nz-copy` entry in `.claude/launch.json` to serve it) — no
  build step, no dependencies. Also has `favicon.ico` and
  `og-social-image.png` (the social-share preview image), both converted
  from Squarespace's WebP to standard formats.
- **`raw/`** — the original scraped Squarespace HTML for every page
  (including `design.html`, `new-page.html`, `about.html` — three
  unlinked/unpublished pages found via the sitemap, all Squarespace's
  lorem-ipsum template placeholder content, nothing real), plus
  `site.css`, `sitemap.xml`, and `meta/page_meta.json` (per-page
  `<title>`/description/OG tags — descriptions were all empty on the live
  site, nothing lost there). Kept as a faithful backup.
- **`parsed/`** — structured JSON (heading/tagline/meta/intro/image+caption)
  extracted from the raw HTML. Intermediate working data — regenerate
  `site/` from this if you want to restructure the templates.

## Hosting and deploying

Static hosting on Vercel. Pushing to `main` on GitHub deploys
automatically — there is no build step, Vercel just serves `site/`.

- **Project root** is `site/` (set in the Vercel project settings).
- **`vercel.json`** (repo root) sets `cleanUrls`, so pages are served at
  `/volition` rather than `/volition.html` — matching the URLs the
  Squarespace site used, so old inbound links still resolve. `/home`
  redirects to `/`. It also sets long cache headers on `images/` and
  `fonts/`.
- Internal links in the HTML still use `.html` so the site can be opened
  straight off disk while editing; on Vercel those 308-redirect to the
  clean URL.
- Manual deploy if ever needed: `vercel deploy --prod` from the repo root.

## Images

The 83 case-study images are WebP, converted at quality 90 from the
original PNGs (27 MB → 10 MB, no visible quality loss — checked at 100%
on text-heavy screenshots). **The untouched PNG originals are kept in
`image-originals/`**, mirroring the same folder structure. Keep them:
Squarespace is gone, so they are the only copies.

To re-convert after editing an original:

```
cwebp -q 90 image-originals/xero/foo.png -o site/images/xero/foo.webp
```

## Image resolution ceiling

All 83 images are downloaded at the largest size Squarespace's public CDN
will serve — confirmed by testing the bare asset URL against every size
parameter it supports (`format=2500w`, `format=original`, no parameter at
all): they all return the identical file, capped at 2500px on the long
edge. Several source images were uploaded larger (one case-study shot's
`data-image-dimensions` attribute says 3782×1837, for example), but the
larger original isn't reachable without being logged into the Squarespace
CMS — the public CDN won't serve past 2500px regardless of request
parameters. The Squarespace account is now closed, so the true originals
are no longer retrievable that way — for any image that looks soft at
large sizes, re-export it from its own source file (Figma etc.).

## What's exact vs. approximated

**Exact**, pulled from the live site's own computed styles:
- Colours — background `#fbfaf9`, text `#333`, muted grey `#6e6e6e`, accent
  red `#c02126`
- Copy — every heading, paragraph, and image caption, verbatim
- Images — all case-study screenshots at original resolution
- Layout — 2-column intro, 2-column project grid, container width 1500px,
  meta/intro/image-caption block structure per case study page

**Approximated — fonts.** The live site uses two Adobe Fonts (Typekit)
families: **Calder Dark** for headings/nav (a *rounded* geometric display
face, soft terminals — not sharp/blocky — which is why everything reads as
full caps even though the underlying text is mixed-case) and **Proxima
Nova** for body text. Both are commercially licensed and can't be
redistributed in this copy, so `site/style.css` names each real font
first (picked up automatically if installed locally — Dave already has
Proxima Nova on his machine) and falls back for headings to **Varela
Round**, an open-license (SIL OFL) Google Font self-hosted in
`site/fonts/`, chosen by Dave as the closest open match to Calder Dark's
rounded character after Chivo and Futura were both tried and rejected as
the wrong shape family (sharp-cornered, not rounded). Body text falls
straight to system fonts, since Proxima Nova doesn't have as close an open
equivalent. If you keep the Adobe Fonts subscription, drop your kit's
`<link>` into each page's `<head>` and update the two `--font-*` variables
to `'calder-dark'` / `'proxima-nova'`. Otherwise, this is a good moment to
just pick new fonts as part of the redesign — none of this is meant to be
permanent.

## Suggested next step

This isn't meant to be a pixel-perfect Squarespace clone — it's real
content and assets in a format that's actually editable, so the redesign
isn't starting from a template's DOM. Reasonable ways to use it:

- Treat `site/` as the working draft: edit the HTML/CSS directly as the
  new design takes shape.
- Or treat it purely as reference (content + images + accurate colours)
  while designing fresh in Figma, then hand the Figma file back for
  implementation.
