# Markbook for GitHub Pages

A static, browser-only CO–PO report generator for the five-sheet two-CAT Excel workbook.

## Open locally
Extract the ZIP and open index.html in Chrome or Edge. Keep all website files together. No build, server, login or database is required. For a local HTTP preview run python -m http.server 8080 --bind 127.0.0.1 from this directory.

## Host on GitHub Pages
Use a dedicated repository. Push the main branch of this repository or upload the extracted website files at the repository root. Under Settings > Pages choose deployment from a branch, main, /(root). Share the resulting Pages URL. Never publish assessment workbooks, student records, or generated PDFs. No remote is configured in the supplied Git bundle.

## Faculty workflow
1. Start directly in Course. Type the batch, course code, title, semester and faculty. Choose a CO count, set proficiency and target percentages, and complete PO mappings. Alternatively choose Use 6-CO pattern for two 60-mark CATs and two 40-mark assignments. Review and adjust those defaults to suit the course.
2. Type or paste registration numbers and names under Students. Configure both tabs of Question pattern, then enter CAT 1, CAT 2, assignment and terminal marks. Record zero for unused alternatives. Review incomplete fields before generating a final report.
3. Select Download Excel to keep a copy of the five-sheet workbook with formulas and charts. Draft downloads are supported. Reopen a saved workbook using Resume from Excel. No Excel file is required to start.
4. Open Reports for the full PDF or use an individual analysis page. Reports contain confidential information.
5. Save before closing or refreshing. Up to 75 students and 8 outcomes are supported. To resume, use the original COURSE_DATA, CAT_1, CAT_2, T & CONS and CO_ATT layout.

## Privacy and limits
The app includes a blank workbook in blank.js, reads optional files in the current tab, performs the supported calculations locally and generates downloads in memory. No student data is embedded. Hosting providers can log ordinary requests for site assets. There is no shared grade book, autosave, central authentication or cross-user editing. Use only trusted workbooks. Adapted templates and arbitrary Excel formula changes are not supported. The PDF uses Latin fonts.

## Components
ECharts 5.6.0 and pdf-lib 1.17.1 are bundled in charts.js. fflate 0.8.2 reads and writes the workbook package. License files are included.
