# IQC Tools: integration guide for the host app's coding agent

Read this whole file before changing anything. It describes three finished, tested, standalone HTML tools (ideaForge incoming QC) and how to merge them into a larger suite that has a login and a choice between **V&V** and **QC**.

Companion file: `README.md` (what each tool does and its internal layout). This file covers only what matters for merging.

---

## 1. Ground rules (from the owner)

1. **Do not rewrite the tools.** They work and were tested. Wrap them, route to them, and add a thin storage/identity adapter. Edit inside them only at the small, named hook points listed below.
2. **One change at a time**, then check what it could have broken (navigation, storage, print, export). Do not bundle unrelated "improvements".
3. **Do not fix the known issues in section 12 unless asked.** Several behaviours that look like bugs are deliberate (section 11).
4. Show the owner screenshots of the merged result before any push. Do not push without being told.

---

## 2. What the product is

Three single-file, static web apps. No build step, no framework, no server, no backend, no login.

| File | Tool | Notes |
|---|---|---|
| `index.html` | Dimensional Inspection Report (home of the QC suite) | ~3,100 lines. Drawing/PO/invoice PDF reading, OCR, ISO 2768 tolerance, A4 print, Excel export |
| `visual-inspection.html` | Incoming Visual Inspection (IGI) report | ~2,150 lines. PO/invoice reading, OCR, checklist, photos, signature, A4 print, Excel |
| `calibration-tracker.html` | Calibration tracker / gauge register | ~1,600 lines. Due dates, reminders (.ics, notifications), Excel master-list import/export, backup JSON |
| `manifest.webmanifest`, `icons/` | PWA install metadata | See section 9 |

Each HTML file contains, in order: inline `<style>`, the markup, `<script id="core">` (the `CFG` settings block, pure logic, report layout) and `<script id="app">` (events, rendering, save, export).

