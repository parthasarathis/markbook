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
5. Check for Saved in browser before closing. Up to 75 students and 8 outcomes are supported. To resume, use the original COURSE_DATA, CAT_1, CAT_2, T & CONS and CO_ATT layout.

## Autosave and course management
- Each valid edit saves immediately. Reopen the same address or local HTML file in the same browser profile to resume the most recent saved course and screen.
- Courses & batches lists saved records and allows searches by code, course name, batch and semester. New course starts blank. New batch copies the current setup and question pattern without any students, attendance, dates or marks. Each record has its own ID. Importing Excel creates a separate record.
- If another tab changed the same course, the next edit saves a separate copy. Deletion requires confirmation. Export a backup before deleting.
- Use a dedicated browser profile and a trusted, dedicated site origin. Anyone using this profile and scripts on the same origin can access stored data. Clearing browser data, private browsing, moving a local HTML file or changing the site address may remove access. Browser storage for local files varies. Save Excel backups regularly. If storage is blocked or full, export before closing.

## Privacy and limits
The app includes a blank workbook in blank.js, reads optional files in the current tab, performs the supported calculations locally and generates downloads in memory. Changes and any imported workbook are stored in this browser profile on this device. No student data is embedded. Hosting providers can log ordinary requests for site assets. There is no shared grade book, central authentication or cross-user editing. Use only trusted workbooks. Adapted templates and arbitrary Excel formula changes are not supported. The PDF uses Latin fonts.

## Components
ECharts 5.6.0 and pdf-lib 1.17.1 are bundled in charts.js. fflate 0.8.2 reads and writes the workbook package. License files are included.

## Landing page and sample course
Open #home to see the welcome page or #demo to explore 22MT420 with 66 simulated students. Demo changes are temporary. Returning users resume their last saved course by default. Select Home to return to the welcome page.
