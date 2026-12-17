# IQC Tools

Incoming quality control tools for ideaForge (YETI Flight Trial), built as plain web pages. They run entirely in the browser: there is no server, no build step and no database.

**Live site:** https://jayanthvt.github.io/IQCTools/

## The three tools

| Tool | File | What it is for |
|---|---|---|
| **Dimensional Inspection Report** | `index.html` | Reads the PO, invoice and drawing, finds the dimensions on the drawing, balloons them, checks measured readings against tolerances and produces the dimensional inspection report. |
| **Incoming Visual Inspection (IGI) Report** | `visual-inspection.html` | Reads the PO and invoice to fill the receiving details and item rows, runs the 9-point visual checklist, records observations and photos, and produces the visual inspection report. |
| **Calibration Tracker** | `calibration-tracker.html` | Keeps a register of measuring instruments, works out each calibration due date, and flags what is overdue or due within 30 days. |

The three pages share the same look and link to each other from the top bar. The Dimensional tool is the home page (`index.html`).

### 1. Dimensional Inspection Report (`index.html`)

Five steps, shown one at a time:

1. **Source documents.** Add the PO, invoice and drawing (PDF or image). Text PDFs are read directly. A scan or photo of a PO, invoice or drawing can be read with the **Read with OCR** button.
2. **Report header.** Supplier, PO number, invoice number, part name, drawing number, material and similar fields, filled from the documents and always editable. A small tag on each field shows where the value came from.
3. **Drawing and dimension schedule.** Dimensions found on the drawing are listed as rows. Each row has a particular (length, diameter, radius and so on), an instrument and its ID, a tolerance and the readings for each piece. Rows are ballooned on the drawing. A reading outside tolerance is marked red.
4. **Photos.**
5. **Disposition and sign-off.**

Other behaviour worth knowing:

