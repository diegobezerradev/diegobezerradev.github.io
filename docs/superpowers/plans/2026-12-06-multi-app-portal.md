# Multi-app portal (Simple Grid + Prumo) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** Turn the SYMO-only developer site into a three-app portal with product pages for Simple Grid and Prumo, each with a real interactive demo.

**Architecture:** Static HTML/CSS/JS, one shared `styles.css`, per-page accent themes via `body[data-app]`, inline page scripts following the existing `symo/index.html` pattern. No build step, no dependencies.

**Tech Stack:** HTML5, CSS custom properties, vanilla JS, Google Fonts (IBM Plex + Barlow for Prumo), Python stdlib for the local preview, Vercel for hosting.

**Spec:** `docs/superpowers/specs/2026-12-06-multi-app-portal-design.md`

## Global Constraints

- PT-BR copy on all marketing pages; `lang="pt-BR"`.
- Never display the developer's personal name: visible brand is `DSB Studio`. Replace the
  name in the existing SYMO pages too, including the privacy policy body. The only contact
  address is `diegobezerra.dev@gmail.com`.
- Play links: Simple Grid `https://play.google.com/store/apps/details?id=com.diegobezerra.simplegrid`; Prumo `https://play.google.com/store/apps/details?id=com.diegobezerra.posture`.
- Privacy links: `https://sites.google.com/view/simple-grid`, `https://sites.google.com/view/posture-maker`.
- Prumo colors: `#051D15`, `#0A3E2C`, `#147550`, `#006D39`, `#3AE07E`, `#4BE086`, `#6CFEA0`, `#FBFDF7`, `#191C19`.
- Do not modify `app-ads.txt` or `symo/`.
- No external JS libraries, no tracking.
- Every page must work from `file://` and from a static server with relative paths.

## Review Focus

- A Play CTA pointing at the wrong package or a 404.
- Prumo demo producing `NaN`/`Infinity` when both handles overlap.
- Mobile header overflow with three app links.
- Range inputs usable by keyboard and readable on the dark theme.
- Long Portuguese words overflowing cards/buttons at 360 px.

---

### Task 1: Branch, design docs and assets

**Files:**
- Create: `docs/superpowers/specs/2026-12-06-multi-app-portal-design.md` (done)
- Create: `docs/superpowers/plans/2026-12-06-multi-app-portal.md` (this file)
- Create: `simplegrid/assets/*`, `prumo/assets/*`

**Interfaces:**
- Produces: asset paths later tasks reference:
  - `simplegrid/assets/icon.png`, `simplegrid/assets/shot-1..5.png`, `simplegrid/assets/reference.webp`
  - `prumo/assets/icon.png`, `prumo/assets/lockup.svg`, `prumo/assets/symbol.svg`,
    `prumo/assets/model-front.jpg`, `prumo/assets/shot-editor.png`, `prumo/assets/shot-result.png`,
    `prumo/assets/shot-comparison.png`

- [x] Copy Simple Grid icon and 5 pt-BR screenshots from `simplegrid/fastlane/metadata/android/pt-BR/images/`.
- [x] Copy Prumo icon, lockup, symbol and the three pt-BR product screenshots from `posturemaker-android`.
- [x] Generate the Simple Grid demo portrait with the image tool and save it as `simplegrid/assets/reference.webp`.
- [x] Verify every file exists and no asset exceeds 1 MB; convert with Pillow if needed.
- [x] Commit docs + assets.

### Task 2: Shared styles

**Files:**
- Modify: `styles.css` (append a `Page themes` section and demo components)

**Interfaces:**
- Produces classes used by later tasks: `.feature-grid`, `.feature-card`, `.steps`, `.step`,
  `.badge`, `.badge-soon`, `.media-tabs`, `.media-tab`, `.shot-frame`, `.demo-panel`,
  `.demo-controls`, `.demo-field`, `.demo-range`, `.demo-swatches`, `.demo-swatch`,
  `.grid-stage`, `.grid-lines`, `.measure-stage`, `.measure-photo`, `.measure-svg`,
  `.measure-readout`, `.disclaimer`, `.brand-lockup`, `.app-hero`.

- [x] Append the per-page themes:
  - `body[data-app="simplegrid"]` → `--accent: #5b9bf5`, blue-tinted glow only.
  - `body[data-app="prumo"]` → emerald ramp (`--bg`, `--surface`, `--surface-raised`,
    `--hairline`, `--text`, `--text-secondary`, `--text-muted`, `--accent`), Barlow headings.
- [x] Append the shared component styles. Use `transform`/`opacity` only for animation.
- [x] Style range inputs for both WebKit and Firefox on dark surfaces, 44 px hit area.
- [x] Verify: open the existing SYMO page in Edge headless and confirm no visual regression
  (`msedge --headless --screenshot`), and that CSS has balanced braces
  (`python -c "print(open('styles.css').read().count('{') == open('styles.css').read().count('}'))"`).
- [x] Commit.

### Task 3: Home as a three-app portal

**Files:**
- Modify: `index.html` (hero, showcase, catalog, support, footer)

**Interfaces:**
- Consumes: classes from Task 2, assets from Task 1.
- Produces: catalog rows linking to `/simplegrid/`, `/prumo/`, `/symo/`.

- [x] Rewrite hero kicker/title/sub: studio-level, three apps, no SYMO-only claim.
- [x] Replace the showcase panel content with Prumo: icon, `shot-result.png`, facts
  (`4` vistas, `14+` pontos, `PDF` laudo, `Offline`), badge `2.0 · em breve`, actions
  `Detalhes` → `prumo/` and `Google Play` → posture listing.
