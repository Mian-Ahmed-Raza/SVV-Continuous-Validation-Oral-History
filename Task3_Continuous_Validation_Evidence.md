# Task 3: Continuous Validation Evidence

Evidence generated and preserved on every CI pipeline execution.

| Evidence Required | Information to Be Recorded | Format / Storage |
|-------------------|----------------------------|------------------|
| Validation test results | Total tests run, number passed, number failed, number skipped, execution time | JUnit XML report, stored as pipeline artifact |
| Quality check outcomes | For each criterion (VC-01 to VC-10): satisfied or not satisfied, with the linked check ID | Quality checklist in JSON/Markdown |
| Failed validation conditions | Failed check ID, test name, expected vs actual result, error message, stack trace, affected module | Failure log in pipeline artifacts |
| Software version | Git commit identifier (SHA), branch name, author, commit timestamp | `summary.txt` and pipeline metadata |
| Pipeline execution status | Successful or failed, start and end time, run ID, failed stage (if any) | CI run record |
| Validation report | Overall validation summary: pass rate, coverage, performance results, release decision | `validation_report.md` or HTML report |

## Additional Supporting Evidence

| Evidence | Information Recorded |
|----------|----------------------|
| Code coverage report | Line coverage percentage and uncovered files |
| Static analysis report | Lint errors and complexity violations |
| Performance report | Mean and 95th percentile search response times |
| Security test report | Unauthorized access tests passed or failed |
| Accessibility report | Number of critical and serious violations |

## Sample Validation Report (One Pipeline Run)

| Field | Value |
|-------|-------|
| Run ID | #128 |
| Git commit | `a3f9c12d7e4b8801c5d6f2a9b7e3d4c1f08a65be` |
| Branch | `feature/search-update` |
| Tests passed / failed | 141 passed / 1 failed |
| Coverage | 86% |
| Criteria satisfied | 9 of 10 |
| Criterion not satisfied | VC-06 (Performance): search time 3.4 s, limit 2.0 s |
| Pipeline status | **Failed** |
| Overall result | **Not approved for merge** |

## Evidence Retention Rules
- Evidence is stored as CI artifacts for every run, whether it passes or fails.
- Reports are kept for at least 90 days.
- Each report is linked to its commit SHA for traceability.
- A failed critical check blocks the merge until it is fixed and the pipeline passes again.
