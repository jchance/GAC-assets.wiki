# Colors

The live color reference is [Web Color Palette](https://assets.griffinarts.org/colors), maintained in `docs/colors.md`.

## Current brand colors

| Name | Hex |
|---|---|
| Navy | `#0D2B45` |
| Teal | `#2BB3B1` |
| Coral | `#FF7A59` |
| Amber | `#FFC857` |

The logo usage page also records production-oriented color values, including RGB, CMYK, and Pantone references. Treat the approved source guidance as authoritative for print work.

## Extended web colors

The web palette includes blue, green, purple, orange, red, rose, gray, and lime accents for digital hierarchy, event badges, notifications, and categories.

Maintain sufficient contrast for text and interactive controls. The current documentation calls out WCAG AA's 4.5:1 minimum contrast target for normal text.

## Editing the palette page

`docs/colors.md` uses the `color_copy` Jekyll plugin to render clickable color swatches. Keep the existing Liquid tag structure when changing a color:

```liquid
{% color_copy '#2BB3B1', swatch %}
```

After editing, run a local build and confirm that the swatches and copied values still render.
