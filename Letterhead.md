# Letterhead

The public page is [Letterhead](https://assets.griffinarts.org/docs/letterhead.html), maintained in `docs/letterhead.md`. It has the Word templates, blank PDFs, printing tips, and layout specs. This page covers how to change and rebuild those files.

## How it's built

Everything comes from one source page, `letterhead/letterhead.html`. `script/build-letterhead` prints that page with headless Chrome to make the PDFs. Then it crops the header and footer out of each PDF at 600 dpi and places them in the Word templates. Because the Word header and footer are images, the templates look right on computers that don't have Rucksack installed.

| File in `images/letterhead/` | Made from |
|---|---|
| `Arts Council Letterhead - Color.pdf` | `letterhead.html` |
| `Arts Council Letterhead - Grayscale.pdf` | `letterhead.html?mode=gray` |
| `Arts Council Letterhead - Color.docx` | The color PDF |
| `Arts Council Letterhead - Grayscale.docx` | The grayscale PDF |
| `letterhead-preview.png` | `letterhead.html?sample` |
| `letterhead-share.png` | `letterhead.html?sample`, as a 1200x630 link preview |

Don't edit the files in `images/letterhead/` by hand. The next build overwrites them.

## Requirements

- Google Chrome
- poppler: `brew install poppler`
- ImageMagick: `brew install imagemagick`
- python-docx: `pip3 install python-docx`

If python-docx lives in a virtual environment, point the script at that Python:

```bash
PYTHON=path/to/venv/bin/python script/build-letterhead
```

## Updating the letterhead

1. Edit `letterhead/letterhead.html`.
2. Start the site with `bundle exec jekyll serve`. The page has to load from localhost so Adobe Fonts serves Rucksack.
3. Run `script/build-letterhead`. It rebuilds both PDFs, both Word templates, and the preview images.
4. Open the new PDF and one of the Word templates and look them over. If you changed the layout, print a test page too.
5. Commit the source change and the rebuilt files together.

If the site runs on another port, pass its address:

```bash
script/build-letterhead http://localhost:4001
```

The script stops with an error if Rucksack didn't make it into the PDF. That usually means the local site isn't running.

## Moving the header or footer

The Word templates crop the header and footer from fixed boxes in `script/letterhead_docx.py` (`HEADER_BOX` and `FOOTER_BOX`, in inches), and the body margins are set there too. If you move anything in `letterhead.html`, update those numbers to match. Otherwise the Word header or footer gets cut off.

## Previewing changes

`letterhead.html` takes two query options:

- `?mode=gray` shows the grayscale version.
- `?sample` fills the page with a sample letter.

Open http://localhost:4000/letterhead/letterhead.html?sample to check a change in the browser before you build.
