# EMR Application Testing — Software QA Portfolio

A structured **software testing portfolio** for an Electronic Medical Record (EMR) application: a test plan, functional and negative test cases, bug reports, a requirements traceability matrix, and a test summary report.

The functional areas mirror an EMR like the NSW Health **SDPR (Epic)** platform and can be exercised hands-on against a free **OpenEMR** demo (or any EMR sandbox). Fictional results, portfolio use only.

> This repository covers **application / functional QA** (do the EMR features behave correctly). It complements the `emr-rollout-simulation` repo, which covers device & infrastructure *deployment* validation.

---

## Repository contents

```
emr-application-testing/
├── docs/
│   ├── test-plan.md             # scope, approach, environments, entry/exit criteria
│   └── test-summary-report.md   # results, pass rate, defects, recommendation
└── data/
    ├── requirements.csv         # 12 functional requirements under test
    ├── test-cases.csv           # 28 functional & negative test cases
    ├── bug-reports.csv          # 8 defects with severity & repro steps
    └── traceability-matrix.csv  # requirements -> test case coverage
```

## Functional areas tested

Patient registration & search, ADT (admit/transfer/discharge), clinical documentation, **medication order entry (CPOE)** with dose-range and **drug-interaction alerts**, allergy recording & alerting, pathology orders/results, vital signs & early-warning scoring, **role-based access control**, audit logging, wristband printing, and session security / single sign-on.

## How to use

- Open the CSVs in Excel / Sheets to review the test cases, bugs and coverage.
- To run the tests live, deploy a free EMR sandbox (e.g. OpenEMR demo) and execute the `test-cases.csv` steps, recording Pass/Fail.
- Test management can be mirrored in **Jira** or **Azure DevOps** (both free tiers) — the CSV columns map directly to test/issue fields.

## What this demonstrates

> *Built an end-to-end EMR test pack — requirements traceability, functional and negative test cases, defect reporting and a test summary report — covering safety-critical workflows like medication ordering and allergy alerting.*

Directly relevant to the Technical Analyst role's **application validation testing** and system validation across environments.

---
*Personal portfolio project. Not affiliated with St Vincent's Health Australia, eHealth NSW, Epic or OpenEMR.*
