# Test Plan — EMR Application

## 1. Purpose
Verify that core EMR application functions behave correctly, securely and safely before they are relied on in clinical use, and confirm coverage of every in-scope requirement.

## 2. Scope
**In scope:** patient registration & search, ADT, clinical documentation, medication ordering (CPOE) with clinical decision support, allergy recording/alerting, pathology orders/results, observations & early-warning scoring, role-based access, audit logging, wristband printing, session security.

**Out of scope:** device/network deployment validation (see `emr-rollout-simulation`), performance/load testing, third-party interface engines.

## 3. Approach
- **Functional testing** of positive paths and **negative testing** of validation, alerts and access controls.
- Emphasis on **safety-critical** workflows (medication dose-range, drug interactions, allergy alerts).
- Each test traces to a requirement (`requirements.csv`) via the **traceability matrix**.

## 4. Test environment
- EMR sandbox (e.g. OpenEMR demo or vendor test environment).
- Separate **test accounts** per role (clinician, nurse, admin).
- Test data only — no real patient information.
- Test management mirrored in Jira / Azure DevOps (CSV columns map to fields).

## 5. Entry criteria
- Build deployed to test environment; test accounts provisioned; test data loaded.

## 6. Exit criteria
- 100% of in-scope requirements have at least one executed test case.
- No **open Critical** defects in safety-critical workflows.
- All High defects triaged with an agreed plan.

## 7. Roles
| Role | Responsibility |
|---|---|
| Test analyst | Write & execute cases, raise defects |
| Technical lead | Triage defects, sign off exit criteria |
| Clinical SME | Validate clinical correctness of expected results |

## 8. Risks
- Safety-critical alert failures (highest priority).
- Role-based access leakage exposing clinical data.
- Environment instability blocking execution.
