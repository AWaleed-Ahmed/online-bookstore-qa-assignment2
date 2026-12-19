# QA Assignment No. 2 — Test Plan and Test Cases (Online Book Store)

This repository contains the deliverables for Assignment No. 2: a high-level test plan,
designed test cases, a CSV export, and a test execution report for the Online Book Store
system.

## Contents

- [`test-plan/Test-Plan-Online-Book-Store.md`](test-plan/Test-Plan-Online-Book-Store.md) —
  high-level test plan (introduction, scope, objectives, environment, testing types, entry/
  exit criteria, risks/assumptions, deliverables).
- [`test-cases/test-cases.md`](test-cases/test-cases.md) — 30 test cases across 8 suites,
  each with ID, scenario, steps, expected result, priority, and test type classification
  (Smoke / Regression / Negative / Automation Candidate).
- [`exports/test-cases-export.csv`](exports/test-cases-export.csv) — CSV export of all test
  cases (Test Case ID, Functional Requirement, Test Scenario, Test Steps, Expected Result,
  Priority, Test Type, Status).
- [`execution-reports/Test-Execution-Report.md`](execution-reports/Test-Execution-Report.md)
  — execution summary (pass/fail/blocked counts, breakdowns, exit-criteria check).

**Important:** the Status column in the CSV and the execution report are a worked example
prepared ahead of actually running the suite in Testworthy. Before final submission, follow
the Testworthy workflow below against the real application, then replace the CSV and
report with Testworthy's own exports so the submission reflects a real execution, not this
example.

## Testworthy workflow (do this part yourself — it needs your login)

Testworthy is a hosted account-based tool, so this can't be driven on your behalf; here is
the exact sequence to follow:

1. **Create the project**
   - Log in to Testworthy → **New Project** → name it `Online Book Store`.
2. **Add test suites**
   - Inside the project, go to **Test Suites** → **Add Suite**, and create one suite per
     functional area to match `test-cases/test-cases.md`: `User Registration`,
     `Login and Authentication`, `Browse Book Catalog`, `Search Books`,
     `View Book Details`, `Add Books to Cart`, `Checkout Process`, `Order Confirmation`.
3. **Add test cases**
   - Under each suite, **Add Test Case** and copy in the Scenario, Steps, Expected Result,
     Priority, and Type for each `TC-xxx` from `test-cases/test-cases.md`. Some tools let
     you bulk-import from CSV/Excel — if Testworthy supports import, you can adapt
     `exports/test-cases-export.csv` for that instead of adding cases one by one.
4. **Create a test run**
   - Go to **Test Runs** → **New Run**, select all (or the relevant) test cases, and start
     the run against your actual Online Book Store build.
5. **Execute and record results**
   - Walk through each test case's steps against the real application and set each result
     to **Pass**, **Fail**, or **Blocked** (not "Not Run") as you go, adding a short note on
     any Fail/Blocked case (what happened vs. what was expected).
6. **Generate and download the execution report**
   - From the test run, use Testworthy's **Report** / **Export Report** action and download
     it. Save it into `execution-reports/` (replacing or alongside the draft report here).
7. **Export test cases to CSV**
   - From the suite or project view, use **Export → CSV**, and save the file into
     `exports/` (replacing `test-cases-export.csv`), making sure it includes Test Case ID,
     Test Steps, Expected Results, and Status at minimum.

## Submission checklist

- [ ] Test plan reviewed and finalized
- [ ] All test cases created in Testworthy, organized by suite
- [ ] Test run executed against the real build; no case left "Not Run"
- [ ] Execution report generated from Testworthy and saved here
- [ ] Test cases exported as CSV from Testworthy and saved here
- [ ] Repository pushed to GitHub and the link submitted
