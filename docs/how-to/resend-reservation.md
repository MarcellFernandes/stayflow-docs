# Resend Reservation Data to the Digital Check-In System

This guide explains how to resend reservation information from the PMS to the digital check-in system when the original synchronization fails or becomes inconsistent.

Resending ensures the guest receives access to the correct check-in workflow and that legal documentation can proceed normally.

---

## When resending is required

Resend reservation data when:

- the guest did not receive the check-in link
- reservation details were changed
- synchronization errors are visible
- the digital check-in record is missing
- status indicators appear inconsistent

Always verify before resending to avoid duplicates.

---

## Step 1 — Verify reservation integrity

Inside the PMS:

1. Locate the reservation.

2. Confirm required fields:
   - guest name
   - email address
   - phone number
   - assigned room/unit

3. Check arrival dates and status.

Correct any missing or incorrect data first.

Resending invalid data causes repeated failures.

---

## Step 2 — Check current synchronization status

Open the integration or check-in panel:

- confirm whether a record already exists
- review error indicators
- inspect last sync timestamp

If synchronization appears healthy, resending may not be necessary.

---

## Step 3 — Initiate manual resend

From the PMS or integration panel:

1. Select **Resend Reservation** (or equivalent action).
2. Confirm the resend operation.
3. Wait for system acknowledgment.

Avoid repeated clicks — allow the process to finish.

---

## Step 4 — Confirm successful transmission

After resending:

1. Verify a digital check-in record is created or updated.
2. Confirm status returns to **Pending** or **In Progress**.
3. Check that a guest notification was triggered.

If no update occurs, investigate integration logs.

---

## Step 5 — Notify the guest (if necessary)

If automated messaging fails:

- manually resend the check-in link
- confirm the guest receives it

Do not assume delivery without verification.

---

## Handling resend failures

If the resend fails:

Possible causes:

- PMS integration outage
- network disruption
- invalid guest contact data
- token generation errors

Actions:

1. Review system logs.
2. Retry once after corrections.
3. Escalate to technical support if failure persists.

Repeated retries without diagnosis may worsen inconsistencies.

---

## Avoiding duplicate records

To prevent duplication:

- confirm the existing record before resending
- do not resend multiple times in rapid succession
- monitor status updates after each action

Duplicate records create guest confusion and compliance risk.

---

## Best practices

- always validate reservation data first
- resend only when justified
- monitor system feedback
- confirm guest notification delivery
- document repeated failures

Controlled resending maintains system reliability.

---

## Operational notes

Manual resend capability:

- restores failed integrations
- preserves guest workflow continuity
- prevents reception bottlenecks
- protects compliance timelines

Resending is a recovery action — not routine operation.

---

## Summary

To resend reservation data:

1. Validate reservation information
2. Check sync status
3. Initiate resend
4. Confirm record creation
5. Verify guest notification

Proper resend handling keeps the digital check-in workflow intact.

---
