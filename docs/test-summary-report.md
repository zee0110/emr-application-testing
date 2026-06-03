# Test Summary Report — EMR Application

**Cycle:** Functional test cycle 1 (simulation)
**Prepared by:** Test Analyst

## 1. Results overview
| Measure | Value |
|---|---|
| Test cases executed | 28 |
| Pass | 18 (64%) |
| Fail | 6 |
| Blocked | 1 |
| Not run | 3 |

## 2. Defects
| Measure | Value |
|---|---|
| Total defects | 8 |
| Open / In Progress | 7 |
| Open Critical or High severity | 4 |

Notable safety-critical defects:
- **BUG-001 (Critical, open):** dose-range warning not shown for weight-based paediatric dose.
- **BUG-006 (High, open):** admin role can view a clinical note via deep link (access-control gap).
- **BUG-002 (High, in progress):** allergy banner not refreshed after adding an allergy.
- **BUG-008 (High, open):** session lock fires late under the theatres profile.

## 3. Coverage
All 12 in-scope requirements have at least one test case (see `traceability-matrix.csv`) — **no coverage gaps**. Pass rate is held down by the safety-critical defects above.

## 4. Recommendation
**Do not sign off** for clinical use while open Critical/High defects remain in medication, allergy and access-control workflows. Recommended actions:
1. Fix and retest **BUG-001** and **BUG-006** as priority (patient-safety / privacy).
2. Resolve **BUG-002** and **BUG-008**, then re-run the affected cases.
3. Execute the 3 not-run and 1 blocked cases once the environment is stable.
4. Re-issue this report after the next cycle.

---
*Figures derived from the data files in this repository. Simulation for portfolio purposes.*
