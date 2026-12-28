# ACME Docs

Source for the ACME developer documentation site, published with GitHub Pages.

- Published from `site/` by `.github/workflows/pages.yml` (Actions `deploy-pages`).
- Landing page: `site/index.html`
- Custom 404: `site/404.html`
- Styling: `site/assets/style.css`

## Local preview

```bash
python3 -m http.server 8000 --directory site
```

## Editing

Add Markdown notes under `docs/` and generated static pages under `site/`. Keep links relative so
they work under `https://codecruncher972.github.io/acme-docs/`.
