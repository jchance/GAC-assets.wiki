# Adding Assets

## Before adding a file

Confirm that:

- The Griffin Arts Council owns or has permission to use the file.
- It is the best available source version.
- The filename is descriptive and stable.
- The file is not a duplicate of an existing asset.
- The asset belongs in this repository rather than in private working files.

Do not commit passwords, API keys, private client files, draft artwork that is not approved for distribution, or personal information.

## Choose the folder

Most current assets belong in `images/logos/`. If a future category is needed, create a clearly named folder under `images/` and document it on a corresponding page in `docs/`.

## Naming convention

Use readable names that describe the mark and variation:

```text
Arts Council Logo - Color Horizontal.svg
Arts Council Logo - Grayscale G-logo.ai
```

Keep the existing naming pattern when adding a related variation. Be consistent about `Color`/`Grayscale`, `Horizontal`/`Stacked`/`G-Logo`, and file extensions.

## Add and document a file

1. Copy the file into the appropriate `images/` folder.
2. Update the matching catalog page in `docs/`.
3. Include a preview when practical.
4. Add a download link with the exact path.
5. Preview locally and test the download link.
6. Commit and push, or open a pull request.

Example catalog entry:

```markdown
| Arts Council Logo - Color Horizontal.svg | SVG | [Download](/images/logos/Arts%20Council%20Logo%20-%20Color%20Horizontal.svg) |
```

When a filename contains spaces, URL-encode them as `%20` in manually written links. Existing pages use paths with spaces; preserve the repository's current style when editing nearby content and verify the link locally.

## Replacing an asset

If a file is being replaced without changing its purpose, keeping the same filename prevents existing links from breaking. Check the old and new dimensions, transparency, colors, and visual appearance before committing.

If the replacement is a new variation, keep the old approved file unless the organization has explicitly decided to retire it. Update every catalog page that references it.

## File size and format

- Prefer SVG for logos and vector artwork.
- Keep editable Illustrator (`.ai`) and print-ready PDF files when they are approved source assets.
- Use PNG for transparency or raster delivery.
- Use JPG only when transparency is not needed.
- Avoid unnecessarily huge files; optimize copies without changing the approved artwork.
