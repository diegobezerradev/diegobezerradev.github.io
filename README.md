# DSB Studio — developer site

Official website for DSB Studio Android apps: product pages, privacy policies and support.

Live at [diegobezerradev.vercel.app](https://diegobezerradev.vercel.app).

## Structure

```
index.html                     Studio portal and app catalog
styles.css                     Shared design system and demos
prumo/                         Prumo product page + privacy policy
simplegrid/                    Simple Grid product page + privacy policy
symo/                          SYMO product page + privacy policy
shootsheet/                    ShootSheet product page + privacy policy
danceflow/                     DanceFlow product page + privacy policy
app-ads.txt                    Authorized ad sellers (root requirement)
sitemap.xml, robots.txt        SEO
```

## Local preview

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

Pushes to `main` deploy to Vercel and GitHub Pages. No build step or dependencies.
