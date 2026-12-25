---
title: "Print a DWG to Scale: 1:50 or 1:100 on Paper"
description: "How to print a DWG at a true 1:50 or 1:100 scale: pick the sheet, check the unit in the file, export a PDF and print it without shrinking."
key: print-to-scale
locale: en
slug: print-dwg-to-scale
date: "2026-12-25"
cluster: convert:print-scale
tags:
  - print
  - pdf
  - convert
facts: []
tool: dwgToPdf
faq:
  - q: Can I print a DWG file without installing CAD software?
    a: Yes. Open the file in the browser, save a vector PDF at the scale you need and print that PDF like any other document. The drawing is read on your own device and is never uploaded.
  - q: What sheet do I need for a house plan at 1:50?
    a: Usually A3 or A2, depending on the size of the building and how far the dimensions extend beyond it. Divide the real width and depth by 50, compare the result with the sheet and confirm it in the preview.
  - q: How do I print a DWG in black and white?
    a: Choose black and white instead of colours in the PDF panel before you download. Pale layer colours then print as solid black lines.
  - q: Can I save the DWG as a JPG or PNG instead?
    a: "Not with this viewer: it exports PDF only. For printing to scale, PDF is the better choice anyway, because it carries a real page size and its lines stay sharp."
  - q: Will the print look exactly like it does in AutoCAD?
    a: Not necessarily. We draw text with the open font osifont, so lettering can look slightly different, and content from external references is not loaded.
---

# How to print a DWG to scale at 1:50 or 1:100

Open the drawing in the [free DWG viewer](/), measure one length you already know, then choose a window, a sheet and a fixed scale in the PDF panel. Print the finished PDF at its actual size, with every "fit to page" option switched off. The file is read in your browser and never uploaded.

Two things commonly ruin the scale: a wrong unit inside the file, and a printer that quietly shrinks the page. Both are easy to catch.

## What 1:50 means on paper

A scale tells you how many real millimetres one millimetre on the sheet stands for. At 1:50, one millimetre on paper is 50 mm in the building, so a metre of wall is 20 mm long on the print. At 1:100, the same metre is 10 mm long.

That is why a builder can put a ruler on the sheet and read a distance nobody wrote down. It only works if the scale is real.

## Which sheet fits which scale

Divide the real size by the scale number to get the size on paper. Take a ground floor plan of 12 by 10 m as an example:

| Scale | Plan on paper | Smallest sheet that fits |
|---|---|---|
| 1:100 | 120 × 100 mm | A4 (210 × 297 mm) or Letter |
| 1:50 | 240 × 200 mm | A3 (297 × 420 mm), too big for A4 or Letter |
| 1:20 | 600 × 500 mm | A1 (594 × 841 mm) |

Leave room for margins, the title block and dimension lines outside the walls. As a rule of thumb, 1:100 is enough to discuss a layout, while 1:50 is more comfortable for checking walls and openings on site.

## Why "fit to sheet" is not a scale you can use

Fit to sheet stretches or shrinks the drawing until it fills the page. The result might be 1:63.7, a ratio that no scale ruler has and nobody on site will guess. Use it to show what a drawing looks like, but choose a fixed scale for anything that will be measured.

## Check the unit in the file first

The scale is calculated from the unit declared in the file header, a setting called INSUNITS. That declaration is often wrong. In 2 of the 3 real drawings we tested, it did not match the drawing: one declared millimetres and was drawn in centimetres, the other declared inches and was metric.

Before you print:

1. Find a dimension the designer wrote on the drawing, such as the length of an outside wall.
2. [Measure that wall in the DWG](/measure-dwg) by clicking both ends. The cursor snaps to the ends of the lines.
3. Compare the reading, in the unit the file declares, with the written dimension.

If they match, use the scale you want. If they do not, shift the scale by the same factor.

For example, a file declares millimetres but was drawn in centimetres. Every length is then treated as ten times too short, and a 1:50 print comes out ten times too small. Choose 1:5 to get a true 1:50, or 1:10 to get a true 1:100. If the reading is too large instead, the scale number has to go up.

A mix-up between inches and metric units does not give such a round factor, so a fixed scale may not correct it exactly. Check that print with a ruler before anyone relies on it.

## Print the DWG to a scaled PDF, step by step

1. **Open the file.** Drop the DWG or DXF into the viewer. If nothing appears, see [what to check when a DWG won't open](/guides/dwg-file-wont-open).
2. **Turn off layers you do not need.** Whatever is hidden stays out of the way on paper.
3. **Choose the area.** In the PDF panel, pick the whole drawing, the current view or a window. A window drawn around one floor plan is usually best, because many files hold several drawings side by side.
4. **Choose the sheet.** Sizes run from A4 to A0, plus Letter. Set the orientation to auto, portrait or landscape.
5. **Set a fixed scale.** Pick 1:50 or 1:100, or the corrected value if the unit check showed a mismatch.
6. **Choose black and white.** Yellow or light grey lines that look fine on screen can almost vanish on white paper.
7. **Pick one of the three line widths.** Thinner lines keep a dense 1:100 plan readable. A thicker setting can suit 1:50.
8. **Read the preview.** If a warning says the drawing will be clipped, part of it falls outside the sheet. Take a larger sheet, change the orientation, pick a smaller window or split the plan over two prints.
9. **Download the PDF.** It is a vector file, so lines stay sharp when you zoom in. The page on [converting DWG to PDF](/dwg-to-pdf) covers the export in more detail.

## Print the PDF without the printer shrinking it

A correct PDF can still come out at the wrong scale. Print dialogs often resize the page to fit inside the printer's margins, and the difference is hard to see by eye.

1. Find the page size or scaling setting in the print dialog.
2. Select "Actual size", "No scaling" or a scale of one hundred percent. The wording varies.
3. Switch off "Fit", "Shrink oversized pages" and similar options.
4. Load the same paper size you chose in the PDF panel. An A3 page sent to A4 paper will be either shrunk or cut off.
5. Put a ruler on a dimension written on the drawing. One metre should measure 20 mm at 1:50 and 10 mm at 1:100.

Do the ruler check before you hand the sheet over. If you use a print shop for A2 or larger, tell them explicitly to print at actual size with no scaling.

## What this print will not do

The viewer shows, measures and exports drawings, but it does not edit them. If a dimension is wrong or a wall has moved, the designer has to correct the file. External references (xrefs) are not loaded, so parts stored in separate files will be missing from the print.

If this is a house plan you have just received and you want to look around before printing, start with [opening the DWG your architect sent](/guides/architect-sent-dwg-file).
