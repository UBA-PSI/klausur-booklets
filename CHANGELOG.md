# Changelog

All notable changes to this project will be documented in this file.

## [1.9.4] - 2026-12-26

- [FIXED] **MBZ Modifier: crafted backups could touch files outside the working folder**: A specially crafted `.mbz` file could use a chain of symbolic links to empty a file outside the temporary folder while it was being modified. Such archives are now rejected with an error message (tar 8.1.10). Backups exported by Moodle are not affected. If you open `.mbz` files from other people, please update.
- [IMPROVED] **Security updates**: Electron 44.13.3 with Chromium 152.0.7977.169 and Node.js 24.24.0. The shipped dependencies have no known vulnerabilities at release time.

## [1.9.3] - 2026-10-30

- [IMPROVED] **Security updates**: Electron 44.10.0 with Chromium 152.0.7977.169 and Node.js 24.22.1. This Node.js version contains the security fixes of October 21, including the Brotli decoder fix (CVE-2026-111497). The Booklet Tool does not decode Brotli data and makes no network requests, so it was not exposed in practice. The shipped dependencies have no known vulnerabilities at release time.

## [1.9.2] - 2026-10-23

- [IMPROVED] **Security updates**: Electron 44.8.0 with Chromium 152.0.7977.167 and Node.js 24.22.0. The shipped dependencies have no known vulnerabilities at release time. The Node.js security fixes of October 21 (24.22.1) are not yet available in any Electron release; they mostly affect TLS and DNS, which the Booklet Tool does not use because it makes no network requests.
- [IMPROVED] **Cleanup**: Removed the deprecated Python MBZ command-line script. Use the MBZ Modifier in the app instead.

## [1.9.1] - 2026-10-07

- [FIXED] **Built-in PDF renderer (PDFium)**: The built-in renderer failed on every PDF submission with "Unable to render PDF after 7 attempts"; only image submissions were converted. The page size was read incorrectly, which crashed the renderer. PDF submissions now convert without Ghostscript again. Ghostscript remains the recommended renderer.
- [FIXED] **macOS on Intel**: The app crashed at startup on Intel Macs because the image library was only bundled for Apple silicon. The universal build now contains both variants.
- [FIXED] **macOS package contents**: The macOS package contained the entire development folder instead of only the files the app needs. It now ships only the app itself, which also cuts the download size roughly in half.
- [IMPROVED] **Security updates**: Electron 44 (Electron 39 is end-of-life), sharp 0.35.5 (libvips/libheif fixes for image and HEIC parsing), tar, adm-zip, csv-parse, and PDFium 2.1.13. The shipped dependencies have no known vulnerabilities at release time.
- [IMPROVED] **Instructor guide**: The recommended Moodle setup now comes first, in the README quick start and in both instructor guides: create a booklet section with placeholder assignments, export only that section as `.mbz`, adjust it in the MBZ Modifier, delete the placeholders, and restore with "merge". Manual setup and reusing an old backup are described as alternatives.
- [IMPROVED] **Cleanup**: Removed the broken command-line script `bin/modify-mbz-js` and unused dependencies. Use the MBZ Modifier in the app instead.

## [1.9.0] - 2026-07-22

