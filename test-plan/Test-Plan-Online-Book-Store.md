# High-Level Test Plan — Online Book Store System

**Document version:** 1.0
**Prepared by:** QA Intern
**Project:** Online Book Store — Assignment No. 2 (Test Plan and Test Cases)

---

## 1. Introduction

This document defines the high-level test plan for the Online Book Store system. The
Online Book Store is a web application that lets a visitor register an account, log in,
browse and search a catalog of books, view book details, add books to a cart, and
complete a checkout to place an order. This plan describes what will be tested, how it
will be tested, the environment it will be tested in, and the criteria used to start and
stop testing. Detailed test cases derived from this plan are tracked and executed in
Testworthy, and are exported alongside this document (see Section 8).

## 2. Scope of Testing

**In scope**

- User registration (new account creation, field validation)
- Login and authentication (valid/invalid credentials, session handling)
- Browse book catalog (listing, pagination/filtering, category navigation)
- Search books (by title/author/keyword, empty and no-match results)
- View book details (price, description, availability, images)
- Add books to cart (add, update quantity, remove, cart persistence)
- Checkout process (shipping/billing entry, payment step, order review)
- Order confirmation (confirmation page/email, order number generation)

**Out of scope**

- Third-party payment gateway internals (only the application's integration points are
  tested, using sandbox/test payment data)
- Backend admin/inventory-management console (unless explicitly added to the project)
- Load/stress testing beyond basic responsiveness checks
- Penetration testing / formal security audit (only baseline security checks listed in
  Section 5 are covered)

## 3. Testing Objectives

- Verify that each core workflow (registration → login → browse/search → view details →
  cart → checkout → confirmation) works end to end as specified.
- Confirm that the system correctly rejects invalid input (negative testing) instead of
  failing silently or crashing.
- Establish a regression suite that can be re-run after every build to catch breaks in
  previously working functionality.
- Identify which test cases are candidates for automation to reduce future manual
  execution effort.
- Produce a traceable, exportable record of test design, execution status, and defects
  for project stakeholders.

## 4. Test Environment

| Item | Detail |
|---|---|
| Application under test | Online Book Store (web application) |
| Browsers | Latest stable Chrome and Firefox (primary); Edge (secondary) |
| Operating systems | Windows 10/11, macOS (latest) |
| Screen sizes | Desktop (1920×1080), laptop (1366×768), mobile viewport (390×844) |
| Test data | Dedicated test accounts and a seeded catalog of test books; sandbox/test payment card data only — never real payment details |
| Test management tool | Testworthy (test suites, test runs, execution tracking, reporting, CSV export) |
| Defect tracking | Testworthy issue fields / linked Jira (if integrated) |
| Network | Standard broadband connection; no special throttling unless a performance case requires it |

## 5. Testing Types

| Type | Purpose |
|---|---|
| **Smoke testing** | A small set of critical-path cases (register, login, search, add to cart, checkout) run first on any new build to confirm it is stable enough for further testing. |
| **Functional testing** | Verifies each feature behaves according to its functional requirement. |
| **Regression testing** | Re-runs previously passed cases after changes to confirm nothing that used to work has broken. |
| **Negative testing** | Confirms the system handles invalid, missing, or malicious input gracefully (validation messages, no crashes, no data corruption). |
| **Usability testing** | Spot-checks that flows are clear and error messages are understandable (informal, folded into functional test execution). |
| **Automation-candidate identification** | Flags stable, high-value, repeatable cases (mainly smoke/regression) as candidates for future automated scripts. |

## 6. Entry and Exit Criteria

**Entry criteria** (testing may begin when):
- The build is deployed to the test environment and is reachable.
- Core pages (home, login, register, catalog, cart, checkout) load without a server error.
- Test cases for the current scope are written and reviewed.
- Test data (test accounts, seeded books, sandbox payment data) is available.

**Exit criteria** (testing is considered complete when):
- 100% of planned test cases have been executed (Pass/Fail/Blocked recorded — no cases
  left "Not Run").
- All Smoke test cases pass.
- No open Critical or High-severity defects remain unresolved on in-scope flows.
- At least 95% of all executed test cases pass (remaining failures are triaged, logged,
  and either fixed or explicitly accepted/deferred by the project owner).
- The test execution report and CSV export have been generated from Testworthy.

## 7. Risks and Assumptions

**Risks**

- Test environment instability or downtime could delay execution.
- Incomplete or changing functional requirements could invalidate written test cases,
  requiring rework.
- Sandbox payment gateway limitations could block full checkout verification.
- Limited time (intern assignment timeline) may constrain the depth of exploratory and
  edge-case testing.

**Assumptions**

- A stable build of the Online Book Store is available in the test environment for the
  full duration of testing.
- Test accounts and seeded catalog data are provided or can be created by the tester.
- Testworthy access (project, suites) is available to the tester for the duration of the
  assignment.
- No real customer data or real payment instruments are used at any point.

## 8. Test Deliverables

- High-Level Test Plan (this document)
- Test cases (designed and maintained in Testworthy, classified by type)
- Test suites and a test run in Testworthy
- Test execution results (Pass/Fail/Blocked) recorded in Testworthy
- Test execution report (generated and downloaded from Testworthy)
- Test cases export in CSV format (Test Case ID, Test Steps, Expected Results, Status,
  Functional Requirement)
- This GitHub repository, containing all of the above
