---
title: DWG from a newer version won't open in older CAD software
description: Older CAD software cannot read a newer DWG format. Read the version ID in the file's first 6 bytes, then pick one of three fixes.
key: newer-dwg-version
locale: en
slug: open-newer-dwg-version
date: "2026-12-18"
cluster: open:version-mismatch
tags:
  - open
  - format
  - versions
facts:
  - oda-dwg-version-ids
tool: home
faq:
  - q: Can I open a newer DWG in my older program without asking the sender?
    a: Not in the older program itself, because it has no way to read a format it predates. You can view, measure and plot the file to PDF in our browser viewer, but to edit it in your own program you need a copy saved in an older format.
  - q: Can your viewer save the file as an older DWG version?
    a: No. The viewer opens drawings only. It does not edit them, does not save DWG or DXF and does not convert between DWG versions. It can export a vector PDF.
  - q: How do I find out which DWG version my program supports?
    a: Read the version ID of a file your program opens without complaint and compare it with the one it refuses. The ID of the working file is the version to ask the sender for.
  - q: Will a DXF always open in older software?
    a: Not always. A DXF is also saved in a specific version, so ask for the same older version you would ask for in DWG.
---

# How do I open a DWG from a newer version in older software?

Your CAD program says the drawing was created with a newer version and refuses to open it, or a colleague can't open the file you sent. In most cases the file is perfectly fine. It was simply saved in a format the older program was never taught to read.

There are three ways out: ask the sender to save it in an older DWG version, ask for a DXF in an older version, or open the file in a viewer that reads the newer format. First, check which version you are dealing with. It is a quick test and it removes the guesswork.

## Why older software can't read a newer DWG

DWG does not change with every release of every program. The format has changed a limited number of times, and each change got its own version ID. A program only knows the IDs that existed when it was released. When it meets a newer one, it has no instructions for reading that file, so it stops with an error.

The other direction usually works: newer software reads older files. That is why the problem almost always appears when someone with current software sends a drawing to someone with an older program.

## DWG version IDs

The first 6 bytes of every DWG file are a version ID written as plain text. This is what each one means:

| ID in the file | Format version |
|---|---|
| AC1012 | R13 |
| AC1014 | R14 |
| AC1015 | R2000 |
| AC1018 | R2004 |
| AC1021 | R2007 |
| AC1024 | R2010 |
| AC1027 | R2013 |
| AC1032 | R2018 |

The format name is not the same as the year of the program that saved it. A recent program can still write a format whose name carries an earlier year. What counts is the ID inside the file, not what the sender says about their software.

## How to check the version yourself

**With a plain text editor (any system):**

1. Right-click the DWG file and open it with Notepad, TextEdit or another simple text editor.
2. Look at the very start of the first line. The first six characters are the ID, for example `AC1032`.
3. The rest of the file shows up as unreadable characters. That is normal: DWG is a binary file.
4. Close the editor **without saving**. Saving from a text editor can damage the drawing.

**With one command on macOS or Linux:**

```
head -c 6 drawing.dwg
```

**In PowerShell on Windows:**

```
Format-Hex .\drawing.dwg | Select-Object -First 1
```

PowerShell prints the first row of bytes with a text reading on the right. Look for a string starting with `AC10`.

Look the result up in the table. Then do the same with a drawing your program opens without trouble. That second ID tells you a format your program definitely understands, and it is the version to ask for.

## Fix 1: ask the sender to save an older DWG

This is the cleanest route if you need to keep editing the drawing. Be specific in your message, for example: "My software opens AC1027 (R2013) files. Could you save the drawing in that format?" Quoting the ID saves a round of emails, because nobody has to guess which program year matches which format.

Saving to an older format can simplify objects the older format has no place for. When the file arrives, look through it and check that nothing important has changed.

## Fix 2: ask for a DXF

DXF is an exchange format that many CAD programs read. It has the same catch as DWG: a DXF is also written in a specific version. If you ask for one, name the same older version you need. A DXF in the newest version can end with the same error message.

## Fix 3: open it here to view, measure or print

If you only need to look at the drawing, check a dimension or print it, you don't have to wait for the sender. Our [free DWG viewer](/) opens files in AC1032 (R2018) and every older format in the table. The file is read by GNU LibreDWG compiled to WebAssembly, on your own computer or phone. Nothing is uploaded, nothing is installed and there is no account.

In our test, a DWG 2018 (AC1032) smart home installation plan with multileaders, 88 dimensions, dynamic blocks with attributes and frozen layers opened in 3.5 s without errors.

With the file open you can:

- pan, zoom and fit the drawing to the screen,
- turn layers on and off,
- [measure lengths, angles and areas](/measure-dwg) with snapping to endpoints, midpoints and crossings,
- [save the drawing as a vector PDF](/dwg-to-pdf) at scale, on sheets from A4 to A0.

Text is drawn with an open font, osifont, so lettering can look slightly different from AutoCAD.

## What about a DWG converter to an older version, online?

Many people search for an online converter that turns a new DWG into an older one. Our viewer is not one: it does not edit the drawing, does not save DWG or DXF, and does not convert between versions. Saving to an older format has to happen in a program that writes DWG, which in practice usually means the sender's own CAD software.

Our opinion: before uploading a client's drawing to a converter run by a stranger, ask the sender. One email with the exact version ID is often faster, and the drawing never leaves the people who should have it.

## The version matches, but the file still won't open

Then the cause is somewhere else. The file may have been cut off during transfer, may have the wrong extension, or may not be a DWG at all. Our guide on [what to check when a DWG file won't open or looks empty](/guides/dwg-file-wont-open) goes through those cases. For other free ways to view a drawing, see [how to open a DWG file without AutoCAD](/open-dwg-without-autocad).

Our opinion: before looking for new software, read those six characters at the start of the file. Most of the time a short message to the sender with the right version ID solves it.