- [NEW] **Email-based name splitting**: In Automatic name detection mode, the first/last name split is now derived from the email address in the Moodle Grading Worksheet CSV (pattern `firstname.lastname@…`, multi-part names joined with hyphens) and verified against the folder name. This correctly handles multi-word last names (e.g. "Bin Ayaz") and multi-word first names, falling back to the heuristic (last word = last name) only when the address does not follow the pattern. Hints are matched by name as well as by ID, so a CSV in a single page folder covers students on all pages.
- [NEW] **Sort order in the HTML report**: `summary.html` now lists students in print order with a "Print Position" and "Name Source" column. Entries whose name split could not be confirmed against a CSV email address are highlighted, so they can be double-checked quickly.
- [NEW] **Live Grading Worksheet CSV status**: The hint label below the action buttons now reflects the actual state of the input folder (CSV found in N of M page folders / no usable CSV / no folder selected), using the same wording as the Settings dialog. The input folder is re-checked every 2 seconds while idle.
- [NEW] **Ghostscript pre-flight warning**: Before a conversion starts without Ghostscript (PDFium selected, or Ghostscript selected but not found), a prominent dialog explains the consequences and shows platform-specific installation steps, with "Open Settings" and "Continue Without Ghostscript" options.
- [NEW] **Submission file name cleanup**: File names from student submissions that break on Windows (trailing spaces or dots, spaces inside the extension, characters invalid in Windows file names) are automatically renamed before conversion. Previously, names like `scan.pdf ` were silently skipped as unsupported.
- [IMPROVED] **Partial CSV coverage warning**: When Grading Worksheet CSVs are missing in some page folders but no name collisions were detected, the pre-check dialog is now informational instead of blocking, explains that only same-name collision resolution is affected (not the sort order), and offers "Continue Anyway".
- [IMPROVED] **Copy log button**: The Process Log copy button now has a text label and clear "Copied!" feedback.
- [IMPROVED] **UI sizing**: Larger log windows (relative to the window height) and wider More Info / sort-order help dialogs.
- [FIXED] **ILIAS name source labeling**: Folder patterns with explicit FIRSTNAME/LASTNAME parts are no longer labeled "heuristic" in `sort-order.txt` and the report — their names come directly from the folder name (source `folder`).
- [FIXED] **Re-entrant start clicks**: Action buttons are disabled before the renderer pre-flight check, preventing a double start while the check or its dialog is pending.

## [1.8.0] - 2026-04-17

- [NEW] **ILIAS Exercise Creator**: New tool for generating ILIAS exercise import ZIPs, complementing the existing MBZ Modifier for Moodle. Configure assignment units, deadlines, and metadata in one place and export a ready-to-import ZIP for your ILIAS course.
- [NEW] **Calendar-based deadline editor**: Single vertical calendar with click-to-set start dates and per-assignment deadlines, shared with the MBZ Modifier for a consistent UX across both creators.
- [NEW] **Weekly bulk generation**: Generate a full series of recurring assignments (e.g., weekly page submissions) in one step, with automatic date progression.
- [NEW] **Template import**: Import an existing ILIAS exercise export as a template — preserves your course's grading scheme and settings while replacing names and dates.
- [NEW] **Post-save import instructions**: After saving the ZIP, the tool shows the exact ILIAS menu path for importing the exercise, so instructors don't have to hunt through the ILIAS UI.
- [IMPROVED] **Shared calendar controller**: Extracted `VerticalCalendarController` is now used by both MBZ and ILIAS creators, with a documented instance contract and runtime validation. ILIAS-specific calendar styles are scoped to `#ilias-creator-view` (no more `!important` overrides).
- [IMPROVED] **XSS hardening**: `sanitizeHtml` now strips inline `style` attributes and blocks `javascript:` / `data:` URIs on `formaction` and `xlink:href`.
- [IMPROVED] **Test coverage**: Added XML well-formedness tests covering ampersands, quotes, and brackets in all generated ILIAS XMLs.
- [FIXED] **MBZ Modifier error messages now visible**: When loading an MBZ file without activities (or any parse error), the error message was written to a DOM element inside a hidden container, so users saw nothing happen. The status message area has been moved out of the hidden Generate section and is now visible during all phases (parse, save, errors).
- [FIXED] **Deadline snap on generate**: Times entered in the deadline input but not committed via blur (e.g., typed and then "Generate" clicked directly) are now snapped to the 5-minute grid before timestamp computation, so the generated ZIP matches what the preview showed.
- [FIXED] **End-of-day deadline rollover**: `snapToFiveMinutes` now clamps to 23:55 instead of wrapping to 00:00 of the next day, preventing deadlines from silently shifting a day earlier.
- [IMPROVED] **CET/CEST documentation**: The intentional hardcoded timezone (Bamberg local) is now documented with cross-references between frontend and backend timezone helpers.

