# Multi-app portal: Simple Grid + Prumo

> Approved in conversation on 2026-12-06.

## Intent

`diegobezerradev.vercel.app` is currently a one-app portal: the home page sells SYMO and
only SYMO has a product page. DSB Studio ships two more Android products, so the site must
become a studio-level catalog where each app has a credible product page, store link and
privacy entry point.

The developer's personal name must not appear anywhere in the site: the visible brand is
**DSB Studio**. The only contact address is **diegobezerra.dev@gmail.com**.

The visitor is someone arriving from Google Play, a store review, an ad, or a search for
the developer. Success: they understand what the studio ships, can reach the right Play
listing in one tap, and the pages look like they belong to the same studio without erasing
each app's own brand.

## Goals

- Home presents three apps: Prumo, Simple Grid and SYMO.
- `/simplegrid/` and `/prumo/` are complete product pages in PT-BR.
- Both pages have a real interactive demo, equivalent in weight to SYMO's pad deck.
- Prumo is presented with its 2.0 brand, linking to the live `com.diegobezerra.posture`
  listing, with a clear "2.0 em breve" note.
- The site stays a zero-dependency static site deployable on Vercel.

## Non-goals

- No changes to `simplegrid` or `posturemaker-android` repositories.
- No new legal text: privacy buttons link to the existing Google Sites policies.
- No English versions of the marketing pages (the portal is PT-BR).
- No framework, build step, CMS or analytics.

## Anti-goals

- Two unrelated visual identities that stop feeling like one studio.
- Copy that promises clinical diagnosis or "AI accuracy" beyond the store listing.
- An interactive demo that fakes data or misrepresents the product.

## Constraints

- Existing design system in `styles.css`: ink dark ramp, IBM Plex Sans/Mono, amber accent,
  4/8/12/16/20 radius scale, 1120 px container, `riseIn` entrance animation.
- Brand sources: `posturemaker-android/docs/branding/prumo/BRAND.md` (emerald/mint, Barlow),
  `simplegrid` blue grid icon.
- Assets must come from the app repos' `fastlane/metadata` or Prumo `product-screenshots`.
- Simple Grid store screenshots all contain a burned-in grid, so the demo needs a clean
  reference image generated for the site.
- Prumo 2.0 is not published yet; the CTA must still work today.
- `app-ads.txt` must remain at the domain root and untouched.

## Approaches considered

1. **One page per app in the existing portal (chosen).** Reuses the design system, keeps one
   domain and one deploy, scales to more apps by duplicating a page. Cost: the home page must
   be reworked from single-app showcase to catalog.
2. **Three standalone sites.** Strongest per-brand expression, but three deploys, three SEO
   properties and duplicated maintenance for a solo developer. Rejected.
3. **Single long page with three sections.** Cheapest, but weak store-link landing pages and
   poor SEO for app-name searches. Rejected.

## Design

### Structure

```
/                      studio portal, 3 apps
/simplegrid/            product page, blue accent
/prumo/                 product page, emerald/mint accent
/symo/                  untouched
```

### Home

- Hero copy is studio-level; primary CTA scrolls to the catalog, secondary opens Google Play.
- The right showcase panel features Prumo: icon, result screenshot, four facts, `2.0 · em breve`
  badge and two actions (page, Play).
- Catalog has three rows with icon, tagline, package, platform/price and Page / Privacy / Play.
- Support panel copy mentions all apps; the per-app support e-mail lives on each product page.

### Simple Grid page

- Blue page accent sampled from the icon; portal amber stays on the home page.
- Hero: icon + package, headline about accurate proportions, CTA to Play, privacy link,
  spec strip (`1–50%` cell, `1–3` thickness, `8` languages, private picker).
- Interactive demo: clean portrait, real controls for cell size, thickness, opacity, color
  presets and black-and-white toggle; caption says the app locks the grid to zoom and exports
  at full resolution.
- Feature grid (8 items), 3-step "how it works", technical panel, Play CTA repeated.

### Prumo page

- Emerald/mint theme scoped with `body[data-app="prumo"]`; Barlow for headings, Prumo symbol
  and lockup.
- Hero: "Postura, medida com clareza", package, CTA to the live listing, `2.0 · em breve` badge.
- Interactive demo on `model-front.jpg`: two draggable shoulder landmarks, vertical reference
  axis, live angle, classification `Normal / Moderado / Grave`, reset. Marked as illustrative.
- Screenshot tabs: Editor, Resultado, Comparação (real pt-BR 2.0 screenshots).
- Feature sections, clinical disclaimer, technical panel with the live listing CTA and a note
  that Prumo is the evolution of Posture Maker.

### Cross-cutting

- Per-page accent: `body[data-app="simplegrid"]` and `body[data-app="prumo"]` override the
  accent and, for Prumo, the surface ramp.
- Demos are pointer + keyboard accessible; handles are buttons with arrow-key support.
- `prefers-reduced-motion` disables entrance movement.
- SEO: unique title/description, canonical, Open Graph, `SoftwareApplication` JSON-LD,
  `sitemap.xml`, robots sitemap line.
- Deploy: branch `site/prumo-simplegrid` → Vercel preview → merge to `main` after review.

## Open items (decided)

- Prumo CTA points to `https://play.google.com/store/apps/details?id=com.diegobezerra.posture`
  (from the repo README) and the page explains the 2.0 rename.
- Privacy policies are hosted at `/simplegrid/privacy-policy.html` and
  `/prumo/privacy-policy.html` (PT-BR + EN), based on the previous Google Sites text and updated
  for current SDKs, local data and Prumo 2.0. The owner updates the Play Console links after launch.
- Simple Grid demo uses a public-domain marble bust from The Met (CC0) as the reference image,
  credited in the caption. Image generation was unavailable; a licensed stock photo was avoided.
