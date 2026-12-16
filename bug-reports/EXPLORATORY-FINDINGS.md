# Exploratory API Testing – Findings

**Project:** Restful Booker API Testing  
**Target:** `https://restful-booker.herokuapp.com`  
**Testing scope:** Exploratory testing after completing the planned API test cases  
**Report date:** 2026-12-15

> These findings reproduce behaviors observed by the tester. They are not automatically confirmed defects until the API contract and repeatability are verified.

---

## Finding 1 – Decimal Precision Loss in `totalprice`

**Area:** Create / Retrieve Booking  
**Related test idea:** Data validation – decimal precision  
**Observed result:** Reproduced

### Steps to reproduce
1. Create a booking using `POST /booking`.
2. Set `totalprice` to a decimal value, for example:

   ```json
   {
     "firstname": "QA",
     "lastname": "Tester",
     "totalprice": 150.75,
     "depositpaid": true,
     "bookingdates": {
       "checkin": "2026-12-20",
       "checkout": "2026-12-25"
     },
     "additionalneeds": "Breakfast"
   }
   ```

3. Save the returned `bookingid`.
4. Retrieve the same booking using `GET /booking/{bookingid}`.
5. Inspect the returned `totalprice`.

### Expected result
If the API contract supports decimal monetary values, the retrieved value should preserve the submitted precision (`150.75`).

### Actual result
The retrieved value was `150`; the fractional part `.75` was lost.

### Evidence currently available
The tester observed `150` in the GET response after submitting `150.75`.

### Follow-up
Confirm the documented type/precision for `totalprice`. If the contract explicitly restricts the field to integers, this may be expected behavior rather than a defect.

---

## Finding 2 – Invalid Date Input Produces a Malformed Date Despite a Successful Response

**Area:** Create / Update Booking – date validation  
**Related test idea:** Invalid date format  
**Observed result:** Reproduced

### Steps to reproduce
1. Submit a booking request with an invalid date value in `bookingdates`.
2. Send the request.
3. Inspect the HTTP status and returned booking data.

### Expected result
The API should validate the date input and either reject an invalid date with an appropriate client error, or handle it according to its documented validation rules. It should not silently return a malformed date as though valid input had been accepted.

### Actual result
The request returned a successful response (`200 OK` was observed), while the returned `checkout` value appeared as:

   ```text
   0NaN-aN-aN
   ```

### Evidence currently available
The tester observed the malformed `checkout` value in the response while the request was reported successful.

### Follow-up
Record the exact invalid input sent, the complete sanitized response, the endpoint and method, and whether the behavior reproduces consistently. The original test note says an invalid date was used but does not preserve the exact input value.

---

## Finding 3 – Deleting a Non-existing Booking Sometimes Returns `405 Method Not Allowed`

**Area:** Delete Booking  
**Related test idea:** Delete non-existing resource  
**Observed result:** Intermittent / not consistent

### Steps to reproduce
1. Send `DELETE /booking/{id}` using an ID that does not correspond to an existing booking.
2. Repeat with a known non-existing ID, ensuring it is not the ID of a booking created during the test.
3. Record the status code and response body for each attempt.

### Expected result
The API should return a consistent response for a non-existing booking, according to its documented behavior. `404 Not Found` is a common response for a missing resource, but the API contract determines the actual expected status.

### Actual result
The API sometimes returned:

   ```http
   405 Method Not Allowed
   ```

### Evidence currently available
The tester observed `405 Method Not Allowed` on some attempts.

### Follow-up
Repeat the test several times and record each outcome. Check that the URL, method, authentication, and ID are identical in each attempt. Do not report this as a confirmed defect until the behavior is repeatable and inconsistent with the API contract.

---

## Evidence checklist

For each finding, retain:
- Request method and endpoint.
- Sanitized request headers (never include the token).
- Sanitized request body.
- HTTP status code.
- Response body.
- Timestamp and repeat count.
- Expected behavior source (API documentation or requirement).

## Current assessment

| Finding | Reproduced? | Consistency | Status |
|---|---|---|---|
| Decimal precision loss | Yes | Observed on retrieval after decimal submission | Pending contract confirmation |
| Invalid date format | Yes | Successful response with malformed date observed | Pending exact-input capture and contract confirmation |
| Delete non-existing booking | Yes | Intermittent | Pending repeatability and contract confirmation |
