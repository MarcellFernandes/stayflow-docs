# Dashboard Metrics Reference

## Overview

This document defines the operational metrics displayed in the Stayflow Digital Guest Check-In dashboard.

These metrics provide visibility into guest progress, system performance, and regulatory workflows. Dashboard values reflect aggregated reservation activity within the selected reporting scope.

Metrics are intended for monitoring — not configuration — and serve as a factual operational snapshot.

---

## Key Metrics

### Check-Ins Completed

Number of reservations where the guest has successfully finished the digital check-in process and all required validations have passed.

This includes:

- identity validation
- document verification
- FRNH generation

---

### Pending Check-Ins

Reservations where the digital check-in invitation exists but guest completion has not yet occurred.

This includes:

- not started sessions
- in-progress submissions

---

### Abandoned Check-Ins

Check-in sessions that were initiated but not completed within expected operational thresholds.

Abandonment may result from:

- session interruption
- guest exit before submission
- validation failure without retry

---

### Reminders Sent

Total number of automated reminder notifications delivered to guests for pending digital check-in completion.

Includes:

- email reminders
- SMS reminders (if enabled)

---

### FRNHs Generated

Count of legally compliant guest registration documents successfully produced by the system.

This metric confirms document pipeline integrity.

---

### Integration Failures

Number of synchronization attempts with the PMS that did not complete successfully.

Failures may include:

- connectivity interruption
- authentication errors
- system downtime

Retry mechanisms may resolve these automatically.

---

### Average Completion Time

Mean duration between invitation dispatch and successful check-in completion.

This metric helps evaluate guest engagement efficiency.

---

## Data Behavior

- Metrics update in near real-time or scheduled refresh intervals.
- Values may reflect property-specific or system-wide scope depending on dashboard configuration.
- Historical exports support audits and reporting workflows.

---

## Operational Context

Dashboard metrics enable staff to:

- monitor guest participation trends
- detect workflow bottlenecks
- confirm compliance pipelines
- track integration reliability

Metrics are observational indicators and do not modify system state.
