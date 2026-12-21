# padgeo.github.io

Personal portfolio, built with [Zola](https://www.getzola.org) (a Rust static site generator) and served at https://padgeo.dev.

## Develop

```bash
zola serve        # live-reloading preview at http://127.0.0.1:1111
zola build        # writes the site to public/
```

## Edit

- `zola.toml` – name, role, tagline, skills and contact links (`[extra]`)
- `content/_index.md` – the About text
- `content/projects/*.md` – one file per project (`weight` sets the order)
- `templates/` – Tera HTML templates
- `sass/style.scss` – styles (light/dark follow the system setting)
- `static/` – copied as-is (includes `CNAME` for the custom domain)

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds with Zola and
publishes to GitHub Pages. In the repo's **Settings → Pages**, set **Source** to
**GitHub Actions**.
