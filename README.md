# Markbook for GitHub Pages

A static, browser-only CO–PO report generator for the five-sheet two-CAT Excel workbook.

## Open locally
Extract the ZIP and open index.html in Chrome or Edge. Keep all website files together. No build, server, login or database is required. For a local HTTP preview run python -m http.server 8080 --bind 127.0.0.1 from this directory.

## Host on GitHub Pages
Use a dedicated repository. Push the main branch of this repository or upload the extracted website files at the repository root. Under Settings > Pages choose deployment from a branch, main, /(root). Share the resulting Pages URL. Never publish assessment workbooks, student records, or generated PDFs. No remote is configured in the supplied Git bundle.

## Faculty workflow
1. Choose Open Excel workbook and select the configured institutional XLSX. Expected tabs are COURSE_DATA, CAT_1, CAT_2, T & CONS and CO_ATT. Use the original two-CAT layout, with up to 75 students and 8 COs. The simplified ten-tab data-entry workbook is not supported here.
2. Check the register under Students, and check incomplete entries in Review. Blank marks count as zero for attainment. Use the CAT and Term pages for edits.
3. Select an analysis in the sidebar to view its chart, table and separate PDF. CAT-only rates are diagnostic. The internal section combines both CATs and assignments by available marks. External attainment compares the terminal score with each CO threshold.
4. In Reports, select the student for the example progress chart. Download the full report or a single section. Treat the PDFs as confidential.
5. Use Save Excel to keep edits before closing or refreshing. Open the downloaded copy in desktop Excel to recalculate formula cells. Keep the source file as a backup.

## Privacy and limits
The app reads files in the current tab, performs the supported calculations locally and generates downloads in memory. No student data is embedded. Hosting providers can log ordinary requests for site assets. There is no shared grade book, autosave, central authentication or cross-user editing. Use only trusted workbooks. Adapted templates and arbitrary Excel formula changes are not supported. The PDF uses Latin fonts.

## Components
ECharts 5.6.0 and pdf-lib 1.17.1 are bundled in charts.js. fflate 0.8.2 reads and writes the workbook package. License files are included.
