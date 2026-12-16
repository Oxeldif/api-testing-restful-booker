# API Test Plan – Restful Booker

## 1. Objective

Validate the main REST API workflows exposed by Restful Booker using Postman, including health check, authentication, booking retrieval, creation, update, deletion, and negative scenarios.

## 2. Scope

### In scope
- API availability / health check.
- Valid and invalid authentication inputs.
- Retrieving booking IDs and booking details.
- Booking filters by first name, last name, and dates.
- Creating bookings with valid and invalid inputs.
- Full update using `PUT`.
- Partial update using `PATCH`.
- Authentication checks for protected update/delete operations.
- Deleting bookings and checking deletion behavior.
- Exploratory checks for data validation and edge cases.

### Out of scope
- Load, stress, and endurance testing.
- Production security assessment.
- Infrastructure penetration testing.
- Mobile or browser UI testing.
- Formal compliance testing.

## 3. Test environment

| Item | Value |
|---|---|
| API | Restful Booker |
| Base URL | `https://restful-booker.herokuapp.com` |
| API documentation | `https://restful-booker.herokuapp.com/apidoc/index.html` |
| Tool | Postman |
| Authentication | Token returned by `POST /auth`, sent as `Cookie: token={{token}}` |

## 4. Test approach

- Use Postman requests organized by feature folders.
- Use Post-response scripts for status and response assertions.
- Store the authentication token and dynamically generated booking ID in the active Postman Environment.
- Use a newly created booking for dependent GET, PUT, PATCH, and DELETE scenarios.
- Perform negative testing with invalid, missing, or unauthorized inputs.
- Record actual results and evidence; do not infer defects from unexpected-looking responses without checking the API contract.

## 5. Entry criteria

- API base URL is reachable.
- Postman Collection and Environment are configured.
- The tester can generate a valid authentication token.
- Test data is available or can be created dynamically.

## 6. Exit criteria

- All planned test cases have an execution result.
- Actual results are recorded.
- Any reproducible deviations are documented with request/response evidence.
- Tokens and other sensitive values are removed from shared exports.
- Exploratory findings are reviewed for repeatability and contract alignment.

## 7. Risks and considerations

- The public practice service may reset bookings or tokens.
- Booking IDs are dynamic and must not be assumed to remain valid.
- API behavior can change; re-check the official API documentation.
- A passing status-code assertion alone is insufficient; response content and data integrity should also be checked.
