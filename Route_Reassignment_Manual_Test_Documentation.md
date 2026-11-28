# Route Reassignment – Manual Test Documentation

**Feature under test:** Route conflict detection and reassignment auditing (Oppizi admin dashboard)
**Document type:** Test plan, test design and test case specification (structured after ISTQB CTFL v4.0 and ISO/IEC/IEEE 29119-3)

---

## Contents

1. [Introduction](#1-introduction)
2. [Test approach](#2-test-approach)
3. [Test conditions](#3-test-conditions)
4. [Test data](#4-test-data)
5. [Test cases](#5-test-cases)
6. [Audit and email verification](#6-audit-and-email-verification)
7. [Traceability matrix](#7-traceability-matrix)
8. [Sample defect report](#8-sample-defect-report)
9. [Assumptions, open questions and product risks](#9-assumptions-open-questions-and-product-risks)
10. [Regression impact checklist](#10-regression-impact-checklist)

---

## 1. Introduction

### 1.1 Why this document exists

Managers can now move a route from one agent to another, even across campaigns. It sounds like a small feature, but a lot depends on it. If the rules are wrong, the same person ends up booked in two places, a client pays for streets nobody walked, or nobody can tell afterwards who changed what. This document explains how we will test the feature by hand and what "done" means, so the team can decide whether it is ready to ship.

### 1.2 Test object and test basis

The **test object** is the route reassignment flow in the admin dashboard and the API behind it. The **test basis** is the feature description we were given. We split it into six requirements so that every test case can point back to one of them:

| Req. ID | Requirement (from the feature description) | Source |
| --- | --- | --- |
| REQ-01 | A route can be reassigned only before the campaign start date. | Stated |
| REQ-02 | A route can be reassigned only if the receiving agent has no overlapping route at the same time. | Stated |
| REQ-03 | A route can be reassigned only if the location types match (indoor vs. outdoor). | Stated |
| REQ-04 | Every reassignment is logged in the audit system. | Stated |
| REQ-05 | Every reassignment triggers a confirmation email to both agents. | Stated |
| REQ-06 | A reassigned route is locked against further changes for 24 hours. | Stated |
| REQ-07 | Only authorised users can reassign routes or read the audit log. | Implied: not written down, but expected of any admin feature |

### 1.3 Scope

**In scope**

- Reassigning a single route through the admin dashboard and through the API.
- All three eligibility rules, alone and in combination.
- The audit entry, both emails and the 24-hour lock.
- Role-based access to the feature and to the audit log.
- Knock-on effects on agent schedules and the field agent mobile app.

**Out of scope (and why)**

- Load and stress testing, apart from one heavy-schedule check (TC-ED-14). This needs a performance pass of its own.
- Rendering on every email client. We spot-check the HTML and plain-text versions only.
- Translations of the email templates.
- Accessibility of the Reassign dialog. We recommend a separate accessibility review.
- Bulk reassignment, unless it turns out to exist (see A-11).

---

## 2. Test approach

### 2.1 Test level and test types

This is **system testing** with some **system integration testing**, because the email service, the audit store and the mobile app are all involved. Most of the work is **functional testing**. Where the feature makes it necessary, we also do some **non-functional testing**: security (access control, request tampering), reliability (what happens when email or the audit store fails) and a light performance check. When the release is ready, the checklist in section 10 drives **regression testing**. Every fixed defect also gets **confirmation testing**, which means re-running the test case that found it.

### 2.2 Test techniques

| Technique (ISTQB) | How we use it here | Where |
| --- | --- | --- |
| Use case testing | Each test case is a real manager task, not a field check | All sections |
| Decision table testing | Three yes/no rules give eight combinations, and we test all eight | Section 2.3, TC-NG-* |
| Equivalence partitioning | Valid and invalid groups of receiving agents (free, busy, wrong type, inactive, outside the pool) and of campaign states | TC-FN-*, TC-NG-* |
| Boundary value analysis | Campaign start time, the edges of an overlap, the 24-hour lock, midnight and daylight-saving changes | TC-ED-*, TC-LK-* |
| State transition testing | Route states Unlocked → Locked → Unlocked, and what is allowed in each | TC-LK-* |
| Error guessing | Timezones, race conditions, stale pages, double clicks, tampered requests | TC-ED-*, TC-PM-* |
| Exploratory testing | One 60-minute session per build, using the open questions in section 9 as the charter | Not scripted |

### 2.3 Decision table for the eligibility rules

There are three rules (REQ-01 to REQ-03), each either met or not, so there are 2³ = 8 combinations. Only the first row should succeed. All the others must be refused, change nothing, and tell the manager which rule failed.

| # | Before start | No overlap | Type matches | Expected outcome | Test case |
| --- | --- | --- | --- | --- | --- |
| 1 | Yes | Yes | Yes | Reassigned | TC-FN-01, TC-FN-02 |
| 2 | Yes | Yes | No | Refused – type | TC-NG-07, TC-NG-08 |
| 3 | Yes | No | Yes | Refused – overlap | TC-NG-02 to TC-NG-06 |
| 4 | Yes | No | No | Refused – overlap and type | TC-NG-09a |
| 5 | No | Yes | Yes | Refused – started | TC-NG-01 |
| 6 | No | Yes | No | Refused – started and type | TC-NG-09b |
| 7 | No | No | Yes | Refused – started and overlap | TC-NG-09c |
| 8 | No | No | No | Refused – all three | TC-NG-09d |

### 2.4 Risk-based prioritisation

Following ISTQB risk-based testing, each test case gets a priority from the risk level of what it protects, where risk level = likelihood × impact (see section 9.3).

| Priority | Meaning | When it runs |
| --- | --- | --- |
| High | Protects against a high-level product risk; a failure blocks the release | Every build, first |
| Medium | Important behaviour; a failure needs a decision before release | Every regression cycle |
| Low | Polish or unlikely cases | When time allows |

### 2.5 Test environment

- A QA or staging environment with the feature flag switched on. We record the build number in every test run.
- A mock SMTP inbox with an API (Mailpit or MailHog), plus the email provider's event log if staging sends real email.
- An API client (a Postman collection) with tokens for every role in section 4.1, and read-only access to the routes, locks and audit tables.
- A way to control time: either a server clock override, or permission to change campaign start times and lock expiry in the seed data.
- Two browsers or browser profiles for the concurrency cases, and the field agent app on a test phone.

### 2.6 Entry criteria

We start executing when all of these are true:

- The build is on the QA environment and passes a smoke test (log in, open a campaign, open the Reassign dialog).
- The seed script loads the data in section 4 without errors.
- The mock inbox and the audit API can be reached.
- Assumptions A-01 to A-04 have been confirmed by the product owner, or the team has agreed to test against them as written.

### 2.7 Exit criteria

We consider testing complete when:

- 100% of High-priority test cases have been executed and passed.
- At least 95% of all test cases have been executed, and every failure has a defect report.
- No open defects of severity Critical or Major remain, unless the product owner has accepted them in writing.
- Every product risk in section 9.3 is covered by at least one test case that passed.
- The regression checklist in section 10 is complete.

### 2.8 Suspension and resumption

We pause testing if the environment is down, the seed data is broken, or a defect blocks the Reassign flow itself. Once the cause is fixed and the smoke test passes again, we resume and re-run any test case that was in progress.

### 2.9 Test deliverables

This document (test plan, conditions, cases and data), the seed script, the Postman collection, execution logs with pass/fail per test case, defect reports, and a short test summary report at the end.

---

## 3. Test conditions

A test condition is something about the feature that we want to check. Each one traces back to a requirement, and each one is covered by one or more test cases (see the matrix in section 7).

| ID | Test condition | Requirement(s) |
| --- | --- | --- |
| TCOND-01 | A route is reassigned when every eligibility rule is met | REQ-01, REQ-02, REQ-03 |
| TCOND-02 | A route cannot be reassigned once its campaign has started, including at the boundary and across timezones | REQ-01 |
| TCOND-03 | A route cannot be reassigned to an agent who is busy at the same time, in any campaign, in any timezone, and even when two managers act at once | REQ-02 |
| TCOND-04 | A route cannot be reassigned to an agent with a different location type | REQ-03 |
| TCOND-05 | When several rules fail together, the request is refused and the message is clear | REQ-01, REQ-02, REQ-03 |
| TCOND-06 | Each reassignment produces one complete, correct and tamper-proof audit entry, and nothing is reassigned without one | REQ-04 |
| TCOND-07 | Both agents get one correct email each, and email problems do not corrupt the reassignment | REQ-05 |
| TCOND-08 | The reassigned route, and only that route, is locked against every kind of change for exactly 24 hours | REQ-06 |
| TCOND-09 | Only authorised users can reassign or read the audit log, whether they use the UI or the API | REQ-07 |
| TCOND-10 | Related data (route details, schedules, the mobile app) stays consistent after a reassignment | REQ-01 to REQ-06 |

---

## 4. Test data

The seed script loads the same baseline before each test case, so every test starts from a known state and data can be reused. Dates are relative, so the suite works on any day:

- **D** is the day we run the test.
- **T0** is the moment the seed is loaded.
- Route times are in the campaign's own timezone.

### 4.1 Users and roles

| User ID | Name | Role | What they can access |
| --- | --- | --- | --- |
| U-ADM | Anna Admin | Super Admin | All campaigns and the audit log |
| U-M1 | Mark Manager | Campaign Manager | CMP-A to CMP-G; agents in the Sofia team |
| U-M2 | Mila Manager | Campaign Manager | CMP-H only |
| U-VW | Victor Viewer | Viewer / Analyst | Read-only access to all campaigns |
| AG-01 (app) | Alex Ivanov | Field agent (mobile app token) | His own routes only |

### 4.2 Campaigns

| ID | Name | Client | Timezone | Starts | Status | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| CMP-A | Spring Coffee Launch | BeanCo | Europe/Sofia | D+10 00:00 | Scheduled | Mark |
| CMP-B | Gym Membership Drive | FitLife | Europe/Sofia | D+1 00:00 | Scheduled | Mark |
| CMP-C | Food Delivery Promo | QuickEats | Europe/Sofia | D−7 00:00 | Running | Mark |
| CMP-D | Flash Sale Weekend | ShopNow | Europe/Sofia | T0 + 30 min (set at run time) | Scheduled | Mark |
| CMP-E | Sydney Summer Sampling | BeanCo AU | Australia/Sydney | D+1 00:00 AEDT (= D 15:00 Sofia) | Scheduled | Mark |
| CMP-F | Winter Charity Drive | HelpHands | Europe/Sofia | D+12 00:00 | Cancelled | Mark |
| CMP-G | Book Fair Promo | ReadMore | Europe/Sofia | D 18:00 | Scheduled | Mark |
| CMP-H | Кафе „Пролет“ – Pop-up ☕ | Prolet Cafe | Europe/Sofia | D+10 00:00 | Scheduled | Mila |

### 4.3 Agents

| ID | Name | Location type | Team | Status | Email (mock inbox) | Why they are in the data |
| --- | --- | --- | --- | --- | --- | --- |
| AG-01 | Alex Ivanov | Outdoor | Sofia | Active | alex.ivanov@qa.oppizi.test | Current holder of most outdoor routes |
| AG-02 | Maria Petrova | Outdoor | Sofia | Active | maria.petrova@qa.oppizi.test | Busy outdoor agent (conflicts) |
| AG-03 | John Smith | Indoor | Sofia | Active | john.smith@qa.oppizi.test | Busy indoor agent (conflicts) |
| AG-04 | Elena Georgieva | Indoor | Sofia | Active | elena.georgieva@qa.oppizi.test | Current holder of indoor routes |
| AG-05 | Liam Chen | Outdoor | Sofia | Active | liam.chen@qa.oppizi.test | Free outdoor agent (happy path) |
| AG-06 | Sara Novak | Outdoor | Sofia | Deactivated | sara.novak@qa.oppizi.test | Inactive agent |
| AG-07 | Nina Dimitrova | Indoor | Sofia | Active | nina.dimitrova@qa.oppizi.test | Free indoor agent |
| AG-08 | Peter Kolev | Indoor | Sofia | Active | peter.kolev@bounce.invalid | Email bounces; busy in a campaign Mark can't see |
| AG-09 | Omar Haddad | Outdoor | Sofia | Active | omar.haddad@qa.oppizi.test | Has a *cancelled* route in the same slot |
| AG-10 | Ivo Stoyanov | Outdoor | Sofia | Active | ivo.stoyanov@qa.oppizi.test | Busy in the same campaign |
| AG-11 | Chloe Martin | Outdoor | Sydney | Active | chloe.martin@qa.oppizi.test | Not in Mark's team |
| AG-12 | Lara Todorova | Outdoor | Sofia | Active | lara.todorova@qa.oppizi.test | 500 generated routes, none overlapping |

### 4.4 Routes and assignment schedule

| Route | Campaign | Type | Date | Time window | Assigned to | Status |
| --- | --- | --- | --- | --- | --- | --- |
| R-101 | CMP-A | Outdoor | D+12 | 09:00–13:00 | Alex | Scheduled |
| R-102 | CMP-A | Indoor | D+12 | 10:00–12:00 | Elena | Scheduled |
| R-105 | CMP-A | Outdoor | D+14 | 01:00–03:00 | Alex | Scheduled |
| R-106 | CMP-A | Outdoor | D+12 | 15:00–17:00 | Alex | Scheduled |
| R-107 | CMP-A | Outdoor | D+12 | 14:59–16:00 | Alex | Scheduled |
| R-108 | CMP-A | Outdoor | D+15 | 09:00–11:00 | Alex | Scheduled |
| R-110 | CMP-A | Outdoor | D+12 | 12:00–14:00 | Ivo | Scheduled |
| R-111 | CMP-A | Outdoor | D+12 | 08:00–16:00 | Alex | Scheduled |
| R-112 | CMP-A | Outdoor | D+20 | 10:00–12:00 | Alex | Scheduled |
| R-113 | CMP-A | Indoor | D+18 | 10:00–12:00 | Elena | Scheduled |
| R-201 | CMP-B | Outdoor | D+12 | 10:00–12:00 | Maria | Scheduled |
| R-202 | CMP-B | Indoor | D+12 | 09:00–13:00 | John | Scheduled |
| R-203 | CMP-B | Outdoor | D+12 | 13:00–15:00 | Maria | Scheduled |
| R-204 | CMP-B | Outdoor | D+13 → D+14 | 22:00–02:00 | Maria | Scheduled |
| R-206 | CMP-B | Outdoor | D+16 | 09:00–11:00 | Maria | Scheduled |
| R-208 | CMP-B | Outdoor | D+12 | 09:00–13:00 | Omar | Cancelled |
| R-210 | CMP-B | Outdoor | D+12 | 09:00–11:00 | – | Unassigned |
| R-211 | CMP-B | Outdoor | D+15 | 10:00–12:00 | Maria | Scheduled |
| R-212 | CMP-B | Outdoor | D+1 | 09:00–11:00 | Maria | Scheduled |
| R-213 | CMP-B | Indoor | D+1 | 08:00–10:00 | John | Scheduled |
| R-301 | CMP-C | Outdoor | D+1 | 08:00–12:00 | Alex | Scheduled (campaign already running) |
| R-401 | CMP-D | Outdoor | D+2 | 09:00–11:00 | Alex | Scheduled |
| R-501 | CMP-E | Outdoor | D+20 | 18:00–20:00 AEDT (= 09:00–11:00 Sofia) | Liam | Scheduled |
| R-502 | CMP-E | Outdoor | D+3 | 09:00–11:00 AEDT | Alex | Scheduled |
| R-601 | CMP-F | Outdoor | D+12 | 09:00–13:00 | Alex | Campaign cancelled |
| R-701 | CMP-G | Outdoor | D | 19:00–21:00 | Alex | Scheduled |
| R-801 | CMP-H | Outdoor | D+10 | 09:00–11:00 | Alex | Scheduled |
| R-802 | CMP-H | Indoor | D+12 | 10:00–11:00 | Peter | Scheduled |

### 4.5 Data sets: which test case uses which data

Read each row as *campaign → current agent → route, handed to the receiving agent*.

| Data set | Campaign → current agent → route | Receiving agent | What it exercises | Test cases |
| --- | --- | --- | --- | --- |
| DS-01 | CMP-A → Alex → R-101 | Liam | Every rule passes (outdoor) | TC-FN-01, TC-FN-05 to 08, TC-NG-06, TC-NG-12, TC-LK-01 to 08, TC-PM-07, TC-PM-08, TC-AE-01, 02, 04, 05, 08, 09 |
| DS-02 | CMP-A → Elena → R-102 | Nina | Every rule passes (indoor) | TC-FN-02 |
| DS-03 | CMP-B → Maria → R-206 | Liam | A second campaign in the same session | TC-FN-03 |
| DS-04 | CMP-A → Alex → R-101 | Omar | A cancelled route is not a conflict | TC-FN-04, TC-LK-01, TC-LK-04, TC-ED-11 |
| DS-05 | CMP-C → Alex → R-301 | Liam | The campaign has started | TC-NG-01 |
| DS-06 | CMP-A → Alex → R-101 | Ivo | Overlap in the same campaign | TC-NG-02 |
| DS-07 | CMP-A → Alex → R-101 | Maria | Overlap in another campaign | TC-NG-03, TC-LK-09, TC-AE-03, TC-AE-06 |
| DS-08 | CMP-A → Elena → R-102 | John | Indoor overlap in another campaign | TC-NG-04 |
| DS-09 | CMP-A → Elena → R-102 | Peter | Overlap in a campaign Mark can't see | TC-NG-05 |
| DS-10 | CMP-A → Alex → R-101 | Nina | Type mismatch (outdoor → indoor) | TC-NG-07 |
| DS-11 | CMP-A → Elena → R-102 | Liam | Type mismatch (indoor → outdoor) | TC-NG-08 |
| DS-12 | CMP-A → Elena → R-102 | Maria | Overlap and type | TC-NG-09a |
| DS-13 | CMP-C → Alex → R-301 | Nina / Maria / John | Started plus type, overlap, or both | TC-NG-09b to 09d |
| DS-14 | CMP-A → Alex → R-101 | Alex / Sara / Chloe | Receiver who is not valid | TC-NG-10, TC-NG-11, TC-PM-06 |
| DS-15 | CMP-F → Alex → R-601 | Liam | Cancelled campaign | TC-NG-13 |
| DS-16 | CMP-D → Alex → R-401 | Liam, then Omar | Start boundary; lock vs. start | TC-ED-01, TC-ED-02, TC-LK-10 |
| DS-17 | CMP-G → Alex → R-701 | Liam | Start date vs. start time | TC-ED-03 |
| DS-18 | CMP-E → Alex → R-502 | Liam | Campaign timezone | TC-ED-04 |
| DS-19 | CMP-A → Alex → R-106 / R-107 / R-111 / R-105 | Maria | Overlap edges: touching, 1 minute, containing, midnight | TC-ED-05 to 08 |
| DS-20 | CMP-A → Alex → R-112 | Liam | Overlap that only shows in UTC | TC-ED-09 |
| DS-21 | CMP-A → Alex → R-108 and CMP-B → Maria → R-211 | Liam | Two managers at once | TC-ED-10 |
| DS-22 | CMP-H → Alex → R-801 | Liam | Admin access, tampering, non-Latin text | TC-ED-13, TC-PM-01, TC-PM-03 |
| DS-23 | CMP-A → Elena → R-113 | Peter | Email bounce | TC-AE-07 |
| DS-24 | CMP-A → Alex → R-101 | Lara | Heavy schedule | TC-ED-14 |

TC-ED-12, TC-PM-02, TC-PM-04, TC-PM-05, TC-PM-09 and TC-PM-10 reuse DS-01 with a different user. TC-LK-11 uses any DS-01-style route on fixed daylight-saving dates. TC-AE-10 uses R-112 handed to Chloe.

---

## 5. Test cases

### How to read the test cases

Unless a test case says otherwise, these **common preconditions** apply:

- The baseline seed from section 4 is loaded.
- You are logged in as **Mark Manager (U-M1)**.
- The mock inbox is empty.

There are two standard checks you'll see referenced again and again (full steps in section 6.1):

- **PC-1** – the checks after every successful reassignment: one audit entry, two emails, a 24-hour lock, updated schedules.
- **NC-1** – the checks after every refused attempt: nothing changed, no success audit entry, no emails, no lock, and a clear error.

**Every negative test is run twice:** once in the UI, and once by calling `POST /api/v1/routes/{routeId}/reassign` directly with the same data. A button that's greyed out is good UX, but it isn't protection. The server has to refuse the request too.

Each test case lists its **objective**, **traceability** (requirement and test condition), **technique**, **priority**, **test data**, **steps** and **expected result**.

---

### 5.1 Functional – the happy paths

#### TC-FN-01 · Hand an outdoor route to a free outdoor agent

- **Objective:** Confirm that the basic flow works when every rule is met.
- **Traces to:** REQ-01, REQ-02, REQ-03 → TCOND-01 · **Technique:** Use case, decision table row 1 · **Priority:** High
- **Test data:** DS-01 (R-101, Alex ⇒ Liam)

**Steps**

1. Go to Campaigns → Spring Coffee Launch → Routes and open R-101.
2. Click **Reassign**, choose Liam Chen and confirm.
3. Open Alex's schedule, then Liam's.
4. Run PC-1.

**Expected result**

- A success message appears and R-101 now shows Liam as the agent.
- R-101 is no longer in Alex's schedule and appears in Liam's. Liam's other route (R-501, a different day) is untouched.
- PC-1 passes.

---

#### TC-FN-02 · Hand an indoor route to a free indoor agent

- **Objective:** Confirm the same flow for indoor routes, the other valid type.
- **Traces to:** REQ-01–03 → TCOND-01 · **Technique:** Use case, equivalence partitioning · **Priority:** High
- **Test data:** DS-02 (R-102, Elena ⇒ Nina)

**Steps:** As TC-FN-01, using R-102 and Nina.

**Expected result:** As TC-FN-01. R-102 moves to Nina and PC-1 passes.

---

#### TC-FN-03 · Reassign routes in two different campaigns in one session

- **Objective:** Make sure each reassignment is recorded against the right campaign when a manager works across campaigns.
- **Traces to:** REQ-04, REQ-05 → TCOND-01, TCOND-06 · **Technique:** Use case · **Priority:** Medium
- **Test data:** DS-01, then DS-03 (R-206, Maria ⇒ Liam)

**Steps**

1. Reassign R-101 to Liam from Spring Coffee Launch.
2. Without logging out, reassign R-206 to Liam from Gym Membership Drive.
3. Look up both routes in the audit log, and check the inbox.

**Expected result**

- Both reassignments succeed.
- Each audit entry names its own campaign (CMP-A and CMP-B).
- Four emails arrive, and each one names the correct campaign.
- Each route has its own lock.

---

#### TC-FN-04 · A cancelled route doesn't count as a clash

- **Objective:** Confirm that the overlap check ignores routes that have been cancelled.
- **Traces to:** REQ-02 → TCOND-01, TCOND-03 · **Technique:** Equivalence partitioning (route status) · **Priority:** Medium
- **Test data:** DS-04 (R-101 ⇒ Omar, who has the cancelled route R-208 at the same time)

**Steps:** Reassign R-101 to Omar, then run PC-1.

**Expected result:** The reassignment is allowed, because a cancelled route isn't a real commitment. PC-1 passes.

---

#### TC-FN-05 · The agents see the change in the mobile app

- **Objective:** Make sure agents in the field aren't left with an out-of-date schedule.
- **Traces to:** REQ-01–03 → TCOND-10 · **Technique:** Use case (system integration) · **Priority:** Medium
- **Test data:** DS-01

**Steps**

1. Log in to the agent app as Alex on one phone and as Liam on another.
2. Put Alex's phone in airplane mode.
3. Reassign R-101 to Liam in the dashboard.
4. On Liam's phone, wait for the push notification or pull to refresh.
5. Turn airplane mode off on Alex's phone.

**Expected result**

- R-101 appears in Liam's app with the right date, time, area and campaign.
- Once Alex's phone reconnects, R-101 disappears from his list.
- No duplicate routes appear on either phone.

---

#### TC-FN-06 · The agent picker steers the manager towards valid choices

- **Objective:** Check that the dialog helps the manager pick an eligible agent instead of letting them fail.
- **Traces to:** REQ-02, REQ-03 → TCOND-03, TCOND-04 · **Technique:** Equivalence partitioning · **Priority:** Medium
- **Test data:** R-101

**Steps:** Open the Reassign dialog for R-101 and look through the agent list, using search as well.

**Expected result**

- Liam and Omar can be selected.
- Maria and Ivo are flagged as having an overlapping route.
- Nina and John are flagged as a location type mismatch.
- Sara (deactivated) isn't listed, and Alex (the current agent) can't be selected.
- If the UI lists every agent without flags, that's acceptable only if submitting is then refused (see section 5.2).

---

#### TC-FN-07 · Add a reason for the reassignment (if the field exists)

- **Objective:** Check that a reason is stored safely and shows up in the audit trail.
- **Traces to:** REQ-04 → TCOND-06 · **Technique:** Boundary value analysis, error guessing · **Priority:** Low
- **Test data:** DS-01, reason: *"Alex is on sick leave"*

**Steps**

1. Reassign R-101 to Liam with the reason above.
2. Reset the data and repeat with a 500+ character reason.
3. Reset again and repeat with the reason `<b>test</b>`.

**Expected result**

- The reason appears in the audit entry.
- Text over the length limit is refused with a clear message.
- The HTML is stored and shown as plain text, never rendered.

---

#### TC-FN-08 · Only the agent changes, nothing else

- **Objective:** Make sure reassigning doesn't silently change other route details.
- **Traces to:** REQ-01–03 → TCOND-10 · **Technique:** Use case · **Priority:** High
- **Test data:** DS-01

**Steps**

1. Save the response of `GET /api/v1/routes/R-101`.
2. Reassign R-101 to Liam.
3. Call the same endpoint again and compare the two responses.

**Expected result:** Only the agent and the lock fields have changed. The time window, area, location type, flyer quantity, campaign and client are exactly the same.

---

### 5.2 Negative – when the rules should say no

#### TC-NG-01 · Reassign a route in a campaign that has already started

- **Objective:** Confirm that REQ-01 is enforced in both the UI and the API.
- **Traces to:** REQ-01 → TCOND-02 · **Technique:** Decision table row 5 · **Priority:** High
- **Test data:** DS-05 (R-301 in Food Delivery Promo, running since D−7 ⇒ Liam)

**Steps**

1. Open R-301 and look at the Reassign button.
2. Send the reassign request through the API.
3. Run NC-1.

**Expected result**

- The UI disables Reassign and explains why, or refuses on submit with a message like "This campaign has already started".
- The API returns a 4xx error (for example 409 or 422) with a code such as `CAMPAIGN_STARTED`.
- NC-1 passes.

---

#### TC-NG-02 · The receiving agent is busy in the same campaign

- **Objective:** Confirm the overlap check within one campaign.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Decision table row 3 · **Priority:** High
- **Test data:** DS-06 (R-101, 09:00–13:00 ⇒ Ivo, who has R-110 from 12:00 to 14:00)

**Steps:** Try the reassignment in the UI, then through the API. Run NC-1.

**Expected result:** The request is refused. The message tells the manager *why* and names R-110 and its time, so they can fix the situation. NC-1 passes.

---

#### TC-NG-03 · The receiving agent is busy in another campaign

- **Objective:** Confirm that the overlap check looks across every campaign, not just the current one.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Decision table row 3 · **Priority:** High
- **Test data:** DS-07 (R-101 ⇒ Maria, who has R-201 in Gym Membership Drive, 10:00–12:00)

**Steps:** As TC-NG-02.

**Expected result:** Refused because of the overlap with R-201. NC-1 passes.

---

#### TC-NG-04 · The receiving agent already has an overlapping indoor route in another campaign

- **Objective:** This is the example from the brief. A matching location type must not hide a time clash.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Decision table row 3 · **Priority:** High
- **Test data:** DS-08 (R-102, indoor, 10:00–12:00 ⇒ John, who has indoor R-202 in Gym Membership Drive, 09:00–13:00)

**Steps:** As TC-NG-02.

**Expected result:** Refused for overlap, even though both routes are indoor. NC-1 passes.

---

#### TC-NG-05 · The clash is in a campaign the manager can't see

- **Objective:** Make sure the rule still applies when the manager doesn't have access to the other campaign, and that the error doesn't leak that campaign's details.
- **Traces to:** REQ-02, REQ-07 → TCOND-03, TCOND-09 · **Technique:** Error guessing · **Priority:** High
- **Test data:** DS-09 (R-102 ⇒ Peter, who has R-802 in Mila's campaign CMP-H, 10:00–11:00)

**Steps:** As Mark, try the reassignment in the UI and through the API. Run NC-1.

**Expected result:** Refused for overlap. The message says Peter is busy at that time but doesn't reveal CMP-H's name or client (A-08). NC-1 passes.

---

#### TC-NG-06 · A clash appears while the dialog is still open

- **Objective:** Make sure the server checks again at the moment of saving, instead of trusting what the dialog showed earlier.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Error guessing (stale data) · **Priority:** High
- **Test data:** DS-01, plus the unassigned route R-210 (09:00–11:00)

**Steps**

1. In tab 1, open Reassign for R-101 and pick Liam, but don't confirm yet.
2. In tab 2, assign R-210 to Liam.
3. Back in tab 1, confirm.

**Expected result:** Refused for overlap with R-210. NC-1 passes.

---

#### TC-NG-07 · Outdoor route to an indoor agent

- **Objective:** Confirm REQ-03 in one direction.
- **Traces to:** REQ-03 → TCOND-04 · **Technique:** Decision table row 2 · **Priority:** High
- **Test data:** DS-10 (R-101 ⇒ Nina, indoor and free)

**Steps:** As TC-NG-02.

**Expected result:** Refused because the location types don't match. NC-1 passes.

---

#### TC-NG-08 · Indoor route to an outdoor agent

- **Objective:** Confirm REQ-03 in the other direction.
- **Traces to:** REQ-03 → TCOND-04 · **Technique:** Decision table row 2 · **Priority:** High
- **Test data:** DS-11 (R-102 ⇒ Liam, outdoor and free)

**Steps:** As TC-NG-02.

**Expected result:** Refused because the location types don't match. NC-1 passes.

---

#### TC-NG-09a to 09d · More than one rule fails at once

- **Objective:** Cover the remaining rows of the decision table and check the error message when several things are wrong.
- **Traces to:** REQ-01–03 → TCOND-05 · **Technique:** Decision table rows 4, 6, 7, 8 · **Priority:** Medium

| Variant | Data | Rules that fail |
| --- | --- | --- |
| 09a | R-102 ⇒ Maria (outdoor, busy 10:00–12:00) | Overlap and type |
| 09b | R-301 ⇒ Nina (indoor, free) | Started and type |
| 09c | R-301 ⇒ Maria (busy with R-212, D+1 09:00–11:00) | Started and overlap |
| 09d | R-301 ⇒ John (indoor, busy with R-213, D+1 08:00–10:00) | All three |

**Steps:** For each variant, try in the UI and through the API. Run NC-1.

**Expected result:** Every variant is refused. The error lists every failed rule, or the first one in a documented order (A-06). Ideally the manager learns everything that's wrong in a single attempt.

---

#### TC-NG-10 · "Reassign" to the agent who already has the route

- **Objective:** Make sure a no-op doesn't create audit noise, emails or a lock.
- **Traces to:** REQ-04–06 → TCOND-06, TCOND-08 · **Technique:** Equivalence partitioning · **Priority:** Medium
- **Test data:** DS-14 (R-101 ⇒ Alex)

**Steps:** Try to pick Alex in the UI. Then send the API request with `agentId = AG-01`.

**Expected result:** Alex can't be picked in the UI, and the API returns a 4xx. There's no audit entry, no email and no lock.

---

#### TC-NG-11 · Reassign to a deactivated agent

- **Objective:** Make sure routes can't go to someone who can no longer work.
- **Traces to:** REQ-07 (implied) → TCOND-09 · **Technique:** Equivalence partitioning · **Priority:** Medium
- **Test data:** DS-14 (R-101 ⇒ Sara)

**Steps:** Search for Sara in the picker, then send the API request with her ID.

**Expected result:** Sara doesn't appear in the picker, and the API refuses with an "agent inactive" error. NC-1 passes.

---

#### TC-NG-12 · The campaign start is moved earlier while the dialog is open

- **Objective:** Make sure REQ-01 is checked at the moment of saving.
- **Traces to:** REQ-01 → TCOND-02 · **Technique:** Error guessing (stale data) · **Priority:** Medium
- **Test data:** DS-01

**Steps**

1. Mark opens Reassign for R-101 and picks Liam.
2. Anna changes the start of Spring Coffee Launch to the current time.
3. Mark confirms.

**Expected result:** Refused because the campaign has started. Nothing is half-saved. NC-1 passes.

---

#### TC-NG-13 · Reassign a route in a cancelled campaign

- **Objective:** Make sure routes in cancelled campaigns can't be changed.
- **Traces to:** REQ-01 → TCOND-02 · **Technique:** Equivalence partitioning (campaign status) · **Priority:** Low
- **Test data:** DS-15 (R-601 ⇒ Liam)

**Steps:** Open R-601, then send the API request.

**Expected result:** Reassign isn't offered, and the API returns a 4xx (A-13).

---

#### TC-NG-14 · Wrong or broken IDs in the request

- **Objective:** Make sure bad input fails cleanly instead of crashing.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Error guessing · **Priority:** Low
- **Test data:** `routeId = R-999`; `agentId` set to `AG-999`, `""`, `null`, and `' OR 1=1 --`

**Steps:** Send one API request per value.

**Expected result:** Each request returns a 400 or 404 with a clear error code. There's never a 500 error, and nothing is written.

---

### 5.3 Edge and boundary cases

#### TC-ED-01 · One minute before the campaign starts

- **Objective:** Test the last valid moment (boundary value analysis on REQ-01).
- **Traces to:** REQ-01 → TCOND-02 · **Technique:** Boundary value analysis · **Priority:** High
- **Test data:** DS-16 (R-401 in Flash Sale Weekend, which starts at T0 + 30 min ⇒ Liam)

**Steps:** Set the clock, or move the campaign start, so that it's one minute before the start. Reassign, then run PC-1.

**Expected result:** The reassignment is allowed and PC-1 passes.

---

#### TC-ED-02 · Exactly at the start, and one minute after

- **Objective:** Test the first invalid moments.
- **Traces to:** REQ-01 → TCOND-02 · **Technique:** Boundary value analysis · **Priority:** High
- **Test data:** DS-16

**Steps:** Try at exactly the start time (00 seconds). Reset and try again one minute after.

**Expected result:** Both attempts are refused because the campaign has started (A-02). NC-1 passes.

---

#### TC-ED-03 · Same day, but before the start time

- **Objective:** Find out whether "start date" means the date or the exact date and time.
- **Traces to:** REQ-01 → TCOND-02 · **Technique:** Boundary value analysis · **Priority:** Medium
- **Test data:** DS-17 (R-701 in Book Fair Promo, which starts today at 18:00 ⇒ Liam)

**Steps:** At 10:00 today, reassign R-701 to Liam.

**Expected result:** If the rule uses date and time, the reassignment is allowed. If it uses only the date, it's refused. Record the actual behaviour against A-02 and get the product owner to confirm.

---

#### TC-ED-04 · The campaign has already started in its own timezone

- **Objective:** Make sure "started" is judged in the campaign's timezone, not the manager's browser.
- **Traces to:** REQ-01 → TCOND-02 · **Technique:** Boundary value analysis, error guessing · **Priority:** High
- **Test data:** DS-18 (R-502 in Sydney Summer Sampling, which starts D+1 00:00 Sydney time = D 15:00 Sofia time ⇒ Liam)

**Steps**

1. At D 14:30 Sofia time, reassign R-502 to Liam.
2. Reset the data and try again at D 15:30 Sofia time.

**Expected result:** The 14:30 attempt is allowed. The 15:30 attempt is refused, because it's already the next day in Sydney.

---

#### TC-ED-05 · Back-to-back routes that touch but don't overlap

- **Objective:** Make sure an agent can work two consecutive shifts.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Boundary value analysis · **Priority:** High
- **Test data:** DS-19 (R-106, 15:00–17:00 ⇒ Maria, whose R-203 ends at 15:00)

**Steps:** Reassign, then run PC-1.

**Expected result:** Allowed. A route ending at 15:00 and another starting at 15:00 don't overlap (A-03).

---

#### TC-ED-06 · A one-minute overlap

- **Objective:** Test the smallest real overlap.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Boundary value analysis · **Priority:** High
- **Test data:** DS-19 (R-107, 14:59–16:00 ⇒ Maria, whose R-203 ends at 15:00)

**Steps:** Try the reassignment, then run NC-1.

**Expected result:** Refused for overlap.

---

#### TC-ED-07 · The new route completely covers existing ones

- **Objective:** Catch an overlap check that only looks at start or end times.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Boundary value analysis · **Priority:** Medium
- **Test data:** DS-19 (R-111, 08:00–16:00 ⇒ Maria, who has R-201 10:00–12:00 and R-203 13:00–15:00)

**Steps:** Try the reassignment, then run NC-1.

**Expected result:** Refused, and the message lists both conflicting routes.

---

#### TC-ED-08 · An overlap across midnight

- **Objective:** Catch an overlap check that only compares routes on the same date.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Boundary value analysis · **Priority:** Medium
- **Test data:** DS-19 (R-105, D+14 01:00–03:00 ⇒ Maria, whose R-204 runs from D+13 22:00 to D+14 02:00)

**Steps:** Try the reassignment, then run NC-1.

**Expected result:** Refused for overlap.

---

#### TC-ED-09 · An overlap you can only see in UTC

- **Objective:** Catch an overlap check that compares local clock times instead of real time.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Error guessing · **Priority:** High
- **Test data:** DS-20 (R-112, Sofia, D+20 10:00–12:00 ⇒ Liam, whose R-501 runs D+20 18:00–20:00 Sydney time = 09:00–11:00 Sofia time)

**Steps:** Try the reassignment, then run NC-1.

**Expected result:** Refused. The local clock times look fine, but in real time the routes overlap from 10:00 to 11:00 Sofia time. *(The sample defect in section 8 describes this case failing.)*

---

#### TC-ED-10 · Two managers book the same agent for the same time

- **Objective:** Make sure two simultaneous requests can't both get past the overlap check.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Error guessing (concurrency) · **Priority:** High
- **Test data:** DS-21 (Mark: R-108, D+15 09:00–11:00 ⇒ Liam; Anna: R-211, D+15 10:00–12:00 ⇒ Liam)

**Steps:** Prepare both dialogs in two browsers and confirm within the same second, or fire both API requests in parallel.

**Expected result:** Exactly one request succeeds. The other is refused for overlap. Liam never ends up with both routes.

---

#### TC-ED-11 · Two managers reassign the same route at once

- **Objective:** Make sure there's exactly one winner and one set of side effects.
- **Traces to:** REQ-04–06 → TCOND-06–08 · **Technique:** Error guessing (concurrency) · **Priority:** High
- **Test data:** DS-01 and DS-04 (Mark: R-101 ⇒ Liam; Anna: R-101 ⇒ Omar)

**Steps:** Confirm both at the same moment.

**Expected result:** One succeeds, and the other gets a lock or conflict error. There's one audit entry, one pair of emails and one lock.

---

#### TC-ED-12 · Double click, or the request is sent twice

- **Objective:** Make sure an impatient click or a network retry doesn't create duplicates.
- **Traces to:** REQ-04–06 → TCOND-06–08 · **Technique:** Error guessing · **Priority:** Medium
- **Test data:** DS-01

**Steps**

1. Double-click **Confirm**.
2. Reset the data, then replay the same API request within one second.

**Expected result:** One reassignment, one audit entry and two emails in total. The repeated request either gets the lock error or a harmless repeat of the first answer.

---

#### TC-ED-13 · Non-Latin characters and emoji in names

- **Objective:** Make sure real-world campaign names don't break emails or the audit log.
- **Traces to:** REQ-04, REQ-05 → TCOND-06, TCOND-07 · **Technique:** Error guessing · **Priority:** Low
- **Test data:** DS-22 (R-801 in *Кафе „Пролет“ – Pop-up ☕* ⇒ Liam, done by Anna)

**Steps:** Reassign, then open both emails (HTML and plain text) and the audit entry.

**Expected result:** The campaign name shows correctly everywhere, with no garbled characters.

---

#### TC-ED-14 · An agent with a very full schedule

- **Objective:** Check that the overlap check stays fast for busy agents.
- **Traces to:** REQ-02 → TCOND-03 · **Technique:** Non-functional (performance, light) · **Priority:** Low
- **Test data:** DS-24 (R-101 ⇒ Lara, who has 500 future routes)

**Steps:** Open the dialog, reassign, and time the request.

**Expected result:** Allowed, with a response in under 2 seconds. Agree this target with the team.

---

### 5.4 The 24-hour lock

The lock is easiest to think of as a small state machine:

```
             successful reassignment
 Unlocked ────────────────────────────▶ Locked (lockedUntil = now + 24 h)
    ▲                                     │
    └──────────── 24 hours pass ──────────┘
     In Locked: every change is refused, by every role, through every channel
```

For TC-LK-01 to TC-LK-08, R-101 has just been reassigned from Alex to Liam (TC-FN-01) at time **T**.

#### TC-LK-01 · Try to reassign the route again straight away

- **Objective:** Confirm that the lock is created and enforced.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** State transition (Locked + reassign) · **Priority:** High
- **Test data:** R-101 (now Liam's) ⇒ Omar

**Steps:** One minute after T, try the reassignment in the UI and through the API.

**Expected result:** Refused with a message like "This route is locked until [T + 24 h]", shown in the manager's timezone. The API returns 423 or 409 with `lockedUntil`. NC-1 passes.

---

#### TC-LK-02 · Try to undo by handing it back

- **Objective:** Make sure there's no quiet way around the lock.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** State transition · **Priority:** High
- **Test data:** R-101 (now Liam's) ⇒ Alex

**Steps:** Five minutes after T, try to give R-101 back to Alex.

**Expected result:** Refused, exactly as in TC-LK-01.

---

#### TC-LK-03 · Try every other kind of change during the lock

- **Objective:** "Changed" means any change, not just another reassignment (A-04).
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** State transition, error guessing · **Priority:** High
- **Test data:** R-101

**Steps:** While R-101 is locked, try each of these in the UI and then through the API (`PATCH` or `DELETE`):

1. Change the time window.
2. Change the area on the map.
3. Change the location type.
4. Unassign the agent.
5. Delete the route.
6. Include it in a bulk edit.
7. Update it through a CSV import.

**Expected result:** Every attempt is refused with the lock message, and the route data is unchanged.

---

#### TC-LK-04 · Right before and right after the lock ends

- **Objective:** Test the lock's boundary.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** Boundary value analysis · **Priority:** High
- **Test data:** R-101 (now Liam's) ⇒ Omar

**Steps:** Using the clock override (or by moving `lockedUntil` in the seed), try at T + 23:59:00, then at T + 24:00:01.

**Expected result:** The first attempt is refused. The second is allowed and starts a new 24-hour lock.

---

#### TC-LK-05 · Only the reassigned route is locked

- **Objective:** Make sure the lock doesn't freeze anything else.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** Equivalence partitioning · **Priority:** Medium
- **Test data:** R-106 (Alex), R-501 (Liam), R-102 (Elena)

**Steps:** During the lock, edit and reassign each of these routes.

**Expected result:** All the changes are allowed. Nothing else belonging to Alex or Liam is locked.

---

#### TC-LK-06 · The lock is visible to the user

- **Objective:** Managers should understand why they can't edit a route.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** Use case · **Priority:** Low
- **Test data:** R-101

**Steps:** Look at the route list, the route details and `GET /api/v1/routes/R-101`.

**Expected result:** The UI shows a lock badge or countdown. The API returns `locked: true` and `lockedUntil` in UTC.

---

#### TC-LK-07 · Even a Super Admin respects the lock

- **Objective:** Find out whether there's an admin override and, if so, whether it's controlled.
- **Traces to:** REQ-06, REQ-07 → TCOND-08 · **Technique:** State transition · **Priority:** Medium
- **Test data:** R-101 ⇒ Omar, done by Anna

**Steps:** During the lock, Anna tries the reassignment.

**Expected result:** Refused. If an override exists, it asks for a reason and is recorded in the audit log as an override (A-04).

---

#### TC-LK-08 · The lock survives a restart

- **Objective:** Make sure the lock is stored properly, not just held in memory or a cache.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** Error guessing (reliability) · **Priority:** Low
- **Test data:** R-101

**Steps:** Restart the application service or clear the cache on staging, then repeat TC-LK-01.

**Expected result:** Still refused.

---

#### TC-LK-09 · A refused attempt doesn't lock the route

- **Objective:** Only a *successful* reassignment should start the lock.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** State transition (Unlocked + refused request = still Unlocked) · **Priority:** High
- **Test data:** DS-07, then DS-01

**Steps:** Run TC-NG-03 (R-101 to Maria, refused). Straight after, reassign R-101 to Liam.

**Expected result:** The second reassignment succeeds.

---

#### TC-LK-10 · When the lock ends, the start rule still applies

- **Objective:** Make sure the end of a lock doesn't reopen a route in a campaign that has started.
- **Traces to:** REQ-01, REQ-06 → TCOND-02, TCOND-08 · **Technique:** State transition · **Priority:** Medium
- **Test data:** DS-16 (R-401 ⇒ Liam ten minutes before the start, then ⇒ Omar after 24 hours)

**Steps:** Reassign R-401 to Liam ten minutes before the campaign starts. After the lock ends, try to reassign it to Omar.

**Expected result:** The second attempt is refused because the campaign has started.

---

#### TC-LK-11 · A lock that spans a daylight-saving change

- **Objective:** Make sure "24 hours" means 24 real hours.
- **Traces to:** REQ-06 → TCOND-08 · **Technique:** Boundary value analysis · **Priority:** Low
- **Test data:** Any route reassigned to Liam on 27 March 2027 at 12:00 Sofia time. Clocks go forward on 28 March.

**Steps:** Check `lockedUntil`. Try to change the route at 12:00 and again at 13:01 local time on 28 March.

**Expected result:** Refused at 12:00 and allowed at 13:01, because the lock ends 24 real hours later, at 13:00 local time.

---

### 5.5 Permissions and security

#### TC-PM-01 · A Super Admin can reassign in any campaign

- **Objective:** Confirm the top role works across campaigns and is recorded correctly.
- **Traces to:** REQ-07, REQ-04 → TCOND-09 · **Technique:** Equivalence partitioning (roles) · **Priority:** Medium
- **Test data:** DS-22 (R-801 in Mila's campaign ⇒ Liam, done by Anna)

**Steps:** Reassign, then run PC-1.

**Expected result:** Allowed. The audit entry shows Anna's user ID and the role `SUPER_ADMIN`.

---

#### TC-PM-02 · A manager tries a campaign that isn't theirs

- **Objective:** Make sure managers stay inside their own campaigns.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Equivalence partitioning (roles) · **Priority:** High
- **Test data:** DS-01, done by Mila

**Steps**

1. Look for Spring Coffee Launch in Mila's dashboard.
2. Send the reassign request with Mila's token.
3. Run NC-1.

**Expected result:** Mila can't see the campaign. The API returns 403, or 404 so as not to confirm the route exists. The attempt is logged as a security event (A-09).

---

#### TC-PM-03 · A tampered request (IDOR)

- **Objective:** Make sure the server checks access to *the route in the request*, not just whether the user is logged in.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Error guessing (security) · **Priority:** High
- **Test data:** DS-22, done by Mila

**Steps**

1. As Mila, reassign R-801 in her own campaign and capture the request in DevTools or Postman.
2. Change only the route ID to R-101 and send it again.

**Expected result:** The first request works. The changed one gets a 403, and R-101 is unchanged.

---

#### TC-PM-04 · A read-only user tries to reassign

- **Objective:** Make sure viewers really are read-only.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Equivalence partitioning (roles) · **Priority:** High
- **Test data:** DS-01, done by Victor

**Steps:** Look for the Reassign button on R-101. Then send the API request with Victor's token.

**Expected result:** There's no Reassign button, and the API returns 403.

---

#### TC-PM-05 · A field agent calls the API directly

- **Objective:** Make sure agents can't move routes themselves, even their own.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Equivalence partitioning (roles) · **Priority:** High
- **Test data:** DS-01, using Alex's mobile app token

**Steps:** Send the reassign request with Alex's token.

**Expected result:** The API returns 403.

---

#### TC-PM-06 · The receiving agent is outside the manager's team

- **Objective:** Find out whether managers are limited to their own pool of agents.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Equivalence partitioning · **Priority:** Medium
- **Test data:** DS-14 (R-101 ⇒ Chloe, Sydney team)

**Steps:** Search for Chloe in the picker. Then send the API request with her ID.

**Expected result:** Chloe isn't offered in the picker, and the API refuses the request (A-10).

---

#### TC-PM-07 · Access is removed while the dialog is open

- **Objective:** Make sure permission is checked when saving, not only when the page loads.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Error guessing (stale data) · **Priority:** Medium
- **Test data:** DS-01

**Steps**

1. Mark opens the Reassign dialog.
2. Anna removes Mark from Spring Coffee Launch.
3. Mark confirms.

**Expected result:** The request gets a 403 and nothing changes.

---

#### TC-PM-08 · The session expires before confirming

- **Objective:** Make sure an expired login never half-saves anything.
- **Traces to:** REQ-07 → TCOND-09 · **Technique:** Error guessing · **Priority:** Medium
- **Test data:** DS-01

**Steps:** Open the dialog. Log out in another tab, or wait for the session timeout. Then confirm.

**Expected result:** The request gets a 401 and Mark is sent to the login page. After logging back in, R-101 is unchanged.

---

#### TC-PM-09 · Who can read the audit log

- **Objective:** The audit log holds personal data, so access to it must be limited.
- **Traces to:** REQ-04, REQ-07 → TCOND-06, TCOND-09 · **Technique:** Equivalence partitioning (roles) · **Priority:** Medium
- **Test data:** The audit entry from TC-FN-01

**Steps:** Ask for the entry as Anna, Mark, Mila, Victor and Alex, through both the UI and `GET /api/v1/audit-logs`.

**Expected result:** Only the roles that policy allows can see the entry. For example, Anna sees everything, Mark sees his own campaigns, and Mila and Alex see nothing.

---

#### TC-PM-10 · Nobody can edit or delete audit entries

- **Objective:** An audit log is only useful if it can't be rewritten.
- **Traces to:** REQ-04 → TCOND-06 · **Technique:** Error guessing (security) · **Priority:** High
- **Test data:** The audit entry from TC-FN-01

**Steps:** As Anna, send `PUT`, `PATCH` and `DELETE` requests to `/api/v1/audit-logs/{id}`.

**Expected result:** Every request is refused with 403 or 405, and the entry is unchanged.

---

### 5.6 Audit and email

The test cases for REQ-04 and REQ-05 are in section 6.4, next to the verification steps they use.

---

## 6. Audit and email verification

We check every reassignment in three places: the audit log (through the UI, the API and the database), the mock inbox, and the route's lock fields. The endpoint and field names below are our assumptions. Swap in the real ones once the API contract is shared.

### 6.1 The standard checks

**PC-1 – after every successful reassignment**

1. **Audit:** there's exactly one new `ROUTE_REASSIGNED` entry for the route, with the fields in 6.2.
2. **Email:** within 2 minutes there are exactly two new emails, one to the previous agent and one to the new agent, with the content in 6.3.
3. **Lock:** `lockedUntil` is the audit timestamp plus 24 hours, to within a second.
4. **Data:** the route shows the new agent, and both agents' schedules are up to date.

**NC-1 – after every refused attempt**

1. The route is unchanged: same agent, `locked: false`.
2. There's no `ROUTE_REASSIGNED` entry. If A-09 is confirmed, there's one `ROUTE_REASSIGNMENT_REJECTED` entry listing the failed rules.
3. No agent received an email. The inbox count hasn't changed.
4. The API returned a 4xx with a machine-readable code, and the UI message names the failed rule(s) in plain words.

### 6.2 Checking the audit log

1. Write down the current UTC time as `T_before`.
2. Do the reassignment and save the `X-Request-Id` header from the response.
3. **UI:** go to Admin → Audit log, filter by *Entity = Route* and *ID = R-101*, and open the newest entry.
4. **API:** call `GET /api/v1/audit-logs?entityType=ROUTE&entityId=R-101&from={T_before}` with Anna's token. You should get a 200 response with exactly one new entry.
5. **Database (read-only):** run
   `SELECT * FROM audit_log WHERE entity_id = 'R-101' AND created_at >= :T_before ORDER BY created_at;`
6. Compare the three field by field. The UI may show times in your own timezone, but the stored value must be UTC.

**What a correct entry looks like (DS-01):**

```json
{
  "eventType": "ROUTE_REASSIGNED",
  "entityType": "ROUTE",
  "entityId": "R-101",
  "campaignId": "CMP-A",
  "fromAgentId": "AG-01",
  "toAgentId": "AG-05",
  "actor": { "userId": "U-M1", "role": "CAMPAIGN_MANAGER" },
  "timestamp": "<UTC ISO-8601, between T_before and now>",
  "lockedUntil": "<timestamp + 24h>",
  "reason": "<if one was entered, otherwise null>",
  "channel": "ADMIN_UI | API",
  "requestId": "<same as the X-Request-Id header>",
  "emailNotificationIds": ["<id for AG-01>", "<id for AG-05>"]
}
```

### 6.3 Checking the emails (mock inbox)

1. Before the test, empty the inbox: `DELETE {mailpit}/api/v1/messages`.
2. Do the reassignment.
3. Every 10 seconds, for up to 2 minutes, check `GET {mailpit}/api/v1/search?query=to:liam.chen@qa.oppizi.test`, and the same for alex.ivanov.
4. **Count:** there should be exactly two messages in the whole inbox, with nobody in CC or BCC.
5. **New agent's email (Liam):** the subject names the route and campaign. The body gives the route ID, campaign, date, time window *with timezone*, area or address, location type, and who to contact. The app link opens R-101.
6. **Previous agent's email (Alex):** it tells him clearly that R-101 is no longer in his schedule and repeats the route details. It may show Liam's name, but not his phone number or email address (A-12).
7. **Both emails:** check the HTML and plain-text versions and the sender address, and make sure no template placeholders such as `{{route_id}}` are left.
8. **Delivery trail:** check the app's notification (outbox) table and, if staging uses a real provider, its event log (processed → delivered or bounced). The `requestId` should match the audit entry, so you can follow one reassignment end to end.

### 6.4 Audit and email test cases

#### TC-AE-01 · The audit entry is complete

- **Traces to:** REQ-04 → TCOND-06 · **Technique:** Use case · **Priority:** High · **Data:** DS-01
- **Steps:** Follow 6.2, steps 1 to 4.
- **Expected result:** One entry that matches the sample above, with no missing fields.

#### TC-AE-02 · The UI, API and database agree

- **Traces to:** REQ-04 → TCOND-06 · **Technique:** Use case · **Priority:** Medium · **Data:** DS-01
- **Steps:** Follow 6.2, steps 3 to 6.
- **Expected result:** The values are the same everywhere, and the stored times are in UTC.

#### TC-AE-03 · A refused attempt in the audit log

- **Traces to:** REQ-04 → TCOND-06 · **Technique:** Use case · **Priority:** Medium · **Data:** DS-07
- **Steps:** Run TC-NG-03, then query the audit log.
- **Expected result:** There's no `ROUTE_REASSIGNED` entry. If A-09 holds, there's a refusal entry with the code `OVERLAP` and the ID of the conflicting route.

#### TC-AE-04 · The history of a route reads as a chain

- **Traces to:** REQ-04 → TCOND-06 · **Technique:** Use case · **Priority:** Medium · **Data:** DS-01, then DS-04 after the lock ends
- **Steps:** Reassign R-101 from Alex to Liam. After 24 hours, reassign it from Liam to Omar. Open the route's history.
- **Expected result:** Two entries, in order. The second entry's "from" agent is the first entry's "to" agent.

#### TC-AE-05 · Both agents get a correct email

- **Traces to:** REQ-05 → TCOND-07 · **Technique:** Use case · **Priority:** High · **Data:** DS-01
- **Steps:** Follow 6.3, steps 1 to 7.
- **Expected result:** Two emails, each sent to the right person with the right content.

#### TC-AE-06 · No email after a refusal

- **Traces to:** REQ-05 → TCOND-07 · **Technique:** Use case · **Priority:** High · **Data:** DS-07
- **Steps:** Empty the inbox, run TC-NG-03 and wait 2 minutes.
- **Expected result:** The inbox is still empty.

#### TC-AE-07 · The new agent's email bounces

- **Traces to:** REQ-05 → TCOND-07 · **Technique:** Error guessing · **Priority:** Medium · **Data:** DS-23 (R-113 ⇒ Peter)
- **Steps:** Reassign, then check the outbox and the provider events.
- **Expected result:** The reassignment stands. Elena's email is delivered. Peter's is marked as bounced, and the bounce is visible to the manager or support, so someone can phone him.

#### TC-AE-08 · The email service is down

- **Traces to:** REQ-05 → TCOND-07 · **Technique:** Error guessing (reliability) · **Priority:** High · **Data:** DS-01
- **Steps:** Stop the mock SMTP server (or block the provider), reassign, and bring the email service back after 5 minutes.
- **Expected result:** The reassignment and its audit entry succeed (A-05). The emails wait in a queue and go out once the service is back, each one exactly once.

#### TC-AE-09 · The audit store is down

- **Traces to:** REQ-04 → TCOND-06 · **Technique:** Error guessing (reliability) · **Priority:** High · **Data:** DS-01
- **Steps:** Make the audit service fail (with a fault-injection flag, or by stopping its consumer), then reassign.
- **Expected result:** The whole reassignment is rolled back with a clear error. No emails are sent and the route isn't locked (A-07). A change without an audit trail must not happen.

#### TC-AE-10 · Times in emails can't be misread

- **Traces to:** REQ-05 → TCOND-07 · **Technique:** Error guessing · **Priority:** Low · **Data:** R-112 ⇒ Chloe (Sydney)
- **Steps:** Compare the times in Chloe's email with the route record.
- **Expected result:** The times have a timezone label and are correct for the recipient's settings (A-12).

---

## 7. Traceability matrix

This table shows that every requirement is covered, and makes it quick to see which tests to re-run when a requirement changes.

| Requirement | Test conditions | Test cases | High-priority cases |
| --- | --- | --- | --- |
| REQ-01 Before campaign start | TCOND-01, 02, 05 | TC-FN-01, 02, TC-NG-01, 09b–d, 12, 13, TC-ED-01–04, TC-LK-10 | TC-NG-01, TC-ED-01, 02, 04 |
| REQ-02 No overlapping route | TCOND-01, 03, 05 | TC-FN-01, 02, 04, 06, TC-NG-02–06, 09a, 09c, 09d, TC-ED-05–10, 14 | TC-NG-02–06, TC-ED-05, 06, 09, 10 |
| REQ-03 Location types match | TCOND-01, 04, 05 | TC-FN-01, 02, 06, TC-NG-07, 08, 09a, 09b, 09d | TC-NG-07, 08 |
| REQ-04 Audit log entry | TCOND-06 | TC-FN-03, 07, TC-NG-10, TC-ED-11–13, TC-PM-01, 09, 10, TC-AE-01–04, 09 | TC-ED-11, TC-PM-10, TC-AE-01, 09 |
| REQ-05 Email to both agents | TCOND-07 | TC-FN-03, TC-NG-10, TC-ED-11–13, TC-AE-05–08, 10 | TC-ED-11, TC-AE-05, 06, 08 |
| REQ-06 24-hour lock | TCOND-08 | TC-NG-10, TC-ED-11, 12, TC-LK-01–11 | TC-LK-01–04, 09 |
| REQ-07 Access control (implied) | TCOND-09 | TC-NG-05, 11, 14, TC-PM-01–10 | TC-NG-05, TC-PM-02–05, 10 |
| All (data consistency) | TCOND-10 | TC-FN-05, 08 | TC-FN-08 |

**Totals:** 70 test cases. That's 8 functional, 17 negative (counting NG-09a to d separately), 14 edge, 11 lock, 10 permission and 10 audit/email.

---

## 8. Sample defect report

The fields follow the ISTQB defect report contents (CTFL v4.0, section 5.5). The build number, IDs and log values are illustrative.

| Field | Value |
| --- | --- |
| **Defect ID** | BUG-RR-0142 |
| **Title** | Overlap check compares local clock times instead of real (UTC) time, so an agent can be double-booked across timezones |
| **Date observed** | 28 Nov 2026 |
| **Reported by** | QA team |
| **Test object** | Admin dashboard → Route reassignment; Scheduling service (overlap check) |
| **Version / build** | 3.18.0-rc2, API v1 |
| **Test environment** | QA staging (qa.oppizi.test), Chrome 131 on macOS 15, Mailpit mock inbox |
| **Context** | System testing; found by TC-ED-09 with data set DS-20 |
| **Severity** | Major – data integrity: one agent is booked on two routes at the same time |
| **Priority** | High – blocks release for any client with campaigns in more than one timezone |
| **Reproducibility** | 5 out of 5 attempts |
| **Status** | New → assigned to the Scheduling team |
| **References** | REQ-02, TCOND-03, TC-ED-09 |

**Summary**

When the receiving agent already has a route in a campaign in a different timezone, the system lets the reassignment through even though the two routes overlap in real time. It seems to compare the clock times as written, without converting them to a common timezone.

**Preconditions**

- The baseline seed is loaded and you're logged in as Mark Manager.
- R-501 (Sydney Summer Sampling, Australia/Sydney) belongs to Liam Chen, on D+20 from 18:00 to 20:00 Sydney time (07:00–09:00 UTC).
- R-112 (Spring Coffee Launch, Europe/Sofia) belongs to Alex Ivanov, on D+20 from 10:00 to 12:00 Sofia time (08:00–10:00 UTC).
- So the two routes overlap from 08:00 to 09:00 UTC, which is 10:00–11:00 in Sofia.

**Steps to reproduce**

1. Go to Campaigns → Spring Coffee Launch → Routes → R-112.
2. Click **Reassign**.
3. In the agent picker, choose Liam Chen. He's shown as "Available".
4. Click **Confirm**.

**Expected result**

The request is refused with a message like *"Liam Chen already has a route at 10:00–11:00 (your time)"* and the error code `OVERLAP`. R-112 stays with Alex: no audit entry, no emails, no lock.

**Actual result**

- A "Route reassigned" message appears and the API returns 200.
- R-112 now belongs to Liam, and his schedule shows it overlapping R-501.
- A `ROUTE_REASSIGNED` audit entry is written, and both agents receive emails confirming the change.
- R-112 is now locked for 24 hours, so the manager can't even correct the double booking.

**Evidence**

```
POST /api/v1/routes/R-112/reassign
{ "agentId": "AG-05" }

200 OK   X-Request-Id: 7f3c9a1e-58d2
{ "routeId": "R-112", "agentId": "AG-05", "lockedUntil": "<T+24h UTC>" }
```

- Audit entry `al_88412` (requestId 7f3c9a1e-58d2).
- Mailpit message IDs for Alex's and Liam's emails.
- Attached: screenshot of Liam's schedule for D+20, a HAR file of the session, and a screen recording of the steps.

**Notes for the developer**

- Overlaps within one timezone are caught correctly (TC-NG-03 passes), so the check exists but ignores timezones.
- The mirror case also fails. If R-501 is moved to 10:00–12:00 Sydney time, which doesn't overlap in real time, the reassignment is wrongly *refused*. Both directions point to the check comparing clock values without converting to UTC.
- The agent picker shows the same wrong "Available" status, so the picker and the server-side check probably share the faulty logic.

**Impact**

One of the two routes won't be walked, and the client pays for distribution that never happens. The 24-hour lock stops anyone fixing it in time, and the emails confirm the impossible schedule to the agent. This affects every client running campaigns in more than one timezone, and every agent who works across regions.

**Workaround**

None during the lock. After 24 hours, an admin can move R-112 to another agent.

**Suggested fix**

Convert both time windows to UTC before comparing them. Add unit tests for pairs of timezones, including daylight-saving changes and cases where the two zones are on different dates.

---

## 9. Assumptions, open questions and product risks

### 9.1 What the brief doesn't tell us

The feature description is short, and several behaviours could reasonably go more than one way. Below is what this suite assumes for each. These questions should go to the product owner **before** we start executing, because a different answer changes the expected results of the test cases listed next to it.

| ID | What we assume | Affects | What we need to ask |
| --- | --- | --- | --- |
| A-01 | "Location types match" means the route's type (indoor/outdoor) must equal the receiving agent's type on their profile. | TC-NG-07, 08, 09 | Is the type stored on the agent, on their other routes, or on the campaign? Is there a "both" option? |
| A-02 | "Before the campaign start date" means before the exact start date and time, in the campaign's timezone. At the exact start time it's already too late. | TC-ED-01 to 04 | Date only, or date and time? Whose timezone counts: the campaign's, the manager's or the server's? |
| A-03 | Two routes overlap when their time windows intersect, measured in UTC. Back-to-back routes (one ends when the next starts) are fine. Cancelled routes don't count. | TC-NG-02 to 06, TC-ED-05 to 09, TC-FN-04 | Should there be travel time between routes? Do draft or completed routes count? |
| A-04 | The lock blocks *every* change to the route (reassigning, editing, unassigning, deleting), by every role, for 24 real hours. | TC-LK-01 to 11 | Can a Super Admin override it? Does it stop the agent starting the route in the app? |
| A-05 | Emails are sent in the background within 2 minutes. If email fails, the reassignment still stands, and the email is retried and the failure recorded. | TC-AE-05 to 08 | What's the delivery target and retry policy? Who hears about a bounce? |
| A-06 | When several rules fail, the error lists all of them. | TC-NG-09a to d | All of them, or just the first in a fixed order? |
| A-07 | The audit entry is saved in the same transaction as the reassignment: no audit entry, no reassignment. | TC-AE-09 | Is the audit written immediately, or through events that might be delayed? |
| A-08 | An overlap error must not reveal campaigns or clients the manager can't access. | TC-NG-05 | What exactly may the message show? |
| A-09 | Refused and unauthorised attempts are logged too, as refusal or security events. | NC-1, TC-AE-03, TC-PM-02 | Are failed attempts part of the audit log? |
| A-10 | Managers can only reassign within their own campaigns, and only to agents in their own team. | TC-PM-02, 03, 06 | Is there a team or pool restriction on receiving agents? |
| A-11 | Routes are reassigned one at a time. | Whole suite | Is there a bulk option? If one route in a batch fails, does the whole batch fail? |
| A-12 | The previous agent's email shows the new agent's name only. Times in emails always carry a timezone. | 6.3, TC-AE-10 | What should each email say, and in which language and timezone? |
| A-13 | Routes in cancelled or archived campaigns can't be reassigned. | TC-NG-13 | Does the same apply to paused campaigns? |

### 9.2 Things we can't control that could affect testing (project risks)

- **No way to control time on staging.** Without it, the boundary tests (TC-ED-01, 02, 04, TC-LK-04, 11) can only be run at specific times of day. *Mitigation:* ask for a clock override, or seed data relative to T0.
- **The API contract isn't final.** The endpoints and field names here are guesses. *Mitigation:* update section 6 as soon as the contract is shared.
- **Late answers to the open questions.** This could force us to re-run test cases. *Mitigation:* agree an answer deadline before execution starts.

### 9.3 What could go wrong in the product if edge cases aren't covered (product risks)

Risk level = likelihood × impact, each rated 1 (low) to 3 (high). A score of 6–9 is High, 3–4 is Medium, 1–2 is Low.

| Risk | What would happen | Likelihood | Impact | Level | Covered by |
| --- | --- | --- | --- | --- | --- |
| Timezones handled wrongly in the start or overlap check | Agents booked twice, or valid moves blocked; clients pay for streets nobody walked | 3 | 3 | **High (9)** | TC-ED-04, ED-09, LK-11 |
| Rules enforced only in the UI | Anyone with API access can skip every rule | 2 | 3 | **High (6)** | API repeat of every TC-NG case, TC-PM-03 to 05 |
| Two managers acting at the same moment | The same agent in two places, or two "winners" for one route | 2 | 3 | **High (6)** | TC-ED-10 to 12 |
| Rules checked only when the page loads | Clashes created between opening and confirming the dialog | 2 | 3 | **High (6)** | TC-NG-06, NG-12, PM-07 |
| Off-by-one at the edges (< instead of ≤) | Back-to-back shifts refused, or one-minute overlaps let through; lock ends early or late | 3 | 2 | **High (6)** | TC-ED-02, ED-05, ED-06, LK-04 |
| Gaps in the lock (bulk edit, CSV import, API, mobile) | The route changes again with no trace, which defeats the lock's purpose | 2 | 3 | **High (6)** | TC-LK-03 |
| Audit entry missing or incomplete | Disputes with agents or clients can't be settled; compliance gap | 2 | 3 | **High (6)** | TC-AE-01, 02, 09, PM-10 |
| Email lost, sent twice or wrong | The agent misses the shift or turns up for the old route | 2 | 3 | **High (6)** | TC-AE-05 to 08, ED-12 |
| Data from other campaigns or clients leaks | Privacy and contract breach (GDPR applies to EU agents) | 2 | 3 | **High (6)** | TC-NG-05, PM-02, PM-09, section 6.3 step 6 |
| Mobile app not updated | The agent walks a route that's no longer theirs | 2 | 2 | Medium (4) | TC-FN-05 |
| Lock too wide | Unrelated routes frozen, slowing operations | 1 | 2 | Low (2) | TC-LK-05 |
| Slow overlap check for busy agents | The dialog times out at peak planning times | 1 | 2 | Low (2) | TC-ED-14 |

---

## 10. Regression impact checklist

This feature touches scheduling, notifications, the audit log and permissions. That means it can break things that were never edited. Run this checklist on the release candidate and tick each item off as it passes.

**Routes and scheduling**

- [ ] Creating a route and assigning it for the first time still works, and the overlap and type checks behave as before (the new check may be shared code)
- [ ] Editing a route that *isn't* locked: time window, area, location type
- [ ] Cancelling or deleting a route frees up the agent's time
- [ ] Bulk edits and CSV route imports respect the 24-hour lock
- [ ] Duplicating a campaign doesn't copy locks or reassignment history

**Campaigns**

- [ ] Creating a campaign and changing its start date, including moving it earlier just after a reassignment
- [ ] Moving a campaign through its states (scheduled → running → completed or cancelled) while some of its routes are locked

**Agents**

- [ ] Changing an agent's location type while they hold reassigned or locked routes
- [ ] Deactivating and reactivating an agent who has future routes
- [ ] Agent availability and calendar views across campaigns

**Field agent mobile app**

- [ ] Route list, starting a route, check-in and GPS tracking on a reassigned route
- [ ] Offline sync and push notifications after a reassignment

**Notifications**

- [ ] Other email templates (route assigned, campaign reminders) look and work the same as before
- [ ] The shared email queue isn't slower and doesn't send duplicates
- [ ] In-app and push notifications aren't sent twice alongside the new emails

**Audit and compliance**

- [ ] Existing audit events are still written in the same format
- [ ] Audit log screen: filters, pagination and CSV export all handle the new event type
- [ ] GDPR deletion requests for an agent vs. audit entries that name that agent

**Reporting, payroll and billing**

- [ ] Campaign coverage and progress reports credit each route to its current agent
- [ ] Agent performance figures (flyers handed out, QR scans, conversions) go to the agent who actually walked the route
- [ ] Payroll, timesheets and agent earnings use the final agent
- [ ] Client dashboards and invoices are unchanged

**Permissions**

- [ ] The permissions for every other admin action are unchanged, and the new permission isn't given to Viewer or Agent roles by default

**Integrations and platform**

- [ ] The public API and webhooks (for example `route.updated`) fire once per reassignment with the new agent
- [ ] Calendar sync and other third-party integrations show the new agent
- [ ] Times and daylight-saving changes display correctly across the dashboard
- [ ] Caches are refreshed: schedules and route pages show the new data straight away
- [ ] With the feature flag off, everything behaves exactly as it did before the release
