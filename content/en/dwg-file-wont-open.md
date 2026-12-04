---
title: "DWG file won't open or looks empty: what to check"
description: "Check the causes in order: wrong file type, a newer DWG version, a cut-off download, missing xrefs, and a drawing sitting off screen."
key: dwg-wont-open
locale: en
slug: dwg-file-wont-open
date: "2026-12-04"
cluster: open:troubleshooting
tags:
  - open
  - troubleshooting
facts:
  - oda-dwg-version-ids
  - oda-dwg-undocumented
  - libredwg-beta
tool: home
faq:
  - q: How can I tell which DWG version a file is without CAD software?
    a: Open a copy in a plain text editor and read the first six characters. AC1024 means R2010, AC1018 means R2004 and AC1032 means R2018.
  - q: Can you convert my DWG to an older version or to DXF?
    a: No. Our viewer displays, measures and prints to PDF, but it does not save DWG or DXF. Ask the person who sent the drawing to save an older version or a DXF from their CAD program.
  - q: Can the viewer repair a damaged file?
    a: No, we do not repair files. Download it again first and compare its size with the sender's copy, because a cut-off download looks exactly like a broken drawing.
  - q: Do you upload my file to find out what is wrong with it?
    a: No. GNU LibreDWG reads the drawing inside your browser, so the file never leaves your computer or phone. For the same reason we cannot see your errors or diagnose them for you.
  - q: Why does the text look different from what the architect sees?
    a: We draw text with the open font osifont because we do not publish or load SHX fonts. The words are the same, but letter shapes and widths can differ slightly.
---

# DWG file won't open, or opens empty: what to check

Most of the time the file is the problem, not the program. The usual reasons are a file that is not really a DWG, a version newer than the program understands, an incomplete download, missing external references and a drawing that sits outside the visible area. Work down the list below and stop when you find the cause. The order is our opinion from practice, not a statistic.

## Is it really a DWG file?

The extension proves nothing. The file may have been zipped, renamed or saved in another format. Checking takes a few steps:

1. Make a copy of the file.
2. Open the copy in a plain text editor.
3. Look at the first few characters.

A code such as AC1018 or AC1032 means a real DWG. The letters PK at the start mean a zip archive: extract it and open the drawing inside. Readable text with words like SECTION and HEADER is a DXF with the wrong name. Change the extension to .dxf and open it as a normal DXF (see our [DXF viewer](/dxf-viewer)).

A file ending in .bak is often a backup that CAD software leaves next to the drawing. Copy it, rename the copy to .dwg and try again. It may be older than the real drawing, so treat it as a fallback.

## Is the version newer than your program?

The first six bytes of a DWG are a version ID, the same code you just saw in the text editor:

| Code | Version |
|---|---|
| AC1012 | R13 |
| AC1014 | R14 |
| AC1015 | R2000 |
| AC1018 | R2004 |
| AC1021 | R2007 |
| AC1024 | R2010 |
| AC1027 | R2013 |
| AC1032 | R2018 |

An older program cannot open a file saved in a newer version, and the error message rarely says so plainly. Messages like "drawing file is not valid" or an "unknown error" often come down to this, or to one of the other causes on this page. The fix is on the sender's side: ask them to save the drawing as an older DWG version or as a DXF. We do not convert files between versions.

What about our viewer? It reads files with GNU LibreDWG, a free library that describes itself as being in beta development. A DWG 2018 (AC1032) smart home installation plan with multileaders, 88 dimensions, dynamic blocks with attributes and frozen layers opened for us in 3.5 s without errors. That is one file, not a guarantee: some advanced objects from recent versions may not show. The Open Design Alliance calls DWG undocumented and proprietary in its own published specification. In our opinion, that is why free tools always lag a little behind new versions. More on the format in [what is a DWG file](/guides/what-is-a-dwg-file).

## Is the file complete?

A cut-off file behaves in different ways: it does not open at all, it opens halfway, or the program reports a read error. Common causes are an interrupted download, a large attachment that the mail system rejected or replaced with a link that has since expired, and a cloud folder that has not finished syncing.

1. Compare the file size on your side with the size on the sender's side. Any difference means something is missing.
2. Download the file again.
3. If that does not help, ask for it to be sent again, zipped or as a download link.

Do not mistake slow opening for damage. On a phone, our viewer warns that files above 25 MB may take a while. Give it time before deciding something is wrong.

## Does the drawing use xrefs?

A drawing can pull in other files as external references (xrefs): an architectural base plan, a site map, a title block. If the sender sent only the main file, you see blank areas or labels with nothing they refer to.

To be honest: our viewer does not load xrefs, even if you have all the files on your disk. You have two options. Ask the sender to bind the references into the drawing before sending, so you get one self-contained file. Or ask for all the files and open each one separately, each in its own tab.

## The drawing is there, you just cannot see it

The file opened without an error, but the screen is blank or shows a single dot. Often the drawing is there, just not where you are looking.

1. Fit the drawing to the screen. Do this every time you open a file.
2. If you see a tiny smudge and something far away from it, one stray object sits a long way from the rest. Fitting includes both, so the real drawing becomes microscopic. Zoom in with the mouse wheel or a pinch where the lines are.
3. Open the layer panel and turn every layer on. A layer that is off or frozen is invisible, and in our viewer turning on a frozen layer also thaws it.
4. Some drawings keep the geometry in model space and the title block, notes and scale on a layout sheet with viewports. If you see geometry without a frame, or only a frame, ask the sender for a DXF or for a PDF printed from the layout. Open that PDF in a normal PDF reader; our viewer does not open PDFs.

## Boxes instead of text

DWG drawings often use SHX fonts. A program that lacks them shows boxes, question marks or nothing where the text should be. We do not publish or load SHX fonts, so we draw text with the open font osifont. You will usually see the words, but letters can look slightly different from AutoCAD.

If a dimension label is unreadable and the value matters, measure it yourself. Snapping to line ends and crossings works on the geometry, not the text ([measure distances in a DWG](/measure-dwg)). Check the unit first: in 2 of the 3 real drawings we tested, the file header declared the wrong one, which is why you can change it.

## If the program itself will not start

If a desktop viewer or another program shows a system error before any file is loaded, the problem is the installation, not your drawing. Our viewer needs no install: it runs in current Chrome, Safari, Firefox and Edge on Windows, macOS, Linux, iPhone, iPad and Android. For other options, see [how to open a DWG without AutoCAD](/open-dwg-without-autocad).

## Quick reference: symptom, cause, fix

| Symptom | Likely cause | What to do |
|---|---|---|
| PK at the start, or readable text | Zip archive or misnamed DXF | Extract it, or change the extension |
| Program rejects the file at once | Newer version | Ask for an older DWG or a DXF |
| Error partway, file smaller than the sender's | Incomplete download | Download again, ask for a zip or a link |
| Empty frames, no base plan | Missing xrefs | Ask for one file with references bound |
| Blank screen or a dot | Stray object far away, layers off | Fit to screen, zoom in, turn layers on |
| Boxes instead of letters | Missing SHX fonts | We use osifont; check dimensions by measuring |

Want to check the file without installing anything? [Open it in our DWG viewer](/). A library running in your browser reads the drawing, so nothing is uploaded.
