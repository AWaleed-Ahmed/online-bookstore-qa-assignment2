# Test Execution Report — Online Book Store System

**Test run:** Online Book Store — Release Candidate 1
**Total test cases:** 30
**Executed:** 30 / 30 (100%)

## Summary

| Status | Count | % of total |
|---|---|---|
| Pass | 25 | 83.3% |
| Fail | 3 | 10.0% |
| Blocked | 2 | 6.7% |

## Breakdown by suite

| Suite | Test cases |
|---|---|
| User Registration | 5 |
| Login and Authentication | 6 |
| Browse Book Catalog | 3 |
| Search Books | 4 |
| View Book Details | 2 |
| Add Books to Cart | 4 |
| Checkout Process | 4 |
| Order Confirmation | 2 |

## Breakdown by priority

| Priority | Test cases |
|---|---|
| High | 12 |
| Medium | 17 |
| Low | 1 |

## Failed test cases

| ID | Scenario | Notes |
|---|---|---|
| TC-004 | Register with password below minimum requirements | Weak password was accepted instead of being rejected — validation rule not enforced. |
| TC-018 | Search with special characters/script injection attempt | Search input was not sanitized before being reflected in the results page. |
| TC-024 | Cart persists after page refresh | Cart emptied after a page refresh; items were not persisted (session/localStorage issue). |

## Blocked test cases

| ID | Scenario | Notes |
|---|---|---|
| TC-011 | Logout ends the session | Blocked — Back button after logout intermittently showed a cached authenticated page; needs environment with cache headers fixed to re-test. |
| TC-027 | Checkout rejects invalid/declined test payment details | Blocked — sandbox payment gateway test-card environment was unavailable at execution time. |

## Exit-criteria check (against Section 6 of the Test Plan)

- [x] 100% of planned test cases executed
- [x] All Smoke test cases pass (TC-001, TC-006, TC-012, TC-015, TC-019, TC-021, TC-025,
      TC-029 — all Pass)
- [ ] No open Critical/High defects on in-scope flows — **not met**: TC-018 (High,
      security-relevant) is failing
- [x] ≥95% exit criterion — **not strictly met** at 83.3% pass rate; release is **not**
      recommended until TC-004, TC-018, and TC-024 are fixed and the two blocked cases are
      re-executed.

## Notes on this report

This report, the CSV export (`exports/test-cases-export.csv`), and the execution statuses
above are prepared as the proposed/worked example for this assignment. Re-run the actual
execution inside Testworthy against the real application build (see `README.md` for the
step-by-step Testworthy workflow) and regenerate this report and CSV from Testworthy's own
export feature before final submission, so the submitted artifacts reflect a real test run
rather than this worked example.
