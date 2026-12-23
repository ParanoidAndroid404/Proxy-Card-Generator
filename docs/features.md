# Features

Everything on this page is in the current release. Ideas that are not built yet are in the
[roadmap](../ROADMAP.md), not here.

## Card design

- Live preview that matches the printed result.
- Name, cost, supertypes, card type, subtypes, rules text, flavor text, two stats, artist credit.
- Costs built with symbol buttons or typed in braces, such as `{2}{RED}`.
- Built-in symbols: numbers, three variables, seven colors and six icons, drawn for this program.
- Symbols inside rules text, italics with `<i>…</i>`, and optional automatic italics for reminder
  text in parentheses.
- Text that shrinks to fit its box, with a warning when it cannot fit.
- A **Problems** list for each card: pictures too small to print sharply, text that does not
  fit, unknown symbols and more. Clicking a problem goes to its field.
- Guides for the trim edge, the safe area for text, and the art and rules boxes.

## Artwork

- Your own pictures: PNG, JPEG, WebP, TIFF, BMP and GIF.
- Drag to move, scroll to zoom, rotate, reset.
- Two art box sizes: short (the frame shows around the picture) and full width.

## Frames and style

- Ten built-in frames: Plain, Stoneworks, Engraved, Brushed Metal, Gilded, Filigree, Radiant,
  Crystal, Arcane and Knotwork. All were drawn for this program.
- Frame colors chosen automatically from the cost, or by hand.
- Four box shapes: square, rounded, angled and pill.
- Fonts: Source Serif 4 is included; any font installed on your computer can be used, and you
  can add `.ttf` and `.otf` files.
- Make a frame template from your own background picture.
- You can install a symbol pack of your own.

## Decks

- Card list with thumbnails, search, filters and sorting; drag to reorder.
- Select several cards and change their appearance or number of copies together.
- Duplicate, remove, and set how many copies of each card to print.
- Undo and redo for every change, including bulk changes and imports.

## Cards from a table

- Import a CSV or TSV file saved from any spreadsheet, one card per row.
- Columns for the name, cost, type line, text, stats, artist, artwork file, copies, template,
  frame colors and art box.
- A result for every row before anything is added; problems are explained.
- An example table to start from.

## Printing and export

- Nine cards per page on Letter or A4, at exact card size (2.50 × 3.50 in).
- 300 or 600 DPI; bleed of 1/16 in or 1/8 in; adjustable margins; cut marks.
- Export a PDF, one PNG per page, or one PNG per card.
- Exports run in the background with a progress bar and Cancel. A cancelled export leaves no file.
- A calibration page for checking your printer's scale.

## Projects and safety

- Save and open projects; recent projects list; double-click a project file to open it.
- A recovery copy every minute, offered back after a crash or power cut.
- Files are written safely: an interrupted save does not damage the previous version.
- A sample project with six invented cards.

## Program

- Light and dark themes, or follow Windows.

  ![The dark theme](media/screenshot-dark.png)

- Installer that needs no administrator rights, and a portable zip.
- Never connects to the internet. No account, advertising or telemetry.

## Known limits

- Windows only (10 and 11, 64-bit). Tested on Windows 10 (version 22H2). On Windows 11, installing, the built-in self-test, opening the window and uninstalling were checked on a clean ARM machine; the full test run has only been done on Windows 10.
- One card layout. Cards have one face; two-sided cards are not supported.
- The symbols, colors and card layout are fixed; you can replace the symbols' pictures.
- Right-to-left and complex scripts are not shaped correctly in card text.
- Fonts are not stored inside project files; a project opened on another computer needs the same
  fonts installed, or it falls back to the standard font with a warning.
- The program is not code-signed, so Windows SmartScreen warns the first time it runs.
- There is no automatic update. Watch this repository's releases for new versions.
