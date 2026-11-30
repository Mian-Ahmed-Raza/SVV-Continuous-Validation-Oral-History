# Task 2: Automated Validation Checks

Each check runs automatically in the CI pipeline on every commit or pull request.
The actual results below are from a sample pipeline run.

| Check ID | Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|----------|-------------------|----------------------------|-----------------|---------------|-----------|
| AC-01 | Functional correctness | Unit test `test_publish_without_consent_rejected`: call publish on an interview with `consent_given=False` | Publish rejected, status stays `Draft` | Publish rejected with error, status stayed `Draft` | Pass |
| AC-02 | Functional correctness | Integration test `test_public_search_excludes_private`: insert 20 private and 20 published interviews, run public search | 0 private interviews in results | 0 private interviews returned | Pass |
| AC-03 | Functional correctness | Unit test `test_incomplete_interview_rejected`: submit records each missing one mandatory field | Each submission rejected with a field-specific error | All 5 submissions rejected with correct errors | Pass |
| AC-04 | Reliability | Full regression suite run with `pytest` (or `npm test`) | 100% of tests pass | 142 of 142 tests passed | Pass |
| AC-05 | Reliability | Test `test_corrupted_upload_handled`: upload a truncated audio file | Handled error, no partial record saved | Handled error returned, no record saved | Pass |
| AC-06 | Performance | Load test with 10,000 seeded interviews and 100 keyword searches, measure 95th percentile response time | 95th percentile is 2.0 s or less | 95th percentile was 3.4 s | Fail |
| AC-07 | Security | API test `test_private_interview_requires_auth`: request private interview without a token | HTTP 401/403, no data returned | HTTP 403, empty body | Pass |
| AC-08 | Security | API test `test_non_admin_cannot_publish`: call publish endpoint with a standard user token | HTTP 403, status unchanged | HTTP 403, status unchanged | Pass |
| AC-09 | Maintainability | Run linter (flake8/ESLint), complexity check, and coverage report | 0 lint errors, complexity 10 or less, coverage 80% or more | 0 lint errors, max complexity 8, coverage 86% | Pass |
| AC-10 | Usability | Run accessibility scan (axe-core/pa11y) on public pages and test form error messages | 0 critical violations, clear error messages | 0 critical violations, messages clear | Pass |

## Summary of Sample Run

| Total Checks | Passed | Failed | Pass Rate |
|--------------|--------|--------|-----------|
| 10 | 9 | 1 | 90% |

**Failed check:** AC-06 (Performance). Search response time exceeded the 2-second limit.
**Pipeline decision:** The merge is blocked until the search performance issue is fixed (for example, by adding a database index on searchable fields).

## Example CI Configuration (GitHub Actions)

```yaml
name: Continuous Validation
on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements.txt
      - run: flake8 . --max-complexity=10
      - run: pytest --junitxml=reports/results.xml --cov=app --cov-fail-under=80 --cov-report=xml
      - run: pytest tests/performance --junitxml=reports/performance.xml
      - name: Record commit and status
        if: always()
        run: |
          echo "commit=${{ github.sha }}" > reports/summary.txt
          echo "status=${{ job.status }}" >> reports/summary.txt
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: validation-evidence
          path: reports/
```
