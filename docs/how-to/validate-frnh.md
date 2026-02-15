# Validate FRNH Generation

This guide explains how to verify that the legally required FRNH (National Guest Registration Form PDF) was successfully generated after a guest completes digital check-in.

FRNH validation is critical for regulatory compliance, audit readiness, and operational assurance.

---

## Why FRNH validation matters

The FRNH document serves as the official legal guest record. Failure to generate it can expose the property to compliance risks.

Validation ensures:

- required legal data was captured
- the document is stored correctly
- PMS synchronization succeeded
- audit trails remain intact

Reception or administrative staff should confirm FRNH generation as part of standard operational checks.

---

## When to perform validation

FRNH verification is recommended:

- after guest status changes to **Completed**
- during daily compliance checks
- before guest arrival confirmation
- when investigating system warnings
- after PMS synchronization issues

Routine validation prevents last-minute surprises.

---

## Step 1 — Confirm check-in completion status

Inside the PMS or check-in dashboard:

1. Locate the guest reservation.
2. Confirm status reads **Completed**.
3. Check for any warning indicators.

If status is not completed, resolve the underlying issue first.

---

## Step 2 — Locate the FRNH record

Navigate to the guest documentation panel:

1. Open the reservation details.
2. Select **Documents**.
3. Locate the FRNH entry.

A valid record should display:

- document timestamp
- generation confirmation
- file size indicator
- verification status

Missing entries require escalation.

---

## Step 3 — Preview the generated document

Open the FRNH preview:

Verify that it contains:

- guest identification details
- reservation information
- digital signature
- document integrity markers

Ensure the PDF renders correctly without corruption.

---

## Step 4 — Confirm storage integrity

Check that the document is:

- stored in the guest record
- accessible from the PMS (if synchronized)
- linked to audit logs

Broken links or missing files indicate storage failure.

---

## Step 5 — Verify PMS synchronization (if applicable)

If PMS integration is active:

1. Open the reservation in the PMS.
2. Confirm FRNH availability or metadata reference.
3. Check synchronization logs.

If the PMS is offline:

- confirm retry queue is active
- monitor pending synchronization status

---

## Handling common validation issues

### FRNH not generated

Possible causes:

- incomplete guest submission
- document validation failure
- system interruption

Action:

- review guest record warnings
- re-trigger generation if available
- escalate to system support

---

### Corrupted or unreadable PDF

Action:

- regenerate document
- verify storage service status
- confirm system integrity
- open an IT ticket

---

### PMS missing FRNH reference

Action:

- retry synchronization
- inspect integration logs
- confirm PMS connectivity

---

## Escalation protocol

Escalate when:

- FRNH repeatedly fails generation
- document storage errors persist
- synchronization cannot complete
- compliance warnings appear

Document all actions in the audit trail.

---

## Best practices

- validate FRNH generation routinely
- never finalize guest registration without confirmation
- investigate warnings immediately
- maintain audit documentation
- coordinate with IT when anomalies appear

Consistency ensures legal protection.

---

## Operational notes

FRNH validation:

- protects the property legally
- supports audit readiness
- ensures guest data integrity
- prevents compliance penalties

Treat validation as a mandatory operational checkpoint.

---

## Summary

To validate FRNH generation:

1. Confirm guest status is completed
2. Locate the FRNH record
3. Preview the document
4. Verify storage integrity
5. Confirm PMS synchronization

Proper validation safeguards both operations and compliance.

---
