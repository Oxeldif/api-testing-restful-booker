# Postman Files

## Environment template

Import `Restful-Booker-Environment.example.json` into Postman and select it before running requests.

Variables:
- `base_url`: API base URL.
- `token`: leave empty; generate it with the valid login request.
- `booking_id`: leave empty; generate it with the create-booking request.

## Collection

`Restful-Booker-Collection.json` is a Postman export (Collection v2.1) with 28 requests, one per test case (API-001 to API-028), grouped by feature folders, with post-response assertions. It was run in Postman against the live API. Import it and run it with the Environment selected.

## Environment files

- `Restful-Booker-Environment.json`: Postman environment export with `base_url`, empty `token` and `booking_id`, and sample test data (`first_name`, `last_name`, `checkin_date`, `checkout_date`).
- `Restful-Booker-Environment.example.json`: minimal template.

Never commit a live authentication token. Clear `token` and `booking_id` before exporting an environment.
