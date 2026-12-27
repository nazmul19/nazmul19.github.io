# GrowStack

Single-page static website for [growstack.tech](https://growstack.tech), hosted on **GitHub Pages** (`nazmul19.github.io`).

## Structure

- `index.html` — self-contained single-page site (HTML, CSS, inline SVG favicon/mark, and small JS helper for WhatsApp/email links)
- `CNAME` — custom domain (`growstack.tech`)
- `.github/workflows/deploy-pages.yml` — publishes `index.html`, `.nojekyll`, and `CNAME` to the `gh-pages` branch on every push to `master` / `main`

## Local preview

Open `index.html` directly in a browser, or serve the folder with any static server.

## Deploy to GitHub Pages

1. In GitHub: **Settings → Pages → Build and deployment → Source**: **Deploy from a branch** → **`gh-pages`** / **`/` (root)**.
2. Custom domain: `growstack.tech`.
3. Every push to `master` / `main` updates `gh-pages` via [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml).
