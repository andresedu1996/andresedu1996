# QA portfolio case study — from failure to verified regression

**Scope:** synthetic storefront, executed locally and in GitHub Actions. This is a personal, AI-assisted demonstration, not an employer project.

## Objective

Demonstrate how a QA engineer translates product risk into browser and API checks, investigates failed tests, corrects the test implementation and verifies the result.

## Risk-based coverage

| Risk | Test | Expected behavior | Priority |
| --- | --- | --- | --- |
| Valid customer cannot sign in | Valid login | Catalog appears; signed-in status is shown | High |
| Invalid credentials accepted | Invalid password | Error shown; catalog stays hidden | High |
| Incorrect order value | Add two products | Total is $15; checkout confirms demo order | High |
| Empty purchase accepted | Empty checkout | Validation message is shown | High |
| API contract changes | Product catalog GET | HTTP 200 and expected product fields | Medium |
| Restricted route returns data | Admin GET | HTTP 403 and forbidden error | High |
| Malformed input breaks service | Invalid login JSON | HTTP 400 and structured error | High |

## Investigation and regression

| Observed failure | Diagnosis | Correction |
| --- | --- | --- |
| Three browser assertions failed | The status locator matched both the message and the cart output | Scoped the locator to the status element |
| Malformed JSON test returned 401 instead of 400 | The request helper serialized the string instead of sending invalid JSON bytes | Sent a raw Buffer payload |

The first execution passed 3 of 7 checks. The corrected execution passed all 7 checks; TypeScript type checking also passed. These were test implementation issues, not confirmed product defects.

The first CI run later failed to install Chromium on Ubuntu 26.04. Pinning the browser job to Ubuntu 24.04 resolved the environment compatibility issue. Both CI jobs subsequently completed successfully.

## Evidence

- [Test source and setup](https://github.com/andresedu1996/QA_Examples/tree/main/portfolio/playwright-typescript)
- [Local execution summary](https://github.com/andresedu1996/QA_Examples/blob/main/portfolio/REPORTS.md)
- [Successful CI run and downloadable artifacts](https://github.com/andresedu1996/QA_Examples/actions/runs/47279214260)

## Limitations and next steps

The local app is intentionally simplified. These tests do not establish production-grade authentication, payment security, accessibility compliance, performance or cross-browser compatibility. Next steps: add isolated API authorization fixtures, boundary-value coverage, accessibility checks and independent browser projects.
