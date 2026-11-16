# Business Cards

The public page is [Business Cards](https://assets.griffinarts.org/docs/business-cards.html), maintained in `docs/business-cards.md`. It has the sample card, the back PDFs, ordering steps for MOO, and the print specs. This page covers how to make cards for board members and how to change the design.

## How it's built

Everything comes from one source page, `business-cards/card.html`. The person's name, title, email, and phone come from the URL, so the same page makes every card. `script/build-business-cards` prints it with headless Chrome, one side at a time. Then Ghostscript converts each side into the file MOO asks for:

- One page per file, 3.66 × 2.16 in: the 3.5 × 2 in card plus 0.08 in bleed
- CMYK, with the Coated GRACoL 2006 output intent
- Text turned into outlines
- PDF/X-1a, no crop marks

There are two backs, and they're the same for everyone. MOO prints more than one back design in a single order at no extra cost, so each person can order a mix.

| Back | QR code links to |
|---|---|
| Membership ("Become a member.") | https://griffinarts.org/membership |
| Sponsor ("Sponsor the arts.") | https://griffinarts.org/become-a-sponsor |

## Requirements

- Google Chrome
- Ghostscript, poppler, and ImageMagick: `brew install ghostscript poppler imagemagick`
- The Coated GRACoL 2006 ICC profile. Adobe's color profiles install it at `/Library/Application Support/Adobe/Color/Profiles/Recommended/CoatedGRACoL2006.icc`. If yours is somewhere else, set `GRACOL_ICC`:

  ```bash
  GRACOL_ICC=path/to/CoatedGRACoL2006.icc script/build-business-cards
  ```

- qrencode, only if you need a new QR code: `brew install qrencode`

## Making cards for board members

The board roster lives in `business-cards/roster.csv`. Git ignores it because it holds personal phone numbers, and the repository is public. Keep it on your own computer.

1. The first time, copy the example roster:

   ```bash
   cp business-cards/roster.example.csv business-cards/roster.csv
   ```

2. Add a row for each person. The columns are `name`, `title`, `email`, and `phone`. Leave `phone` empty to drop that line from the card.
3. Start the site with `bundle exec jekyll serve`. The card has to load from localhost so Adobe Fonts serves Rucksack.
4. Build everyone's cards, or just the people you name:

   ```bash
   script/build-business-cards
   script/build-business-cards "Jason Chance"
   ```

5. Send each person their proof and wait for an OK before anyone orders.

The files land in `business-cards/print/`, which git also ignores:

| File | Use |
|---|---|
| `<Name>/<Name> - Front.pdf` | Upload to MOO as the front |
| `<Name>/<Name> - proof.png` | The front and both backs with trim and safe-area lines, for the person to check |
| `Backs/Back - Membership.pdf` | Upload to MOO as a back |
| `Backs/Back - Sponsor.pdf` | Upload to MOO as a back |

If the site runs on another port, pass its address:

```bash
script/build-business-cards --base-url http://localhost:4001
```

## What the script checks

The script stops with an error if any of these go wrong:

- A name, email, or phone is too long for the card. A long name wraps to two lines on its own, but if it still doesn't fit, or an email is too long, shorten it in the roster.
- Rucksack didn't make it into the PDF. That usually means the local site isn't running.
- A file isn't one page at 3.66 × 2.16 in, or its TrimBox isn't the 3.5 × 2 in card.
- Live fonts are left in a MOO file. The text should all be outlines.

Ghostscript converts the brand colors through the GRACoL 2006 profile. They land within a few points of the CMYK values in the logo guidelines. Navy comes out a little richer (about C98 M85 Y42 K43 against C91 M77 Y41 K36).

## Updating the design

1. Edit `business-cards/card.html`.
2. Start the site with `bundle exec jekyll serve`.
3. Check the change in the browser. Open http://localhost:4000/business-cards/card.html?name=Your%20Name&back=all&guides to see the front and every back with the trim and safe-area lines.
4. Rebuild the sample files for the public page:

   ```bash
   script/build-business-cards --sample
   ```

   That rewrites the sample front, both backs, the proof, the preview image, and the 1200x630 link preview in `images/business-cards/`. Don't edit those by hand. The next build overwrites them.

5. Commit the source change and the rebuilt files together.
6. Rebuild everyone's cards from the roster and send out new proofs.

Text and the logo stay at least 0.1875 in inside the trim, which is well inside MOO's 0.08 in safe area. Keep new elements inside the blue dashed line on the proof.

## Previewing a card

`card.html` takes these query options:

- `name`, `title`, `email`, `phone`: the person's details
- `back=membership`, `back=sponsor`, or `back=plain` picks the back. `back=all` shows every back, and a comma list like `back=membership,sponsor` shows the ones you name. The default is `membership`.
- `side=front` or `side=back` prints one side only
- `guides` draws the bleed, trim, and safe-area lines

Opened with no `name`, the page shows a form so a board member can type their details and preview their own card. It's linked from the public page. Board members send their details to hello@griffinarts.org, and whoever keeps the roster builds their files.

## Changing a QR code

The QR codes are `images/business-cards/qr-membership.svg` and `qr-become-a-sponsor.svg`. If a link changes, make a new code, rebuild, and scan the printed proof with a phone before anyone orders:

```bash
qrencode -l M -m 4 -t SVG --svg-path --foreground=162B48 --background=FFFFFF \
  -o images/business-cards/qr-membership.svg "https://griffinarts.org/membership"
```

Use the real page address, not a short one. A link like griffinarts.org/membership makes a code no denser than a short URL would, and it never needs a redirect. Watch out for `/sponsors`: it's the sponsor list, not the page for becoming a sponsor.