## [1.7.0] - 2026-03-02

- [NEW] **Name detection modes**: New settings card (Moodle only) with three modes for determining first/last name from folder names: *Automatic* (gradebook columns → email heuristic → fallback), *Registration list* (CSV with separate name columns), and *Heuristic only* (last word = last name).
- [NEW] **sort-order.txt**: After conversion, a tab-separated `sort-order.txt` is written to the output directory listing each student's detected last/first name and source. Editable before merging – manual corrections are applied during the merge step.
- [NEW] **Refresh sort-order.txt**: A link below the action buttons (visible in Moodle registration-list mode) regenerates `sort-order.txt` from existing `processed_files.json` data without re-converting pages. Useful after changing the registration list CSV or name detection mode.
- [NEW] **Registration list validation**: When selecting a registration list CSV in Settings, the file is validated immediately. A status indicator shows the number of entries, detected delimiter, and sample names – or an error if columns are missing.
- [NEW] **CSV delimiter autodetection**: Registration list CSVs and grading worksheet CSVs now auto-detect whether the delimiter is a semicolon or comma. Previously, semicolon-separated CSVs (common in European locales) were silently misparsed.
- [NEW] **Gradebook name columns**: When the Moodle grading worksheet CSV contains separate first name/last name columns, these are used directly for name splitting instead of heuristics.
- [NEW] **Email-based name hints**: For students with hyphenated first names (e.g., `hans-peter.mueller@…`), the email structure is used to determine where the first name ends.
- [FIXED] **German locale sorting**: Summary HTML now sorts with `localeCompare('de', { numeric: true })`, consistent with the merge step.

## [1.6.0] - 2026-02-18

- [NEW] **MBZ Modifier (replaces MBZ Creator)**: Rebuilt as a modifier that takes an existing Moodle backup and lets you adjust all assignments at once, instead of generating a new backup from scratch. Load any `.mbz` file, and the tool discovers all assignment activities inside it.
- [NEW] **Timestamp grouping**: Assignments on the same date are grouped automatically. The preview table shows all computed open/due/cutoff timestamps before saving.
- [NEW] **Open modes (Chain / Fixed)**: Choose whether each assignment opens when the previous one closes (Chain) or a fixed number of days before its own deadline (Fixed).
- [NEW] **Rename All**: Enter a prefix (e.g., "Page") and apply sequential names ("Page 1", "Page 2", ...) to all assignments in one click.
- [NEW] **Timestamp preview table**: Expandable section showing all computed activation, due, and cutoff timestamps before saving.
- [FIXED] **UTC timezone bug**: Times entered in the MBZ Modifier were interpreted as UTC, causing deadlines to appear shifted (e.g., 1 hour later in CET) after import into Moodle. All date handling now uses local time consistently.
- [IMPROVED] Extracted shared helpers, removed redundant button-disable logic, simplified code (~240 lines removed).
- [IMPROVED] Comprehensive test coverage for timestamp computation and MBZ roundtrip (parse, modify, re-parse).
- [IMPROVED] Documentation rewritten to match the new MBZ Modifier workflow. CLI tools (`bin/modify-mbz-js`, `python-cli/`) deprecated in favor of the GUI.

## [1.5.0] - 2026-02-16

- [SECURITY] **Electron upgrade 35 to 39**: Fixes critical CVEs (CVE-2025-10585, CVE-2025-55305, CVE-2026-0628) and adds macOS Tahoe compatibility. Removed deprecated `@electron/remote` dependency.
- [NEW] **Abort button**: Processing steps (Convert, Merge, Booklets) can now be canceled mid-operation. Already-completed files are kept. The abort button appears in the status bar during processing.
- [NEW] **Button disabling during processing**: All action buttons are disabled while a processing step is running, preventing accidental double-clicks or conflicting operations.
- [NEW] **Progress indicator for all steps**: The status bar now shows progress (x/y and percentage) during all three processing steps, including Merge PDFs and Create Booklets.
- [NEW] **Detailed merge log output**: The Merge PDFs step now shows detailed progress in the process log (previously only visible on the console).
- [FIXED] **Booklet crash with blank pages**: Fixed "Can't embed page with missing Contents" error when PDFs were padded to multiples of 4 with blank pages.
- [IMPROVED] **IPC safety**: All renderer IPC sends now check for destroyed webContents, preventing crashes when the window is closed during processing.
- [IMPROVED] **XSS hardening**: User-controlled content in the collision modal is now HTML-escaped.
- [IMPROVED] Code simplification: extracted shared helpers, deduplicated Unicode character map (~70 lines), simplified fallback chains, removed dead code (-240 lines net).

