# Printing guide

A printed card should measure **2.50 × 3.50 in (63.5 × 88.9 mm)**. The program exports pages at
exactly that size; the rest depends on printing at 100% scale. Ten minutes with the calibration
page saves paper and ink.

![A Letter page as exported: nine invented cards with bleed and cut marks](media/screenshot-printed-page.png)

## 1. Calibrate once per printer

1. Open **Print Sheet** (F9) and click **Calibration Page…**. Save the PDF and open it.
2. Print it at **Actual size** or **100%**. Turn off *Fit to page*, *Shrink oversized pages* and
   any similar option. These are in the print dialog of your PDF viewer.
3. Measure an outlined card on the paper with a ruler. It must be 2.50 × 3.50 in (63.5 × 88.9 mm).
4. If it is not, the scale is being changed by the PDF viewer or the printer driver. Fix it there
   (look for *Scale*, *Fit*, *Borderless* or *Zoom* settings), not in this program, and print the
   page again.

## 2. Set up the sheet

In the **Print Sheet** panel:

| Setting | Choices | What it does |
| --- | --- | --- |
| **Paper** | Letter, A4 | Nine cards fit on either |
| **Quality** | 300 DPI (standard), 600 DPI (fine, slower) | 300 DPI is plenty for home printers |
| **Bleed** | None, 1/16 in (1.6 mm), 1/8 in (3.2 mm) | Extends each card's border outwards, so a slightly off cut does not leave a white edge |
| **Margin** | 0.125 to 1 in | Space kept clear at the paper edges. Raise it if your printer cuts off the marks; fewer cards may then fit |
| **Cut marks** | On, off | Short lines at the card corners to cut along |

**Copies to print**, in the card list, sets how many of each card go on the sheet. The panel shows
each page as it will print and says how many pages there are.

## 3. Export

- **Export PDF…** makes one file with every page. This is the usual choice for home printing.
- **Export Page Images…** makes one PNG per page.
- **Export Card Images…** makes one PNG per card, for a print service that wants single cards.

A progress bar shows the export. You can keep working, or click **Cancel**; a cancelled export
leaves no file behind. If a card has a problem that would print wrongly, the export stops before
writing anything, lists the cards to fix and selects the first one.

## 4. Print and cut

1. Open the PDF and print at **Actual size (100%)**, as you did for the calibration page.
2. Use the paper size you chose in the panel. Plain paper is fine for testing; heavier paper or
   card stock feels better in a sleeve.
3. Cut along the marks with a paper trimmer or a steel ruler and a sharp knife. With bleed turned
   on, cut on the marks, not on the edge of the printed colour.

## If the print is wrong

| What you see | Likely cause | What to do |
| --- | --- | --- |
| Cards are slightly too small or too large | The viewer or driver scaled the page | Print at Actual size (100%); repeat the calibration page |
| Cut marks or card edges are cut off | The printer cannot print that close to the edge | Raise **Margin** |
| White slivers at card edges after cutting | Small cutting errors | Turn on **Bleed** |
| Pictures look soft | The artwork is too small | Use a larger picture; the Problems list names the cards |
| Colours differ from the screen | Screens and printers show colour differently | Try your printer's photo or best-quality mode, and print one page before the whole deck |

Printer accuracy varies. If the calibration page measures correctly, your cards will too. Still stuck?
[Open a printing issue](https://github.com/ParanoidAndroid404/Proxy-Card-Generator/issues/new/choose)
with your printer model, paper size and the size you measured.
