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

## Part 3 – Manual Testing: Route Reassignment

Manual test documentation for reassigning routes across campaigns.
- Test plan following ISTQB CTFL v4.0 and ISO/IEC/IEEE 29119-3
- **70 use-case test cases:** functional, negative, edge, 24-hour lock, permissions, audit and email
- Techniques: use case testing, decision table, equivalence partitioning, boundary value analysis, state transition, error guessing
- Test data with relative dates, mapped to test cases; audit and email checks via UI, API, database and a mock inbox
- Traceability matrix, sample defect report, assumptions and risks, regression checklist