## [1.4.0] - 2026-02-15

- [NEW] **Configurable minimum margin**: The minimum margin for student PDFs can now be configured in Settings (default: 3.5 mm, set to 0 to disable). Pages with content extending into the margin zone are automatically scaled down to enforce the minimum margin.
- [NEW] **Pad to multiple of 4**: New setting to pad merged PDFs with blank pages so the total page count is a multiple of 4, ready for saddle-stitch booklet printing without manual adjustment.
- [NEW] **Booklet number on cover sheet**: Each cover sheet now shows its sequential booklet number (001, 002, ...) in the top-right corner at 24 pt bold for easier sorting after printing.
- [FIXED] **TXT summary column alignment with umlauts**: Fixed misaligned columns in the page summary TXT file when student names contain umlauts or other multi-byte characters. Now uses NFC normalization for correct visual width calculation.

## [1.3.0] - 2026-02-14

- [NEW] **Smart margin enforcement**: Automatically detects pages with content extending to the edge (borderless) and scales them down to enforce a minimum margin. Pages that already have sufficient margins are left untouched, preserving original quality and file size. Uses the existing Sharp image buffer in the transform pipeline — no additional rendering overhead.
- [NEW] **Page count summary**: Generates `page-summary.txt` (with CRLF line endings for Windows) and `page-summary.xlsx` alongside the merged PDFs. Lists per-student page counts, A4 pages/sheets needed for saddle-stitch booklet printing, and totals.
- [NEW] Added `node-xlsx` dependency for XLSX summary generation.

## [1.2.1] - 2026-02-07

- [IMPROVED] Removed bundled Ghostscript binaries (~39 MB smaller). Ghostscript must now be installed separately on all platforms.
- [IMPROVED] Default PDF renderer changed to PDFium WASM (built-in). Ghostscript is opt-in for users who install it.
- [NEW] Startup banner recommending Ghostscript installation when using the built-in PDFium renderer.
- [NEW] "Why Ghostscript?" section in README explaining renderer differences.
- [IMPROVED] Settings UI: replaced "Bundled Version" with "System PATH" option, added platform-specific installation instructions.
- [IMPROVED] Added ability to open external links in system browser.

## [1.2.0] - 2026-02-07

- [NEW] **ILIAS ZIP Export Support**: Added automatic detection and preprocessing of ILIAS ZIP exports. Supports both per-assignment format (one ZIP per exercise with all students) and per-student format (one ZIP per student with all assignments). Simply place downloaded ZIP files in the input directory—the tool automatically detects the format and restructures submissions for processing.
- [NEW] Settings UI documentation explaining ILIAS download options and workflow.
- [FIXED] **ILIAS missing pages detection**: Fixed missing pages detection for ILIAS ZIP exports. The preprocessor now ensures all page/assignment directories are created (including empty ones), and the temporary directory is preserved until after the merging phase completes. This enables accurate detection of missing student submissions on booklet cover sheets.
- [SECURITY] **ZIP bomb protection**: Size validation now uses ZIP header metadata instead of decompressing files, preventing memory exhaustion from malicious archives. Added compression ratio check.
- [SECURITY] **Path traversal hardening**: Replaced string-based path traversal check with resolve-based containment verification, including checks at all file extraction points.
- [FIXED] **Partial ZIP failure handling**: ILIAS preprocessing now fails explicitly when any ZIP file cannot be processed, instead of silently continuing with incomplete data.
- [FIXED] **Race condition in ambiguity resolution**: Fixed premature cleanup of ILIAS temp directory during ambiguity resolution that could cause missing pages detection to fail during merging.

