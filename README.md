# Restful-Booker API Testing with Bruno

API test automation project for the [Restful-Booker](https://restful-booker.herokuapp.com) API, built with [Bruno](https://www.usebruno.com/) and JavaScript scripting.

> 🚧 **Work in progress.** This project is built step by step as a learning portfolio. See the [Roadmap](#roadmap) for current status.

<!-- CI badge will be added here once GitHub Actions is set up -->

---

## About

Restful-Booker is a public hotel booking API designed for practicing API testing. This project covers:

- **Positive tests**: verifying that endpoints return the correct status code, data structure, and data types.
- **End-to-end flow**: a full booking lifecycle (login → create → read → update → delete → verify deletion), chained together with runtime variables.
- **Negative tests**: verifying that the API correctly rejects invalid requests (missing token, wrong credentials, non-existent data, invalid payloads).
- **Bug reporting**: documenting cases where the API behaves differently from HTTP standards or expected behavior.

## Tech Stack

| Tool | Purpose |
|---|---|
| [Bruno](https://www.usebruno.com/) | API client and test runner (collections stored as plain text, Git-friendly) |
| JavaScript | Pre-request scripts, post-response scripts, and tests |
| [Chai](https://www.chaijs.com/) | Assertion library (built into Bruno) |
| Git & GitHub | Version control |

## Test Coverage

| Endpoint | Method | Scenario | Type | Status |
|---|---|---|---|---|
| `/booking` | GET | Returns a non-empty array of bookings with numeric `bookingid` | Positive | ✅ |
| `/booking` | GET | Response time is under 2 seconds | Performance | ✅ |
| `/booking/{id}` | GET | Returns booking with required fields and correct data types | Positive | ✅ |
| `/booking/{id}` | GET | Returns 404 for a non-existent booking | Negative | ✅ |
| `/auth` | POST | Returns a non-empty token for valid credentials | Positive | ✅ |
| `/booking` | POST | Creates a booking; stored data matches request data | Positive | ✅ |
| `/booking/{id}` | PUT | Updates all fields with a valid token | Positive | ✅ |
| `/booking/{id}` | DELETE | Deletes booking with a valid token | Positive | ✅ |
| `/booking/{id}` | GET | Deleted booking returns 404 | Positive | ✅ |
| `/booking/{id}` | PATCH | Partial update changes only the sent fields | Positive | 🔄 |
| `/booking/{id}` | PUT | Rejected without token | Negative | 🔄 |
| `/booking/{id}` | PUT | Rejected with an invalid token | Negative | 🔄 |
| `/booking/{id}` | DELETE | Rejected without token | Negative | 🔄 |
| `/auth` | POST | Wrong password does not return a token | Negative | 🔄 |
| `/booking` | POST | Missing required field is rejected | Negative | 🔄 |

✅ Done · 🔄 In progress

## Test Strategy

- **Self-contained E2E flow.** The booking flow creates its own test data and deletes it at the end, so tests do not depend on existing data on the shared public server.
- **Dynamic test data.** Pre-request scripts generate unique values (e.g. `"Tester" + Date.now()`) for every run, so each run can be distinguished from previous ones.
- **Request chaining.** Values from one response (auth token, booking ID) are stored with `bru.setVar()` and reused in later requests.
- **Actual vs expected.** Expected values are read from variables (`bru.getVar()`) instead of being hard-coded, so tests stay valid when the data changes.
- **Verify, don't assume.** A successful DELETE response is not treated as proof of deletion; a follow-up GET must return 404.
- **Failing tests reveal bugs.** Negative tests are written against the *expected* behavior (HTTP standards), not adjusted to match the API's actual behavior.

## Project Structure

```
Restful-booker-api/
├── opencollection.yml              # Collection config (Bruno, OpenCollection YAML format)
├── environments/
│   └── prod.yml                    # baseURL for the public Restful-Booker server
├── Get All Bookings.yml
├── Get Booking by ID.yml
├── Get Booking Not Found.yml
├── E2E Booking Flow/
│   ├── folder.yml
│   ├── 01 Create Token.yml
│   ├── 02 Create Booking.yml
│   ├── 03 Get Created Booking.yml
│   ├── 04 Update Booking.yml
│   ├── 05 Delete Booking.yml
│   └── 06 Get Deleted Booking.yml
└── Negative Test/
    └── folder.yml
```

Each `.yml` file is one request, containing its URL, headers, body, pre-request script, and tests in plain text.

## How to Run

### Using the Bruno app

1. Install [Bruno](https://www.usebruno.com/downloads).
2. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
3. In Bruno, click **Open Collection** and select the cloned folder (the one containing `opencollection.yml`).
4. Select the **prod** environment in the top-right dropdown.
5. Right-click the collection or a folder (e.g. `E2E Booking Flow`) and choose **Run**.

### Using Bruno CLI

```bash
npm install -g @usebruno/cli
cd <repo-name>
bru run --env prod
```

## Findings

Observations found while testing. Each finding includes the expected and actual behavior.

| # | Endpoint | Finding | Expected | Actual | Severity | Report |
|---|---|---|---|---|---|---|
| 1 | `DELETE /booking/{id}` | Successful delete returns `201 Created` (documented behavior, but non-standard) | `200 OK` or `204 No Content` | `201 Created` | Low | [BR-001](bug-reports/BR-001-delete-returns-201-created.md) |
| 2 | `PUT /booking/{id}` | No input validation on `firstname`: the literal text `{{updatedFirstName}}` (an unresolved template variable) was accepted and stored | `400 Bad Request` or sanitized value | `200 OK`, stored as-is | Low | [BR-002](bug-reports/BR-002-put-accepts-unresolved-template-as-firstname.md) |
| 3 | `PUT /booking/{id}` | Invalid token is rejected as forbidden instead of unauthorized | `401 Unauthorized` | `403 Forbidden` booking unchanged | Low | [BR-003](bug-reports/BR-003-invalid-token-returns-403.md) |

<!-- Add new findings here. Each finding gets the next BR number and a file in bug-reports/ -->

## Roadmap

- [x] Basic GET tests (status code, fields, data types, response time)
- [x] First negative test (non-existent booking)
- [x] E2E booking flow with token and ID chaining
- [ ] Negative tests for authentication and authorization
- [ ] Bug reports for findings
- [ ] Run tests with Bruno CLI and generate HTML reports
- [ ] Tag tests (smoke, regression, known-bug)
- [ ] CI pipeline with GitHub Actions
- [ ] Data-driven tests with CSV/JSON
- [ ] JSON schema validation

## Author

**Esteric Indrawan**
- LinkedIn: https://www.linkedin.com/in/esteric-indrawan-the/
- GitHub: https://github.com/ricndraaa
