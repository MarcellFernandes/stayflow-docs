# Handle PMS Integration Failure

This guide explains how to respond when the digital guest check-in system cannot successfully synchronize data with the Property Management System (PMS).

Integration failures are operational issues — they do not stop guest check-in, but they require corrective action to maintain data consistency and legal records.

---

## Recognize an integration failure

Common indicators include:

- guest status not updating inside the PMS
- missing guest records
- FRNH or registration documents not appearing
- dashboard alerts in the check-in system
- reception staff reporting missing check-in data

The guest workflow may still complete successfully — the issue is data synchronization.

---

## Step 1 — Confirm the failure scope

Before acting:

1. Check if the issue affects:
   - a single reservation
   - multiple reservations
   - all recent check-ins

2. Verify PMS availability:
   - confirm PMS is online
   - test access locally

If PMS is offline, wait for restoration before retrying synchronization.

---

## Step 2 — Review synchronization status

Open the check-in administration panel:

1. Navigate to:

   **Dashboard → Integration Status**

2. Locate the affected reservation.
3. Review error indicators such as:
   - transmission timeout
   - authentication failure
   - database rejection
   - format mismatch

Record the error message for troubleshooting.

---

## Step 3 — Attempt manual resynchronization

Most failures resolve with a manual retry:

1. Select the affected reservation.
2. Click:

   **Retry PMS Sync**

3. Wait for confirmation.

If successful:

- verify guest data inside PMS
- confirm document availability

Repeat for additional reservations if needed.

---

## Step 4 — Validate data integrity

After synchronization:

- confirm guest identity fields
- verify room assignment
- check document attachments
- confirm FRNH availability

Any discrepancies should be corrected immediately.

---

## Step 5 — Escalate persistent failures

If manual retries fail:

1. Collect diagnostic details:
   - reservation ID
   - error code/message
   - timestamp
   - PMS version

2. Notify technical support or IT staff.

Avoid repeated retries without diagnosis — this may overload queues.

---

## Step 6 — Maintain guest operations

While integration is being resolved:

- reception can proceed using the check-in system interface
- documents remain accessible inside the check-in platform
- guest arrival is not blocked

If PMS access is required:

- temporarily reference check-in system records
- complete PMS entry manually if operationally necessary

---

## Special scenario — PMS offline mode

If PMS is temporarily unavailable:

- the check-in system stores completed data
- automatic retry continues in the background
- no guest action is required

Reception should monitor dashboard alerts until synchronization resumes.

---

## Prevention practices

To reduce integration failures:

- keep PMS software updated
- verify token/authentication settings
- maintain stable network connectivity
- review integration logs periodically

Routine monitoring prevents escalation.

---

## Troubleshooting reference

### Sync retry fails repeatedly

Possible causes:

- PMS authentication expired
- API endpoint unavailable
- local firewall blocking communication

Action:

- revalidate credentials
- test network connectivity
- escalate to IT support

---

### Data appears partially synced

Cause:

- interrupted transmission

Action:

- perform manual resync
- confirm PMS record integrity

---

### Dashboard shows delayed sync

Cause:

- queued retry cycle

Action:

- allow background retry
- monitor status

---

## Operational notes

Integration failures affect data synchronization — not guest completion.

The check-in system is designed to:

- continue operating independently
- preserve legal records
- retry transmission automatically

Reception workflow should remain uninterrupted.

---

## Summary

When integration fails:

1. Identify the scope
2. Confirm PMS availability
3. Retry synchronization
4. Validate records
5. Escalate if necessary

Quick response ensures operational continuity and legal compliance.

---