## [1.1.0] - 2025-09-10

- [NEW] **External PDF renderer support**: Added configurable PDF rendering system with support for both bundled Ghostscript and system-installed Ghostscript. Users can now specify custom Ghostscript paths for better compatibility across different environments. By default, Ghostscript replaces the PDFium-based renderer that could not parse some esoterical files.
- [NEW] **Linux compatibility**: Enhanced Ghostscript detection and configuration on Linux systems with automatic fallback options and clear user guidance when Ghostscript is not found.
- [NEW] Added renderer information display during PDF processing to show which rendering engine and version is being used.
- [NEW] Settings interface for configuring PDF renderer preferences including bundled vs system Ghostscript selection.
- [IMPROVED] PDF renderer handles incorrectly built oversized PDFs (larger than A4) when rendering pages.
- [IMPROVED] Better error handling and user feedback for PDF rendering issues with detailed troubleshooting information.

## [1.0.3]

- [FIXED] **Sorting issue**: Pages are now sorted numerically instead of lexicographically. This fixes the major issue where pages were incorrectly ordered as "1, 10, 11, 2" instead of "1, 2, 10, 11". The fix applies to PDF merging order, missing pages lists, and cover sheet displays. Supports all naming conventions including prefixed names like "Page 1", "Seite 2", etc.

## [1.0.2]

- [FIXED] Folder name parsing bug where patterns starting with FULLNAMEWITHSPACES failed to detect underscore separator, causing incorrect student grouping and name splitting.
- [FIXED] Added support for Moodle folder names ending with "assignsubmission_file" (without trailing underscore) in addition to the existing "_assignsubmission_file_" format.
- [IMPROVED] Updated default Moodle pattern and settings dialog documentation to clarify that trailing underscore is optional.
- [IMPROVED] Changed default Moodle format to use "FULLNAMEWITHSPACES_SOMENUMBER_assignsubmission_file" (without trailing underscore) to match folder structures (apparently this was changed in a recent Moodle update).
- [FIXED] Unicode character encoding error when generating cover sheets for students with non-ASCII characters (like umlauts) in their names. Now uses Roboto fonts with full Unicode support via fontkit library, with automatic fallback to character sanitization if fonts can't be loaded.
- [FIXED] Added Roboto fonts to asarUnpack configuration to ensure they're available in built Electron applications and improved font path resolution for both development and production environments.
- [IMPROVED] Added filename sanitization for output PDFs to prevent filesystem issues with non-ASCII characters while preserving readability (e.g., "ä" becomes "ae").
- [IMPROVED] Added automatic numbering system for PDF filenames: students are sorted by last name and numbered sequentially (001, 002, 003, etc.) for easier organization.
- [FIXED] Improved filename sanitization to properly handle German umlauts and other Unicode characters with correct ASCII replacements.
- [FIXED] Added Unicode normalization (NFC) to convert combining diacritical marks (like U+308 combining diaeresis) to composed characters (like ä U+E4) for proper display in cover sheets and filename handling.
- [FIXED] Applied Unicode normalization to page names and filenames in submitted/missing pages lists on cover sheets to fix display issues with non-ASCII characters in directory and file names.

## [1.0.1] - 2025-04-21

- Release of Windows (x64) and Linux (x64 and arm64) versions.
- Version number display and "More Info" button have been added. 
- More detailed logging output during merging.

- [FIXED] Import Config and Export Config buttons did not work.
- [FIXED] Grace Period in MBZ creator was not honoured.

- [KNOWN LIMITATION] Automatic saving of Settings does not work on Windows. Workaround: Use Export and Import Settings for manual saving.

## [1.0.0] - 2025-04-20

- Initial Release of the Booklet Tool (macOS)
- booklet-tool-testdata.zip contains dummy submissions to test the Booklet generation. Extract it and set the folder as input directory.