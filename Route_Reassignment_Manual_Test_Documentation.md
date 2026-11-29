# Route Reassignment – Manual Test Documentation

Manual test suite for the admin dashboard feature that lets managers reassign routes across campaigns.

---

## Contents

1. [Test Design](#1-test-design)
2. [Test Data Table](#2-test-data-table)
3. [Audit and Email Verification](#3-audit-and-email-verification)
4. [Bug Reporting Sample](#4-bug-reporting-sample)
5. [Assumptions & Risks](#5-assumptions--risks)
6. [Checklist for Regression Impact](#6-checklist-for-regression-impact)

---

## 1. Test Design

A route can be reassigned only if all three of these are true:

1. The campaign hasn't started yet.
2. The receiving agent has no other route at the same time.
3. The location type of the route (indoor or outdoor) matches the receiving agent.

After every successful reassignment, three things must happen:

1. An entry is written to the audit log.
2. Both agents get a confirmation email.
3. The route is locked against any change for 24 hours.

**How the test cases are organised**

- Each test case is a real task a manager would do, not a field check. They're grouped as functional, negative, edge, lock and permission. The audit and email test cases are in section 3.
- **Data** is written as *campaign → current agent → route ⇒ receiving agent*. All campaigns, agents and routes are listed in section 2.
- Unless a test case says otherwise, the baseline test data is loaded, you're logged in as **Georgi Stanchev (manager)**, and the mock inbox is empty.
- After every successful reassignment, run the **success checks**; after every refused one, run the **refusal checks**. Both are listed in section 3.1.
- **Every negative test is run twice:** once in the UI, and once by calling `POST /api/v1/routes/{routeId}/reassign` directly. A greyed-out button isn't protection; the server has to refuse too.
- Priority: **High** blocks the release, **Medium** runs every regression cycle.

**Rule combinations**

Three yes/no rules give eight combinations. Only the first should succeed; every other one must be refused, change nothing, and say which rule failed.

| # | Before start | No overlap | Type matches | Expected outcome | Test case |
| --- | --- | --- | --- | --- | --- |
| 1 | Yes | Yes | Yes | Reassigned | 1, 2 |
| 2 | Yes | Yes | No | Refused – type | 13 |
| 3 | Yes | No | Yes | Refused – overlap | 9, 10, 11, 12 |
| 4 | Yes | No | No | Refused – overlap and type | 14a |
| 5 | No | Yes | Yes | Refused – started | 8 |
| 6 | No | Yes | No | Refused – started and type | 14b |
| 7 | No | No | Yes | Refused – started and overlap | 14c |
| 8 | No | No | No | Refused – all three | 14d |

---

### 1.1 Functional

#### Test case 1 – Reassign an outdoor route to a free outdoor agent before the campaign starts

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Open Spring Coffee Launch → Routes → R-101.
2. Click **Reassign**, choose Dimitar Vasilev and confirm.
3. Open Ivan's and Dimitar's schedules.
4. Run the success checks.

**Expected result**

- A success message appears and R-101 shows Dimitar as the agent.
- R-101 is gone from Ivan's schedule and appears in Dimitar's. Dimitar's other routes (R-114 and R-501, on other days) are untouched.
- The success checks pass.

---

#### Test case 2 – Reassign an indoor route to a free indoor agent

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Elena Nikolova → R-102 ⇒ Yordanka Marinova

**Steps:** Same as test case 1, with R-102 and Yordanka.

**Expected result:** R-102 moves to Yordanka and the success checks pass.

---

#### Test case 3 – Reassign routes from two different campaigns in the same session

- **Priority:** Medium
- **Data:**
  - Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev
  - Gym Membership Drive (Campaign B) → Maria Dimitrova → R-206 ⇒ Dimitar Vasilev

**Steps**

1. Reassign R-101 to Dimitar from Spring Coffee Launch.
2. Without logging out, reassign R-206 to Dimitar from Gym Membership Drive.
3. Look up both routes in the audit log and check the inbox.

**Expected result:** Both reassignments succeed. Each audit entry names its own campaign, the four emails name the right campaigns, and each route has its own lock.

---

#### Test case 4 – Reassign a route to an agent whose only clashing route is cancelled

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Todor Angelov (his R-208 at the same time is cancelled)

**Steps:** Reassign R-101 to Todor, then run the success checks.

**Expected result:** Allowed. A cancelled route isn't a real commitment, so it doesn't count as an overlap.

---

#### Test case 5 – Check that both agents see the change in the mobile app

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Log in to the agent app as Ivan on one phone and as Dimitar on another.
2. Put Ivan's phone in airplane mode.
3. Reassign R-101 to Dimitar in the dashboard.
4. On Dimitar's phone, wait for the push notification or pull to refresh.
5. Turn airplane mode off on Ivan's phone.

**Expected result:** R-101 shows up in Dimitar's app with the right date, time, area and campaign. It disappears from Ivan's app once his phone reconnects. No duplicates on either phone.

---

#### Test case 6 – Check that the agent list helps the manager pick a valid agent

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101

**Steps:** Open the Reassign dialog for R-101 and go through the agent list, using search too.

**Expected result**

- Dimitar and Todor can be selected.
- Maria, Hristo and Nikolay are marked as busy at that time.
- Yordanka, Stoyan, Elena and Petar are marked as the wrong location type (they're indoor agents).
- Radka (deactivated) and Kalina (another team) aren't in the list, and Ivan (the current agent) can't be picked.
- If the list shows every agent without marks, the server must still refuse invalid choices (section 1.2).

---

#### Test case 7 – Check that only the agent changes on the route

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Save the response of `GET /api/v1/routes/R-101`.
2. Reassign R-101 to Dimitar.
3. Call the same endpoint again and compare.

**Expected result:** Only the agent and the lock fields have changed. Time window, area, location type, flyer quantity, campaign and client are the same.

---

### 1.2 Negative

#### Test case 8 – Attempt to reassign a route in a campaign that has already started

- **Priority:** High
- **Data:** Food Delivery Promo (Campaign C, running since D−7) → Ivan Petrov → R-301 ⇒ Dimitar Vasilev

**Steps**

1. Open R-301 and look at the **Reassign** button.
2. Send the reassign request through the API.
3. Run the refusal checks.

**Expected result:** The UI disables Reassign and explains why, or refuses on submit with "This campaign has already started". The API returns a 4xx (e.g. 409 or 422) with a code like `CAMPAIGN_STARTED`. The refusal checks pass.

---

#### Test case 9 – Attempt to reassign a route to an agent who already has a route at that time

- **Priority:** High
- **Data:**
  - a) Same campaign: Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 (09:00–13:00) ⇒ Hristo Popov (has R-110 in Campaign A, 12:00–14:00)
  - b) Another campaign: Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Maria Dimitrova (has R-201 in Gym Membership Drive, 10:00–12:00)

**Steps:** For each variant, try in the UI and through the API, then run the refusal checks.

**Expected result:** Both are refused for overlap. The message names the clashing route and its time, so the manager knows what to fix.

---

#### Test case 10 – Attempt to reassign a route to an agent with an overlapping indoor route in another campaign

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Elena Nikolova → R-102 (indoor, 10:00–12:00) ⇒ Stoyan Georgiev (has indoor R-202 in Gym Membership Drive, 09:00–13:00)

**Steps:** Try in the UI and through the API, then run the refusal checks.

**Expected result:** Refused for overlap, even though both routes are indoor. A matching type must not hide a time clash.

---

#### Test case 11 – Attempt to reassign a route to an agent who is busy in a campaign the manager can't see

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Elena Nikolova → R-102 ⇒ Petar Kolev (has R-802 in Rumyana Boneva's campaign Campaign G, 10:00–11:00)

**Steps:** As Georgi, try in the UI and through the API, then run the refusal checks.

**Expected result:** Refused for overlap. The message says Petar is busy at that time, but doesn't reveal the other campaign's name or client (see assumption 10).

---

#### Test case 12 – Attempt to confirm a reassignment after a clash appeared while the dialog was open

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev; unassigned route R-210 (Gym Membership Drive, 09:00–11:00)

**Steps**

1. In tab 1, open Reassign for R-101 and pick Dimitar. Don't confirm yet.
2. In tab 2, assign R-210 to Dimitar.
3. Back in tab 1, confirm.

**Expected result:** Refused for overlap with R-210. The server checks again when saving instead of trusting what the dialog showed. The refusal checks pass.

---

#### Test case 13 – Attempt to reassign a route to an agent with a different location type

- **Priority:** High
- **Data:**
  - a) Outdoor to indoor: Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Yordanka Marinova (indoor, free)
  - b) Indoor to outdoor: Spring Coffee Launch (Campaign A) → Elena Nikolova → R-102 ⇒ Dimitar Vasilev (outdoor, free)

**Steps:** For each variant, try in the UI and through the API, then run the refusal checks.

**Expected result:** Both are refused because the location types don't match.

---

#### Test case 14 – Attempt a reassignment that breaks more than one rule

- **Priority:** Medium
- **Data:**

| Variant | Campaign → current agent → route ⇒ receiving agent | Rules broken |
| --- | --- | --- |
| a | Campaign A → Elena Nikolova → R-102 ⇒ Maria Dimitrova (outdoor, busy 10:00–12:00) | Overlap and type |
| b | Campaign C → Ivan Petrov → R-301 ⇒ Yordanka Marinova (indoor, free) | Started and type |
| c | Campaign C → Ivan Petrov → R-301 ⇒ Maria Dimitrova (busy with R-212) | Started and overlap |
| d | Campaign C → Ivan Petrov → R-301 ⇒ Stoyan Georgiev (indoor, busy with R-213) | All three |

**Steps:** For each variant, try in the UI and through the API, then run the refusal checks.

**Expected result:** All four are refused. Ideally the error lists every broken rule, so the manager learns everything in one try (see assumption 4).

---

#### Test case 15 – Attempt to reassign a route to the agent who already has it

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Ivan Petrov

**Steps:** Try to pick Ivan in the UI. Then send the API request with Ivan's ID.

**Expected result:** Ivan can't be picked, and the API returns a 4xx. No audit entry, no email, no lock.

---

#### Test case 16 – Attempt to reassign a route to a deactivated agent

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Radka Ilieva (deactivated)

**Steps:** Search for Radka in the agent list. Then send the API request with her ID.

**Expected result:** Radka isn't in the list, and the API refuses with an "agent inactive" error. The refusal checks pass.

---

#### Test case 17 – Attempt to confirm a reassignment after the campaign start was moved earlier

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Georgi opens Reassign for R-101 and picks Dimitar.
2. Tsvetanka Petkova (admin) moves the start of Spring Coffee Launch to the current time.
3. Georgi confirms.

**Expected result:** Refused because the campaign has started. Nothing is half-saved. The refusal checks pass.

---

### 1.3 Edge cases

#### Test case 18 – Reassign a route just before, exactly at, and just after the campaign start

- **Priority:** High
- **Data:** Flash Sale Weekend (Campaign D, starts at T0 + 30 min) → Ivan Petrov → R-401 ⇒ Dimitar Vasilev

**Steps:** Set the clock (or move the campaign start) and try at three moments: 1 minute before the start, exactly at the start, and 1 minute after. Reset the data between attempts.

**Expected result:** 1 minute before is allowed and the success checks pass. At the start and 1 minute after are refused, because the campaign has started (see assumption 2).

---

#### Test case 19 – Reassign a route on the start day, a few hours before the start time

- **Priority:** Medium
- **Data:** Book Fair Promo (Campaign F, starts today at 18:00) → Ivan Petrov → R-701 ⇒ Dimitar Vasilev

**Steps:** At 10:00 today, reassign R-701 to Dimitar.

**Expected result:** Allowed if the rule uses the start date and time; refused if it uses the date only. Record what happens and confirm the intended behaviour with the product owner (see assumption 2).

---

#### Test case 20 – Reassign a route in a campaign in another timezone close to its start

- **Priority:** High
- **Data:** Sydney Summer Sampling (Campaign E, starts D+1 00:00 Sydney time = D 15:00 Sofia time) → Ivan Petrov → R-502 ⇒ Dimitar Vasilev

**Steps**

1. At 14:30 Sofia time on day D, reassign R-502 to Dimitar.
2. Reset the data and try again at 15:30 Sofia time.

**Expected result:** 14:30 is allowed. 15:30 is refused, because the campaign has already started in Sydney.

*The Sofia times assume a run between late October and late March (see the timezone note in section 2).* The start is judged in the campaign's timezone, not the manager's.

---

#### Test case 21 – Reassign a route that starts exactly when the agent's other route ends

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Nikolay Iliev → R-106 (15:00–17:00) ⇒ Maria Dimitrova (her R-203 ends at 15:00)

**Steps:** Reassign, then run the success checks.

**Expected result:** Allowed. Back-to-back routes don't overlap (see assumption 3).

---

#### Test case 22 – Attempt to reassign a route that overlaps by one minute

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Nikolay Iliev → R-107 (14:59–16:00) ⇒ Maria Dimitrova (her R-203 ends at 15:00)

**Steps:** Try the reassignment, then run the refusal checks.

**Expected result:** Refused for overlap.

---

#### Test case 23 – Attempt to reassign a route that fully covers the agent's existing routes

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Nikolay Iliev → R-111 (08:00–16:00) ⇒ Maria Dimitrova (has R-201 10:00–12:00 and R-203 13:00–15:00)

**Steps:** Try the reassignment, then run the refusal checks.

**Expected result:** Refused, and the message lists both clashing routes. This catches a check that only compares start or end times.

---

#### Test case 24 – Attempt to reassign a route that overlaps across midnight

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-105 (D+14, 01:00–03:00) ⇒ Maria Dimitrova (her R-204 runs from D+13 22:00 to D+14 02:00)

**Steps:** Try the reassignment, then run the refusal checks.

**Expected result:** Refused for overlap. The check must look past the route's own date.

---

#### Test case 25 – Attempt to reassign a route that overlaps only when timezones are converted

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A, Sofia) → Ivan Petrov → R-112 (D+20, 10:00–12:00) ⇒ Dimitar Vasilev (his R-501 in Sydney runs 18:00–20:00 Sydney time = 09:00–11:00 Sofia time)

**Steps:** Try the reassignment, then run the refusal checks.

**Expected result:** Refused. On paper the times don't clash, but in real time the routes overlap from 10:00 to 11:00 Sofia time. (The sample bug report in section 4 describes this test failing.)

*The Sofia times assume a run between late October and late March (see the timezone note in section 2).*

---

#### Test case 26 – Two users reassign different routes to the same agent at the same time

- **Priority:** High
- **Data:**
  - Georgi: Spring Coffee Launch (Campaign A) → Ivan Petrov → R-108 (D+15, 09:00–11:00) ⇒ Dimitar Vasilev
  - Tsvetanka: Gym Membership Drive (Campaign B) → Maria Dimitrova → R-211 (D+15, 10:00–12:00) ⇒ Dimitar Vasilev

**Steps:** Prepare both dialogs in two browsers and confirm within the same second, or send both API requests in parallel.

**Expected result:** Exactly one succeeds and the other is refused for overlap. Dimitar never ends up with both routes.

---

#### Test case 27 – Two users reassign the same route at the same time

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101; Georgi picks Dimitar Vasilev, Tsvetanka picks Todor Angelov

**Steps:** Confirm both at the same moment.

**Expected result:** One succeeds; the other gets a lock or conflict error. One audit entry, one pair of emails, one lock.

---

#### Test case 28 – Double-click Confirm or send the same request twice

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Double-click **Confirm**.
2. Reset the data, then replay the same API request within one second.

**Expected result:** One reassignment, one audit entry and two emails in total. The repeat gets the lock error or a harmless copy of the first answer.

---

### 1.4 The 24-hour lock

A route has two states: **unlocked** and **locked**. A successful reassignment locks it for 24 hours; after that it unlocks on its own. While it's locked, nobody can change it in any way.

For test cases 29–33, R-101 has just been reassigned from Ivan to Dimitar (test case 1) at time **T**.

#### Test case 29 – Attempt to reassign the route again, or give it back, during the lock

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Dimitar Vasilev → R-101 ⇒ Todor Angelov, then ⇒ Ivan Petrov

**Steps**

1. One minute after T, try to reassign R-101 to Todor (UI and API).
2. Five minutes after T, try to give it back to Ivan.

**Expected result:** Both are refused with a message like "This route is locked until [T + 24 h]", shown in the manager's timezone. The API returns 423 or 409 with `lockedUntil`. The refusal checks pass.

---

#### Test case 30 – Attempt to edit, unassign or delete the route during the lock

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Dimitar Vasilev → R-101

**Steps:** While R-101 is locked, try each of these in the UI and then through the API:

1. Change the time window.
2. Change the area on the map.
3. Change the location type.
4. Unassign the agent.
5. Delete the route.
6. Include it in a bulk edit or a CSV import.

**Expected result:** Every attempt is refused with the lock message, and the route data is unchanged (see assumption 5).

---

#### Test case 31 – Reassign the route just before and just after the lock ends

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Dimitar Vasilev → R-101 ⇒ Todor Angelov

**Steps:** Using the clock override (or by moving `lockedUntil` in the test data), try at T + 23:59:00, then at T + 24:00:01.

**Expected result:** The first attempt is refused. The second is allowed and starts a new 24-hour lock.

---

#### Test case 32 – Check that other routes of both agents stay editable

- **Priority:** Medium
- **Data:**
  - Campaign A → Ivan Petrov → R-108 ⇒ Todor Angelov
  - Campaign A → Dimitar Vasilev → R-114 ⇒ Todor Angelov
  - Campaign A → Elena Nikolova → R-102 ⇒ Yordanka Marinova

**Steps:** While R-101 is locked, change the time window of each route by 30 minutes, then undo it. Then reassign each route as listed above.

**Expected result:** All changes are allowed. Only R-101 is locked.

---

#### Test case 33 – Attempt to override the lock as Super Admin

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Dimitar Vasilev → R-101 ⇒ Todor Angelov, done by Tsvetanka Petkova

**Steps:** During the lock, Tsvetanka tries the reassignment.

**Expected result:** Refused. If an admin override exists, it must ask for a reason and be recorded in the audit log as an override (see assumption 5).

---

#### Test case 34 – Check that a refused reassignment doesn't lock the route

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Maria Dimitrova (refused), then ⇒ Dimitar Vasilev

**Steps:** Run test case 9b (refused). Straight after, reassign R-101 to Dimitar.

**Expected result:** The second reassignment succeeds. Only a successful reassignment starts the lock.

---

#### Test case 35 – Attempt to reassign a route after its lock ends but its campaign has started

- **Priority:** Medium
- **Data:** Flash Sale Weekend (Campaign D) → Ivan Petrov → R-401 ⇒ Dimitar Vasilev, then ⇒ Todor Angelov

**Steps:** Reassign R-401 to Dimitar ten minutes before the campaign starts. After the lock ends, try to reassign it to Todor.

**Expected result:** The second attempt is refused because the campaign has started. The end of a lock doesn't reopen the route.

---

### 1.5 Permissions

#### Test case 36 – Reassign a route in another manager's campaign as Super Admin

- **Priority:** Medium
- **Data:** Prolet Café Pop-up (Campaign G, Rumyana's campaign) → Ivan Petrov → R-801 ⇒ Dimitar Vasilev, done by Tsvetanka Petkova

**Steps:** Reassign, then run the success checks.

**Expected result:** Allowed. The audit entry shows Tsvetanka's user ID and the Super Admin role.

---

#### Test case 37 – Attempt to reassign a route in a campaign the manager doesn't own

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev, done by Rumyana Boneva

**Steps**

1. Look for Spring Coffee Launch in Rumyana's dashboard.
2. Send the reassign request with Rumyana's token.
3. Run the refusal checks.

**Expected result:** Rumyana can't see the campaign. The API returns 403 (or 404, so it doesn't confirm the route exists). The attempt is logged as a security event (see assumption 7).

---

#### Test case 38 – Attempt to reassign another manager's route by changing the route ID in the request

- **Priority:** High
- **Data:** Prolet Café Pop-up (Campaign G) → Ivan Petrov → R-801 ⇒ Dimitar Vasilev, done by Rumyana Boneva; then the same request with R-101

**Steps**

1. As Rumyana, reassign R-801 in her own campaign and capture the request in DevTools or Postman.
2. Change only the route ID to R-101 and send it again.

**Expected result:** The first request works. The changed one gets a 403 (or 404, as in test case 37), and R-101 is unchanged.

---

#### Test case 39 – Attempt to reassign a route as a read-only user

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev, done by Kiril Atanasov (viewer)

**Steps:** Look for the Reassign button on R-101. Then send the API request with Kiril's token.

**Expected result:** There's no Reassign button, and the API returns 403.

---

#### Test case 40 – Attempt to reassign a route through the API with a field agent's token

- **Priority:** High
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev, using Ivan's mobile app token

**Steps:** Send the reassign request with Ivan's token.

**Expected result:** 403. Agents can't move routes, not even their own.

---

#### Test case 41 – Attempt to reassign a route to an agent outside the manager's team

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Kalina Stefanova (Varna team)

**Steps:** Search for Kalina in the agent list. Then send the API request with her ID.

**Expected result:** Kalina isn't offered, and the API refuses the request (see assumption 11).

---

#### Test case 42 – Attempt to confirm a reassignment after the manager's access was removed

- **Priority:** Medium
- **Data:** Spring Coffee Launch (Campaign A) → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Georgi opens the Reassign dialog.
2. Tsvetanka removes Georgi from Spring Coffee Launch.
3. Georgi confirms.

**Expected result:** 403 and nothing changes. Permission is checked when saving, not only when the page loads.

---

#### Test case 43 – Check who can read the audit log

- **Priority:** Medium
- **Data:** The audit entry from test case 1

**Steps:** Request the entry as Tsvetanka, Georgi, Rumyana, Kiril and Ivan, through the UI and `GET /api/v1/audit-logs`.

**Expected result:** Only the roles allowed by policy can see it. For example, Tsvetanka sees everything and Georgi sees his own campaigns. Rumyana, Kiril and Ivan see nothing: Rumyana's audit access covers only Campaign G, and Kiril's read-only access covers campaigns, not the audit log (see assumption 13).

---

#### Test case 44 – Attempt to edit or delete an audit entry

- **Priority:** High
- **Data:** The audit entry from test case 1

**Steps:** As Tsvetanka, send `PUT`, `PATCH` and `DELETE` requests to `/api/v1/audit-logs/{id}`.

**Expected result:** All refused with 403 or 405, and the entry is unchanged. An audit log is only useful if nobody can rewrite it.

---

## 2. Test Data Table

The same baseline data is loaded before each test case, so every test starts from a known state. Dates are relative, so the suite can run on any day:

- **D** is the day the test is run.
- **T0** is the moment the test data is loaded.
- Route times are in the campaign's own timezone.

Two notes on the data:

- **It's loaded straight into the database,** not through the dashboard, so the reassignment rules don't apply while loading. Nikolay's three routes overlap on purpose; each one is used by a different test case (21–23), never together.
- **Sydney–Sofia times** are converted for the period from late October to late March, when Sydney is 9 hours ahead of Sofia. At other times of the year Sydney is 7 or 8 hours ahead, so recalculate the Sofia and UTC times for Campaign E (test cases 20 and 25).

### 2.1 Users

| User ID | Name | Role | Access |
| --- | --- | --- | --- |
| ADM | Tsvetanka Petkova | Super Admin | All campaigns and the audit log |
| M1 | Georgi Stanchev | Campaign Manager | Campaigns A to F; agents in the Sofia team; audit log for his own campaigns |
| M2 | Rumyana Boneva | Campaign Manager | Campaign G only; agents in the Sofia team; audit log for her own campaign |
| VW | Kiril Atanasov | Viewer | Read-only, all campaigns |

### 2.2 Campaigns

| ID | API ID | Name | Client | Timezone | Starts | Status | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Campaign A | camp_A | Spring Coffee Launch | BeanCo | Europe/Sofia | D+10 00:00 | Scheduled | Georgi |
| Campaign B | camp_B | Gym Membership Drive | FitLife | Europe/Sofia | D+1 00:00 | Scheduled | Georgi |
| Campaign C | camp_C | Food Delivery Promo | QuickEats | Europe/Sofia | D−7 00:00 | Running | Georgi |
| Campaign D | camp_D | Flash Sale Weekend | ShopNow | Europe/Sofia | T0 + 30 min (set at run time) | Scheduled | Georgi |
| Campaign E | camp_E | Sydney Summer Sampling | BeanCo AU | Australia/Sydney | D+1 00:00 Sydney (= D 15:00 Sofia) | Scheduled | Georgi |
| Campaign F | camp_F | Book Fair Promo | ReadMore | Europe/Sofia | D 18:00 | Scheduled | Georgi |
| Campaign G | camp_G | Prolet Café Pop-up | Prolet Café | Europe/Sofia | D+10 00:00 | Scheduled | Rumyana |

### 2.3 Agents

| ID | Name | Location type | Team | Status | Email (mock inbox) | Why they're in the data |
| --- | --- | --- | --- | --- | --- | --- |
| AG-01 | Ivan Petrov | Outdoor | Sofia | Active | ivan.petrov@qa.oppizi.test | Holds most of the outdoor routes |
| AG-02 | Maria Dimitrova | Outdoor | Sofia | Active | maria.dimitrova@qa.oppizi.test | Busy outdoor agent |
| AG-03 | Stoyan Georgiev | Indoor | Sofia | Active | stoyan.georgiev@qa.oppizi.test | Busy indoor agent |
| AG-04 | Elena Nikolova | Indoor | Sofia | Active | elena.nikolova@qa.oppizi.test | Holds the indoor routes |
| AG-05 | Dimitar Vasilev | Outdoor | Sofia | Active | dimitar.vasilev@qa.oppizi.test | Free outdoor agent |
| AG-06 | Radka Ilieva | Outdoor | Sofia | Deactivated | radka.ilieva@qa.oppizi.test | Inactive agent |
| AG-07 | Yordanka Marinova | Indoor | Sofia | Active | yordanka.marinova@qa.oppizi.test | Free indoor agent |
| AG-08 | Petar Kolev | Indoor | Sofia | Active | petar.kolev@qa.oppizi.test | His email fails in test case 52; busy in Rumyana's campaign |
| AG-09 | Todor Angelov | Outdoor | Sofia | Active | todor.angelov@qa.oppizi.test | Has a cancelled route at the same time as R-101 |
| AG-10 | Hristo Popov | Outdoor | Sofia | Active | hristo.popov@qa.oppizi.test | Busy in the same campaign |
| AG-11 | Kalina Stefanova | Outdoor | Varna | Active | kalina.stefanova@qa.oppizi.test | Not in Georgi's team |
| AG-12 | Nikolay Iliev | Outdoor | Sofia | Active | nikolay.iliev@qa.oppizi.test | Holds R-106, R-107 and R-111, which are used one at a time in test cases 21–23 |

### 2.4 Routes and assignment schedule

| Route | Campaign | Type | Date | Time | Assigned to | Status |
| --- | --- | --- | --- | --- | --- | --- |
| R-101 | Campaign A | Outdoor | D+12 | 09:00–13:00 | Ivan | Scheduled |
| R-102 | Campaign A | Indoor | D+12 | 10:00–12:00 | Elena | Scheduled |
| R-105 | Campaign A | Outdoor | D+14 | 01:00–03:00 | Ivan | Scheduled |
| R-106 | Campaign A | Outdoor | D+12 | 15:00–17:00 | Nikolay | Scheduled |
| R-107 | Campaign A | Outdoor | D+12 | 14:59–16:00 | Nikolay | Scheduled |
| R-108 | Campaign A | Outdoor | D+15 | 09:00–11:00 | Ivan | Scheduled |
| R-110 | Campaign A | Outdoor | D+12 | 12:00–14:00 | Hristo | Scheduled |
| R-111 | Campaign A | Outdoor | D+12 | 08:00–16:00 | Nikolay | Scheduled |
| R-112 | Campaign A | Outdoor | D+20 | 10:00–12:00 | Ivan | Scheduled |
| R-113 | Campaign A | Indoor | D+18 | 10:00–12:00 | Elena | Scheduled |
| R-114 | Campaign A | Outdoor | D+17 | 09:00–11:00 | Dimitar | Scheduled |
| R-201 | Campaign B | Outdoor | D+12 | 10:00–12:00 | Maria | Scheduled |
| R-202 | Campaign B | Indoor | D+12 | 09:00–13:00 | Stoyan | Scheduled |
| R-203 | Campaign B | Outdoor | D+12 | 13:00–15:00 | Maria | Scheduled |
| R-204 | Campaign B | Outdoor | D+13 → D+14 | 22:00–02:00 | Maria | Scheduled |
| R-206 | Campaign B | Outdoor | D+16 | 09:00–11:00 | Maria | Scheduled |
| R-208 | Campaign B | Outdoor | D+12 | 09:00–13:00 | Todor | Cancelled |
| R-210 | Campaign B | Outdoor | D+12 | 09:00–11:00 | – | Unassigned |
| R-211 | Campaign B | Outdoor | D+15 | 10:00–12:00 | Maria | Scheduled |
| R-212 | Campaign B | Outdoor | D+1 | 09:00–11:00 | Maria | Scheduled |
| R-213 | Campaign B | Indoor | D+1 | 08:00–10:00 | Stoyan | Scheduled |
| R-301 | Campaign C | Outdoor | D+1 | 08:00–12:00 | Ivan | Scheduled (campaign running) |
| R-401 | Campaign D | Outdoor | D+2 | 09:00–11:00 | Ivan | Scheduled |
| R-501 | Campaign E | Outdoor | D+20 | 18:00–20:00 Sydney (= 09:00–11:00 Sofia) | Dimitar | Scheduled |
| R-502 | Campaign E | Outdoor | D+3 | 09:00–11:00 Sydney | Ivan | Scheduled |
| R-701 | Campaign F | Outdoor | D | 19:00–21:00 | Ivan | Scheduled |
| R-801 | Campaign G | Outdoor | D+10 | 09:00–11:00 | Ivan | Scheduled |
| R-802 | Campaign G | Indoor | D+12 | 10:00–11:00 | Petar | Scheduled |

### 2.5 Test case to data mapping

| Test case | Campaign → current agent → route | Receiving agent | What it checks |
| --- | --- | --- | --- |
| 1 | Campaign A → Ivan → R-101 | Dimitar | All rules met (outdoor) |
| 2 | Campaign A → Elena → R-102 | Yordanka | All rules met (indoor) |
| 3 | Campaign A → Ivan → R-101; Campaign B → Maria → R-206 | Dimitar | Two campaigns in one session |
| 4 | Campaign A → Ivan → R-101 | Todor | Cancelled route isn't a clash |
| 5 | Campaign A → Ivan → R-101 | Dimitar | Mobile app update |
| 6 | Campaign A → Ivan → R-101 | (agent list) | Which agents are offered |
| 7 | Campaign A → Ivan → R-101 | Dimitar | Only the agent changes |
| 8 | Campaign C → Ivan → R-301 | Dimitar | Campaign already started |
| 9 | Campaign A → Ivan → R-101 | a) Hristo, b) Maria | Overlap in the same / another campaign |
| 10 | Campaign A → Elena → R-102 | Stoyan | Indoor overlap in another campaign |
| 11 | Campaign A → Elena → R-102 | Petar | Overlap in a campaign the manager can't see |
| 12 | Campaign A → Ivan → R-101 (+ R-210) | Dimitar | Clash appears while the dialog is open |
| 13 | a) Campaign A → Ivan → R-101, b) Campaign A → Elena → R-102 | a) Yordanka, b) Dimitar | Location type mismatch |
| 14 | a) Campaign A → Elena → R-102, b–d) Campaign C → Ivan → R-301 | a) Maria, b) Yordanka, c) Maria, d) Stoyan | Several rules broken |
| 15 | Campaign A → Ivan → R-101 | Ivan | Same agent |
| 16 | Campaign A → Ivan → R-101 | Radka | Deactivated agent |
| 17 | Campaign A → Ivan → R-101 | Dimitar | Start moved while the dialog is open |
| 18 | Campaign D → Ivan → R-401 | Dimitar | Start time boundary |
| 19 | Campaign F → Ivan → R-701 | Dimitar | Start date vs. start time |
| 20 | Campaign E → Ivan → R-502 | Dimitar | Campaign in another timezone |
| 21 | Campaign A → Nikolay → R-106 | Maria | Back-to-back routes |
| 22 | Campaign A → Nikolay → R-107 | Maria | One-minute overlap |
| 23 | Campaign A → Nikolay → R-111 | Maria | Route covers other routes |
| 24 | Campaign A → Ivan → R-105 | Maria | Overlap across midnight |
| 25 | Campaign A → Ivan → R-112 | Dimitar | Overlap only after timezone conversion |
| 26 | Campaign A → Ivan → R-108; Campaign B → Maria → R-211 | Dimitar | Two users, same agent |
| 27 | Campaign A → Ivan → R-101 | Dimitar / Todor | Two users, same route |
| 28 | Campaign A → Ivan → R-101 | Dimitar | Double click / repeated request |
| 29 | Campaign A → Dimitar → R-101 | Todor, then Ivan | Reassign during the lock |
| 30 | Campaign A → Dimitar → R-101 | – | Other changes during the lock |
| 31 | Campaign A → Dimitar → R-101 | Todor | Lock end boundary |
| 32 | Campaign A → Ivan → R-108; Campaign A → Dimitar → R-114; Campaign A → Elena → R-102 | Todor, Todor, Yordanka | Lock covers only one route |
| 33 | Campaign A → Dimitar → R-101 | Todor | Super Admin and the lock |
| 34 | Campaign A → Ivan → R-101 | Maria, then Dimitar | Refusal doesn't lock |
| 35 | Campaign D → Ivan → R-401 | Dimitar, then Todor | Lock ends after campaign start |
| 36 | Campaign G → Ivan → R-801 | Dimitar | Super Admin in any campaign |
| 37 | Campaign A → Ivan → R-101 | Dimitar | Manager of another campaign |
| 38 | Campaign G → Ivan → R-801, then R-101 | Dimitar | Changed route ID in the request |
| 39 | Campaign A → Ivan → R-101 | Dimitar | Read-only user |
| 40 | Campaign A → Ivan → R-101 | Dimitar | Field agent token |
| 41 | Campaign A → Ivan → R-101 | Kalina | Agent outside the manager's team |
| 42 | Campaign A → Ivan → R-101 | Dimitar | Access removed while the dialog is open |
| 43 | Audit entry from test case 1 | – | Who can read the audit log |
| 44 | Audit entry from test case 1 | – | Audit entries can't be changed |
| 45 | Campaign A → Ivan → R-101 | Dimitar | Audit entry through the API |
| 46 | Campaign A → Ivan → R-101 | Maria | No audit entry after a refusal |
| 47 | Campaign A → Ivan → R-101 | Dimitar, then Todor | Route history |
| 48 | Campaign A → Ivan → R-101 | Dimitar | Application logs |
| 49 | Campaign A → Ivan → R-101 | Dimitar | Audit service down |
| 50 | Campaign A → Ivan → R-101 | Dimitar | Email content |
| 51 | Campaign A → Ivan → R-101 | Maria | No email after a refusal |
| 52 | Campaign A → Elena → R-113 | Petar | Email can't be delivered |
| 53 | Campaign A → Ivan → R-101 | Dimitar | Email service down |