- [x] Update catalog head to `3 aplicativos` and add two rows:
  - Prumo — `com.diegobezerra.posture` — `Android 7.0+ · Gratuito com anúncios` — badge `2.0 em breve`.
  - Simple Grid — `com.diegobezerra.simplegrid` — `Android 7.0+ · Gratuito com anúncios`.
  - Keep SYMO row.
- [x] Update nav (Prumo, Simple Grid, SYMO; `Apps` and `Suporte` stay `.nav-link-secondary`)
  and footer links to all three.
- [x] Update the support panel copy to cover purchases, reports and privacy for all apps.
- [x] Verify: `Invoke-WebRequest http://localhost:8000/` contains `prumo/`, `simplegrid/`,
  `com.diegobezerra.posture`, and both Play package ids.
- [x] Commit.

### Task 4: Simple Grid product page

**Files:**
- Create: `simplegrid/index.html`

**Interfaces:**
- Consumes: `simplegrid/assets/*`, Task 2 classes.
- Produces: page at `/simplegrid/`; CTA to the Simple Grid package.

- [x] Header with `data-app="simplegrid"`, nav current page, privacy link, back to portal.
- [x] Hero: icon, `com.diegobezerra.simplegrid`, headline, sub, Play CTA + privacy button,
  spec strip (`1–50%`, `1–3`, `8`, `0`).
- [x] Interactive demo:
  - Stage with `reference.webp`, a CSS grid overlay whose line count derives from cell size.
  - Controls: cell size 1–50 (%), thickness 1–3, opacity 10–100 (%), four color swatches +
    native color input, B&W toggle, reset.
  - Live readout `Grade 8×11 · 12%`.
  - Pointer/keyboard native inputs; no JS dependency for layout.
- [x] Feature grid with 8 cards from the store copy (uniform opacity, B&W, zoom/pan,
  full-res export, private picker, saved preferences, portrait/landscape, 8 languages).
- [x] 3-step "Como usar" + technical panel + repeated Play CTA + privacy link.
- [x] Verify: page returns 200, contains both `Simple Grid` and `Grade Simples`, and the
  demo grid element renders at 360 px without horizontal scroll.
- [x] Commit.

### Task 5: Prumo product page

**Files:**
- Create: `prumo/index.html`

**Interfaces:**
- Consumes: `prumo/assets/*`, Task 2 classes.
- Produces: page at `/prumo/`; CTA to the live posture listing with the 2.0 note.

- [x] Header with `data-app="prumo"`, Prumo symbol + wordmark, current page nav.
- [x] Hero: lockup, package, "Postura, medida com clareza", sub, Play CTA + privacy button,
  badge `2.0 · em breve`, note that Prumo is the evolution of Posture Maker.
- [x] Interactive demo:
  - `model-front.jpg` in a stage, vertical reference axis, two draggable shoulder handles.
  - Live shoulder inclination in degrees (one decimal, `pt-BR` comma) and classification:
    `< 2°` Normal, `2–4°` Moderado, `> 4°` Grave.
  - Reset; arrow keys move the focused handle; guard against zero distance / NaN.
- [x] Screenshot tabs (Editor, Resultado, Comparação) with real images and accessible labels.
- [x] Feature list (patients/history, 4 views + loupe, measures, PDF, comparison, on-device AI,
  privacy), disclaimer block, technical panel, repeated CTA + rename note.
- [x] Verify: page returns 200, contains `Prumo`, the posture package id, `2.0 em breve`, and
  `Não é um dispositivo médico`; demo math returns `0,0°` when handles are level.
- [x] Commit.

### Task 6: SEO, sitemap and redirects

**Files:**
- Create: `sitemap.xml`
- Modify: `robots.txt`, `vercel.json`

- [x] Add canonical, Open Graph (`og:title`, `og:description`, `og:image`, `og:url`,
  `og:type=website`) to all three pages.
- [x] Add `SoftwareApplication` JSON-LD to `/simplegrid/` and `/prumo/` with name, package,
  operatingSystem `Android`, applicationCategory, offers price `0`.
- [x] Add hosted policies at `/simplegrid/privacy-policy.html` and `/prumo/privacy-policy.html`
  (PT-BR + EN, updated from the previous Google Sites text) and link them from every catalog row,
  product page, footer and nav.
- [x] Add `sitemap.xml` with `/`, `/simplegrid/`, `/prumo/`, `/symo/` and all three policies.
- [x] Add `Sitemap: https://diegobezerradev.vercel.app/sitemap.xml` to `robots.txt`.
- [x] Add a permanent redirect `/posturemaker/` → `/prumo/` in `vercel.json` (old links).
- [x] Verify: every URL in the sitemap returns 200 locally; JSON-LD parses with
  `python -c "import json..."` after extracting the script.
- [x] Commit.

### Task 7: Full verification and preview deploy

**Files:** none.

- [x] `python -m http.server 8000` from the repo root; request every page and asset, assert 200.
- [x] Check every internal `href` and `src` resolves (small Python crawler over the three pages).
- [x] Capture desktop (1440×900) and mobile (390×844) screenshots with Edge headless for
  `/`, `/simplegrid/`, `/prumo/`; inspect for overflow and contrast.
- [x] Confirm `prefers-reduced-motion` path and keyboard operation of both demos.
- [x] Push branch `site/prumo-simplegrid`; report the Vercel preview URL.
- [ ] After human approval, merge to `main`.
