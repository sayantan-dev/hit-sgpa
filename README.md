# HIT SGPA Calculator

A lightweight, browser-based SGPA calculator for Haldia Institute of Technology (HIT) first-year B.Tech students. Select a branch and semester, enter marks out of 100 for each credit-bearing subject, and calculate an estimated SGPA.

## Open the calculator

Open `layout.html` in any modern browser, or open this folder in VS Code and use Live Server if installed. The page works without a backend or package installation.

On GitHub Pages, open the published site URL. The `index.html` entry page redirects to `layout.html` so the calculator opens at the repository's site root.

## Use

1. Choose your branch.
2. Choose Semester 1 or Semester 2.
3. Enter marks from 0 to 100 in every credit-bearing subject field.
4. Select **Calculate SGPA** to see SGPA, total credit index, credits counted, and marks entered.

Subjects are loaded from the shared branch group shown in the HIT curriculum. Lab subjects carry their own credit values. Audit courses marked 0 credits are listed for context and excluded from the calculation.

## Formula

For each credit-bearing subject:

`Credit Index = Subject Credits × Grade Points`

Then:

`SGPA = Sum of Credit Indexes ÷ Sum of Credits`

The calculator shows SGPA to two decimal places. Each mark value maps to the HIT grading scale below.

| Marks | Grade | Grade points |
| ---: | :---: | ---: |
| 90–100 | O | 10 |
| 80–89 | E | 9 |
| 70–79 | A | 8 |
| 60–69 | B | 7 |
| 50–59 | C | 6 |
| 40–49 | D | 5 |
| 0–39 | F | 2 |

An Incomplete (I) result is not a marks band, so it is not generated from a numeric mark entry. Confirm official grade treatment and results with HIT.

## Branches covered

This calculator uses the attached HIT B.Tech curriculum for the 2026–2030 academic cohort. The curriculum assigns branches to common first-year subject groups:

| Group | Branches |
| :---: | --- |
| A | Agricultural Engineering (AGE), Biotechnology (BT), Chemical Engineering (CHE), Food Technology (FT) |
| B | Applied Electronics & Instrumentation Engineering (AEIE), Civil Engineering (CE), Electrical Engineering (EE), Mechanical Engineering (ME) |
| C | Artificial Intelligence & Machine Learning (AIML), Computer Science (CS), Data Science (DS) |
| D | Computer Science & Engineering (CSE) |
| E | Electronics & Communication Engineering (ECE) |
| F | Information Technology (IT) |

The included Sem 1 and Sem 2 subjects and credits follow the corresponding group tables in the supplied HIT curriculum PDF (Sem 1: pages 5–10; Sem 2: pages 11–16). Department-specific subjects use the generic title and code where the document does not give a single department-wide name.

## Files

- `layout.html` — calculator interface and grading scale.
- `semstyle.css` — responsive dark theme and layout.
- `calc.js` — branch/semester subject data, grade mapping, validation, and SGPA calculation.
- `README.md` — setup, formula, grading rules, and curriculum notes.
- `index.html` — GitHub Pages entry point that opens `layout.html`.

## Notes

- This project covers the first-year subjects in the supplied 2026–2030 curriculum. Subject lists can differ for earlier cohorts or later curriculum revisions.
- The shared group schedule from the PDF is used for each branch in that group.
- The result is an estimate for planning; official assessment, rounding, incomplete grades, and academic rules are determined by HIT.
- No student marks are saved or sent anywhere. All calculations run in the browser.

## Hosting

Repository: https://github.com/REPLACE_WITH_GITHUB_USERNAME/hit-sgpa

GitHub Pages site: https://REPLACE_WITH_GITHUB_USERNAME.github.io/hit-sgpa/

Replace the username placeholders with the GitHub account that owns the new `hit-sgpa` repository after publishing.

## Source

- Attached HIT B.Tech curriculum PDF for academic sessions 2026–2030, pages 5–16 (first-year Sem 1 and Sem 2 schemes).
- HIT academic regulations: https://hithaldia.ac.in/academic-regulations
