# PROGRESS

Last updated: 2026-11-22 (Path A done; report 47 pages, all portrait). Read this file, CLAUDE.md, PROJECT_PLAN.md and HANDOFF.md to resume in a fresh session.

## Status by phase (PROJECT_PLAN.md section 3)

| Phase | Prompts | Status |
|---|---|---|
| A Pilot and approval | P0, P1 | Pilot done. Guide approval of the results is still pending: the dashboard banner says "Draft results". |
| B Data, frozen snapshot, Action | P2, P3 | Done. 41-stock panel; `data/frozen/` hashed and untouched since P2; daily Action runs on weekdays at 13:30 UTC. |
| C Full run | P4 | Done for 5 labelled market-data sets (price, VIX level, VIX relative, USD/INR changes, both). Interest rates not run, because `data/raw/repo_rate.csv` is not fully verified (Path B). CPI and IIP are excluded by design. |
| D Figures, dashboard, chapters | P5-P8 | Done. Dashboard: https://ghiris-a11y.github.io/capstone-nifty50-downside-risk/ (redesign plus "What a firm should do" cards; mobile-checked in Chromium and WebKit at 360-480 px and in landscape; Flesch-Kincaid grade 3.0-4.0). |
| E Assembly and QA | P9, P10 | Done. `report/Phase2_Report.docx` and `.pdf`: 48 pages after the restructure, local only (ITM logo). `QA_report.md` is clean. |

## Report build (in order; use `.venv\Scripts\python.exe`)
1. `src/report_numbers.py`: 373 numbers and 23 tables, logged in `outputs/tables/report/report_numbers.csv`.
2. `src/make_report_visuals.py`
3. `src/report_screens.py --mode all`: desktop first screens (1100 x 700, scale 3, cropped to 560 px high), phone first screens (390 x 844, scale 3) and the QR code, from the live site. Printed body-text sizes go to `report/figures/dashboard/screen_sizes.json`.
4. `src/build_report.py`: DOCX and `report/qa_phase2.md`.
5. `src/export_pdf.py`
6. `src/report_pages.py`, `src/report_layout_check.py` (pages under 40% filled, words split in tables, PDF links) and `src/report_readability.py`.

Pages (restructure, 2026-11-22): 48 in total (front matter 6; chapters 1-9: 42).
- Chapters 5-6: 18 pages, 43% of chapters 1-9, or 60% of chapters 1-7. Chapters 1-3: 9 pages (21%).
- Only one page is under 40% filled (page 4, the end of the contents). Words split in tables: 0. The dashboard link is clickable on pages 9, 35 and 42.
- Readability: every chapter averages 9-15 words per sentence, with none over 30; reading ease is 65-76 (before: 47-70). See `report/readability_before.json` and `report/readability_after.json`.

## Checks
- `python -m pytest -q`: 25 passed.
- `python nifty50_var_pipeline.py --demo`: exit 0.
- `python src/design_review.py --url <live site>`: overflow, clipping, chart drawing, legends, annotations, tap targets of 40 px, body text of 14 px and chart text of 11 px, plus the menu drawer.
- `python src/dashboard_check.py --url ...`: Flesch-Kincaid grade per tab.
- `python src/qa_final.py --rerun-dir <2-ticker rerun>`: writes `QA_report.md`.

## Log
- 2026-11-19: plain-language dashboard (6c38c94).
- 2026-11-21: Phase 2 report (ee738f0); retry added to the deploy step (1286f40).
- 2026-11-22:
  - RBI and Ali & Dembo references (e1ade21); `repo_rate.csv` prefilled, UNVERIFIED (64cf944).
  - Macro guard (e4c1059).
  - Dashboard redesign (a427bcc).
- 2026-11-22, this session:
  - **Path B scope.** The banner keeps only the approval note. The macro note is written by the export script as a grey info line. The report says "market data only; CPI and IIP excluded by design" (e316721).
  - **Start here:** "What a firm should do" cards. **Mobile:** review in Chromium and WebKit, with fixes (6e51b84).
  - **Report Step 5:**
    - Chapter 5: meaning paragraphs after every table and figure, Basel coverage, the DM caveat, and a findings table.
    - Chapter 6: the ML verdict, the stress cushion (x2.75) and the India VIX alert (a high VIX did not predict breaches), sector floors, money set aside per Rs 100 crore, the 30/60/90-day plan, risks (9786f71), and a monitoring scorecard (ce3fd7b).
  - **Report Step 6:** Phase 1 changes table, no-shuffling wording, Kupiec and Christoffersen citations, cover, Figma credit (0781c58).
  - **Step 7:** the Figure 14 label moved above the plot; Tailwind breakpoint order fixed; new Appendix G screenshots (6f288c3).
  - **P10 QA (3b0de80):**
    - the 2-ticker rerun matches (backtest and regime files byte-identical; daily and DM files within 1e-16; no decision changes);
    - manifest hashes match; no ticker has fewer than 500 test days and no fit failed.

## Path A (done 2026-11-22)
- `data/raw/repo_rate.csv`: 28 rows, all VERIFIED by the student (RBI Handbook Table 43 and MPC releases); file check passed (bdfc3b9).
  - Do not open and save it in Excel: Excel rewrote the dates as DD-MM-YYYY once.
