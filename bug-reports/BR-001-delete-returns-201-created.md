# BR-001: DELETE /booking/{id} returns 201 Created instead of 200 or 204

**Severity:** Low. The booking is deleted correctly, but the status code is misleading: `201 Created` means a new resource was created, not deleted.

> Note: this behavior is documented in the Restful-Booker API docs, so it is reported as a deviation from HTTP standards rather than a broken feature.

## Steps to reproduce
1. Send `POST https://restful-booker.herokuapp.com/auth`
   - Header: `Content-Type: application/json`
   - Body:
     ```json
     { "username": "admin", "password": "password123" }
     ```
   - Save the `token` from the response.
2. Send `POST https://restful-booker.herokuapp.com/booking` with any valid booking body and save the `bookingid` from the response.
3. Send `DELETE https://restful-booker.herokuapp.com/booking/{bookingid}`
   - Header: `Cookie: token={token}`

## Expected result
`200 OK` or `204 No Content`. According to HTTP semantics (RFC 9110), a successful DELETE returns 200, 202, or 204. `201 Created` is reserved for requests that create a new resource.

## Actual result
`201 Created`. A follow-up `GET /booking/{bookingid}` returns `404 Not Found`, so the deletion itself works.

## Evidence
- Request file: `E2E Booking Flow/05 Delete Booking.yml`
- Test `status code harus 201` passes because it follows the documented behavior.
- Request file `E2E Booking Flow/06 Get Deleted Booking.yml` confirms the booking is deleted (404).