- Up to 6 pieces go on one page of the report. More pieces continue on extra sheets, and the column-title row repeats on every continuation page.
- Tolerances follow the drawing note, with an ISO 2768 / IS 2102 general-tolerance fallback.
- Typing a number in a row's number box inserts that row at that position, so a missed dimension can be added later without breaking the numbering.
- Exports: PDF (through the browser's print dialog, A4 portrait) and Excel.
- **Save record** downloads a copy of the whole report as a file, and **Load record** reads it back.

### 2. Incoming Visual Inspection Report (`visual-inspection.html`)

Six steps plus a preview:

1. **Source documents.** PO and invoice (PDF, or a scan or photo read with OCR).
2. **Company and receiving details.** Includes the inward serial number, which is never filled in automatically. A hint shows the last number used in this browser.
3. **Items received.** One card per item: part number, description, drawing number, revision, quantity received and inspected, unit, batch, serial and acceptance status. Quantities read from an invoice are the shipped quantity: count what actually arrived.
4. **Visual inspection checklist.** Nine check points. Nothing is pre-marked, so a point cannot pass by default. A Not Ok point needs a finding in Remarks.
5. **Observations and photos.** Non-conformance rows, plus photos that can be linked to an observation.
6. **Approval and authorization.** Inspector name, date and a drawn signature, with an optional second signatory.

The preview matches the layout of the company's IGI report. Exports are PDF and Excel. The export file name follows `{inward date}_Logistics_{project}_{supplier}_Materials_IGI_Report_F`.

### 3. Calibration Tracker (`calibration-tracker.html`)

Four tabs:

- **Overview.** Counts of overdue, due soon, in calibration and out of service instruments, a needs-action list and a 12-month chart of what falls due.
- **Instruments.** The register: search, filter, sort, add or edit an instrument and log calibrations with lab, certificate number and result.
- **Reminders.** The reminder window (default 30 days), a calendar file (.ics) with an alert on each due date, a daily browser notification when the page is opened, and a summary you can copy or email.
- **Import / Export.** Excel, CSV and a JSON backup.

Rules it applies:

- A calibration is valid through its due date and overdue from the next day.
- Status order: retired, not required, out of service, at lab, failed latest calibration, overdue, due soon, in calibration, no due date.
- Logging a calibration as adjusted or failed adds a note to review earlier measurements (ISO 9001:2015 clause 7.1.5.2). The wording comes from a secondary summary of the standard and should be confirmed against your quality manual.

**Excel layout.** Import and export use the columns of the company's *Calibration Master List* (25 columns, in the same order): instruments that need calibration go on the **Calibration Master List** sheet and the rest on **Other**. Every sheet with a MET Number column is read. Rows with no MET number (the Other sheet) are numbered OTH-001, OTH-002 and so on. *Next Due Date (Auto)* and *Calibration Status* are worked out by the tracker and not read back. The export also has a Dashboard sheet and a Calibration history sheet.

## How the pages fit together

```
index.html  <-->  visual-inspection.html  <-->  calibration-tracker.html
 (home)             (top-bar links)               (top-bar links)
```

- Each page lists the others in a `modules` list inside its `CFG` block (the tracker and the visual page) or as buttons in its top bar (the Dimensional tool). If a file is renamed, update those links.
- The pages do not share code: each is a single self-contained file with its own CSS and JavaScript. This keeps them easy to host and to copy, at the cost of some repeated code (helpers, the top bar, the Excel export).
- Instrument numbers connect the tools. The Dimensional tool uses instrument IDs such as `IF/MET/001`, which are the same MET numbers kept in the calibration tracker. The tracker is not yet connected to the reports (see *Ideas for later*).

## Repository layout

```
index.html                 Dimensional Inspection Report (home page)
visual-inspection.html     Incoming Visual Inspection (IGI) Report
calibration-tracker.html   Calibration Tracker
manifest.webmanifest       Makes the site installable as an app
icons/                     App icons (ideaForge logo with a "Quality" tag)
README.md                  This file
```

Each HTML file has the same inner structure:

- `<style>`: all CSS. Colours are the `:root` variables at the top.
- HTML: the page and its dialogs.
- `<script id="core">`: settings (`CFG`), the reading and calculation logic and the report layout. This part has no dependence on the page, so it is where the rules live.
- `<script id="app">`: the page behaviour: events, rendering, saving, exporting.

## Settings you are likely to change

Everything shop-specific is in the `CFG` block at the top of each file's script.

| File | What is in `CFG` |
|---|---|
| `index.html` | Pieces per page and maximum pieces, default comment, inspection stages, list of particulars, instruments and their IDs, PO / drawing / material number patterns, title-block area of the drawing |
| `visual-inspection.html` | Storage keys, company and division defaults, commodity and unit lists, item statuses, dispositions, the 9 checklist points with their method and criteria, export file name pattern, limits on items, observations and photos |
| `calibration-tracker.html` | Storage key, reminder window (30 days), urgent window (7 days), default interval (12 months), instrument categories, top-bar links |

The company logo is loaded from `chayan-idea.github.io/YETI-Flight-Trial` in all three files (`logoUrl`). If it cannot load, a text "ideaForge" mark is shown instead. Moving the logo into `icons/` and pointing `logoUrl` at it would remove that outside dependency.

## Where data is kept

Nothing is sent to a server. Everything is stored in the browser that is being used:

| Data | Where | Key / name |
|---|---|---|
| Dimensional report draft | localStorage | `yeti-qc-ir-draft-v1` |
| Dimensional report photos | IndexedDB | `yeti-qc` |
| Visual report draft and last inward number | localStorage | `iqc-visual-draft-v1`, `iqc-visual-last-inward` |
| Visual report photos | IndexedDB | `iqc-visual` |
| Calibration register | localStorage | `iqc-cal-register-v1` |

This means:

- A different browser, device or profile sees none of it.
- Clearing the browser's site data deletes it, and private windows do not keep it.
- The page opened from a folder is a different place from the live site, so it does not see the live site's data.
- Everything on `jayanthvt.github.io` shares one browser origin, so other pages hosted there could read this data. It holds instrument details and inspection records, not personal data, but nothing confidential should be stored in it.

To keep a copy: use **Save record** in the two inspection tools, and **Import / Export, Download backup** in the tracker. Uploaded PDFs and images are not kept between visits: add them again to re-read.

## Outside libraries

Loaded from a CDN when first needed, so an internet connection is required for these features. Everything else works offline once the page is open.

| Library | Used for | Where from |
|---|---|---|
| pdf.js 3.11.174 | Reading PDFs | cdnjs |
| ExcelJS 4.3.0 | Excel export, and Excel import in the tracker | cdnjs |
| Tesseract.js 5.1.1 and English data | OCR of scans and photos (about 8 MB the first time) | jsDelivr |

There is no service worker, so the app does not work offline.

## Hosting

The site is published from the `main` branch, root folder, using GitHub Pages. Pushing to `main` updates the live site within a minute or two (hard-refresh, or close and reopen the installed app, to see it). There is nothing to build.

To run it locally, serve the folder over http instead of opening the files directly, for example `python3 -m http.server` and then open `http://localhost:8000/`. Some features (notifications, installing as an app, the browser's storage) behave differently or are blocked when a page is opened straight from a folder.

## Install as an app

Open the live site in Chrome or Edge and click **Install app**. On iPhone or iPad, use Safari: Share, then Add to Home Screen. The app icon is the ideaForge logo with a "Quality" tag.

## Limits and things to check

- **Reading documents is a suggestion.** PDF and OCR reading depends on the layout. Every value is editable, and OCR values are marked "check". Always compare against the paper. OCR does not read handwriting.
- **Not tested on real equipment.** Opening the exported Excel files in Microsoft Excel itself, importing the calendar file into Outlook or Google Calendar, notifications on the live site, and the OCR on scans from other scanners or suppliers have not been checked.
- **Known gaps in the Dimensional tool.** The ISO 2768 linear table is also applied to angles and to measured weight rows (for example, 45° gets ±0.3° and 124.5 g gets ±0.5 g). Check the tolerance on those rows.
- **Not shared between people.** Each person has their own drafts and register. Moving to a shared register (a committed file or a small database) is a separate step.
- **Reminders need the page or a calendar.** A web page cannot send an email or notification while it is closed. The calendar file is the only reminder that works on its own.

## Ideas for later

1. In the inspection reports, warn when an instrument on a report was not in calibration on the inspection date, or is not in the register. The tracker already has the function that answers this (`validOn`).
2. Suggest gauges for a dimension by least count against its tolerance.
3. Read calibration certificate PDFs to fill the lab, certificate number and dates.
4. A scheduled job that emails the due list when nobody opens the page. This needs a shared copy of the register in the repository.
5. Move the logo and the shared code (top bar, Excel helpers) into files in the repository so that each fix is made once.
