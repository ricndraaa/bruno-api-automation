# BR-002: PUT /booking/{id} accepts an unresolved template variable as firstname

**Severity:** Low. No data is lost, but the API stores any text as a name without validation, so invalid data can reach other systems that use this booking.

## Steps to reproduce
1. Send `POST https://restful-booker.herokuapp.com/auth` with the demo credentials and save the `token`.
2. Send `POST https://restful-booker.herokuapp.com/booking` with any valid booking body and save the `bookingid`.
3. Send `PUT https://restful-booker.herokuapp.com/booking/{bookingid}`
   - Headers:
     - `Content-Type: application/json`
     - `Accept: application/json`
     - `Cookie: token={token}`
   - Body:
     ```json
     {
       "firstname": "{{updatedFirstName}}",
       "lastname": "Bruno",
       "totalprice": 500,
       "depositpaid": false,
       "bookingdates": { "checkin": "2026-12-10", "checkout": "2026-12-15" },
       "additionalneeds": "Dinner"
     }
     ```

## Expected result
`400 Bad Request`, or the value is rejected or sanitized. A first name containing template syntax such as `{{ }}` is clearly invalid input.

## Actual result
`200 OK`. The response contains `"firstname": "{{updatedFirstName}}"`, and the value is stored as-is.

## Evidence
- Found while debugging `E2E Booking Flow/04 Update Booking.yml`: a typo in the variable name (`updatedFirstName` instead of `updatedFirstname`) caused Bruno to send the template text literally.
- Test error message: `expected '{{updatedFirstName}}' to equal undefined`
