# Oppizi – QA Engineer Assignment (Automation & Manual)

| Part | Topic | File |
|---|---|---|
| 1 | System Journeys and Architecture | `Oppizi_Diagrams.pdf` |
| 2 | API Testing (Postman) | `ocm-api-tests.zip` |
| 3 | Manual Testing – Route Reassignment | `Route_Reassignment_Manual_Test_Documentation.md` |

## Part 1 – System Journeys and Architecture

Integration-flow diagrams for **Campaign Creation** and **Agent Flyer Scan**, for system integration testing (SIT).
- Component overview plus a sequence diagram for each journey
- 14 integration points (IP1–IP14), numbered the same in all diagrams and in the table
- Happy-path and negative/edge checks for each integration point
- Key assumptions, e.g. asynchronous audit log and reporting, and the QR code marked as handed out rather than used

## Part 2 – API Testing (Postman)

Automated tests for the Open Charge Map API: `GET /poi/` and `GET /referencedata/`.
- **39 test cases, 176 checks:** response time (< 1000 ms), status code, JSON schema, business logic, authentication
- **Result:** 168 passed, 8 failed. All 8 failures are intentional tests that document real API defects.
- Test design: equivalence partitioning, boundary value analysis, ISTQB-style IDs and traceability

**How to run:** extract the zip, import the two files from `postman/` into Postman, set `apiKey` in the **Open Charge Map** environment, and run the collection (1 iteration, 300 ms delay). Full instructions, the test report and screenshots are inside the zip.

## Part 3 – Manual Testing

**File:** `Route_Reassignment_Manual_Test_Documentation.md`

Manual test suite for the admin dashboard feature that lets managers reassign routes across campaigns. The document follows the six items in the assignment:

1. **Test Design** – 44 test cases written as manager tasks: functional, negative, edge cases, the 24-hour lock and permissions. Also a table of all 8 combinations of the three reassignment rules.
2. **Test Data Table** – users, campaigns (A–G), agents, routes with their schedules, and a table mapping each test case to its data (e.g. Campaign A → Ivan Petrov → R-101 ⇒ Dimitar Vasilev).
3. **Audit and Email Verification** – 9 API test cases (45–53) checking the audit log, the application logs and a mock inbox (Mailpit).
4. **Bug Reporting Sample** – BUG-142: an agent can be booked on two routes at once when the campaigns are in different timezones.
5. **Assumptions & Risks** – 13 unclear points to confirm with the product owner, and the key risks if edge cases aren't covered.
6. **Checklist for Regression Impact** – grouped by the system components from Part 1.
