# Nexora HR (HRMS) — QA Test Plan & Test Case Portfolio

**Author:** Derrick Jordan
**Role:** QA Engineer (Manual Testing)
**Project:** Nexora HR — Web-Based Human Resource Management System (HRMS)
**Tools:** Jira · Zephyr · Postman · MySQL/DBeaver · BrowserStack · Confluence

## About This Project

Nexora HR is a multi-module HRMS web application supporting the full employee
lifecycle — Dashboard, Employee Management, Leave Management, Time &
Attendance, Recruitment, Payroll, Training, Reporting, and Authentication.

I worked this project end-to-end as a QA Engineer inside a simulated Agile
sprint: reviewing business requirements, writing a test plan, designing and
executing manual test cases, validating the API and database layers, running
cross-browser/mobile testing, and making a release sign-off recommendation.

This document is a portfolio sample of that work — not the full test suite —
selected to show how I approach test planning, test case design, defect
reporting, and API/SQL validation.

---

## 1. Test Plan (Excerpt)

**Test Plan ID:** TP-NEXORA-S1
**Project / Sprint:** Nexora HR — Sprint 1
**Prepared by:** Derrick Jordan, QA Engineer

### Scope of Testing

**In scope:** Dashboard & Workforce Metrics, Employee Management, Leave
Requests & Approvals, Time & Attendance, Recruitment Pipeline, Payroll,
Authentication & Role-Based Access.

**Out of scope (this cycle):** Training module, third-party integrations,
performance/load testing.

### Objectives

- Verify each in-scope module meets its documented acceptance criteria
  (Given/When/Then) before release.
- Confirm data entered through the UI persists accurately at the API and
  database layers.
- Identify and report defects with enough detail for a developer to
  reproduce them without follow-up questions.

### Test Strategy

| Testing Type | Approach |
|---|---|
| Functional | Manual execution against acceptance criteria, one test case per scenario (positive, negative, edge case) |
| Regression | Re-run of prior passing test cases after each new build |
| API | Postman validation of GET/POST/PUT/DELETE against documented endpoints |
| Database | SQL queries (MySQL/DBeaver) to confirm UI/API values match backend records |
| Cross-Browser & Mobile | BrowserStack + physical Android device against core workflows |
| UAT Support | Retesting of maintenance-release (MR) defects tied to production |

### Entry Criteria
- Story marked "Ready for QA" with acceptance criteria attached
- Test environment stable and credentials available
- Test data prepared

### Exit Criteria
- All planned test cases executed
- No open Critical or High severity defects
- All defects triaged with a documented resolution or accepted risk

### Risks & Mitigation

| Risk | Mitigation |
|---|---|
| Ambiguous acceptance criteria | Raise clarifying questions to BA before writing test cases |
| Unstable test data | Confirm seeded data at the start of each test cycle |
| Late-arriving builds compress test window | Prioritize test cases by business risk (auth, payroll, data persistence first) |

---

## 2. Sample Test Cases

Each test case below follows the same format used in Zephyr: preconditions,
numbered steps, and an explicit expected result — written so anyone on the
team could execute it without me in the room.

### TC-001 — Add a New Employee (Positive Path)

| Field | Detail |
|---|---|
| **Module** | Employee Management (US-002) |
| **Preconditions** | User is logged in as HR Manager; on the Employee Management page |
| **Test Data** | First Name: `Jane`, Last Name: `Doe`, Email: `jane.doe@test.com`, Department: `Engineering`, Start Date: valid future-dated |

**Steps:**
1. Click **Add Employee**.
2. Enter valid data into all required fields.
3. Click **Save**.
4. Refresh the page and locate the new employee in the list.

**Expected Result:** Employee is created, appears in the employee list with
all entered values displayed correctly, and the record persists after page
refresh.

---

### TC-002 — Employee Data Does Not Persist After Refresh (Negative / Defect-Finding)

| Field | Detail |
|---|---|
| **Module** | Employee Management (US-004) |
| **Preconditions** | Employee record successfully created per TC-001 |

**Steps:**
1. Add a new employee with valid data.
2. Confirm the employee appears in the list.
3. Refresh the browser (F5).
4. Re-check the employee list.

**Expected Result:** Employee record remains visible with unchanged data
after refresh.

**Actual Result (defect found):** Employee record disappeared from the list
after refresh, though the underlying database record still existed.

**Defect Logged:** `NEXORA-104` — Severity: High. Root cause traced to a
front-end state issue (data not being re-fetched on load, only held in local
component state). Reported with repro steps, screenshot, and expected vs.
actual results.

---

### TC-003 — Delete Employee Requires Confirmation (Negative / Guardrail)

| Field | Detail |
|---|---|
| **Module** | Employee Management (US-010) |
| **Preconditions** | At least one employee record exists |

**Steps:**
1. Locate an existing employee record.
2. Click **Delete**.
3. Observe system behavior before the record is removed.

