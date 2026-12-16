# Restful Booker API Testing

A practical API testing project using **Postman** against the public Restful Booker practice API.

- **Base URL:** `https://restful-booker.herokuapp.com`
- **API documentation:** https://restful-booker.herokuapp.com/apidoc/index.html
- **Testing tool:** Postman
- **Scope:** Health check, authentication, booking retrieval, booking creation, update, deletion, negative testing, and exploratory API testing.

> This is a learning and portfolio project against a public practice API. It is not a production security assessment. The service may reset data, and behavior can change.

## Project status

- Planned test cases: **28**
- Recorded execution result: **28 Passed**
- Bugs found in the planned test cases: **0**
- Additional exploratory findings: **3 observations**, pending final contract/reproducibility review.

The 28 planned test cases passed according to the expected results used during execution. This does **not** prove that the API is defect-free; it means the tested scenarios passed.

## Repository structure

```text
api-testing-restful-booker/
├── README.md
├── .gitignore
├── docs/
│   └── TEST-PLAN.md
├── postman/
│   ├── README.md
│   ├── Restful-Booker-Collection.json
│   ├── Restful-Booker-Environment.json
│   └── Restful-Booker-Environment.example.json
├── test-cases/
│   └── API-TEST-CASES.md
├── test-results/
│   └── TEST-EXECUTION-REPORT.md
└── bug-reports/
    ├── BUG-REPORTS.md
    └── EXPLORATORY-FINDINGS.md
```

## Test coverage

| Area | Test case IDs | Result |
|---|---:|---|
| Health Check | API-001–API-002 | Passed |
| Authentication | API-003–API-007 | Passed |
| Get Bookings | API-008–API-013 | Passed |
| Create Booking | API-014–API-018 | Passed |
| Update Booking | API-019–API-024 | Passed |
| Delete Booking | API-025–API-028 | Passed |

See [API Test Cases](test-cases/API-TEST-CASES.md) and [Test Execution Report](test-results/TEST-EXECUTION-REPORT.md).

## Exploratory findings

Three additional behaviors were observed during exploratory testing:

1. Decimal precision loss: submitting `totalprice: 150.75` and retrieving the booking returned `150`.
2. Invalid date handling: an invalid date input resulted in a successful response containing a malformed date such as `0NaN-aN-aN`.
3. Delete of a non-existing booking: `405 Method Not Allowed` was observed intermittently.

These are documented as **findings/observations**, not automatically confirmed defects. Confirm the API contract and repeatability before assigning final bug status or severity. Details and follow-up recommendations are in [Exploratory Findings](bug-reports/EXPLORATORY-FINDINGS.md).

## Authentication notes

Restful Booker uses a token returned by `POST /auth` and expects it in a cookie for protected booking operations:

```http
Cookie: token={{token}}
```

Do not use `Authorization: Bearer` for this API unless the API documentation explicitly changes.

## How to run

1. Import `postman/Restful-Booker-Collection.json` into Postman.
2. Import `postman/Restful-Booker-Environment.json` (or the `.example.json` template).
3. Select the imported environment.
4. Verify `base_url` is set to `https://restful-booker.herokuapp.com`.
5. Run the authentication request to generate a fresh token.
6. Run requests in a sensible order. Create a booking before tests that depend on `booking_id`.
7. Re-run the collection after reviewing any environment reset or data changes.

The example environment intentionally contains no real token or booking ID. Generate these values at runtime.

## Postman collection

`postman/Restful-Booker-Collection.json` is exported from Postman (Collection v2.1) and contains 28 requests, one per test case (API-001 to API-028), grouped in folders by feature, each with post-response assertions. It was run in Postman against the live API.

Notes:
- Run requests in order: API-003 stores `token`, API-014 stores `booking_id`.
- API-009 uses `booking_id`, so on a fresh environment run API-014 first (or run the collection twice).
- The negative create tests (API-016 to API-018) accept more than one status code, so review the actual response body manually.
- Environment files contain no real token or booking ID.

## Limitations

- The practice API may reset data periodically.
- Booking IDs and tokens are dynamic; do not hardcode them.
- Test results describe the observed execution and may differ if the service changes.
- Exploratory findings need repeatability checks and comparison with the documented contract.
