# Status Lifecycle Reference

## Purpose

This document defines the lifecycle states of a digital guest check-in session and explains how transitions occur between them.

The lifecycle model ensures consistent operational behavior, visibility for staff, and reliable compliance workflows.

This is a system reference — not an operational guide.

---

## Overview

Every reservation synchronized with the digital guest check-in platform progresses through a defined lifecycle.

The lifecycle communicates:

- guest progress
- system readiness
- compliance status

States are intentionally simple to allow rapid interpretation by reception staff and administrators.

---

## Lifecycle States

The system uses three primary operational states.

### Pending

**Meaning:**
The guest has not started the digital check-in process.

**Characteristics:**

- invitation sent
- no form interaction recorded
- FRNH not generated

**Operational Interpretation:**

Reception should expect guest action or provide reminders.

---

### In Progress

**Meaning:**
The guest has begun completing the check-in form but has not finalized submission.

**Characteristics:**

- partial data saved
- validation incomplete
- session resumable

**Operational Interpretation:**

Guest intent exists; assistance or reminders may be appropriate.

---

### Completed

**Meaning:**
All required data has been validated and the check-in process is finished.

**Characteristics:**

- identity verification successful
- FRNH generated
- synchronization ready or complete

**Operational Interpretation:**

Reception confirmation can proceed without paperwork.

---

## State Transition Model

Lifecycle progression follows controlled transitions:

```
Pending → In Progress → Completed
```

Backward transitions do not occur automatically.

Administrative intervention is required to reopen or invalidate a session.

---

## Transition Triggers

### Pending → In Progress

Triggered when:

- guest opens the secure link
- any required field interaction is saved

The session becomes resumable.

---

### In Progress → Completed

Triggered when:

- all mandatory fields validated
- document verification succeeds
- digital acknowledgment recorded

The FRNH is generated immediately after completion.

---

## Exceptional Conditions

The lifecycle is resilient to interruption.

### Session interruption

If the guest stops midway:

- status remains In Progress
- session persists for later continuation

---

### Validation failure

If required checks fail:

- status remains In Progress
- guest must correct errors

Completion is blocked until resolved.

---

### Integration delay

If synchronization with external systems fails:

- session remains Completed
- retries occur in the background

Operational readiness is preserved.

---

## Administrative Overrides

Authorized administrators may:

- reset a session to Pending
- reopen an In Progress session
- invalidate a Completed session

All overrides are audit logged.

---

## Visual Indicators

Dashboards typically represent lifecycle states using intuitive signals:

- Pending → attention required
- In Progress → active engagement
- Completed → operationally ready

Visual consistency reduces interpretation errors.

---

## Lifecycle Persistence

State information is:

- stored transactionally
- protected against corruption
- audit traceable

Lifecycle changes are irreversible without administrative action.

---

## Operational Importance

A clear lifecycle enables:

- predictable reception workflows
- reminder automation
- compliance readiness
- performance monitoring

Ambiguous states are intentionally avoided.

---

## Summary

The status lifecycle provides:

- a simple three-state progression
- deterministic transitions
- interruption resilience
- audit visibility
- operational clarity

It is the foundation for guest progress tracking and system coordination.

---
