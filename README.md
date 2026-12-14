# IQC Tool

Incoming quality control: dimensional inspection reports, built in the browser.

**Live:** https://jayanthvt.github.io/IQCTools/

## What it does
1. Reads the purchase order, invoice and drawing (PDF or image) to fill the report header.
2. Detects dimensions on the drawing, balloons them and checks readings against tolerances.
3. Attaches photos, records disposition and signatures.
4. Exports to PDF or Excel.

Uploaded files are processed in the browser and are not sent to a server.
Drafts are kept in the browser; use **Save record** to keep a copy.

## Visual inspection
`visual-inspection.html` produces the Incoming Visual Inspection (IGI) report: it reads the supplier's PO and invoice PDFs to fill the header and item rows, has the 9-point checklist, observations, photos and sign-off, and exports PDF and Excel. It opens from the **Visual inspection** button in the top bar. The draft is kept in the browser.

## Calibration tracker
`calibration-tracker.html` keeps a register of measuring instruments, flags calibrations that are overdue or due within 30 days, and exports reminders (.ics), Excel, CSV and a JSON backup. It opens from the **Calibration tracker** button in the top bar. Its Excel import and export use the columns of the Calibration Master List (Calibration Master List and Other sheets). The register is stored in the browser only; use Import / Export, Backup to keep a copy.

## Install as an app
Open the live site in Chrome or Edge and click **Install app**. On iPhone or iPad, use Safari: Share, then Add to Home Screen.

## Editing
Everything is in `index.html`. Shop settings (instruments, stages, part-number patterns,
default comment) are in `CFG`.

An internet connection is needed to load the PDF, Excel and OCR libraries.