**Expected Result:** A confirmation modal appears before deletion; canceling
the modal leaves the record untouched; confirming removes the record.

---

### TC-004 — API: Get Employee by ID (Postman)

| Field | Detail |
|---|---|
| **Module** | API Validation |
| **Preconditions** | Valid employee ID exists in the system |
| **Endpoint** | `GET /employees/{id}` |

**Steps:**
1. Send a `GET` request to the endpoint with a valid employee ID.
2. Review the response status code and body.

**Expected Result:** Status code `200`; response body returns exactly one
employee record; the `id` field in the response matches the requested ID;
all expected fields (name, department, email) are present and non-null.

---

### TC-005 — API: Reject Invalid Employee Creation (Negative)

| Field | Detail |
|---|---|
| **Module** | API Validation |
| **Endpoint** | `POST /employees` |
| **Test Data** | Payload missing required `email` field |

**Steps:**
1. Send a `POST` request with a payload missing the required `email` field.
2. Review the response.

**Expected Result:** Status code `400` (Bad Request); response body includes
a clear validation error identifying the missing field; no record is created
in the database.

**Why this matters:** Positive-path API tests confirm the happy path works —
negative tests like this confirm the API actually enforces its own
validation rules instead of silently accepting bad data.

---

### TC-006 — Database Validation: UI/API/DB Consistency (End-to-End)

| Field | Detail |
|---|---|
| **Module** | Cross-layer data integrity |
| **Goal** | Confirm a candidate created in the UI matches the API response and the database row exactly |

**Steps:**
1. **UI:** Create a new candidate via the Recruitment page with a unique
   test email.
2. **API:** `GET` the candidate filtered by email; confirm status `200` and
   that response fields match what was entered in the UI.
3. **Database:**
   ```sql
   SELECT *
   FROM modern_hr_manager.candidates
   WHERE email = 'unique_test_email@domain.com';
   ```
4. Compare the returned row against the UI and API values.

**Expected Result:** `first_name`, `last_name`, `email`, `phone`, and
`source` match exactly across all three layers; `created_at` is populated.

**Pass Criteria:** UI = API = Database, with no discrepancy in any field.

---

### TC-007 — Payroll Net Pay Calculation (UAT Retest — Real Defect)

This is a maintenance-release retest I performed on a reported payroll
defect, using the original bug report's reproduction steps.

| Field | Detail |
|---|---|
| **Module** | Payroll |
| **Environment** | UAT |
| **Test Data** | Base Salary: `5000`, Overtime: `500`, Bonuses: `200` → `400`, Deductions: `150` |

**Steps:**
1. Add a payroll record with the test data above.
2. Verify Net Pay = Base Salary + Overtime + Bonuses − Deductions.
3. Edit the record, updating Bonuses from `200` to `400`.
4. Verify Net Pay recalculates correctly.

**Expected Result:** Net Pay = 5000 + 500 + 400 − 150 = **$5,750**

**Retest Result:** ✅ **Resolved** — Net Pay calculated correctly after the
fix; value matched the expected formula output exactly.

---

## 3. Sample Defect Report

| Field | Detail |
|---|---|
| **Defect ID** | NEXORA-104 |
| **Title** | Employee record disappears from list after browser refresh |
| **Severity / Priority** | High / P2 |
| **Environment** | QA |
| **Steps to Reproduce** | 1) Add a new employee with valid data. 2) Confirm it appears in the list. 3) Refresh the browser. |
| **Expected Result** | Employee remains visible in the list after refresh. |
| **Actual Result** | Employee disappears from the visible list; record still exists in the database. |
| **Evidence** | Screenshot of employee list before/after refresh; DB query confirming record still exists |
| **Notes** | Appears to be a front-end state/re-fetch issue rather than a data-loss issue — database record is intact. |

---

## 4. Requirements Traceability Matrix (Sample Excerpt)

| User Story | Test Case(s) | Status |
|---|---|---|
| US-002 — Add a New Employee | TC-001 | ✅ Passed |
| US-004 — Employee Data Persists After Refresh | TC-002 | ❌ Failed → NEXORA-104 |
| US-010 — Delete Employee Requires Confirmation | TC-003 | ✅ Passed |
| US-013 — User Sign In | (API/UI auth suite, not shown) | ✅ Passed |

*Full RTM covered all 16 user stories in scope; excerpt shown for brevity.*

---

## 5. What I'd Automate Next

If this project moved into an automation phase, I'd prioritize:

- **US-013 (Sign In)** — entry point to the whole system, run on every build
- **US-004 (Data Persistence)** — a real defect was found here; automating
  it protects against regression
- **US-002 (Add Employee)** — high-frequency, stable CRUD workflow with
  predictable inputs/outputs

These were chosen using standard automation-candidate criteria: high
frequency, business criticality, and stability — not tests that are
one-off, still-changing, or better suited to human exploratory judgment.

---

## Contact

**Derrick Jordan** · derjordan72@gmail.com · 813-391-4960 · Bartow, FL
