# Artwork Tags

The public page is [Artwork Tags](https://assets.griffinarts.org/docs/documents/artwork-tags.html), maintained in `docs/documents/artwork-tags.md`. It has the print-ready PDFs and tips for filling in, printing, and cutting the tags. This page covers how to change the tags and rebuild those files.

## How it's built

Everything comes from one source page, `tags/artwork-tags.html`. It has two pages: the fronts, then the backs with the buyer's details. `script/build-tags` prints that page with headless Chrome to make the PDFs, then makes the proof and share images from the color PDF.

| File in `images/tags/` | Made from |
|---|---|
| `GAC Artwork Tags - Color.pdf` | `artwork-tags.html` |
| `GAC Artwork Tags - Grayscale.pdf` | `artwork-tags.html?mode=gray` |
| `GAC Artwork Tags - Color - No Cut Lines.pdf` | `artwork-tags.html?cuts=off` |
| `GAC Artwork Tags - proof.png` | Page 1 (fronts) of the color PDF |
| `GAC Artwork Tags - proof - back.png` | Page 2 (backs) of the color PDF |
| `artwork-tags-share.png` | Page 1 of the color PDF, as a 1200x630 link preview |

Don't edit the files in `images/tags/` by hand. The next build overwrites them.

## Requirements

- Google Chrome
- poppler: `brew install poppler`
- ImageMagick: `brew install imagemagick`

## Updating the tags

1. Edit `tags/artwork-tags.html`. The markup for one front (`tag`) and one back (`back`) is in the script at the bottom of the page, and the script repeats each 10 times.
2. Start the site with `bundle exec jekyll serve`. The page has to load from localhost so Adobe Fonts serves Rucksack.
3. Run `script/build-tags`. It rebuilds all three PDFs, the proof image, and the share image.
4. Open the new PDF and look it over. If you changed the layout, print a test sheet and cut one tag out.
5. Commit the source change and the rebuilt files together.

If the site runs on another port, pass its address:

```bash
script/build-tags http://localhost:4001
```

The script stops with an error in two cases:

- Rucksack didn't make it into the PDF. That usually means the local site isn't running.
- The PDF isn't exactly 2 pages, fronts then backs.

## Layout

The grid is 2 tags across and 5 down, each 3.5 × 2 in, with a 0.5 in margin at the top and bottom and 0.75 in at the sides. That matches standard 10-up business card sheets (Avery 5371 and similar), so the No Cut Lines PDF lines up with their perforations. Keep the tag size and the sheet margins as they are, or the perforated sheets stop lining up.

The margins are the same on opposite sides of the sheet, so the backs land behind their fronts whether the printer flips on the long edge or the short edge. Keep the grid centered if you change it. Only the front gets cut lines, so a back that prints slightly off never shows doubled lines.

The logo is 1.25 in wide, the print minimum for the horizontal logo in the [logo usage guidelines](https://assets.griffinarts.org/docs/logos/usage-guidelines.html). Don't make it smaller.

## Previewing changes

Open http://localhost:4000/tags/artwork-tags.html to check a change in the browser before you build. Add `?mode=gray` for the grayscale version or `?cuts=off` to hide the cut lines.