Suggested grouping in the host: **QC** = all three tools. **V&V** = not part of this code (the host's own modules). The tools do not know about V&V.

---

## 3. How to embed: separate documents, never merge into one page

Each page declares top-level globals (`CFG`, `S`, `esc`, `squash`, `$`, `KEY`, `XL_URL` and many more) and styles bare elements (`input`, `button`, `table`, `body`) plus `:root` tokens. Putting two of them, or one of them plus the host UI, in one document causes name collisions and CSS leaks.

**Recommended: serve each file as its own route and load it in an `<iframe>`** inside the host shell, or open it as a full page.

* Iframe: give it `sandbox` only if you include `allow-scripts allow-same-origin allow-modals allow-downloads allow-popups allow-forms`. The tools use `confirm()`/`prompt()`, file downloads (`Blob` + `<a download>`), `window.print()`, `localStorage`, IndexedDB, file inputs, and in the tracker, Notifications and the clipboard. Missing any of these breaks a feature silently.
* Same-origin iframes are required for the storage adapter in section 5 (so the host can hand data to the frame).
* Printing: each page prints itself with `window.print()` and a `@page` A4 stylesheet; `.noprint` hides UI. Inside an iframe, `window.print()` prints the frame content, which works. Do not wrap the iframe in anything that adds headers to print output (use `@media print` to hide the host chrome).
* Do **not** copy the pages' scripts into one bundle or convert to React components as a first step. If a native rewrite is wanted later, treat these files as the specification and the tests in section 13 as the acceptance suite.

---

## 4. Navigation

Links are relative file names.

* `calibration-tracker.html` and `visual-inspection.html`: `CFG.modules` is an array `{id,label,href}` rendered as the top-bar `<nav id="mods">` (`aria-current` marks the active one). Current value:
  `qc → index.html`, `vis → visual-inspection.html`, `cal → calibration-tracker.html`.
* `index.html`: no `CFG.modules`. The top bar has two plain anchors, lines ~331 and ~332: `href="visual-inspection.html"` and `href="calibration-tracker.html"`. `index.html` itself is the "home".

To route under the host: change those hrefs (the two anchors, and `CFG.modules[*].href` in the two other files) to the host's routes, e.g. `/qc/dimensional`, `/qc/visual`, `/qc/calibration`. These are the only navigation edits needed. Alternatively hide the in-page navs and let the host shell provide the menu (empty `CFG.modules` hides nothing automatically; check how `#mods` renders and hide it with CSS or remove the container).

After changing, verify navigation in every direction (3 pages × other 2) and at 360 px width (no horizontal overflow).

---

## 5. Storage: the main integration hazard

Everything is stored in the **browser**, per origin, with no concept of a user. If several people log in on one browser, or the same person on another device, they see the same data (or none). Decide up front: (a) per-user namespacing of keys (simple, still local), or (b) server storage through an adapter.

### Keys in use

| Tool | Store | Key / name | Contents | Save point in code |
|---|---|---|---|---|
| Dimensional | localStorage | `yeti-qc-ir-draft-v1` | Report draft JSON (`v:1`), photos removed (only `photoN`) | `const KEY` (index.html ~1104); `save()` ~1188; clear ~2856 |
| Dimensional | IndexedDB db `yeti-qc`, store `kv`, key `photos` | | Report photos | ~2877–3110 |
| Visual | localStorage | `iqc-visual-draft-v1` (`CFG.storeKey`) | Report draft JSON | `const KEY = CFG.storeKey` ~1066 |
| Visual | localStorage | `iqc-visual-last-inward` (`CFG.lastInwardKey`) | Last inward serial no. (a hint only) | ~1420–1424 |
| Visual | IndexedDB db `iqc-visual`, store `kv` | | Photos | ~1624 |
| Calibration | localStorage | `iqc-cal-register-v1` (`CFG.storeKey`) | Whole register (see 6) | `loadStore` ~961, `save()` ~973; also `storage` event listener ~1590 |
| Calibration | localStorage | `iqc-cal-register-v1-probe` | Temporary write test, removed at once | ~976 |

Notes:
* The dimensional and visual tools keep a **single working draft** (one report at a time). Completed reports are saved/loaded by the user as JSON files (`Save record` / `Load record` buttons) and exported as PDF (print) or Excel. There is no report history in the app. If the host wants report history, add it in the host: capture the draft JSON at a "finalise" moment.
* Capacity: localStorage is about 5 MB for the whole origin. Photos are deliberately kept out of it for that reason.
* The tracker listens for the `storage` event, so changes made in another tab of the same origin refresh it.

### Recommended adapter (least invasive)

Make three kinds of keys user-specific by changing only the key strings and the IndexedDB names:

* `yeti-qc-ir-draft-v1` → `yeti-qc-ir-draft-v1:<userId>`
* `iqc-visual-draft-v1`, `iqc-visual-last-inward` → suffix `:<userId>` (or add the suffix to `CFG.storeKey`/`CFG.lastInwardKey` at load time)
* `iqc-cal-register-v1` → `…:<userId>` or, **better, a shared key per site/team**, because the calibration register is an organisation-wide asset list, not a personal one. Decide this with the owner. Multi-user editing of one shared register needs server storage (concurrent writes in different browsers will overwrite each other).
* IndexedDB names `yeti-qc` and `iqc-visual` → append `-<userId>`.
* Source the `userId` from the host session; inject it as a global before the page script runs (for an iframe, a query string such as `?u=<id>` or `window.name`; for same-origin, set `window.__IQC_USER__` from the parent before load). Keep the tools falling back to today's keys when no id is provided so they still run standalone.

For server storage later, replace the bodies of `save()`/`load`, the two IndexedDB helpers, and `loadStore`/`save` in the tracker with calls to the host API. Keep the JSON shapes in section 6 unchanged so the Save/Load-record files and Excel import stay compatible.

### Identity hooks

Names typed by hand today: dimensional `inspectedBy` / `approvedBy` and `sig.insp` / `sig.appr` (draft fields); visual `S.insp.name` (default blank) and optional `S.appr.name`; tracker has no user fields. After login, prefill `inspectedBy` / `S.insp.name` from the host profile at "new report" time (the `blank()` function in index.html ~1131 and the visual defaults ~884). Leave the field editable.

---

## 6. Data shapes

**Dimensional draft** (`blank()` in index.html): `{v:1, header:{partName, drawingNo, rev, supplier, poNo, invoiceNo, reportNo, stage, date, material}, hsrc:{}, qty, qtyTouched, cols, genTol, annex, photos:[], photosOn, photoPP, sig:{insp,appr}, rows:[…], disp:{acc,rej,snag,touched}, comments, inspectedBy, approvedBy}`. `cols` = pieces per table (max `CFG.maxCols` = 6). `CFG.maxPieces` = 30; beyond 6 pieces the report adds stacked tables of 6, piece numbers continue.

**Visual draft**: a normalised object with `insp:{name,date,sig}`, `appr:{on,label,name,date,sig}`, items, checklist, photos reference (see the normaliser around visual-inspection.html lines 880–925, which defines and sanitises every field; copy its field list from there rather than from this summary).

**Calibration register**: `{v:1, settings:{…}, items:[{id, no, name, …, cals:[{date,next,…}]}]}`. Item fields beyond the original model: `assetId, qty, cond, trace, how, appr, ver, calReq`. The file's `normalizeStore()` (~961) is the authority and repairs old or partial data.

**Calibration rules** (do not change): due date = latest calibration's `next`, else `due`, else date + interval. Valid **through** the due date; overdue the next day. "Due soon" window 30 days (urgent 7). Default interval 12 months. Status priority: retired, not required, out, lab, failed, overdue, soon, ok, no date. Function `validOn(item, iso)` answers "was this gauge in calibration on this date" and is **not yet wired** to the inspection reports; this is a good first cross-tool feature once merged (the instrument ID `IF/MET/xxx` in a dimensional report row can be checked against the register, if both live in the same store).

**Excel master list (tracker import/export)** follows the owner's *Calibration Master List (IFG Hanger)* layout, 25 columns in this order: Sl. No., Instrument Description, Instrument Category, MET Number, Product ID / Asset ID, Serial Number, Brand / Make, Model Number, Quantity, Department / Bin Owner, Location / Bin Number, Calibration Required (Yes/No), Last Calibration Date, Calibration Due Date, Next Due Date (Auto) (EDATE formula), Calibration Status, Calibration Vendor, Certificate Number, Calibration Frequency, Condition of Instrument, Remarks, Traceability (NABL / ISO), Internal / External Calibration, Approval Status, Verified By / Date. Sheets: "Calibration Master List" (calibration required = Yes), "Other" (= No; rows without a MET number get `OTH-001…`, and Sl. No. is that OTH number), plus Dashboard and Calibration history sheets (skipped on import). Frequency: Yearly = 12, Half-Yearly = 6, Quarterly = 3, Monthly = 1 months. Export status: ok/soon → Completed, overdue → Overdue, no date/out/lab → Pending, not required/retired → NA. The UI says **"MET no."**, not "Asset no." (deliberate). Do not alter this layout; the owner's real file round-trips with 0 changes (101 rows).

---

## 7. External dependencies (network)

| What | URL | Used by | Loaded |
|---|---|---|---|
| pdf.js 3.11.174 | `https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js` (worker URL derived from this script's URL) | dimensional, visual | at page load |
| ExcelJS 4.3.0 | `https://cdnjs.cloudflare.com/ajax/libs/exceljs/4.3.0/exceljs.min.js` (`XL_URL`) | all three | on first Excel use |
| Tesseract.js 5.1.1 + language data `@tesseract.js-data/eng@1.0.0/4.0.0_best_int` | `cdn.jsdelivr.net/npm/...` (`DOCOCR_JS`, `DOCOCR_LANG`, `OCR_JS`, `OCR_LANG`) | dimensional, visual | on first "Read with OCR" (about 8 MB) |
| ideaForge logo | `https://chayan-idea.github.io/YETI-Flight-Trial/assets/ideaforge-logo.png` (`CFG.logoUrl`, all three; text "ideaForge" fallback on error) | all | at load, and inside printed reports |

Actions for the host:
* If the host has a Content-Security-Policy, allow `cdnjs.cloudflare.com`, `cdn.jsdelivr.net`, `chayan-idea.github.io` (img), `blob:` and `data:`; Tesseract also needs `worker-src blob:` and WebAssembly (`'wasm-unsafe-eval'`).
* For an offline or locked-down network, vendor the libraries at the same versions into the host's static files and change the URL constants. Keep the versions; they were tested.
* The logo is hosted in another GitHub account's Pages site. Copy it into the host's assets and update `CFG.logoUrl` in the three files. This is recommended.

---

## 8. Styling

Each page defines its own tokens in `:root` (navy `--navy:#102f57` and friends) and styles bare elements. An iframe isolates this. If the host themes the tools, change the token values inside each page's `:root`, not the component rules. The printed A4 report layout (`@page`, `.rep-*` classes) must not be altered for theming.

---

## 9. PWA

`manifest.webmanifest` has `id/start_url/scope` set to `./`, `display: standalone`, theme `#102f57`, icons in `icons/` (192, 512, maskable 512, favicon, touch). Only `index.html` shows an Install button; there is **no service worker**, so the apps do not work offline. If the host is itself a PWA, remove or replace this manifest (two manifests with overlapping scope conflict) and rely on the host's. Notifications, install prompts and clipboard require **https** (or localhost).

---

## 10. Behaviour reference (so tests and agents don't misread it)

* Dimensional: typing a row number inserts the row at that number. "Delete all" clears rows. Particulars/Instrument use a custom combo (`data-combo`, `#combo`) that shows the whole list on arrow click. Auto-selection by text: a plain number gives Distance + Digital Vernier Caliper `IF/MET/001`; ⌀ gives Diameter; R gives Radius Gauge `IF/MET/010`; "Weight" gives weighing machine `IF/MET/025`. General tolerance fallback: ISO 2768 / IS 2102. Blue info boxes are closable.
* Reports: PDF = `window.print()`. Excel = ExcelJS, one tab per set of 6 pieces, images included.
* OCR: "Read with OCR" on PO and invoice cards (also JPG/PNG); values it fills are tagged "OCR · check" and must be checked by a person.
* Tracker reminders: `.ics` file, browser notification, text summary; backup JSON; read-only file mode when opened from a file.

---

## 11. Intentional choices. Do not "fix" these

* Dates are handled as plain `YYYY-MM-DD` days (UTC-day approach), not local timestamps.
* 6 pieces per table with stacked tables beyond that.
* The inward serial number is never auto-filled (only remembered as a hint).
* "MET no." naming; OTH numbering for non-calibrated items.
* Calibration is valid through the due date and overdue the next day.
* Extracted values are marked for checking rather than trusted.

---

## 12. Known limits and open issues (not fixed on purpose)

* ISO 2768 linear tolerance table is also applied to angle and measured-weight rows.
* PO auto-fill clamps piece quantity to 6 (`CFG.maxCols`), although the report supports up to 30.
* `findQty` in the dimensional page reads "10,500 Nos" as 500 (Indian digit grouping); the visual page's `QTY_RE` and `maxItems:60` have related limits.
* Tracker import silently cuts rows after 5,001.
* Logo and libraries load from the internet (section 7).
* localStorage shared by the whole origin (section 5); no multi-user concurrency.
* A separate audit file (`QUANTITY-AUDIT-findings.md`) exists; none of it is applied.
* **Not tested:** a real phone, real Microsoft Excel, real Outlook/Google Calendar, notifications on a live https site, the owner's real supplier documents, OCR on other scanners/suppliers, the 8 MB OCR download on a slow connection.

---

## 13. Suggested merge procedure and acceptance checks

1. Copy the three HTML files and `icons/` into the host's static area (for example `/qc/`). Keep file contents unchanged at first.
2. Serve them behind the host's login (route guard). Embed per section 3.
3. Change the navigation hrefs (section 4). Add the host's QC entry (V&V / QC chooser → QC menu → three tools).
4. Apply the storage adapter (section 5) and the identity prefill.
5. Localise external assets (section 7) and the manifest (section 9).
6. Re-test. At minimum:
   * Each page loads with no console errors; navigation works across all three.
   * Dimensional: PO + invoice + drawing PDF fill the header; 3, 6 and 14 pieces with 50 rows print as 2, 2 and 6 pages with column titles on every page; Excel export opens; draft survives a reload; photos survive a reload.
   * Visual: PO/invoice PDFs fill header and 3 items; checklist; 30 items + observations + photos + signature; PDF is 1 page (short) and 3 pages (long with photos); draft saves/loads.
   * Tracker: import the master-list xlsx, export, re-import shows all rows unchanged; due-soon/overdue status correct; reload keeps data; at 360 px no horizontal overflow.
   * Two different logins on one browser do not see each other's drafts (after the adapter).
   * Print preview of every report with the host chrome hidden.
7. The previous test rig used Playwright (headless Chromium), a local `http.server`, and routed the CDN URLs in section 7 to local npm copies (pdfjs-dist 3.11.174, exceljs 4.3.0, tesseract.js 5.1.1, @tesseract.js-data/eng 1.0.0). Recreate the same approach for repeatable, network-free runs.

---

## 14. Quick edit map

| Task | Where |
|---|---|
| Change nav links | index.html ~331–332; `CFG.modules` in visual-inspection.html ~458 and calibration-tracker.html ~457 |
| Change logo | `CFG.logoUrl` in index.html ~533, visual ~456, tracker ~455 |
| Change storage keys | index.html `KEY` ~1104 and IDB name ~2877; visual `CFG.storeKey`/`CFG.lastInwardKey` ~454–455 and IDB ~1624; tracker `CFG.storeKey` ~450 |
| Prefill inspector from login | `blank()` index.html ~1131; visual defaults ~884 |
| Pieces per report | `CFG.maxCols`, `CFG.maxPieces` in index.html |
| Reminder windows / default interval | `CFG` in calibration-tracker.html |
| CDN URLs | constants listed in section 7 |