- Labelled set `price_vixrel_fxchg_repo` run on 41 stocks, 0 failed (log in `data/logs/run.log`). No new line in `macro_skipped.log`; all 2,846 existing output files byte-identical (7385d48).
- Result: repo-rate changes moved every ML 99% miss rate further from 1%:
  - XGBoost 1.54% to 1.58%; Random Forest 1.30% to 1.35%; MLP 1.20% to 1.58%;
  - DM on FZ0: GARCH better 87 to 112, ML better 19 to 20.
  - H4 is rejected for both the India VIX and the repo rate.
- Written into the report (Chapters 1-7, post-hike table with small-sample warning, RBI Handbook reference) and the dashboard (new input set, macro note from the data).
- Report: 47 pages; desktop screenshots now on portrait A4 (content area, 15.5 cm, two per page).

## Full check and redesign (2026-11-22)
- **Figma:** a reconnect was refused (Starter-plan MCP limit; an upgrade would be needed). The local reference images in `design/figma/` were used instead.
- **Dashboard "risk ledger" identity:**
  - Fraunces headlines and numbers; IBM Plex Sans body; IBM Plex Mono labels;
  - ink on warm paper, hairline rules, a numbered menu, a model-colour ribbon and a masthead.
  - Stale interest-rate wording fixed on Start here and on What drives the forecasts.
  - Checks: Flesch-Kincaid grade 3.1-4.0; design review clean in Chromium and WebKit (360-480 px, landscape, 1440 px).
- **Report:**
  - desktop screenshots now crop to each tab's own content (menu and masthead removed);
  - Yahoo Finance data set now cited;
  - new `src/report_content_check.py`: every reference cited, no stale wording or leftover markup, no missing figure or table numbers.
- **All checks:**
  - pytest 25 passed; demo exit 0;
  - report 47 pages, 0 split words in tables, 397 numbers traced;
  - only two pages under 40% (page 4, the contents end; page 19, a chapter end).

## Open items (need the user)
1. **Interest rates.** Verify `data/raw/repo_rate.csv` row by row and fill the 13 blank rows, then set every status to VERIFIED.
   - Only then run Path A (one extra labelled set, `price_vixrel_fxchg_repo`). That needs your go-ahead, because it adds results.
2. **Guide approval** of the results and of the cover designation "HoD BTech" (marked "pending guide confirmation").
3. **Figma licences:** not checked on the Community pages. The credit says so.
4. **Scheduled Action:**
   - the last scheduled run (20 Nov) failed at deploy because of the GitHub artifact API; the deploy retry has been in place since 21 Nov;
   - Monday's run (23 Nov) will be the first scheduled test of the retry.
   - The Node 20 deprecation warning is harmless for now.

## Next phases
1. Final proofread with the guide's comments; viva preparation (PROJECT_PLAN.md section 7); submit the PDF.
2. Optional, after the repo-rate file is verified: Path A run and the post-hike view per model.

## 2026-11-28
- Guide approval received; final report completed by the student. Dashboard: amber "Draft results" banner removed (shown again only if `approval_note` starts with "Draft"); masthead says "Approved by project guide"; Glossary and About updated. Note set in `src/export_dashboard_json.py` (`APPROVAL_NOTE`).
- "Daily example to" shows the last day with final Yahoo prices: the 27 Nov run (started 22:13 IST) got no final prices for 27 Nov, held the row back and retries next run, as designed.
- Project moved to user folder `C:\Users\BurmaBurma`; `.venv\pyvenv.cfg` repointed to this machine's Python 3.12.10. pytest 25 passed; demo exit 0.
- Daily lag fixed (`src/update_data.py`): every evening run since 23 Nov held back that day (empty Yahoo prices at ~22:00 IST), so "Daily example to" was always one trading day behind. The newest day's missing adjusted close is now set equal to its close when open/high/low/close are present (logged); any other gap is still held back, and the warning now names the empty columns. Two new tests; pytest 27 passed; demo exit 0. Check the 30 Nov run's `data/logs/update_log.csv`.

## 2026-12-01
- Daily runs of 1 Dec (04:03 and 04:07 IST) failed on TECHM.NS: 2:1 split on 27 Nov 2026 (Yahoo split event), Yahoo halved the whole history, so 27 and 30 Nov looked like a -71.5% log move and were quarantined. Dashboard still advanced to 30 Nov for the other stocks.
- Fix (`src/update_data.py`, `rescale_for_corporate_action`): when every overlap day (at least 3) changes by the same factor (within 0.1%) and the factor differs from 1 by more than 0.5%, the stored adj_close history of that ticker is rescaled to Yahoo's new basis and a `flag` line is logged. Non-uniform changes (e.g. INR=X revisions) are untouched. Dry run on real TECHM data: factor 0.5, 27 Nov/30 Nov/1 Dec appended, none quarantined. pytest 29 passed; demo exit 0. `data/frozen/` and report numbers unaffected.
- The evening adjusted-close fix (28 Nov) was not exercised: both runs started after 04:00 IST, when Yahoo data was complete.
