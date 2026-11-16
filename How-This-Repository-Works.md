# How This Repository Works

This is a documentation site around a file library. It is not the main Griffin Arts Council website and it does not contain the site's events, posts, or supporter records.

## Folder map

```text
images/             Downloadable logos and other brand assets
  logos/            Color, grayscale, and source logo files
  letterhead/       Letterhead PDFs and Word templates (built by script/build-letterhead)
docs/               Catalog and usage-guidance pages
  logos/            Logo catalog and usage pages
letterhead/         Letterhead print source (letterhead.html)
script/             Build scripts, such as build-letterhead
_layouts/           Just the Docs page templates
_includes/          Theme customizations
_sass/              Site styling
.github/workflows/  GitHub Pages deployment workflow
_config.yml         Jekyll and theme configuration
index.md            Asset-site homepage
```

## Two things must stay in sync

Adding a file to `images/` makes it downloadable, but it does not automatically make it easy to find. For every new asset:

1. Add the file to the appropriate folder.
2. Add it to the relevant catalog page under `docs/`.
3. Include its format, intended use, and any important background or sizing notes.

## Jekyll basics

- **Front matter** is the YAML block between `---` lines at the top of a Markdown page.
- **Markdown** is the readable text format used for documentation.
- **Liquid** is the template syntax used for links and theme features, such as `{% link docs/colors.md %}`.
- **`_site/`**, if generated locally, is output and should never be edited or committed.

## Important files

- `_config.yml` sets the site title, domain, theme, logo, search, and exclusions.
- `index.md` defines the landing page and category links.
- `docs/logos/index.md` is the logo category landing page.
- `docs/logos/color.md` catalogs color variants.
- `docs/logos/grayscale.md` catalogs grayscale variants.
- `docs/logos/usage-guidelines.md` contains the current usage guidance.
- `docs/colors.md` documents the web palette and demonstrates the color-copy plugin.
- `.github/workflows/deploy.yml` builds and deploys on pushes to `main`.
