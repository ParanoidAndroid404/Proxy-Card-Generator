# User guide

The same guide is inside the program: **Help › User Guide**. **Help › Getting Started** (F1) shows a
five-step introduction, and **Help › Open Sample Project** opens six finished example cards.

## The window

- **Cards** (left): every card in the project, with a thumbnail. Click to select one; Ctrl-click or
  Shift-click to select several. Drag cards to change their order. Search, filter and sort at the
  top. A card shown in red with ⚠ has a problem that would print wrongly.
- **Card editor** (middle): the selected card's text and appearance. Click a section title to fold it away.
- **Preview** (middle right): the card exactly as it will print. **Problems**, below it, lists
  anything to fix; click a problem to jump to its field.
- **Print Sheet** (right, F9): the pages as they will print, the paper and quality settings, and
  the export buttons.

Drag the dividers between panels to resize them. The layout is remembered.

## Making a card

1. Type the **Name**, then build the **Cost** with the symbol buttons, or type it, for example `{2}{RED}`.
2. Fill in **Supertypes**, **Card type** and **Subtypes**, the **Rules** text and, if you like, **Flavor** text.
3. If the card has stats, enter **Attack | health**. Leave both empty for none. Add the **Artist**
   name if you want it printed.
4. Under **Appearance**, choose the **Frame template**, the **Frame colors** (Automatic follows the
   cost), the **Art box** (short shows the frame around the picture; full width runs the picture edge
   to edge), the **Box shape** and the **Font**.

### Writing rules text

| Type this | To get |
| --- | --- |
| `{2}`, `{X}`, `{RED}`, `{STAR}`, `{USE}` | A symbol ([full list](#symbols)) |
| `{{` and `}}` | A literal `{` or `}` |
| `<i>text</i>` | Italic text |
| `(text in parentheses)` | Italic reminder text, when *Italicize reminder text in parentheses* is ticked |
| Enter | A new paragraph |

A symbol has to open and close on the same line. If something is not understood (an unknown
symbol, a missing brace), the text is shown as typed and the Problems list explains what to fix.
Text shrinks to fit its box; if it still does not fit, the Problems list says so before you print.

## Artwork

- Click **Choose…** under *Artwork*, or drag a picture from File Explorer onto the preview or the window.
- Supported pictures: PNG, JPEG, WebP, TIFF, BMP and GIF.
- In the preview, drag the picture to move it and scroll over it to zoom. **Rotate** and **Reset**
  are under *Artwork*.
- Use pictures that are large enough. The Problems list warns when a picture would print soft
  (below about 300 DPI at the size you chose).

## Working on many cards

- **Add to Sheet & New Card** keeps the current card and starts the next one with the same template.
- **Duplicate** (Ctrl+D) copies the selected cards. **Copies to print** sets how many of each card
  go on the sheet.
- **Changing many cards:** select them (Ctrl-click, Shift-click, or Ctrl+A in the list), then
  change anything under *Appearance*, or the number of copies. Values that differ show as *mixed*.
  One Undo (Ctrl+Z) reverses the whole change.
- Right-click the list for Duplicate, Remove and Template.

## Many cards from a table

Keep your cards in any spreadsheet, with one card per row, and save it as **CSV**.

1. **File › Import Cards from Table (CSV)** (Ctrl+Shift+I), or drag the `.csv` file onto the window.
2. Click **Open Table…**. Every row shows its result; rows with a problem are left out and say why.
3. Click **Add Cards**. The cards are added after the current card, with its template unless the
   table names another. One Undo removes them all.

The first row names the columns. Only `name` is needed, order does not matter, and other columns
are ignored:

| Column | What it holds |
| --- | --- |
| `name` | The card's name |
| `cost` | Symbols, such as `{2}{RED}`, or simply `2 RED` |
| `supertypes`, `type`, `subtypes` | The type line |
| `text`, `flavor` | The text. Line breaks inside a cell are kept |
| `attack`, `health` | The two stats |
| `artist` | The artist credit |
| `artwork` | A picture file: a full path, or a path relative to the table's folder |
| `copies` | How many to print |
| `template` | A frame template's name, such as `Crystal` |
| `colors` | Frame colors, such as `Teal` or `Red, Blue` |
| `art box` | `short` or `full` |

**Save an Example…** in the same window writes a small table to start from.

## Symbols

Built in: any whole number (`{0}`, `{1}`, `{12}`), `{X}`, `{Y}`, `{Z}`, the colors `{RED}`,
`{AMBER}`, `{GREEN}`, `{TEAL}`, `{BLUE}`, `{VIOLET}` and `{SLATE}`, and the icons `{STAR}`,
`{HEART}`, `{SHIELD}`, `{COIN}`, `{BOLT}` and `{USE}`. What they mean is up to your game.

**File › Symbols** installs a symbol pack of your own: a folder or zip with an SVG picture for each
symbol and a `manifest.json` that names them. Symbols your pack lacks are drawn with the built-in ones.

## Printing

See the [printing guide](printing-guide.md). In short: print the **Calibration Page** once, check
it with a ruler, then **Export PDF…** from the Print Sheet panel and print at **Actual size (100%)**.

## Saving and recovery

- **Save** (Ctrl+S) and **Save As**. Project files end in `.pcgproj`; a
  package (`.pcgpack`) also holds the pictures. **Open Recent** is in the
  File menu, and you can double-click a project file to open it (installed version).
- A recovery copy of your work is saved every minute. After a crash or power cut, the program
  offers to restore it when it next starts.
- **Undo** and **Redo** (Ctrl+Z, Ctrl+Y) cover everything, including bulk changes and imports.

## Fonts, symbols and templates

- **Font:** the list includes the fonts installed on your computer. **Add…** adds a `.ttf` or
  `.otf` file you may use. If a project is opened on a computer that lacks its font, the cards
  use the standard font and a warning says so.
- **Symbols:** see [Symbols](#symbols) below.
- **Templates:** **Add…**, next to *Frame template*, makes a template from your own background picture.

## Look and layout

**View › Theme** switches between Light, Dark and Follow Windows. **View** also has zoom
(Ctrl+= / Ctrl+- / Ctrl+0) and **Show Guides** (Ctrl+G), which marks the trim edge, the safe area
for text, and the art and rules boxes.

## Where things are kept

| What | Where |
| --- | --- |
| Projects and exports | *Documents\Proxy Card Generator*, unless you save elsewhere |
| Settings, recovery files, logs, added fonts, templates and symbol packs | *%LOCALAPPDATA%\ProxyCardGenerator* (paste that into File Explorer's address bar) |

Uninstalling removes the program only; these folders stay.
