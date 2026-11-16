# Documentation Pages

The asset library is only useful if people can find and understand the files. Documentation pages live under `docs/` and are rendered by the Just the Docs theme.

## Existing pages

| Page | File | Purpose |
|---|---|---|
| Logos | `docs/logos/index.md` | Logo category landing page and basic selection guidance |
| Color Logos | `docs/logos/color.md` | Download table for color variants |
| Grayscale Logos | `docs/logos/grayscale.md` | Download table for grayscale variants |
| Logo Usage Guidelines | `docs/logos/usage-guidelines.md` | Approved configurations, colors, and usage standards |
| Web Color Palette | `docs/colors.md` | Web colors and copyable swatches |
| Letterhead | `docs/letterhead.md` | Letterhead downloads, printing tips, and layout specs |

## Add a page

Create a Markdown file under `docs/`:

```markdown
---
layout: default
title: Photography
nav_order: 5
---

# Photography

Describe what belongs here and link to approved files.
```

Use a `parent:` field when the page belongs under an existing category:

```yaml
parent: Logos
nav_order: 3
```

Use `has_children: true` on a category landing page when it has child pages. Keep `nav_order` values intentional so the sidebar remains easy to scan.

## Catalog page checklist

For each asset entry, include:

- A useful preview where the format supports it.
- The exact display name.
- The file format.
- A working download link.
- A short note about intended use when it is not obvious.

## Markdown and Liquid

Use Markdown for headings, paragraphs, lists, links, and tables. Use Jekyll's `{% link %}` tag for internal navigation when linking to a known Markdown page, because Jekyll can validate and generate the correct URL:

```liquid
[Color logos]({% link docs/logos/color.md %})
```

Do not paste generated `_site/` HTML into `docs/`. Edit the source Markdown instead.
