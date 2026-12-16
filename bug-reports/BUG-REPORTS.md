# Bug Reports – Restful Booker

## Summary

No confirmed bugs were reported within the original 28 planned test cases. All 28 were reported as Passed.

Three additional behaviors were found during exploratory testing and are documented as **pending findings**, not confirmed defects yet:

1. Decimal precision loss in `totalprice`.
2. Invalid date input producing a malformed date in a successful response.
3. Intermittent `405 Method Not Allowed` when deleting a non-existing booking.

See [EXPLORATORY-FINDINGS.md](EXPLORATORY-FINDINGS.md) for reproduction details, expected/actual behavior, evidence currently available, and follow-up checks.

## Reporting policy

A behavior should be promoted to a confirmed bug report only after:
- It can be reproduced reliably.
- The expected behavior is supported by API documentation or a clear requirement.
- The request and response evidence are captured with secrets removed.
- The impact is understood well enough to assign severity and priority.

No severity or priority has been assigned to the three pending findings yet.
