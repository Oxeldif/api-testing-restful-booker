# Test Execution Report – Restful Booker

## 1. Execution summary

| Metric | Result |
|---|---:|
| Planned test cases | 28 |
| Passed | 28 |
| Failed | 0 |
| Not executed | 0 |
| Bugs found in planned test cases | 0 |

**Overall result:** All 28 planned test cases were reported as Passed by the tester against the expected results used during execution.

> This summary records the user's reported execution outcomes. It does not imply that every possible API behavior has been tested or that the API is defect-free.

## 2. Results by feature

| Feature | Test cases | Passed | Failed |
|---|---:|---:|---:|
| Health Check | API-001–API-002 | 2 | 0 |
| Authentication | API-003–API-007 | 5 | 0 |
| Get Bookings | API-008–API-013 | 6 | 0 |
| Create Booking | API-014–API-018 | 5 | 0 |
| Update Booking | API-019–API-024 | 6 | 0 |
| Delete Booking | API-025–API-028 | 4 | 0 |
| **Total** | **API-001–API-028** | **28** | **0** |

## 3. Detailed execution status

| ID | Test Case | Status | Execution note |
|---|---|---|---|
| API-001 | Verify API health | Passed | Health-check request returned the expected result |
| API-002 | Verify health response body | Passed | Response body assertion passed |
| API-003 | Login with valid credentials | Passed | HTTP 200 and token assertion passed |
| API-004 | Login with invalid password | Passed | HTTP 200 and authentication-error assertion passed |
| API-005 | Login with invalid username | Passed | Reported passed by tester |
| API-006 | Login with missing credentials | Passed | Reported passed by tester |
| API-007 | Verify token is stored in variable | Passed | Token variable was present in Environment |
| API-008 | Get all booking IDs | Passed | Reported passed by tester |
| API-009 | Get booking by valid ID | Passed | HTTP 200; assertions for booking data and dates passed |
| API-010 | Get booking by invalid ID | Passed | Reported passed by tester |
| API-011 | Filter bookings by firstname | Passed | Reported passed by tester |
| API-012 | Filter bookings by lastname | Passed | Reported passed by tester |
| API-013 | Filter bookings by dates | Passed | Reported passed by tester |
| API-014 | Create booking with valid data | Passed | HTTP 200 observed; booking ID returned |
| API-015 | Verify created booking data | Passed | Assertions for returned booking data passed |
| API-016 | Create booking with missing fields | Passed | Reported passed by tester |
| API-017 | Create booking with invalid data types | Passed | Reported passed by tester |
| API-018 | Create booking with empty body | Passed | Reported passed by tester |
| API-019 | Full update using PUT | Passed | Reported passed by tester |
| API-020 | Verify updated booking | Passed | Reported passed by tester |
| API-021 | Partial update using PATCH | Passed | Reported passed by tester |
| API-022 | Verify unchanged fields | Passed | Reported passed by tester |
| API-023 | Update without authentication | Passed | Request rejection assertion passed |
| API-024 | Update with invalid token | Passed | Request rejection assertion passed |
| API-025 | Delete booking with valid authentication | Passed | Reported passed by tester |
| API-026 | Verify deleted booking | Passed | Reported passed by tester |
| API-027 | Delete without authentication | Passed | Reported passed by tester |
| API-028 | Delete invalid booking ID | Passed | Planned test reported passed; separate exploratory attempts sometimes returned 405 |

## 4. Important status-code clarification

The initial API-014 test-case draft listed `201` as the expected status. During the actual valid create-booking request in this project, the API returned `200 OK`, and the Postman assertion checked for `200`. This report records the observed result as `200`; the test-case expectation should be aligned with the current API documentation before a future rerun.

## 5. Exploratory testing summary

Separate exploratory testing produced three observations:
- `totalprice` decimal precision loss (`150.75` retrieved as `150`).
- Invalid date input returned a malformed date (`0NaN-aN-aN`) despite a successful response.
- Deleting a non-existing booking sometimes returned `405 Method Not Allowed`.

These are tracked separately in `bug-reports/EXPLORATORY-FINDINGS.md` because they were discovered outside the original planned test cases and require contract/repeatability review.

## 6. Conclusion

The planned functional and negative API scenarios passed during the reported execution. Additional exploratory testing identified data-handling and response-consistency behaviors worth further investigation. The next quality step is to validate those observations against the API contract, repeat them with controlled inputs, and retain sanitized request/response evidence.