---

## 3. Audit and Email Verification

Every reassignment is checked in two places: the **audit log** (through its API and the application logs) and the **inbox** (through the mock mail server's API). The endpoints and field names for our own API are assumptions; swap in the real ones once the API contract is shared. The mock inbox is [Mailpit](https://mailpit.axllent.org/), which has its own REST API.

### 3.1 Success checks and refusal checks

These short checklists are used by the test cases in section 1.

**Success checks – after every successful reassignment**

1. **Audit:** exactly one new `ROUTE_REASSIGNED` entry for the route (test case 45).
2. **Email:** exactly two new emails within 2 minutes, one to the previous agent and one to the new agent (test case 50).
3. **Lock:** `GET /api/v1/routes/{routeId}` returns `locked: true` and `lockedUntil` = audit timestamp + 24 hours.
4. **Data:** the route shows the new agent, and both agents' schedules are up to date.

**Refusal checks – after every refused attempt**

1. **Route unchanged:** same agent, `locked: false`.
2. **Audit:** no new `ROUTE_REASSIGNED` entry (test case 46).
3. **Email:** no new email to anyone (test case 51).
4. **Error:** the API returned a 4xx with a clear error code, and the UI message names the failed rule in plain words.

### 3.2 Audit log test cases

**Preconditions for all audit test cases:** an API client (e.g. Postman) with Tsvetanka's (admin) token, and access to the log tool used by the team (e.g. Kibana or Grafana).

#### Test case 45 – Check the audit log entry through the API after a successful reassignment

- **Priority:** High
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Write down the current UTC time as `T_before`.
2. Reassign R-101 to Dimitar. Save the `X-Request-Id` header from the response.
3. Send:

   ```http
   GET /api/v1/audit-logs?entityType=ROUTE&entityId=R-101&from={T_before}
   Authorization: Bearer {admin_token}
   ```

4. Open the same entry in the dashboard (Admin → Audit log, filter by route R-101) and compare.

**Expected result**

- Status **200**, with exactly **one** item in the response.
- The item matches this, field by field:

  ```json
  {
    "eventType": "ROUTE_REASSIGNED",
    "entityType": "ROUTE",
    "entityId": "R-101",
    "campaignId": "camp_A",
    "fromAgentId": "AG-01",
    "toAgentId": "AG-05",
    "actor": { "userId": "M1", "role": "CAMPAIGN_MANAGER" },
    "timestamp": "<UTC, between T_before and now>",
    "lockedUntil": "<timestamp + 24 hours>",
    "channel": "ADMIN_UI",
    "requestId": "<same as the X-Request-Id header>"
  }
  ```

- No field is empty or `null`.
- The dashboard shows the same values. It may show times in your timezone, but the API value is in UTC.

---

#### Test case 46 – Check that a refused reassignment doesn't create an audit entry

- **Priority:** High
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Maria Dimitrova (refused: she has R-201 at the same time)

**Steps**

1. Write down `T_before`.
2. Send the reassignment through the API:

   ```http
   POST /api/v1/routes/R-101/reassign
   Authorization: Bearer {manager_token}
   Content-Type: application/json

   { "agentId": "AG-02" }
   ```

3. Send the same `GET /api/v1/audit-logs…` request as in test case 45.

**Expected result**

- Step 2 returns **409** with an error code such as `OVERLAP` and the clashing route `R-201`.
- Step 3 returns **200** with **no** `ROUTE_REASSIGNED` item.
- If refused attempts are logged (see assumption 7), there's one `ROUTE_REASSIGNMENT_REJECTED` item with `"reasons": ["OVERLAP"]`.

---

#### Test case 47 – Check that the route history shows every reassignment in order

- **Priority:** Medium
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Dimitar Vasilev, then (after the 24-hour lock) ⇒ Todor Angelov

**Steps**

1. Reassign R-101 to Dimitar.
2. After the lock ends (or using the clock override), reassign R-101 to Todor.
3. Send `GET /api/v1/audit-logs?entityType=ROUTE&entityId=R-101`.

**Expected result**

- Two `ROUTE_REASSIGNED` items, oldest first.
- First: `AG-01 → AG-05`. Second: `AG-05 → AG-09`. The second item's `fromAgentId` equals the first item's `toAgentId`.

---

#### Test case 48 – Find the reassignment in the application logs

- **Priority:** Medium
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Reassign R-101 to Dimitar and copy the `X-Request-Id` header.
2. In the log tool, search for that request ID.

**Expected result**

- The logs show the whole flow for that request: request received, the three rule checks passed, audit entry written, two emails queued, route locked.
- No `ERROR` lines for that request.
- No personal data or secrets in the logs: no email addresses, phone numbers or tokens.

---

#### Test case 49 – Reassign a route while the audit service is down

- **Priority:** High
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Make the audit service fail (with a fault-injection flag, or by stopping it on the test environment).
2. Send the reassignment through the API.
3. Bring the audit service back and check the route, the audit log and the inbox.

**Expected result**

- Step 2 returns a **5xx** error (e.g. 503) with a clear message.
- R-101 still belongs to Ivan and isn't locked. There's no audit entry and no email (see assumption 6).
- A change without an audit trail must never happen.

### 3.3 Email test cases

**Preconditions for all email test cases:** the test environment sends email to Mailpit, and the inbox is emptied before each test:

```http
DELETE {mailpit}/api/v1/messages
```

> **Using a real inbox instead:** if the test environment sends real emails, use team test mailboxes (for example `qa+ivan@company.com`) and do the same checks by opening the mailbox.

#### Test case 50 – Check that both agents get the right email

- **Priority:** High
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Reassign R-101 to Dimitar.
2. Every 10 seconds, for up to 2 minutes, send `GET {mailpit}/api/v1/messages` until two messages arrive.
3. Find each agent's email:

   ```http
   GET {mailpit}/api/v1/search?query=to:dimitar.vasilev@qa.oppizi.test
   GET {mailpit}/api/v1/search?query=to:ivan.petrov@qa.oppizi.test
   ```

4. Open each one with `GET {mailpit}/api/v1/message/{ID}` and check its content.

**Expected result**

- Step 2: `messages_count` is exactly **2**, with nobody in CC or BCC.
- **Dimitar's email (new agent):** the subject names the route and the campaign. The body has the route ID, campaign name, date, time window *with timezone*, area, location type and a contact person.
- **Ivan's email (previous agent):** it says clearly that R-101 is no longer his and repeats the route details. It may show Dimitar's name, but not his phone or email (see assumption 9).
- **Both:** a valid sender address, both HTML and plain-text versions, and no leftover template placeholders such as `{{route_id}}`.

---

#### Test case 51 – Check that no email is sent after a refused reassignment

- **Priority:** High
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Maria Dimitrova (refused for overlap)

**Steps**

1. Try the reassignment (refused, as in test case 46).
2. Wait 2 minutes, then send `GET {mailpit}/api/v1/messages`.

**Expected result:** `messages_count` is **0**.

---

#### Test case 52 – Reassign a route to an agent whose email can't be delivered

- **Priority:** Medium
- **Data:** Campaign A → Elena Nikolova → R-113 ⇒ Petar Kolev
- **Setup:** make Petar's address fail in one of these ways:
  - **Mailpit (simplest):** start it with `--smtp-allowed-recipients` set to a regular expression of the addresses it should accept. Every other address is refused with `550 5.1.0 Requested action not taken: mailbox unavailable`. Mailpit's regular expressions can't say "everything except Petar", so list the allowed addresses instead. For this test, `^elena\.nikolova@qa\.oppizi\.test$` is enough.
  - **A stub of the notification service** that returns a hard bounce for `petar.kolev@qa.oppizi.test`.
  - **The email provider's test mode,** if the test environment uses a real provider (for example, Amazon SES has a special address that always bounces).

**Steps**

1. Reassign R-113 to Petar and copy the `X-Request-Id`.
2. Check the email status for that request:

   ```http
   GET /api/v1/notifications?requestId={X-Request-Id}
   ```

3. Check the inbox in Mailpit: `GET {mailpit}/api/v1/messages`.

**Expected result**

- The reassignment stands: R-113 belongs to Petar and is locked.
- Step 2 shows two emails: Elena's `DELIVERED`, and Petar's `FAILED` with the Mailpit setup (refused when sending) or `BOUNCED` with the stub or provider setup.
- Petar's email isn't retried over and over: a 550 error is permanent.
- Step 3 shows only one message, Elena's. Petar's isn't in Mailpit.
- The failure is visible to the manager or to support, so someone can call Petar.

---

#### Test case 53 – Reassign a route while the email service is down

- **Priority:** High
- **Data:** Campaign A → Ivan Petrov → R-101 ⇒ Dimitar Vasilev

**Steps**

1. Stop Mailpit (or block the email provider).
2. Reassign R-101 to Dimitar.
3. After 5 minutes, start Mailpit again and wait 2 more minutes.
4. Send `GET {mailpit}/api/v1/messages` and `GET /api/v1/notifications?requestId={X-Request-Id}`.

**Expected result**

- Step 2 succeeds: the route moves to Dimitar, is locked and has its audit entry (see assumption 8).
- While the service is down, the two emails wait with status `QUEUED` / `RETRYING`.
- After step 3, `messages_count` is exactly **2**: each email is sent once, with no duplicates.

---

## 4. Bug Reporting Sample

The build number, IDs and log values below are illustrative.

| Field | Value |
| --- | --- |
| **ID** | BUG-142 |
| **Title** | Reassignment allowed when the agent's routes overlap across timezones |
| **Component** | Admin dashboard → Route reassignment (overlap check) |
| **Environment** | QA staging (qa.oppizi.test), build 3.18.0-rc2, Chrome 131 on macOS 15 |
| **Date found** | 28 Nov 2026 |
| **Reported by** | QA team |
| **Found by** | Test case 25 |
| **Severity** | Major – one agent is booked on two routes at the same time |
| **Priority** | High – blocks release for clients with campaigns in more than one timezone |
| **Reproducible** | Always (5 out of 5) |
| **Status** | New |

**Summary**

If the receiving agent already has a route in a campaign in another timezone, the reassignment goes through even though the two routes overlap in real time. The check seems to compare the times as written, without converting them to the same timezone.

**Preconditions**

- Logged in as Georgi Stanchev (manager).
- R-501 (Sydney Summer Sampling, Sydney timezone) belongs to Dimitar Vasilev on 18 Dec 2026, 18:00–20:00 Sydney time (07:00–09:00 UTC).
- R-112 (Spring Coffee Launch, Sofia timezone) belongs to Ivan Petrov on 18 Dec 2026, 10:00–12:00 Sofia time (08:00–10:00 UTC).
- The two routes overlap from 08:00 to 09:00 UTC, which is 10:00–11:00 in Sofia.

**Steps to reproduce**

1. Go to Campaigns → Spring Coffee Launch → Routes → R-112.
2. Click **Reassign**.
3. Choose Dimitar Vasilev. The agent list shows him as "Available".
4. Click **Confirm**.

**Expected result**

The reassignment is refused with a message like *"Dimitar Vasilev already has a route at 10:00–11:00 (your time)"*. R-112 stays with Ivan: no audit entry, no emails, no lock.

**Actual result**

- "Route reassigned" is shown and the API returns 200.
- R-112 now belongs to Dimitar, and his schedule shows two routes at the same time.
- An audit entry is written and both agents get confirmation emails.
- R-112 is locked for 24 hours, so the manager can't fix the double booking.

**Evidence**

```http
POST /api/v1/routes/R-112/reassign
Authorization: Bearer {manager_token}
Content-Type: application/json

{ "agentId": "AG-05" }
```

```http
HTTP/1.1 200 OK
X-Request-Id: 7f3c9a1e-58d2

{ "routeId": "R-112", "agentId": "AG-05", "lockedUntil": "2026-11-29T14:12:05Z" }
```

Attachments:

- `dimitar_schedule_18dec.png` – Dimitar's schedule with both routes
- `reassign_R-112.mp4` – screen recording of the steps
- `session.har` – network log of the session
- Audit entry `al_88412` and the two Mailpit message IDs

**Notes**

- Overlaps in the same timezone are caught correctly (test case 9 passes), so the check exists but ignores timezones.
- The opposite case is also wrong: if R-501 is moved to 10:00–12:00 Sydney time (no real overlap), the reassignment is refused.
- The agent list shows the same wrong "Available" status, so it probably uses the same faulty check.

**Impact**

The agent list shows Dimitar as available, so the double booking is likely to go unnoticed until the day itself. One of the two routes won't be walked, and the client pays for distribution that never happens. The lock also blocks an immediate fix.

**Workaround**

None during the lock. Once it ends (29 Nov, 16:12 Sofia time), Georgi can move R-112 to another free outdoor agent. Moving R-501 instead isn't possible: Sydney Summer Sampling started at 15:00 Sofia time on 28 Nov, so its routes can no longer be reassigned.

**Possible cause**

Route times are compared in their local timezones instead of being converted to UTC first.

---

## 5. Assumptions & Risks

### 5.1 Unclear or assumed behaviour

The feature description is short, and several behaviours could reasonably work more than one way. Below is what this suite assumes for each. These questions should go to the product owner **before** testing starts, because a different answer changes the expected results of the test cases listed next to it.

**Rules**

| # | What we assume | Test cases | Question for the product owner |
| --- | --- | --- | --- |
| 1 | "Location types match" means the route's type (indoor/outdoor) must equal the receiving agent's type on their profile. | 13, 14 | Is the type stored on the agent, on their other routes, or on the campaign? Is there a "both" option? |
| 2 | "Before the campaign start date" means before the exact start date and time, in the campaign's timezone. At the exact start time it's already too late. | 18, 19, 20 | Date only, or date and time? Whose timezone counts: the campaign's, the manager's or the server's? |
| 3 | Two routes overlap when their time windows intersect, measured in UTC. Back-to-back routes are fine. Cancelled routes don't count. | 4, 9–12, 21–25 | Should there be travel time between routes? Do draft or completed routes count? |
| 4 | When several rules fail, the error lists all of them. | 14 | All of them, or just the first one? |

**Lock**

| # | What we assume | Test cases | Question for the product owner |
| --- | --- | --- | --- |
| 5 | The lock blocks every change to the route (reassigning, editing, unassigning, deleting), by every role, for 24 real hours. | 29–35 | Can a Super Admin override it? Does it stop the agent from starting the route in the app? |

**Audit and email**

| # | What we assume | Test cases | Question for the product owner |
| --- | --- | --- | --- |
| 6 | The audit entry is saved together with the reassignment: no audit entry, no reassignment. | 49 | Is the audit written immediately, or later through events that might be delayed? |
| 7 | Refused and unauthorised attempts are logged too. | 37, 46 | Are failed attempts part of the audit log? |
| 8 | Emails are sent in the background within 2 minutes. If email fails, the reassignment still stands, and the email is retried. | 50, 52, 53 | What's the delivery time and retry policy? Who is told about a bounce? |
| 9 | The previous agent's email shows the new agent's name only. Times in emails always include the timezone. | 50 | What should each email say, and in which language? |

**Access**

| # | What we assume | Test cases | Question for the product owner |
| --- | --- | --- | --- |
| 10 | An overlap error doesn't reveal campaigns or clients the manager can't see. | 11 | What exactly may the message show? |
| 11 | Managers can reassign only in their own campaigns, and only to agents in their own team. | 37, 38, 41 | Can a manager give a route to an agent from another team? |
| 12 | Routes are reassigned one at a time. | All | Is there a bulk option? If one route in a batch fails, does the whole batch fail? |
| 13 | Super Admins can read the whole audit log; managers can read entries for their own campaigns only; viewers and agents can't read it. | 43 | Who may read the audit log, and for which campaigns? |

**One thing needed from the team:** the time-based tests (18, 19, 20, 31, 35, 47) need a way to set the clock on the test environment. Without it, they can only be run at specific times of day, and 35 and 47 have to wait 24 hours for the lock to end.

### 5.2 Key risks if edge cases aren't covered

| Risk | What would happen | Level | Covered by test cases |
| --- | --- | --- | --- |
| Timezones handled wrongly in the start or overlap check | Agents booked twice, or valid moves blocked; clients pay for streets nobody walked | High | 20, 25 |
| Rules checked only in the UI | Anyone with API access can skip every rule | High | API run of every negative test, 38–40 |
| Two users acting at the same moment | The same agent in two places, or two "winners" for one route | High | 26, 27, 28 |
| Rules checked only when the page loads | Clashes created between opening and confirming the dialog | High | 12, 17, 42 |
| Mistakes at the exact boundaries | Back-to-back shifts refused, or one-minute overlaps let through; lock ends early or late | High | 18, 21, 22, 31 |
| Gaps in the lock (bulk edit, CSV import, API, mobile) | The route is changed again with no trace, which defeats the purpose of the lock | High | 30 |
| Audit entry missing or incomplete | Disputes with agents or clients can't be settled | High | 44, 45, 48, 49 |
| Email lost, sent twice or wrong | The agent misses the shift or goes to the old route | High | 28, 50–53 |
| Data from other campaigns or clients leaks | Privacy and contract breach (GDPR for EU agents) | High | 11, 37, 43 |
| Mobile app not updated | The agent walks a route that's no longer theirs | Medium | 5 |
| Lock too wide | Unrelated routes frozen, slowing down operations | Low | 32 |
| Slow overlap check for agents with very full schedules | The dialog times out at busy planning times | Low | Not covered here; needs a separate performance check |

---

## 6. Checklist for Regression Impact

Reassignment touches route scheduling, the field app, reports, notifications and the audit log, so it can break flows that were never edited. The checklist is grouped by the system components from Part 1. Run it on the release candidate and tick each item off as it passes.

**Campaign Dashboard**

- [ ] Campaign creation (Journey 1): the geolocation, QR pool and flyer stock checks still run, and the new campaign ends up in Draft
- [ ] Changing a campaign's start date, including moving it earlier right after a reassignment
- [ ] Campaign status changes (Draft → Scheduled → Running → Completed or Cancelled) while some routes are locked
- [ ] Creating a route and assigning it for the first time: the overlap and location type checks behave as before
- [ ] Editing a route that isn't locked: time, area, location type
- [ ] Cancelling or deleting a route frees the agent's time for other routes
- [ ] Bulk edit and CSV import respect the 24-hour lock
- [ ] Duplicating a campaign doesn't copy locks or reassignment history
- [ ] Changing an agent's location type, and deactivating or reactivating an agent who has future routes
- [ ] Permissions for all other dashboard actions are unchanged

**Field Agent Mobile App**

- [ ] The new agent sees the reassigned route; the previous agent no longer does (also after being offline)
- [ ] Flyer scan on a reassigned route (Journey 2): the new agent's scans are accepted; the previous agent's are refused
- [ ] Check-in/out and GPS tracking work on a reassigned route
- [ ] Push notifications aren't sent twice alongside the new emails

**Reporting Engine**

- [ ] Delivery and performance metrics (flyers scanned, conversions) are credited to the agent who actually did the work
- [ ] Campaign progress and coverage reports show the current agent for each route
- [ ] Agent hours and payouts use the final agent
- [ ] Client dashboards and exports are unchanged

**APIs and Microservices**

- [ ] The agent API accepts scan data from the new agent and refuses it from the previous one
- [ ] Webhooks and external integrations (e.g. a `route.updated` event) fire once per reassignment, with the new agent
- [ ] Other email templates (route assigned, campaign reminders) look and work as before, and the shared email queue isn't slower
- [ ] With the feature flag off, everything behaves as it did before the release

**Data Services**

- [ ] QR validation checks a flyer against the route's current agent and campaign
- [ ] Geofencing still uses the route's area, which doesn't change on reassignment
- [ ] Route optimisation can't move a locked route or create an overlap for an agent
- [ ] Existing audit log events are still written in the same format; the audit log screen's filters and export handle the new event
- [ ] Deleting an agent's personal data (GDPR request) works alongside audit entries that name that agent
- [ ] Times and daylight-saving changes display correctly across the dashboard and the app
