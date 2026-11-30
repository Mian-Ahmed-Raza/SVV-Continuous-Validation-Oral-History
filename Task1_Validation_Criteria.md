# Task 1: Software Quality Validation Criteria

Digital Oral History Archive: measurable criteria for continuous validation.

| ID | Quality Attribute | Validation Criterion | Expected Result |
|----|-------------------|----------------------|-----------------|
| VC-01 | Functional correctness | Attempt to publish an interview whose `consent_given` flag is `false` or missing | Publication is rejected with an error. Interview status remains `Draft`. 0 interviews published without consent. |
| VC-02 | Functional correctness | Search public results after adding interviews marked `Private` | 0 private interviews appear in public search results. Only `Published` interviews are returned. |
| VC-03 | Functional correctness | Submit an interview missing a mandatory field (title, interviewee name, date, recording file, or consent status) | Submission is rejected with a validation error naming the missing field. No record is saved. |
| VC-04 | Reliability | Run the full regression suite after every code change | 100% of existing regression tests pass. 0 new failures introduced. |
| VC-05 | Reliability | Upload a corrupted or interrupted recording file | System returns a handled error message. No crash and no partial record saved. |
| VC-06 | Performance | Search a database of 10,000 interviews by keyword | 95% of searches complete in 2 seconds or less. |
| VC-07 | Security | Request a private interview URL as an unauthenticated user | Response is HTTP 401/403. No interview data or recording is returned. |
| VC-08 | Security | Non-administrator attempts to change publication status | Request is denied (HTTP 403). Publication status is unchanged. |
| VC-09 | Maintainability | Measure automated test coverage and static analysis results | Line coverage is at least 80%. 0 lint errors. Cyclomatic complexity of each function is 10 or less. |
| VC-10 | Usability | Submit a form with invalid input and run an automated accessibility scan on public pages | Error messages state the problem clearly. 0 critical accessibility violations. |

## Traceability to Problems

| Identified Problem | Related Criteria |
|--------------------|------------------|
| Published without permission | VC-01, VC-08 |
| Private interviews in public search | VC-02, VC-07 |
| Incomplete information accepted | VC-03, VC-10 |
| Slow search | VC-06 |
| Unexpected failures after changes | VC-04, VC-05, VC-09 |
