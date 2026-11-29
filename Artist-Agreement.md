# Artist Agreement

The public page is [Artist Agreement](https://assets.griffinarts.org/docs/documents/artist-agreement.html), maintained in `docs/documents/artist-agreement.md`. It has the print-ready PDFs, a summary of the terms, and printing tips. This page covers how to change the agreement and rebuild those files.

## How it's built

Everything comes from one source page, `agreements/artist-agreement.html`. `script/build-agreements` prints that page with headless Chrome to make the PDFs, then makes the proof and share images from the color PDF.

| File in `images/agreements/` | Made from |
|---|---|
| `GAC Art Show Artist Agreement - Color.pdf` | `artist-agreement.html` |
| `GAC Art Show Artist Agreement - Grayscale.pdf` | `artist-agreement.html?mode=gray` |
| `GAC Art Show Artist Agreement - proof.png` | The color PDF |
| `artist-agreement-share.png` | The color PDF, as a 1200x630 link preview |

Don't edit the files in `images/agreements/` by hand. The next build overwrites them.

## Requirements

- Google Chrome
- poppler: `brew install poppler`
- ImageMagick: `brew install imagemagick`

## Updating it for another show

1. Open `agreements/artist-agreement.html`. The show's name, date, and place are in one marked block near the top of the page body (`<p class="show">`). Change them there.
2. Start the site with `bundle exec jekyll serve`. The page has to load from localhost so Adobe Fonts serves Rucksack.
3. Run `script/build-agreements`. It rebuilds both PDFs, the proof image, and the share image.
4. Open the new PDF and look it over. If you changed the layout, print a test page too.
5. Update the show name and date in `docs/documents/artist-agreement.md`, in the intro and in the share image's alt text.
6. Commit the source change and the rebuilt files together.

If the site runs on another port, pass its address:

```bash
script/build-agreements http://localhost:4001
```

## Changing the terms

The terms are the numbered list in `artist-agreement.html`. The public page repeats them in its Terms table, so change both.

The agreement has to stay on one sheet, and the page is nearly full. If you add text, make room by shortening another term or trimming the row height of the pieces table (`td { height }` in the page's styles).

The script stops with an error in two cases:

- Rucksack didn't make it into the PDF. That usually means the local site isn't running.
- The agreement runs past one page.

## Previewing changes

Open http://localhost:4000/agreements/artist-agreement.html to check a change in the browser before you build. Add `?mode=gray` to see the grayscale version.
